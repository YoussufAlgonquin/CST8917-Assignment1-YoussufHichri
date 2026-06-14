# CST8917 Assignment 1: Serverless Computing Critical Analysis

**Name:** Youssuf Hichri
**Student Number:** 041145623
**Course:** CST8917 | Serverless Applications
**Assignment:** Assignment 1: Serverless Computing Critical Analysis
**Date:** June 14, 2026

---

## Part 1: Paper Summary

Hellerstein et al. (2019) make the argument that serverless computing, and more specifically Functions-as-a-Service (FaaS), represents a meaningful but incomplete step forward for cloud programming. The central thesis of the paper is captured in its title: serverless takes one step forward by delivering autoscaling and a pay-per-invocation billing model, but then takes two steps back by fundamentally crippling the developer's ability to work with data and distributed systems efficiently. The authors are not dismissing serverless outright; they are arguing that first-generation FaaS platforms are too limited to serve as a real vehicle for cloud innovation, particularly for the kinds of data-centric and distributed workloads that define modern computing.

The paper identifies a fairly long list of specific limitations. The first is execution time constraints: AWS Lambda, their primary example, terminates function invocations after 15 minutes. Because there is no guarantee a subsequent invocation will run on the same VM, functions cannot safely rely on any locally cached state surviving between calls. This alone rules out a significant class of long-running or stateful workloads.

The second limitation is what the authors call the I/O bottleneck. A single Lambda function can achieve roughly 538 Mbps of network bandwidth on average, which is already an order of magnitude slower than a single modern SSD. It gets worse under concurrency: when 20 Lambda functions share a VM, that bandwidth collapses to around 28.7 Mbps. This means that as you scale out compute, per-function I/O performance actively degrades.

Closely related is the communication-through-slow-storage problem. Lambda functions are not directly network-addressable while running. Two functions that need to exchange data have no choice but to use an intermediary storage service like S3 or DynamoDB. The paper includes benchmarks that make the cost of this concrete: communicating 1 KB through S3 from Lambda takes 108 ms, compared to 290 microseconds for a direct ZeroMQ message between two EC2 instances. That is a difference of roughly three orders of magnitude.

The authors label the deeper architectural consequence of this the data-shipping anti-pattern. Traditional system design wisdom says you should move code to data rather than data to code. FaaS inverts this: functions are spun up in isolation from storage, and data has to be fetched into them on every invocation. This is expensive in latency, bandwidth, and cost, and it is a problem that faster networks alone will not solve because the issue is architectural, not just a matter of tuning.

Limited hardware access is another major gap. FaaS offerings today provision only a slice of a CPU hyperthread and some RAM. There is no API to access GPUs or any other specialized hardware, even though GPU-accelerated workloads like deep learning have become central to modern computing. The paper also argues that FaaS discourages open source service innovation: most scalable open source software was not built for the stateless, ephemeral FaaS execution model, and the FaaS limitations around data and networking make it nearly impossible to build new systems software on top of current offerings.

Finally, FaaS stymies distributed computing. Distributed protocols like leader election, consensus, and transaction coordination require fine-grained, low-latency communication between agents. Forcing all of that through shared storage at S3 or DynamoDB speeds makes these protocols impractically slow and expensive. The paper demonstrates this with a leader election benchmark where each round takes 16.7 seconds and running a 1,000-node cluster costs a minimum of $450 per hour via DynamoDB.

For future directions, the authors propose several characteristics that a more capable cloud programming model should have. First, they call for fluid code and data placement, meaning the infrastructure should be able to physically co-locate computation and data to avoid the data-shipping anti-pattern, while still maintaining logical separation for elasticity. Second, they argue for heterogeneous hardware support, so cloud programmers can access GPUs, accelerators, and other specialized hardware, ideally through high-level abstractions that let the platform compile workloads to the most appropriate hardware. Third, they want long-running, addressable virtual agents: persistent software entities with known identities that can be reached over the network with performance comparable to standard networking, but that remain virtual and dynamically remappable across physical resources. Fourth, they propose what they call disorderly programming, drawing on work in asynchronous and declarative programming models that embrace the loosely-consistent, fine-grained nature of distributed cloud workloads rather than trying to impose sequential semantics on top of them. Fifth, they suggest developing a common intermediate representation for cloud execution, so that different high-level languages and DSLs can share a common compilation target and optimization pipeline.

---

## Part 2: Azure Durable Functions Deep Dive

