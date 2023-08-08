```gdb
# tb /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/layer/vulkan/reshape_vulkan.cpp:784
# tb /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:3285
# r --only-test debug --backend=v

dashboard variables
dashboard breakpoints

# NCNN_LOGE("VkBlobAllocator M %p +%lu %lu", ptr->buffer, ptr->offset, ptr->capacity);
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:715
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:784

# NCNN_LOGE("VkBlobAllocator M %p +%lu %lu", ptr->memory, ptr->bind_offset, ptr->bind_capacity);
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:980
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:1041

# NCNN_LOGE("submit_and_wait");
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:2293
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:3372

# NCNN_LOGE("record_upload src = %d | %d %d %d @ %d", src.dims, src.w, src.h, src.c, src.elempack);
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:2996

# NCNN_LOGE("VkWeightAllocator fastMalloc %lu", size);
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:1234

# NCNN_LOGE("VkWeightAllocator M %p", block->buffer);
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:1367

# NCNN_LOGE("forward_layer %d %d %s", layer->support_vulkan, layer_index, layer->name.c_str());
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/net.cpp:238

# NCNN_LOGE("forward_layer %d %d %s done", layer->support_vulkan, layer_index, layer->name.c_str());
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/net.cpp:366

# NCNN_LOGE("record_clone buffer to buffer");
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:980

# NCNN_LOGE("record_pipeline %p", pipeline);
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:1522

# NCNN_LOGE("record_upload buffer");
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:360

# NCNN_LOGE("VkStagingAllocator M %p %lu", ptr->buffer, size);
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:1742

# NCNN_LOGE("VkStagingAllocator M %p %lu reused %lu", ptr->buffer, size, capacity);
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:1710

# NCNN_LOGE("upload_staging_buffer %p  ->   %p +%d ~%d", src_fp16.data, dst_staging.buffer(), dst_staging.buffer_offset(), dst_staging.buffer_capacity());
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:389

# NCNN_LOGE("VkStagingAllocator F %p", ptr->buffer);
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:1684
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:1749

# NCNN_LOGE("record_download buffer");
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:494

# NCNN_LOGE("VkBlobAllocator F %p +%lu %lu", ptr->buffer, ptr->offset, ptr->capacity);
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:791
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:1048

# NCNN_LOGE("VkStagingAllocator M %p %lu reused %lu", ptr->buffer, size, capacity);
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:1710

# NCNN_LOGE("convert_packing b2b %d %d %d", cast_type_from_index, cast_type_to_index, packing_type_to_index);
b /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:3094
```