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
Folly’s hazard pointers (from Meta, used in production code like `ConcurrentHashMap` use asymmetric fences. Readers only use a cheap compiler barrier. Before scanning hazard slots, the reclaimer calls Linux `membarrier()`, which forces every thread in the process to execute a memory barrier. Publish-on-Ping (POP) [1] has readers keep their reservations private, with no fences at all. When a reclaimer wants to scan, it sends a POSIX signal to every thread, and each thread’s signal handler publishes its reservations.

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
We wrote everything in C++17. The implementation uses C++ atomics (\texttt{std::atomic}, \texttt{std::atomic\_thread\_fence}, and \texttt{std::atomic\_signal\_fence}), POSIX threads and signals (\texttt{pthread\_kill} and \texttt{sigaction}), and the Linux \texttt{membarrier(MEMBARRIER\_CMD\_PRIVATE\_EXPEDITED)} system call. We developed and tested the code on Linux x86-64 machines and used AddressSanitizer to catch use-after-free errors. All performance results were collected on NCSA Delta CPU nodes, using 1 to 128 threads.

## The Challenge

Reclamation cost depends on memory ordering, cache coherence, and OS scheduling all at once, so we can't predict which scheme wins without building and measuring them.

- **Workload:** threads run random lookups, inserts, and deletes on a shared lock-free list or hash table. We vary the read/write mix, key range, and thread count.
- **Correctness:** with no locks, a reader's announcement and a reclaimer's scan must happen in the right order, which is easy to get wrong.
- **Memory and communication:** pointer chasing has poor locality, and shared hazard slots and retired lists cause cache coherence traffic.
- **System constraints:** x86 can reorder a store with a later load, which every scheme must handle. POP's signals add their own challenges: handlers must be async-signal-safe, threads that aren't running delay reclamation, and Folly is a large codebase to work in.

## Resources

## Resources

- [Folly](https://github.com/facebook/folly)
- [Publish on Ping (Singh and Brown, PPoPP 2025)](https://arxiv.org/abs/2501.04250)


## Goals and Deliverables

We plan to reimplement POP, integrate it into Folly, and compare it against production and textbook baselines.

### Plan to achieve

- **Reimplement POP:** build a test harness with a lock-free list and hash table, and implement POP alongside EBR, textbook hazard pointers, and a never-free baseline.
- **Integrate into Folly:** first swap `membarrier` for signals to measure their cost, then implement full POP, keeping Folly's existing API.
- **Evaluation:** measure throughput as threads increase, memory use when a thread stalls, tail latency, and oversubscription, using perf counters to explain the results.

### Hope to achieve

- EpochPOP and Hazard Eras
- Folly's `ConcurrentHashMap` as a real-world workload
- A pull request to Folly with our changes and benchmarks

## Questions We Will Answer

- Are signals or `membarrier` cheaper, and does that change with more threads or more frequent reclamation?
- How do these schemes affect tail latency, not just throughput?
- How do POP and Folly behave when threads aren't always running?
- How much of POP's benefit comes from removing the fence vs. keeping reservations private?
- Does shifting cost from readers to reclaimers make the system faster overall, or just move the slowdown elsewhere?

## Platform Choice

We'll develop on our local Linux machines and benchmark on PSC, whose many cores let us see how costs change as we add threads. We'll use [Google Benchmark](https://github.com/google/benchmark) to measure runtime and memory usage.

## Schedule

**Week 1 (11/9 – 11/15)**
- Build a lock-free list and our reclamation implementations.
- Set up the Folly build and benchmarks, and trace the `hazptr_holder` and `membarrier()` code.

**Week 2 (11/16 – 11/22)**
- Integrate POP into Folly's hazard pointers.
- Stress test on Folly's `ConcurrentHashMap` to check for use-after-free and ABA bugs.

**Week 3 (11/23 – 11/29)**
- Profile with perf: oversubscription tests, context switches, signal latency, and CPU stalls.
- Make throughput and tail-latency graphs, draft the final report, and prepare the upstream PR.

**Week 4 (11/30 - 12/6)**
- Finalize the final report, the website, poster, and other visualization demo for the presentation.

## References

[1] Ajay Singh and Trevor Brown. 2025. Publish on Ping: A Better Way to Publish Reservations in Memory Reclamation for Concurrent Data Structures. In *PPoPP '25*, Las Vegas, NV, USA. ACM. https://doi.org/10.1145/3710848.3710890