### Orchestration Model

Azure Durable Functions extends the basic FaaS model by introducing three distinct function types that work together: the client function, the orchestrator function, and the activity function. The client function is a regular Azure Function that starts new orchestration instances by calling into the Durable Task Framework. The orchestrator function defines the workflow logic, calling activity functions in sequence or in parallel and waiting for their results, all while being written in ordinary procedural code using async/await syntax. The activity function is where the actual work happens, each one performing a single discrete task. This is fundamentally different from basic FaaS, where the developer has no built-in orchestration primitive and must instead chain functions together externally through queues or storage. In the basic model, coordinating multi-step workflows means writing your own state management and glue code. Durable Functions encapsulates all of that inside the framework (Microsoft, 2026a).

### State Management

Durable Functions manages state through an event sourcing mechanism built on top of Azure Storage. The orchestrator function does not store its current state directly; instead, the framework records every event that affects the orchestration, such as activity completions and external events, as an append-only log in Azure Storage. When an orchestrator needs to resume after being unloaded from memory, the framework replays the entire event history to reconstruct the current state from scratch. This replay behavior is why orchestrator code must be deterministic. This directly addresses the paper's criticism that FaaS functions are stateless and cannot maintain state across invocations. With Durable Functions, a workflow can pause for hours or days waiting on an external event and then pick up exactly where it left off without any data being lost, because the state is durably checkpointed in the event log (Microsoft, 2026b).

### Execution Timeouts

Regular Azure Functions have a configurable maximum execution timeout that defaults to 5 minutes on the Consumption plan and caps out at 10 minutes. Orchestrator functions in Durable Functions effectively bypass this limit because they are not continuously running. When an orchestrator is waiting on an activity or an external event, it is unloaded from memory entirely. It only consumes compute resources when it is actively executing code, and between those periods it sits dormant as a set of records in storage. This means an orchestration can span days, weeks, or even longer without violating any timeout constraint. Activity functions, however, are still subject to the standard Azure Functions execution limits, since each one runs as a regular function invocation. If an activity needs to perform a long-running operation, it must be designed to complete within the allowed timeout window (Microsoft, 2026c).

### Communication Between Functions

In Durable Functions, orchestrators and activity functions communicate through the Durable Task Framework's internal queuing mechanism. The framework puts work items onto Azure Storage queues, activity workers pick them up and execute the corresponding function, and results are written back through the same durable queue infrastructure. From the developer's perspective, calling an activity function looks like a simple async function call; the framework handles all the queuing and polling transparently. This partially addresses the paper's criticism about slow storage intermediaries. The communication does still flow through Azure Storage, so it is not remotely comparable to direct point-to-point networking. However, the abstraction layer hides the complexity from the developer, and the framework is designed to minimize the round trips required. The key difference from raw FaaS is that the communication pattern is managed and optimized by the runtime rather than left entirely to the developer to implement on top of storage (Microsoft, 2026d).

### Parallel Execution (Fan-Out / Fan-In)

The fan-out/fan-in pattern in Durable Functions lets an orchestrator spawn a large number of activity functions in parallel and then wait for all of them to complete before continuing. The orchestrator calls multiple activity functions without awaiting each one individually, collects the resulting task objects, and then awaits them all together using a pattern like Task.WhenAll. The framework automatically dispatches each activity to a worker and tracks their completion events. This directly addresses the paper's concern about FaaS being unable to coordinate distributed work at scale. In vanilla FaaS, achieving parallel fan-out requires external coordination infrastructure and custom state tracking. Durable Functions makes it a native, first-class pattern with built-in fan-in synchronization. The framework handles the bookkeeping of which sub-tasks have completed and delivers a clean, aggregated result to the orchestrator once all activities finish (Microsoft, 2026e).

---

## Part 3: Critical Evaluation

### Limitations That Remain Unresolved

**The Data-Shipping Anti-Pattern**

Azure Durable Functions does not resolve the data-shipping anti-pattern that the paper identifies as the single biggest architectural shortcoming of FaaS. The paper's core complaint is that serverless functions are physically separated from the data they operate on, which forces the system to repeatedly pull data across a network boundary rather than running computation where the data already lives. Durable Functions does nothing to change this. Activity functions still execute on workers that are isolated from data stores, and every piece of data they need must be fetched over the network from Azure Storage, Azure SQL, Cosmos DB, or whatever backing store the developer is using. The orchestration layer adds workflow coordination on top of FaaS, but it does not give the runtime any mechanism to co-locate compute with data. The result is that data-intensive workloads like ML model training or large-scale ETL, the exact cases the paper uses to demonstrate how badly Lambda performs, would fare no better in Durable Functions. The framework is a workflow tool, not a data-placement system, and those are fundamentally different problems.

