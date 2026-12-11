# PingHaz:  Signal-Based vs. Asymmetric-Fence Memory Reclamation
### Team: Akanksha Akkihal (aakkihal), Lilly Yang (qingqiny)

#### Final Project Report
## Summary

Our project focuses on implementing a Publish-on-Ping-based hazard pointer to compare with the asymmetric fence-based hazard pointer in Meta's Folly (Facebook Open-Source Library). In our test harness, we implemented distinct safe memory reclamation algorithms (SMRs) including a Folly-style asymmetric fence hazard pointer, regular hazard pointers, epoch-based reclamation (EBR) and a "leaky" version that never frees memory. We then implemented the POP-based hazard pointer, largely inspired by the POP research paper proposed by Singh and Brown. We also integrated POP into Folly's hazard pointer library, introducing a flag that allows replacing the membarrier-based heavy fence in its reclamation path with POP's signal-based pings. To test correctness and benchmark performance, we built lock-free sorted linked lists and ran the experiments on the NCSA Delta Machines (128 cores). The paper compares the distinct algorithms for memory reclamation, discussing the strengths and trade-offs of each on different workloads.

## Background
### Problem
#### Overview on Hazard Pointers
Lock-free data structures let many threads read and update shared data without locks, which is why they scale on multi-core machines. In languages without garbage collection (C, C++, Rust), they need a safe memory reclamation (SMR) scheme. When a writer removes a node, it cannot free it immediately, because another thread may still be reading it.
Hazard pointers (HP) fix this by having readers announce each node before using it.

```text
protect(src):
    do:
        p = src.load()
        my_hazard_slot = p          // announce
        MFENCE                      // make it visible before re-checking
    while p != src.load()           // still reachable?
    return p
```
When a writer removes a node, it doesn’t free it right away. It puts the node on a retired list and later frees only the nodes that no thread has in its hazard slot. This makes HP robust, since a stuck thread can only hold onto a few nodes. The downside is that readers need a fence for every node they visit, which gets expensive when most operations are reads. Epoch-based reclamation (EBR) is much cheaper for readers, but if even one thread gets stuck, no memory can be freed, so memory use can keep growing.

