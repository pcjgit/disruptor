## 2025-05-14 - Batch Optimization in MultiProducerSequencer
**Learning:** Replacing per-element memory barriers (setRelease/getAcquire) with plain stores/loads in a loop, wrapped with manual fences (releaseFence/acquireFence), significantly improves batch performance. For a batch size of 10, it improved publish(lo, hi) by ~60% and sequence tracking by ~25%.
**Action:** Always check for early return paths when using manual acquireFence; failing to call the fence before return can lead to visibility bugs.