**Specialized Hardware Access**

The paper flags the total absence of GPU and custom hardware access in FaaS as a major limitation for software innovation, and Azure Durable Functions does not change this situation at all. Durable Functions runs activity functions on the Azure Functions runtime, which still provisions only general-purpose compute. If an activity function needs GPU access for model inference or any other accelerated workload, there is no API or mechanism within Durable Functions to request it. The developer would have to break out of the serverless model entirely, calling an external Azure service like Azure Machine Learning or Azure Batch that provisions GPU-backed compute separately. This is essentially the orchestration workaround the paper already describes, where serverless functions act as orchestrators that kick off work on proprietary autoscaling services rather than doing that work themselves. The hardware limitation persists at the FaaS layer and Durable Functions, as a higher-level abstraction built on top of that layer, inherits it directly.

### Verdict

Durable Functions represents progress in the direction the authors envisioned, but it is more of a pragmatic workaround than a fundamental resolution of the underlying problems.

The paper called for long-running, addressable virtual agents as one of its key future directions, meaning persistent entities with known identities that can coordinate work over time without being bound by ephemeral function lifetimes. Durable Functions delivers something close to this through its orchestrator model and its Durable Entities feature, which allows small pieces of stateful logic to persist in the cloud with their own identity and be addressed by name. The stateless-function lifetime limit, one of the paper's first listed constraints, is effectively bypassed for orchestrators. That is a real architectural advance that aligns with what the paper was asking for.

The fan-out/fan-in pattern also addresses the distributed computing criticism in a meaningful way, at least for the category of workloads that can be decomposed into independent parallel tasks. The paper conceded that embarrassingly parallel workloads were already a reasonable use case for FaaS, and Durable Functions makes that category significantly easier to develop and more reliable to operate.

However, the paper's two deepest criticisms remain untouched. The data-shipping architecture is structural: as long as activity functions execute on isolated compute nodes, they will always be pulling data across a network. And the lack of hardware specialization means the entire class of GPU-accelerated workloads remains outside the serverless boundary. The paper warned that serverless might produce a local minimum, pulling developer effort toward refactoring existing workloads rather than enabling new categories of innovation. Durable Functions mitigates that risk for workflow-oriented applications, but it does not break out of it for data-intensive or hardware-accelerated use cases.

My verdict is that Durable Functions represents a meaningful partial answer. It validates the paper's call for orchestration and long-running agents, and it raises the ceiling of what serverless can do in a practical sense. But it works around the fundamental limitations rather than solving them. The data and hardware problems the paper identified in 2019 are still waiting on a platform-level solution, and Durable Functions, for all its real improvements, is not that solution.

---

## References

Hellerstein, J. M., Faleiro, J., Gonzalez, J. E., Schleier-Smith, J., Sreekanti, V., Tumanov, A., & Wu, C. (2019). Serverless computing: One step forward, two steps back. *Conference on Innovative Data Systems Research (CIDR)*. https://www.cidrdb.org/cidr2019/papers/p119-hellerstein-cidr19.pdf

Microsoft. (2026a). *Durable Functions overview*. https://learn.microsoft.com/azure/azure-functions/durable/durable-functions-overview

Microsoft. (2026b). *Durable Orchestrations*. https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-orchestrations?tabs=csharp&pivots=durable-functions

Microsoft. (2026c). *Azure Functions hosting options*. https://learn.microsoft.com/azure/azure-functions/functions-scale

Microsoft. (2026d). *Durable Functions types and features*. https://learn.microsoft.com/azure/azure-functions/durable/durable-functions-types-features-overview

Microsoft. (2026e). *Fan-out/fan-in scenario in Durable Functions*. https://learn.microsoft.com/azure/azure-functions/durable/durable-functions-cloud-backup



---

## AI Disclosure Statement

AI tools were used in the completion of this assignment. Claude (Anthropic) was used in relevant source research and report writing. Notebook LM was used to turn the paper into different, more digestable, forms of media (podcast and video slideshow) for an easier time understanding the content. It was also used to pull relevant references / citations from the sources found through Claude.
