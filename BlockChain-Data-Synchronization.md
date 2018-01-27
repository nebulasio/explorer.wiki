We divided the block synchronization into several segments. E.G., [Zone(from=1, to=81732), Zone(from=81733, to=163464), Zone(from=163465, to=245196), Zone(from=245197, to=326928)], and for each segment, we start a thread to synchronize paralleled.

Thread 45 starting populate
Thread 48 starting populate
Thread 47 starting populate
Thread 46 starting populate

In each segment, we keep the thread retry for fail connection or unstable rpc access. And each thread would never affect others.

Meantime, we subscribe to the block link to append the toppest block.
