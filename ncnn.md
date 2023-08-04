```cpp
/* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/net.cpp:2423 */
int Extractor::extract(const char* blob_name, Mat& feat, int type) {
    int blob_index = d->net->find_blob_index_by_name(blob_name);
    return extract(blob_index, feat, type);
    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/net.cpp:2452 */
    int Extractor::extract(int blob_index, Mat& feat, int type) {
        set_kmp_blocktime(d->opt.openmp_blocktime);
        set_flush_denormals(d->opt.flush_denormals);
        d->blob_mats[blob_index].dims
        int layer_index = d->net->blobs()[blob_index].producer;
        d->opt.blob_allocator = d->net->d->local_blob_allocator;
        d->opt.workspace_allocator = d->net->d->local_workspace_allocator;
        d->opt.use_vulkan_compute
        d->local_blob_vkallocator = d->net->vulkan_device()->acquire_blob_allocator();
        d->opt.blob_vkallocator = d->local_blob_vkallocator;
        d->opt.workspace_vkallocator = d->opt.blob_vkallocator;
        d->local_staging_vkallocator = d->net->vulkan_device()->acquire_staging_allocator();
        d->opt.staging_vkallocator = d->local_staging_vkallocator;
        ncnn::VkCompute cmd(d->net->vulkan_device());
        !d->opt.use_image_storage
        ret = extract(blob_index, feat_gpu, cmd); | VkMat feat_gpu;
        /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/net.cpp:2713 */
        int Extractor::extract(int blob_index, VkMat& feat, VkCompute& cmd) {
            set_kmp_blocktime(d->opt.openmp_blocktime);
            set_flush_denormals(d->opt.flush_denormals);
            d->blob_mats_gpu[blob_index].dims == 0
            d->blob_mats_gpu_image[blob_index].dims == 0
            d->blob_mats[blob_index].dims == 0
            ret = d->net->d->forward_layer(layer_index, d->blob_mats, d->blob_mats_gpu, cmd, d->opt);
            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/net.cpp:234 */
            int NetPrivate::forward_layer(int layer_index, std::vector<Mat>& blob_mats, std::vector<VkMat>& blob_mats_gpu, VkCompute& cmd, const Option& opt) const {
                const Layer* layer = layers[layer_index];
                for (size_t i = 0; i < layer->bottoms.size(); i++) // load bottom blobs
                int bottom_blob_index = layer->bottoms[i];
                blob_mats_gpu[bottom_blob_index].dims == 0 && blob_mats[bottom_blob_index].dims == 0
                int ret = forward_layer(blobs[bottom_blob_index].producer, blob_mats, blob_mats_gpu, cmd, opt);
                .... 递归调用！
                layer->support_vulkan
                blob_mats_gpu[bottom_blob_index].dims == 0
                cmd.record_upload(blob_mats[bottom_blob_index], blob_mats_gpu[bottom_blob_index], opt); // host to buffer
                /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:358 */
                void VkCompute::record_upload(const Mat& src, VkMat& dst, const Option& opt) {
                    src.elemsize == src.elempack * 4u
                    !(vkdev->info.type() == 0 && (opt.use_fp16_storage || (opt.use_fp16_packed && src.elempack % 4 == 0)))
                    dst_staging.create_like(src_fp16, opt.staging_vkallocator); //  VkMat dst_staging;
                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/mat.cpp:814 */
                    void VkMat::create_like(const Mat& m, VkAllocator* _allocator) {
                        int _dims = m.dims;
                        create(m.w, m.h, m.c, m.elemsize, m.elempack, _allocator); // _dims == 3
                        /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/mat.cpp:748 */
                        void VkMat::create(int _w, int _h, int _c, size_t _elemsize, int _elempack, VkAllocator* _allocator) {
                            !(dims == 3 && w == _w && h == _h && c == _c && elemsize == _elemsize && elempack == _elempack && allocator == _allocator)
                            release();
                            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/mat.h:1543 */
                            NCNN_FORCEINLINE void VkMat::release() {
                                !(refcount && NCNN_XADD(refcount, -1) == 1) // refcount==0
                            }
                            cstep = alignSize(w * h * elemsize, 16) / elemsize;
                            total() > 0
                            size_t totalsize = alignSize(total() * elemsize, 4);
                            data = allocator->fastMalloc(totalsize);
                            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:1695 */
                            VkBufferMemory* VkStagingAllocator::fastMalloc(size_t size) {
                                VkBufferMemory* ptr = new VkBufferMemory;
                                ptr->buffer = create_buffer(size, VK_BUFFER_USAGE_STORAGE_BUFFER_BIT | VK_BUFFER_USAGE_TRANSFER_SRC_BIT | VK_BUFFER_USAGE_TRANSFER_DST_BIT);
                                /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:434 */
                                VkBuffer VkAllocator::create_buffer(size_t size, VkBufferUsageFlags usage) {
                                    VkResult ret = <<vkCreateBuffer(vkdev->vkdevice(), &bufferCreateInfo, 0, &buffer);
                                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:2340 */
                                    VkDevice VulkanDevice::vkdevice() const
                                }
                                <<vkGetBufferMemoryRequirements(vkdev->vkdevice(), ptr->buffer, &memoryRequirements);
                                buffer_memory_type_index == (uint32_t)-1
                                buffer_memory_type_index = vkdev->find_memory_index(memoryRequirements.memoryTypeBits, VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT | VK_MEMORY_PROPERTY_HOST_COHERENT_BIT, VK_MEMORY_PROPERTY_HOST_CACHED_BIT, VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT);
                                /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:2690 */
                                uint32_t VulkanDevice::find_memory_index(uint32_t memory_type_bits, VkFlags required, VkFlags preferred, VkFlags preferred_not) const {
                                    const VkPhysicalDeviceMemoryProperties& memory_properties = info.physical_device_memory_properties();
                                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:285 */
                                    const VkPhysicalDeviceMemoryProperties& GpuInfo::physical_device_memory_properties() const {
                                        return d->physical_device_memory_properties;
                                    }
                                }
                                ptr->memory = allocate_memory(memoryRequirements.size, buffer_memory_type_index);
                                /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:457 */
                                VkDeviceMemory VkAllocator::allocate_memory(size_t size, uint32_t memory_type_index) {
                                    VkResult ret = <<vkAllocateMemory(vkdev->vkdevice(), &memoryAllocateInfo, 0, &memory);
                                }
                                <<vkBindBufferMemory(vkdev->vkdevice(), ptr->buffer, ptr->memory, 0);
                                <<vkMapMemory(vkdev->vkdevice(), ptr->memory, 0, size, 0, &ptr->mapped_ptr);
                            }
                            refcount = (int*)((unsigned char*)data + offsetof(VkBufferMemory, refcount));
                        }
                    }
                    d->upload_staging_buffers.push_back(dst_staging);
                    // memcpy src to device
                    <<memcpy(dst_staging.mapped_ptr(), src_fp16.data, src_fp16.total() * src_fp16.elemsize);
                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/mat.h:1529 */
                    NCNN_FORCEINLINE void* VkMat::mapped_ptr() const
                    dst_staging.allocator->flush(dst_staging.data);
                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:390 */
                    int VkAllocator::flush(VkBufferMemory* ptr)
                        coherent
                    vkdev->convert_packing(dst_staging, dst, dst_elempack, *this, opt);
                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:3064 */
                    void VulkanDevice::convert_packing(const VkMat& src, VkMat& dst, int dst_elempack, VkCompute& cmd, const Option& _opt) const {
                        src.elembits() == 32
                        const ncnn::Packing_vulkan* uop = d->get_utility_operator(0, 0, cast_type_from_index, cast_type_to_index, packing_type_to_index);
                        const ncnn::Packing_vulkan*
                        /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:1899 */
                        VulkanDevicePrivate::get_utility_operator(int storage_type_from, int storage_type_to, int cast_type_from_index, int cast_type_to_index, int packing_type_to_index) const {
                            ncnn::Packing_vulkan* uop = new ncnn::Packing_vulkan;
                            uop->load_param(pd); // ncnn::ParamDict pd;
                            uop->create_pipeline(opt); // Option opt;
                        }
                        uop->forward(src, dst, cmd, opt);
                        /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/layer/vulkan/packing_vulkan.cpp:257 */
                        int Packing_vulkan::forward(const VkMat& bottom_blob, VkMat& top_blob, VkCompute& cmd, const Option& opt) const {
                            out_elemsize = out_elempack * 2u;
                            top_blob.create(w, h, outc, out_elemsize, out_elempack, opt.blob_vkallocator);
                            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/mat.cpp:748 */
                            void VkMat::create(int _w, int _h, int _c, size_t _elemsize, int _elempack, VkAllocator* _allocator)
                            elempack == 1 && out_elempack == 1
                            cmd.record_pipeline(pipeline_packing, buffer_bindings, image_bindings, constants, top_blob);
                            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:1506 */
                            void VkCompute::record_pipeline(const Pipeline* pipeline, const std::vector<VkMat>& buffer_bindings, const std::vector<VkImageMat>& image_bindings, const std::vector<vk_constant_type>& constants, const VkMat& dispatcher) {
                                Mat dispatcher_mat(dispatcher.w, dispatcher.h, dispatcher.d, dispatcher.c, (void*)0);
                                record_pipeline(pipeline, buffer_bindings, image_bindings, constants, dispatcher_mat);
                                /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:1520 */
                                void VkCompute::record_pipeline(const Pipeline* pipeline, const std::vector<VkMat>& buffer_bindings, const std::vector<VkImageMat>& image_bindings, const std::vector<vk_constant_type>& constants, const Mat& dispatcher) {
                                    const ShaderInfo& shader_info = pipeline->shader_info();
                                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/pipeline.cpp:170 */
                                        return d->shader_info;
                                    binding_type == 1
                                    const VkMat& binding = buffer_bindings[buffer_index].empty() ? vkdev->get_dummy_buffer() : buffer_bindings[buffer_index];
                                    barrier_readwrite(binding);
                                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:2600 */
                                    void VkCompute::barrier_readwrite(const VkMat& binding) {
                                        binding.data->access_flags & VK_ACCESS_SHADER_WRITE_BIT || binding.data->stage_flags != VK_PIPELINE_STAGE_COMPUTE_SHADER_BIT
                                        VkBufferMemoryBarrier* barriers = new VkBufferMemoryBarrier[1];
                                        vkdev->info.support_VK_KHR_push_descriptor()
                                        /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:600 */
                                        int GpuInfo::support_VK_KHR_push_descriptor() const
                                            return d->support_VK_KHR_push_descriptor;
                                        <<vkCmdPipelineBarrier(d->compute_command_buffer, src_stage, dst_stage, 0, 0, 0, 1, barriers, 0, 0);
                                    }
                                    <<vkCmdBindPipeline(d->compute_command_buffer, VK_PIPELINE_BIND_POINT_COMPUTE, pipeline->pipeline());
                                    binding_count > 0
                                    descriptorInfos.resize(sizeof(VkDescriptorBufferInfo) * buffer_binding_count + sizeof(VkDescriptorImageInfo) * image_binding_count);
                                    memcpy(p_descriptorInfos, &descriptorBufferInfo, sizeof(VkDescriptorBufferInfo)); // VkDescriptorBufferInfo descriptorBufferInfo;
                                    vkdev->vkCmdPushDescriptorSetWithTemplateKHR(d->compute_command_buffer, pipeline->descriptor_update_template(), pipeline->pipeline_layout(), 0, descriptorInfos.data());
                                    // /usr/lib/aarch64-linux-gnu/tegra/libnvidia-eglcore.so.35.2.1
                                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/pipeline.cpp:165 */
                                    VkDescriptorUpdateTemplateKHR Pipeline::descriptor_update_template() const
                                        return d->descriptor_update_template;
                                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/pipeline.cpp:155 */
                                    VkPipelineLayout Pipeline::pipeline_layout() const
                                        return d->pipeline_layout;
                                    <<vkCmdPushConstants(d->compute_command_buffer, pipeline->pipeline_layout(), VK_SHADER_STAGE_COMPUTE_BIT, 0, constant_count * sizeof(vk_constant_type), constants.data());
                                    <<vkCmdDispatch(d->compute_command_buffer, group_count_x, group_count_y, group_count_z);
                                }
                            }
                        }
                    }
                }
                !layer->featmask
                ret = do_forward_layer(layer, blob_mats_gpu, cmd, opt);
                /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/net.cpp:879 */
                int NetPrivate::do_forward_layer(const Layer* layer, std::vector<VkMat>& blob_mats_gpu, VkCompute& cmd, const Option& opt) const {
                    layer->one_blob_only
                    !(layer->support_inplace && *bottom_blob_ref.refcount != 1)
                    int ret = layer->forward(bottom_blob, top_blob, cmd, opt);
                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/layer/vulkan/convolution_vulkan.cpp:1106 */
                    int Convolution_vulkan::forward(const VkMat& bottom_blob, VkMat& top_blob, VkCompute& cmd, const Option& opt) const {
                        (pad_left > 0 || pad_right > 0 || pad_top > 0 || pad_bottom > 0)
                        /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/layer/vulkan/padding_vulkan.cpp:354 */
                        int Padding_vulkan::forward(const VkMat& bottom_blob, VkMat& top_blob, VkCompute& cmd, const Option& opt) const {
                            top_blob.create(outw, outh, outc / out_elempack, out_elemsize, out_elempack, opt.blob_vkallocator);
                            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/mat.cpp:748 */
                            void VkMat::create(int _w, int _h, int _c, size_t _elemsize, int _elempack, VkAllocator* _allocator)
                            cmd.record_pipeline(pipeline, bindings, constants, top_blob);
                            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:1496 */
                            void VkCompute::record_pipeline(const Pipeline* pipeline, const std::vector<VkMat>& bindings, const std::vector<vk_constant_type>& constants, const VkMat& dispatcher) {
                                record_pipeline(pipeline, bindings, std::vector<VkImageMat>(), constants, dispatcher);
                                /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:1520 */
                                void VkCompute::record_pipeline(const Pipeline* pipeline, const std::vector<VkMat>& buffer_bindings, const std::vector<VkImageMat>& image_bindings, const std::vector<vk_constant_type>& constants, const Mat& dispatcher)
                            }
                        }
                        top_blob.create(outw, outh, num_output / out_elempack, out_elemsize, out_elempack, opt.blob_vkallocator);
                        /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/mat.cpp:748 */
                        void VkMat::create(int _w, int _h, int _c, size_t _elemsize, int _elempack, VkAllocator* _allocator)
                        cmd.record_pipeline(pipeline_convolution, bindings, constants, dispatcher);
                        /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:1496 */
                            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/command.cpp:1520 */
                            void VkCompute::record_pipeline(const Pipeline* pipeline, const std::vector<VkMat>& buffer_bindings, const std::vector<VkImageMat>& image_bindings, const std::vector<vk_constant_type>& constants, const Mat& dispatcher)
                    }
                }
            }
        }
    }
}
```