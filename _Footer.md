```cpp
g_blob_pool_allocator.set_size_compare_ratio(0.f);
/* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:272 */
void UnlockedPoolAllocator::set_size_compare_ratio(float scr)
    d->size_compare_ratio = (unsigned int)(scr * 256);
g_workspace_pool_allocator.set_size_compare_ratio(0.f);
/* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:95 */
void PoolAllocator::set_size_compare_ratio(float scr)
    d->size_compare_ratio = (unsigned int)(scr * 256);
```