Two newer designs keep Hazard Pointer’s safety but remove the fence from the read path:
Folly’s hazard pointers (from Meta, used in production code like `ConcurrentHashMap` use asymmetric fences. Readers only use a cheap compiler barrier. Before scanning hazard slots, the reclaimer calls Linux `membarrier()`, which forces every thread in the process to execute a memory barrier. Publish-on-Ping (POP) [[2]](#ref-singh2025pop) has readers keep their reservations private, with no fences at all. When a reclaimer wants to scan, it sends a POSIX signal to every thread, and each thread’s signal handler publishes its reservations.

#### Epoch-based reclamation (Test Harness)
The executions are divided into increasing timestamps called epochs. Per operation, the readers announce the current epoch they are executing in and the reclaimers can free the nodes retired in or before an epoch once every thread has completed their execution in it and has transitioned into a more recent epoch. There is a two-epoch gap when freeing in entry in our code so that all the readers that could have seen the node would have either exited or reannounced at a newer epoch. A fence is used per operation and not per node. 

#### Leaky reclamation (Test Harness)
The leaky scheme is designed to only add nodes to the retire list without ever freeing them, so memory grows without bound. It's used as a worst case baseline to compare other schemes against.

## Key Data Structures
For collecting metrics in our test harness, we built we built a lock-free hash set of integers where each bucket contains its own Harris-Michael list. The supported operations include search, insert, and delete. To implement thread safety when multiple threads are reading and modifying the list, we use the compare-and-swap (CAS) atomic CPU instruction. The main functions for the list operations are as follows:
- `insert` first selects the bucket head using `bucket(key)` and then calls `find`, which traverses that list searching for a key. If found found, `insert` returns false. If `find` reaches a larger key or the end of the list, the key is not present. If another thread changes the link to the current node during the traversal, `find` restarts from the head. Else if the current node is marked but not yet unlinked,`find` attempts a single CAS to unlink it. On success, it retires the node and continues the traversal; on failure, it restarts from the head. Once the position is found, `insert` points the new node at the current node and uses a CAS to link it in. If this CAS succeeds, `insert` returns true; otherwise, it calls `find` again.
- `remove` also starts with selecting the bucket head using `bucket(key)` and then calls `find` to check if the key exists. If the key is not found, `remove` returns false. Otherwise, it uses a CAS to logically delete the node by marking the current node's next pointer. If CAS succeeds, it uses another CAS to unlink the current node from the list, retiring the node if the operation succeeds. Else, it calls `find()` to try again to help with unlinking the marked node and retiring it. `remove` returns true only if the marking succeeded.

## Approach
Our implementation has two parts. First, we built a standalone benchmark harness where all memory reclamation schemes use the same interface and run on the same lock-free data structures and workloads. This lets us compare the schemes fairly under the same workload and environment. Second, we integrated Publish-on-Ping (POP) into Meta's Folly OpenSource library by adding a flag to turn on POP to instead of the existing asymmetric fence. This shows how POP works inside a real, production hazard pointer implementation.

### Technologies Used
We wrote everything in C++17. The implementation uses C++ atomics (`std::atomic`, `std::atomic_thread_fence`, and `std::atomic_signal_fence`), POSIX threads and signals (`pthread_kill` and `sigaction`), and the Linux `membarrier(MEMBARRIER_CMD_PRIVATE_EXPEDITED)` system call. We developed and tested the code on Linux x86-64 machines and used AddressSanitizer to catch use-after-free errors. All performance results were collected on NCSA Delta CPU nodes, using 1 to 128 threads.

### Safe Reclamation Schemes

We implemented three standard schemes as baselines: Leaky (never frees memory, giving an upper bound on throughput), epoch-based reclamation (EBR) [[3]](#ref-fraser2004), and textbook hazard pointers [[4]](#ref-michael2004).
Our main focus is the other three schemes, which all remove the fence from the reader's path and move that cost to the reclaimer.

All six schemes share one interface (`begin_op`, `protect`, `retire`, `end_op`), so they run on the same data structures and workloads. A thread calls `begin_op` before each data structure operation and `end_op` after it, which drops any reservations it holds. `protect` safely loads a shared pointer and reserves the node it points to, so the node cannot be freed while the thread uses it. `retire` hands over a node that has been removed from the data structure, and the scheme frees it once no thread can still be reading it.

<a id="hp-asym"></a>
### Hazard Pointers with Asymmetric Fence

This implementation models Folly's Hazard Pointer implementation [[1]](#ref-folly) in a standalone setting. Readers write the node's address to a shared slot with only a compiler barrier, which stops the compiler from reordering but costs nothing at run time. Before scanning the slots, the reclaimer calls `membarrier()`, which makes every core running one of our threads execute a memory barrier. This is an asymmetric fence because the cost of ordering is split unevenly between the two sides. Readers, which run often, pay only a cheap compiler barrier. The reclaimer, which runs rarely, pays a heavy fence, `membarrier()`. Shown in [Figure 1](#fig-hp-membarrier).

<style>
figure { margin: 1.5em 0; text-align: center; }
figure img { max-width: 100%; }
figcaption { font-size: 0.9em; margin-top: 0.4em; }
.pair { display: flex; gap: 2%; text-align: left; }
.pair > div { width: 49%; min-width: 0; }
.pair pre { font-size: 0.8em; overflow-x: auto; }
.subfigs { display: flex; gap: 2%; }
.subfigs figure { width: 49%; margin: 0; }
mark { background: #fff3a3; }
</style>
<a id="fig-hp-membarrier"></a>
 
```text
protect(src):
    do:
        p = src.load()
        my_hazard_slot = p          // announce
        compiler_barrier()          // no CPU fence on the read path
    while p != src.load()           // still reachable?
    return p
 
retire(node):
    my_retired_list.add(node)
    if my_retired_list.size >= THRESHOLD:
        scan()
 
scan():
    membarrier()                    // heavy fence on all cores running our threads
    hazards = all threads' hazard slots
    for node in my_retired_list:
        if node not in hazards:
            free(node)
```
 
*Figure 1. Hazard pointers with Asymmetric fence.*

<a id="hp-signals"></a>
### Hazard Pointers with Signals
 
This scheme keeps the same reader path as [Hazard Pointers with Asymmetric Fence](#hp-asym), but replaces `membarrier()` with POSIX signals. Readers announce each node they are about to use in a shared hazard slot, using only a compiler barrier, so reads stay cheap. When a thread has retired enough nodes, it starts a reclamation pass in which it sends a signal to every other thread and waits until each one has run its signal handler and acknowledged. Running the handler forces each thread's earlier hazard slot writes to become visible, so once all threads have acknowledged, the reclaimer can safely scan the hazard slots and free every retired node that no thread has reserved.
 
Signals can act as a fence because the signal handler runs on the target thread itself. It sees every store that thread made before the signal arrived, including any hazard slot it has just written, even if that store is not yet visible to other cores. The handler then writes the acknowledgement counter, `ack`. Since x86 makes a core's stores visible in order, once the reclaimer observes the new `ack`, it also observes the hazard slot. The kernel entry and exit around signal delivery also drain the core's pending stores, which is similar to giving the thread a full fence only when a reclaimer requests it. Finally, the handler reads `ping_req`, which the reclaimer incremented after the compare-and-swap that unlinked the node. As a result, everything the thread does after the handler returns observes the unlink. If the thread was about to reserve an unlinked node, its validation re-read in `protect()` fails and it retries.
 
<figure id="fig-signals-vs-pop">
<div class="pair">
<div>
<b>(a) HP with signals</b>
<pre><code>protect(src):
    do:
        p = src.load()
        <mark>shared_slot = p</mark>
        compiler_barrier()
    while p != src.load()
    return p
 
retire(node):
    retired.add(node)
    if retired.size &gt;= THRESHOLD:
        scan()
 
scan():
    for each other thread T:
        signal(T)
    wait until all T acknowledge
    H = all shared_slots
    free retired nodes not in H
 
signal_handler():
    acknowledge()
</code></pre>
</div>
<div>
<b>(b) Publish-on-Ping</b>
<pre><code>protect(src):
    do:
        p = src.load()
        <mark>private_slot = p</mark>
        compiler_barrier()
    while p != src.load()
    return p
 
retire(node):
    retired.add(node)
    if retired.size &gt;= THRESHOLD:
        scan()
 
scan():
    for each other thread T:
        signal(T)
    wait until all T acknowledge
    H = all shared_slots
    free retired nodes not in H
 
signal_handler():
    <mark>shared_slot = private_slot</mark>
    acknowledge()
</code></pre>
</div>
</div>
<figcaption><b>Figure 2.</b> HP with signals and Publish-on-Ping.</figcaption>
</figure>
 
### Publish-on-Ping (POP) {#pop}
 
This scheme is our reimplementation of Publish-on-Ping (POP) [[2]](#ref-singh2025pop). Our implementation is the same as [HP with signals](#hp-signals), except for where readers write their reservations. In HP with signals, a reader writes each reservation directly to a shared hazard slot that reclaimers read. In POP, the reader writes it to a private slot that no other thread ever reads, so reservations stay in the reader's own cache and are never shared during normal operation. Reservations are made visible only on demand: when a reclaimer signals a thread, that thread's signal handler copies its private slots to its shared slots and then acknowledges. Shown in [Figure 2](#fig-signals-vs-pop).
 
### Development and Debugging of Publish-on-Ping
 
We built POP incrementally, starting from hazard pointers with signals. That scheme already removes the fence from the reader's path. POP changes one thing: readers write reservations to private slots and copy them to the shared slots only when a reclaimer asks. Making this simple change correctly involved solving several problems, and we applied concepts from the course to make our design decisions, including memory consistency, cache coherence and synchronization.
 
**Private and shared slots.** Each thread has two arrays of slots, kept on separate cache lines. The private slots are written by the thread in `protect` and read only by that same thread, so their cache line stays in the thread's own core. The shared slots are read by reclaimers during a scan. The shared slot is updated only when the thread is pinged. The motivation for private slots is to reduce cache coherence traffic.
 
**Publishing on ping.** The signal handler copies the private slots into shared slots and then acknowledges. The reclaimer already waits for every acknowledgment before scanning, so by the time it scans, every thread's current reservations are in the shared slots.
 
**Problem - Signal coalescing.** In HP with signals, a simple acknowledgement counter (`ack++`) seemed sufficient. In POP it is not, because the handler now publishes data, so it matters exactly when the handler ran. Linux does not queue signals. If a thread receives a second `SIGUSR1` while one is already pending, the two are merged and the handler runs only once. Several reclaimers can also ping the same thread at once. In both cases, one handler run can answer several pings, and a reclaimer cannot tell whether that run happened after its own ping.
 
We fixed this with a request and acknowledgement pair per thread:
 
```text
reclaimer:  req = ++T.ping_req;  signal(T);  wait until T.ack >= req
handler:    r = ping_req;  publish reservations;  ack = r
```
 
Now a single handler run can safely answer several merged pings, and concurrent reclaimers each wait for their own request number.
 
**Problem - Threads exiting during a ping.** Calling `pthread_kill` on a thread that has already exited is undefined behavior, and a reclaimer walking the list of threads without any locking could signal a thread that was in the middle of exiting. So, we added a mutex. The reclaimer holds it for the entire ping round, from sending the signals to receiving all acknowledgements, and an exiting thread must take the same mutex before removing itself from the list.
 
**Problem - Oversubscription.** After correctness tests passed, throughput collapsed when we ran more threads than cores. The reclaimer spun while waiting for acknowledgments, occupying a core, while the threads it was waiting for could not get scheduled to run their handlers. We changed the wait to spin briefly and then call `sched_yield()`, giving the pinged threads a chance to run. This is a real cost of signal-based reclamation: a reclaimer must wait until every thread has been scheduled, which becomes expensive when threads outnumber cores.
 
### Integration into Folly
 
To test our design in a production codebase, we integrated signal-based hazard pointers into the existing hazard pointer domain of Meta's Folly library [[1]](#ref-folly), behind a compile-time feature flag, `FOLLY_HAZPTR_USE_POP_SIGNALS`, using our standalone POP implementation as the reference. We did the integration in two phases.
 
**First phase: replacing the heavy fence with a ping.** We replaced the heavy fence in `do_reclamation()` with a ping round using the same request and acknowledgement protocol as our standalone design. Since Folly had no list of threads to signal, we added a registry that threads join and leave through Folly's per-thread hazard pointer cache, under the same mutex the reclaimer holds while pinging.
 
**Second phase: private slots.** Each hazard pointer record gained a private slot. Readers write only the private slot, and the signal handler walks a per-thread list of active records and copies each private slot into the published field that the reclaimer reads. When a record is released, both slots are cleared so a recycled record never keeps an old pointer.
 
With the flag on, the full `synchronization_hazptr_test` suite passes all 76 tests, and `concurrency_concurrent_hash_map_test` passes all 54 tests, showing that ConcurrentHashMap works unchanged on top of our signal-based hazard pointers.
 
Our Folly changes are available as a pull request on our fork of Folly at <https://github.com/Q2L2/folly/pull/1>.
 
## Results
 
### Experiment Setup
 
- **Hardware:** NCSA Delta CPU (128 cores and hardware threads per node, 256 GB RAM)
- **Configuration parameters:** number of threads, number of keys, number of list buckets, percentage of reads or updates
- **Labels:** Harris-Michael List (HML), Harris-Michael Hash Table (HMHT), 90% read-heavy loads (R90), 50% update loads (U50), Lower reclamation threshold (T2k)
 
### Experiment Outcomes
 
Asymmetric-fence hazard pointers and publish-on-ping (POP) both improve on the three baselines, in different aspects. They remove textbook Hazard Pointer's per-read fence, which gives up to 33% more throughput on list traversals. Unlike Epoch Based Reclamation (EBR), they keep garbage bounded, at 3.5 to 5x less than EBR on the hash table at 128 threads. When a thread stalls, EBR stops reclaiming and its garbage grows without bound. On read-heavy hash tables at 128 threads, asymmetric fence reaches 92% of the throughput achieved without any reclamation (leaky). Between asymmetric fence and POP, performance is similar but each comes with trade-offs. Asymmetric fence keeps up at high thread counts with less memory, while POP needs a larger retire threshold to match it. Where POP stands out is isolation. It signals only the threads that use the concurrent data structure, while `membarrier` acts as a barrier on every thread in the process, interrupting threads that never touch the data structure.
 
### Advantages over baselines
 
Asymmetric fence and POP keep the safety and bounded garbage of hazard pointers while removing most of textbook hazard pointer's reader-side cost. Each baseline loses to them on a different axis.
 
**Comparison with Textbook hazard pointer.** Both schemes move the fence cost from every protected read to the rare reclamation round. [Figure 3](#fig-results-4-1) shows that, on list traversals with 1 thread, this yields 32--33% more throughput on the 1,000-key list and 24--25% more on the 2,000-key list.
 
**Comparison with Epoch based Reclamation.** [Figure 4](#fig-results-4-2) shows how much deleted memory each scheme is still holding before it can be freed. On the hash table with 128 threads, EBR holds 331K to 452K nodes, while asymmetric fence (`hp_membarrier`) and POP hold only 69K to 98K. This is because EBR can only free memory once every thread has moved past a checkpoint, called an epoch, while hazard pointers can free any node that no thread is currently using. The difference is biggest when one thread gets stuck in the middle of an operation. EBR then can never move past the checkpoint, so it stops freeing memory, and the garbage keeps piling up (1.76M nodes at 32 threads). Therefore, hazard pointers keep memory use under control, and EBR does not.
 
**Comparison with Leaky, trading little throughput for memory.** Leaky never frees memory, so it skips all reclamation work and is usually the fastest, but its memory keeps growing. At 128 threads, it uses 2.45 GB on the read-heavy (R90) hash table and 4.6 GB on the update-heavy (U50) hash table. `hp_membarrier` and POP spend some time freeing deleted nodes, and in return keep memory in the hundreds of MB. On the R90 hash table, `hp_membarrier` gives up 8% of leaky's throughput to use about 5x less memory. The retire threshold controls how much of the trade-off is made. A larger threshold means fewer, bigger reclamation rounds and more throughput, but more memory held before it is freed. Even at these larger thresholds, both POP and `hp_membarrier` stay 11x to 14x below leaky's memory while almost matching its throughput. On U50, `hp_membarrier` and POP match or slightly exceed leaky's throughput, as shown in [Figure 5](#fig-results-4-3). We believe this is because leaky keeps allocating new memory (4.6 GB), which costs page faults and cache locality, while the reclaiming schemes reuse freed nodes.
 
<figure id="fig-results-4-1"><img src="images/graph1.png" alt="Single threaded throughput" style="width:80%"><figcaption><b>Figure 3.</b> Single threaded throughput, removing the per-read fence</figcaption></figure>
 
<figure id="fig-results-4-2"><img src="images/graph2.png" alt="Unreclaimed memory comparison" style="width:100%"><figcaption><b>Figure 4.</b> Unreclaimed memory comparison</figcaption></figure>
 
<figure id="fig-results-4-3"><img src="images/graph3.png" alt="Memory vs throughput trade-off" style="width:80%"><figcaption><b>Figure 5.</b> Memory vs throughput trade-off (U50 hash table, 128 threads)</figcaption></figure>
 
### Publish-on-Ping vs Asymmetric Fence
 
**POP Pros:** The ping costs a constant 5 microseconds per registered thread, so its cost grows linearly with the thread count. As shown in [Figure 6](#fig-graph4), `membarrier`'s cost turns superlinear past 32 threads. To break down reclamation cost, we instrumented each reclamation round with timestamps around three phases: making reservations visible (the `membarrier` call or POP's ping-and-wait), waiting for the thread registry lock (POP only), and scanning and freeing retired nodes.
 
<figure id="fig-graph4"><img src="images/graph4.png" alt="Fence cost per reclamation round" style="width:80%"><figcaption><b>Figure 6.</b> Fence cost per reclamation round: POP ping vs membarrier.</figcaption></figure>
 
<figure id="fig-graph5"><img src="images/graph5.png" alt="Effect of bystander threads" style="width:80%"><figcaption><b>Figure 7.</b> Effect of bystander threads</figcaption></figure>
 
<figure id="fig-graph6"><img src="images/graph6.png" alt="Where each reclamation round spends its time" style="width:80%"><figcaption><b>Figure 8.</b> Where each reclamation round spends its time (hash table, threshold 512)</figcaption></figure>
 
<figure id="fig-graph7"><img src="images/graph7.png" alt="Throughput vs retire threshold" style="width:80%"><figcaption><b>Figure 9.</b> Throughput vs retire threshold (U50 hash table)</figcaption></figure>
 
To model real-world workloads, we designed an experiment with bystander threads that do not touch the concurrent data structure. The two schemes behave differently here. Each `membarrier` call interrupts every running thread of the process, including bystanders, while POP sends signals only to the threads registered as hazard-pointer users. In our experiment, 8 worker threads run the U50 hash-table workload alongside 0 to 112 bystander threads in the same process. Each bystander spins in a loop and counts how often it is interrupted. [Figure 7](#fig-graph5) shows that as bystanders increase from 0 to 112, `hp_membarrier`'s worker throughput drops 14%. Each `membarrier` call must interrupt every running thread in the process, so its cost grows with the total thread count. POP's throughput stays flat at about 17.3 Mops/s because it signals only the threads that use hazard pointers. `hp_membarrier` remains faster, but POP isolates reclamation from the rest of the program, which matters when only a few threads use the shared data structure.
 
**Asymmetric Fence Pros:** POP's reclamation rounds are serialized by the thread registry mutex. A reclaimer holds the mutex while it pings every registered thread and waits for their replies, so only one round can run at a time. Each ping costs about 5 µs per thread, so a round holds the lock longer as threads are added. [Figure 8](#fig-graph6) shows the result. Up to 16 threads the lock is free often enough, but from 32 threads on it is held 96 to 100% of the run. POP rounds then serialize. Threads waiting to reclaim simply wait for the lock: at 128 threads, a POP round spends 99% of its time waiting for the mutex.
 
`hp_membarrier` avoids this bottleneck because it has no registry lock. Each reclaimer issues its own `membarrier` call, so rounds from different threads run in parallel. Even though a single `membarrier` call becomes expensive at high thread counts (4.3 ms at 128 threads), `hp_membarrier` still completes far more rounds. At 64 threads, it finishes about 133K rounds in a 5 s run, while POP finishes only about 14.6K. Because `hp_membarrier` frees memory as fast as threads create garbage, threads rarely have to stop and wait to reclaim. This shows up directly in throughput. This advantage holds at a small retire threshold, where reclamation rounds are frequent. At a high retire threshold, POP performs well. Each thread collects many more nodes before reclaiming, so rounds become rare, and POP's lock is no longer always busy.
 
[Figure 9](#fig-graph7) shows throughput vs retire threshold for an update-heavy (U50) hash table with 6 million keys. The retire threshold is how many deleted nodes a thread collects before running a reclamation round. At small thresholds, rounds are frequent and `hp_membarrier` is far faster than POP, whose rounds are serialized by its registry lock. As the threshold grows, rounds become rare and POP catches up: at 2K for 32 threads, 8K for 64 and 16K to 24K for 128. `hp_membarrier` reaches full speed at much smaller thresholds (1K to 2K).
 
### Which Scheme Fits Which Workload
 
From our analysis of different workloads and data structures, and by varying parameters such as thread count, read/update mix, and retire threshold, we conclude that no single scheme is best everywhere. Which scheme works best depends on these parameters. [Table 1](#tab-workload-choice) summarizes our findings and the supporting graphs are in the [Appendix](#app-graphs).
 
<a id="tab-workload-choice"></a>
 
| Workload | Best choice | Evidence |
|---|---|---|
| Few threads (up to 16), any structure | POP or `hp_membarrier` | Throughput within 10% of each other, POP's lock is rarely busy. Shown in Figures [21b](#fig-results-4-22), [15b](#fig-results-4-12), [18b](#fig-results-4-17) |
| Long traversals (linked lists) | POP or `hp_membarrier` | Both 24--33% faster than textbook hp at 1 thread, identical scaling up to 128 threads. Shown in Figures [18b](#fig-results-4-17), [12b](#fig-results-4-7), [45](#fig-results-4-53) |
| Many threads, read-heavy (R90 hash table) | `hp_membarrier` | 316 Mops/s at 128 threads, 92% of leaky, POP drops to 45 Mops/s at the default threshold. Shown in Figures [21b](#fig-results-4-22), [20](#fig-results-4-20) |
| Many threads, update-heavy (U50 hash table) | `hp_membarrier` with threshold ≥ 2K | Reaches 176 Mops/s at a 2K threshold, POP needs 16K or more to catch up. Shown in Figures [39](#fig-results-4-47), [33](#fig-results-4-41), [37](#fig-results-4-45) |
| Large retire threshold acceptable | POP or `hp_membarrier` | At a 24K threshold and 128 threads, POP 167, `hp_membarrier` 169 Mops/s. Shown in Figures [38](#fig-results-4-46), [39](#fig-results-4-47) |
| Limited memory, many threads | `hp_membarrier` | Full throughput at a small threshold, so less unreclaimed memory. Shown in Figures [39](#fig-results-4-47), [33](#fig-results-4-41), [37](#fig-results-4-45) |
| Many threads that do not use the data structure | POP | Bystanders are not interrupted and worker throughput stays flat, `membarrier` interrupts every thread. Shown in Figures [31](#fig-results-4-39), [32](#fig-results-4-40), [40](#fig-results-4-48) |
| A thread may stall mid-operation | POP or `hp_membarrier` (not EBR) | Garbage stays near 14K nodes, EBR stops reclaiming and reaches 1.76M. Shown in Figures [29](#fig-results-4-35), [30a](#fig-results-4-36) |
 
*Table 1. Recommended reclamation scheme for each type of workload.*
 
## Conclusion
 
We implemented publish-on-ping (POP) hazard pointers and evaluated them against various safe memory reclamation schemes across update- and read-heavy Harris-Michael linked list workloads. POP and Folly's asymmetric fence hazard pointers both make the reader-side path cheaper and bound garbage more effectively than epoch-based and leaky schemes. POP's reclamation performance is bottlenecked by the registry mutex that the reclaimer holds when pinging other participant threads, so the asymmetric fence hazard pointer completes more reclamation rounds. But at higher thresholds where reclamation becomes less frequent, POP catches up in performance.
 
## Work Distribution
 
Both of us contributed equally to the project, and we request that the total credit be distributed **50%--50%**.
 
**Akanksha Akkihal:**
 
- Built the safe memory reclamation (SMR) schemes in the test harness.
- Integrated POP-based hazard pointers into Folly.
- Performance analysis.
- Worked on the report.
 
**Lilly Yang:**
 
- Implemented the Harris-Michael lock-free set.
- Ran the performance experiments and analysis.
- Helped understand Folly.
- Worked on the report and created the poster.
 
## References
 
1. <a id="ref-folly"></a>Meta Platforms, Inc. *Folly: Facebook Open-source Library.* 2026. <https://github.com/meta/folly>
2. <a id="ref-singh2025pop"></a>Ajay Singh and Trevor Brown. *Publish on Ping: A Better Way to Publish Reservations in Memory Reclamation for Concurrent Data Structures.* In Proceedings of the 30th ACM SIGPLAN Annual Symposium on Principles and Practice of Parallel Programming (PPoPP '25), Las Vegas, NV, USA, 2025. <https://doi.org/10.1145/3710848.3710890>
3. <a id="ref-fraser2004"></a>Keir Fraser. *Practical Lock-Freedom.* Ph.D. dissertation, University of Cambridge, 2004. Technical Report UCAM-CL-TR-579.
4. <a id="ref-michael2004"></a>Maged M. Michael. *Hazard Pointers: Safe Memory Reclamation for Lock-Free Objects.* IEEE Transactions on Parallel and Distributed Systems, 15(6):491--504, 2004. <https://doi.org/10.1109/TPDS.2004.8>
 
## Appendices (Experiment Plots) {#app-graphs}
 
### Update-Mix Harris-Michael List (2K Nodes)
 
<figure id="fig-results-4-4"><img src="images/hml_u50_latency_stall0.png" alt="U50 HML latency" style="width:100%"><figcaption><b>Figure 10.</b> U50 HML latency comparisons</figcaption></figure>
 
<figure id="fig-results-4-5"><img src="images/hml_u50_memory_stall0.png" alt="U50 HML memory" style="width:100%"><figcaption><b>Figure 11.</b> U50 HML memory comparisons</figcaption></figure>
 
<figure id="fig-results-4-8">
<div class="subfigs">
<figure id="fig-results-4-6"><img src="images/hml_u50_reclamation_stall0.png" alt="Reclamation comparisons"><figcaption>(a) Reclamation comparisons</figcaption></figure>
<figure id="fig-results-4-7"><img src="images/hml_u50_throughput_stall0.png" alt="Throughput comparisons"><figcaption>(b) Throughput comparisons</figcaption></figure>
</div>
<figcaption><b>Figure 12.</b> U50 HML reclamation and throughput comparisons</figcaption>
</figure>
 
### Update-Mix Hash Set (large key space and many buckets)
 
<figure id="fig-results-4-9"><img src="images/hmht_u50_latency_stall0.png" alt="U50 HMHT latency" style="width:100%"><figcaption><b>Figure 13.</b> U50 HMHT latency comparisons</figcaption></figure>
 
<figure id="fig-results-4-10"><img src="images/hmht_u50_memory_stall0.png" alt="U50 HMHT memory" style="width:100%"><figcaption><b>Figure 14.</b> U50 HMHT memory comparisons</figcaption></figure>
 
<figure id="fig-results-4-13">
<div class="subfigs">
<figure id="fig-results-4-11"><img src="images/hmht_u50_reclamation_stall0.png" alt="Reclamation comparisons"><figcaption>(a) Reclamation comparisons</figcaption></figure>
<figure id="fig-results-4-12"><img src="images/hmht_u50_throughput_stall0.png" alt="Throughput comparisons"><figcaption>(b) Throughput comparisons</figcaption></figure>
</div>
<figcaption><b>Figure 15.</b> U50 HMHT reclamation and throughput comparisons</figcaption>
</figure>
 
### Read-Heavy Scaling Workloads
 
<figure id="fig-results-4-14"><img src="images/hml_r90_latency_stall0.png" alt="R90 HML latency" style="width:100%"><figcaption><b>Figure 16.</b> R90 HML latency comparisons</figcaption></figure>
 
<figure id="fig-results-4-15"><img src="images/hml_r90_memory_stall0.png" alt="R90 HML memory" style="width:100%"><figcaption><b>Figure 17.</b> R90 HML memory comparisons</figcaption></figure>
 
<figure id="fig-results-4-18">
<div class="subfigs">
<figure id="fig-results-4-16"><img src="images/hml_r90_reclamation_stall0.png" alt="Reclamation comparisons"><figcaption>(a) Reclamation comparisons</figcaption></figure>
<figure id="fig-results-4-17"><img src="images/hml_r90_throughput_stall0.png" alt="Throughput comparisons"><figcaption>(b) Throughput comparisons</figcaption></figure>
</div>
<figcaption><b>Figure 18.</b> R90 HML reclamation and throughput comparisons</figcaption>
</figure>
 
<figure id="fig-results-4-19"><img src="images/hmht_r90_latency_stall0.png" alt="R90 HMHT latency" style="width:100%"><figcaption><b>Figure 19.</b> R90 HMHT latency comparisons</figcaption></figure>
 
<figure id="fig-results-4-20"><img src="images/hmht_r90_memory_stall0.png" alt="R90 HMHT memory" style="width:100%"><figcaption><b>Figure 20.</b> R90 HMHT memory comparisons</figcaption></figure>
 
<figure id="fig-results-4-23">
<div class="subfigs">
<figure id="fig-results-4-21"><img src="images/hmht_r90_reclamation_stall0.png" alt="Reclamation comparisons"><figcaption>(a) Reclamation comparisons</figcaption></figure>
<figure id="fig-results-4-22"><img src="images/hmht_r90_throughput_stall0.png" alt="Throughput comparisons"><figcaption>(b) Throughput comparisons</figcaption></figure>
</div>
<figcaption><b>Figure 21.</b> R90 HMHT reclamation and throughput comparisons</figcaption>
</figure>
 
### Update-Mix, longer list and smaller threshold workload
 
<figure id="fig-results-4-24"><img src="images/longlist_u50_t2k_latency_stall0.png" alt="U50 Long HML T2k latency" style="width:100%"><figcaption><b>Figure 22.</b> U50 Long HML T2k latency comparisons</figcaption></figure>
 
<figure id="fig-results-4-25"><img src="images/longlist_u50_t2k_memory_stall0.png" alt="U50 Long HML T2k memory" style="width:100%"><figcaption><b>Figure 23.</b> U50 Long HML T2k memory comparisons</figcaption></figure>
 
<figure id="fig-results-4-28">
<div class="subfigs">
<figure id="fig-results-4-26"><img src="images/longlist_u50_t2k_reclamation_stall0.png" alt="Reclamation comparisons"><figcaption>(a) Reclamation comparisons</figcaption></figure>
<figure id="fig-results-4-27"><img src="images/longlist_u50_t2k_throughput_stall0.png" alt="Throughput comparisons"><figcaption>(b) Throughput comparisons</figcaption></figure>
</div>
<figcaption><b>Figure 24.</b> U50 Long HML T2k reclamation and throughput comparisons</figcaption>
</figure>
 
### Read-Heavy, longer list and smaller threshold workload
 
<figure id="fig-results-4-29"><img src="images/longlist_r90_t2k_latency_stall0.png" alt="R90 long HML T2k latency" style="width:100%"><figcaption><b>Figure 25.</b> R90 long HML T2k latency comparisons</figcaption></figure>
 
<figure id="fig-results-4-30"><img src="images/longlist_r90_t2k_memory_stall0.png" alt="R90 Long HML T2k memory" style="width:100%"><figcaption><b>Figure 26.</b> R90 Long HML T2k memory comparisons</figcaption></figure>
 
<figure id="fig-results-4-32"><img src="images/longlist_r90_t2k_throughput_stall0.png" alt="R90 Long HML T2k throughput" style="width:60%"><figcaption><b>Figure 27.</b> R90 Long HML T2k throughput comparisons</figcaption></figure>
 
### Read-Heavy Stall Workloads
 
<figure id="fig-results-4-34"><img src="images/stall_r90_latency_stall1.png" alt="R90 Stall HML T2k latency" style="width:100%"><figcaption><b>Figure 28.</b> R90 Stall HML T2k latency comparisons</figcaption></figure>
 
<figure id="fig-results-4-35"><img src="images/stall_r90_memory_stall1.png" alt="R90 Stall HML T2k memory" style="width:100%"><figcaption><b>Figure 29.</b> R90 Stall HML T2k memory comparisons</figcaption></figure>
 
<figure id="fig-results-4-38">
<div class="subfigs">
<figure id="fig-results-4-36"><img src="images/stall_r90_reclamation_stall1.png" alt="Reclamation comparisons"><figcaption>(a) Reclamation comparisons</figcaption></figure>
<figure id="fig-results-4-37"><img src="images/stall_r90_throughput_stall1.png" alt="Throughput comparisons"><figcaption>(b) Throughput comparisons</figcaption></figure>
</div>
<figcaption><b>Figure 30.</b> R90 Stall HML T2k reclamation and throughput comparisons</figcaption>
</figure>
 
### Mixed-Update Bystanders On `hp_membarrier`, `leaky`, `pop`
 
<figure id="fig-results-4-39"><img src="images/bystanders_th128.png" alt="Bystanders threshold 128" style="width:100%"><figcaption><b>Figure 31.</b> Bystanders (threshold = 128) comparisons</figcaption></figure>
 
<figure id="fig-results-4-40"><img src="images/bystanders_th512.png" alt="Bystanders threshold 512" style="width:100%"><figcaption><b>Figure 32.</b> Bystanders (threshold = 512) comparisons</figcaption></figure>
 
### Mixed-Update Threshold Comparisons
 
<figure id="fig-results-4-41"><img src="images/thr_garbage.png" alt="Garbage comparisons" style="width:100%"><figcaption><b>Figure 33.</b> Garbage comparisons</figcaption></figure>
 
<figure id="fig-results-4-42"><img src="images/thr_p99.png" alt="P99 comparisons" style="width:100%"><figcaption><b>Figure 34.</b> P99 comparisons</figcaption></figure>
 
<figure id="fig-results-4-43"><img src="images/thr_passes.png" alt="Passes comparisons" style="width:100%"><figcaption><b>Figure 35.</b> Passes comparisons</figcaption></figure>
 
<figure id="fig-results-4-44"><img src="images/thr_rel_hp.png" alt="Throughput relative to HP" style="width:100%"><figcaption><b>Figure 36.</b> Throughput relative to HP comparisons</figcaption></figure>
 
<figure id="fig-results-4-45"><img src="images/thr_rss.png" alt="Maximum resident set size" style="width:100%"><figcaption><b>Figure 37.</b> Maximum resident set size comparisons</figcaption></figure>
 
<figure id="fig-results-4-46"><img src="images/thr_throughput.png" alt="Throughput comparisons" style="width:100%"><figcaption><b>Figure 38.</b> Throughput comparisons</figcaption></figure>
 
<figure id="fig-results-4-47"><img src="images/thr_tradeoff.png" alt="Tradeoff comparisons" style="width:100%"><figcaption><b>Figure 39.</b> Tradeoff comparisons</figcaption></figure>
 
### Rounds On `hp_membarrier` and `pop`
 
<figure id="fig-results-4-48"><img src="images/rounds_breakdown_bystanders.png" alt="Bystanders breakdown" style="width:100%"><figcaption><b>Figure 40.</b> Bystanders breakdown comparisons</figcaption></figure>
 
<figure id="fig-results-4-49"><img src="images/rounds_breakdown_threads.png" alt="Threads breakdown" style="width:100%"><figcaption><b>Figure 41.</b> Threads breakdown comparisons</figcaption></figure>
 
### Mixed-Update HMHT Perf Stats On `pop` and `hp_membarrier`
 
<figure id="fig-results-4-50"><img src="images/hmht_u50_t128_pop_vs_hp_membarrier.png" alt="U50 HMHT comparisons" style="width:100%"><figcaption><b>Figure 42.</b> U50 HMHT comparisons</figcaption></figure>
 
<figure id="fig-results-4-51"><img src="images/hmht_u50_t128_stats_perf_pop_vs_hp_membarrier.png" alt="U50 HMHT perf stats" style="width:100%"><figcaption><b>Figure 43.</b> U50 HMHT Perf stats comparisons</figcaption></figure>
 
### Read-Heavy Longer List Perf Stats on `pop` and `hp`
 
<figure id="fig-results-4-52"><img src="images/list2k_t1_pop_vs_hp.png" alt="R90 HML comparisons" style="width:100%"><figcaption><b>Figure 44.</b> R90 HML comparisons</figcaption></figure>
 
<figure id="fig-results-4-53"><img src="images/list2k_t1_stats_perf_pop_vs_hp.png" alt="R90 HML perf stats" style="width:100%"><figcaption><b>Figure 45.</b> R90 HML Perf Stats comparisons</figcaption></figure>
 
