Guide Questions

Why is message passing required in distributed systems?
- In a distributed system, computers do not share the same physical memory (RAM). Imagine two students in different buildings trying to solve a math problem together; they can't see each other's notebooks. Message passing is the "text message" they send to share their answers. It is the only way for independent processes to synchronize their work and share data.

What happens if one process fails?
- If a worker process crashes before sending its result, the Master will get stuck waiting forever (this is called deadlock). In professional-grade systems, they use "timeouts" or "heartbeats" to detect a failed process and re-assign its task to someone else.

How does this model differ from shared-memory programming?
- Shared-Memory, Multiple processors look at the same bucket of data. It’s fast, but you have to be careful that two processors don't try to change the same value at the exact same time (race conditions).

- Distributed, Each process has its own private bucket. To share, they must explicitly "send" and "receive." It’s a bit slower because of network lag, but it allows you to connect thousands of computers together across the world, which shared memory cannot do.
