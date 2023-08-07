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

```cpp
g_vkdev = ncnn::get_gpu_device(gpu_device);
/* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:3285 */
VulkanDevice* get_gpu_device(int device_index) {
    try_create_gpu_instance();
    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:1735 */
    static void try_create_gpu_instance() {
        !is_gpu_instance_ready()
        /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:1727 */
        static bool is_gpu_instance_ready() {
            MutexLockGuard lock(g_instance_lock);
            return (VkInstance)g_instance != 0;
        }
        create_gpu_instance();
        /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:900 */
        int create_gpu_instance() {
            MutexLockGuard lock(g_instance_lock);
            (VkInstance)g_instance == 0
            td::vector<const char*> enabledLayers;
            ret = <<vkEnumerateInstanceExtensionProperties(NULL, &instanceExtensionPropertyCount, NULL); | uint32_t instanceExtensionPropertyCount
            std::vector<VkExtensionProperties> instanceExtensionProperties(instanceExtensionPropertyCount);
            ret = <<vkEnumerateInstanceExtensionProperties(NULL, &instanceExtensionPropertyCount, instanceExtensionProperties.data());
            const VkExtensionProperties& exp = instanceExtensionProperties[j];
            !support_VK_EXT_validation_features
            support_VK_KHR_external_memory_capabilities --> enabledExtensions.push_back("VK_KHR_external_memory_capabilities");
            support_VK_KHR_get_physical_device_properties2 --> enabledExtensions.push_back("VK_KHR_get_physical_device_properties2");
            support_VK_KHR_get_surface_capabilities2 --> enabledExtensions.push_back("VK_KHR_get_surface_capabilities2");
            !support_VK_KHR_portability_enumeration
            support_VK_KHR_surface --> enabledExtensions.push_back("VK_KHR_surface");
            typedef VkResult(VKAPI_PTR * PFN_vkEnumerateInstanceVersion)(uint32_t * pApiVersion);
            PFN_vkEnumerateInstanceVersion vkEnumerateInstanceVersion = (PFN_vkEnumerateInstanceVersion)<<vkGetInstanceProcAddr(0, "vkEnumerateInstanceVersion");
            ret = vkEnumerateInstanceVersion(&instance_api_version);
            ret = <<vkCreateInstance(&instanceCreateInfo, 0, &instance);
            init_instance_extension();
            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:674 */
            static int init_instance_extension() {
                // support_VK_KHR_external_memory_capabilities -->
                vkGetPhysicalDeviceExternalBufferPropertiesKHR = (PFN_vkGetPhysicalDeviceExternalBufferPropertiesKHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceExternalBufferPropertiesKHR");
                // support_VK_KHR_get_physical_device_properties2 -->
                vkGetPhysicalDeviceFeatures2KHR = (PFN_vkGetPhysicalDeviceFeatures2KHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceFeatures2KHR");
                vkGetPhysicalDeviceProperties2KHR = (PFN_vkGetPhysicalDeviceProperties2KHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceProperties2KHR");
                vkGetPhysicalDeviceFormatProperties2KHR = (PFN_vkGetPhysicalDeviceFormatProperties2KHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceFormatProperties2KHR");
                vkGetPhysicalDeviceImageFormatProperties2KHR = (PFN_vkGetPhysicalDeviceImageFormatProperties2KHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceImageFormatProperties2KHR");
                vkGetPhysicalDeviceQueueFamilyProperties2KHR = (PFN_vkGetPhysicalDeviceQueueFamilyProperties2KHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceQueueFamilyProperties2KHR");
                vkGetPhysicalDeviceMemoryProperties2KHR = (PFN_vkGetPhysicalDeviceMemoryProperties2KHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceMemoryProperties2KHR");
                vkGetPhysicalDeviceSparseImageFormatProperties2KHR = (PFN_vkGetPhysicalDeviceSparseImageFormatProperties2KHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceSparseImageFormatProperties2KHR");
                // support_VK_KHR_get_surface_capabilities2 -->
                vkGetPhysicalDeviceSurfaceCapabilities2KHR = (PFN_vkGetPhysicalDeviceSurfaceCapabilities2KHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceSurfaceCapabilities2KHR");
                vkGetPhysicalDeviceSurfaceFormats2KHR = (PFN_vkGetPhysicalDeviceSurfaceFormats2KHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceSurfaceFormats2KHR");
                // support_VK_KHR_surface -->
                vkDestroySurfaceKHR = (PFN_vkDestroySurfaceKHR)vkGetInstanceProcAddr(g_instance, "vkDestroySurfaceKHR");
                vkGetPhysicalDeviceSurfaceSupportKHR = (PFN_vkGetPhysicalDeviceSurfaceSupportKHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceSurfaceSupportKHR");
                vkGetPhysicalDeviceSurfaceCapabilitiesKHR = (PFN_vkGetPhysicalDeviceSurfaceCapabilitiesKHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceSurfaceCapabilitiesKHR");
                vkGetPhysicalDeviceSurfaceFormatsKHR = (PFN_vkGetPhysicalDeviceSurfaceFormatsKHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceSurfaceFormatsKHR");
                vkGetPhysicalDeviceSurfacePresentModesKHR = (PFN_vkGetPhysicalDeviceSurfacePresentModesKHR)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceSurfacePresentModesKHR");
                // VK_NV_cooperative_matrix
                vkGetPhysicalDeviceCooperativeMatrixPropertiesNV = (PFN_vkGetPhysicalDeviceCooperativeMatrixPropertiesNV)vkGetInstanceProcAddr(g_instance, "vkGetPhysicalDeviceCooperativeMatrixPropertiesNV");
            }
            ret = vkEnumeratePhysicalDevices(g_instance, &physicalDeviceCount, 0);
            std::vector<VkPhysicalDevice> physicalDevices(physicalDeviceCount);
            ret = vkEnumeratePhysicalDevices(g_instance, &physicalDeviceCount, physicalDevices.data());
            g_gpu_infos[gpu_info_index] = new GpuInfo;
            GpuInfoPrivate& gpu_info = *(g_gpu_infos[gpu_info_index]->d)
            <<vkGetPhysicalDeviceProperties(physicalDevice, &physicalDeviceProperties); | VkPhysicalDeviceProperties physicalDeviceProperties;
            (physicalDeviceProperties.deviceType == VK_PHYSICAL_DEVICE_TYPE_INTEGRATED_GPU) --> gpu_info.type = 1;
            // find compute queue
            vkGetPhysicalDeviceQueueFamilyProperties(physicalDevice, &queueFamilyPropertiesCount, 0); | uint32_t queueFamilyPropertiesCount;
            std::vector<VkQueueFamilyProperties> queueFamilyProperties(queueFamilyPropertiesCount);
            <<vkGetPhysicalDeviceQueueFamilyProperties(physicalDevice, &queueFamilyPropertiesCount, queueFamilyProperties.data());
            gpu_info.compute_queue_family_index = find_device_compute_queue(queueFamilyProperties);
            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:752 */
            static uint32_t find_device_compute_queue(const std::vector<VkQueueFamilyProperties>& queueFamilyProperties)
            gpu_info.graphics_queue_family_index = find_device_graphics_queue(queueFamilyProperties);
            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:793 */
            static uint32_t find_device_graphics_queue(const std::vector<VkQueueFamilyProperties>& queueFamilyProperties)
            gpu_info.transfer_queue_family_index = find_device_transfer_queue(queueFamilyProperties);
            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:834 */
            static uint32_t find_device_transfer_queue(const std::vector<VkQueueFamilyProperties>& queueFamilyProperties)
            <<vkGetPhysicalDeviceProperties2KHR(physicalDevice, &queryProperties);
            // cache memory properties
            <<vkGetPhysicalDeviceMemoryProperties(physicalDevice, &gpu_info.physical_device_memory_properties);
            // get device extension
            ret = vkEnumerateDeviceExtensionProperties(physicalDevice, NULL, &deviceExtensionPropertyCount, NULL);
            ret = vkEnumerateDeviceExtensionProperties(physicalDevice, NULL, &deviceExtensionPropertyCount, deviceExtensionProperties.data());
            // support_VK_KHR_get_physical_device_properties2
            // query int8 storage
            VkPhysicalDevice8BitStorageFeaturesKHR query8BitStorageFeatures;
            // query fp16/int16 storage
            VkPhysicalDevice16BitStorageFeaturesKHR query16BitStorageFeatures;
            // query fp16/int8 arithmetic
            VkPhysicalDeviceFloat16Int8FeaturesKHR queryFloat16Int8Features;
            // query ycbcr_conversion
            VkPhysicalDeviceSamplerYcbcrConversionFeaturesKHR querySamplerYcbcrConversionFeatures;
            // query cooperative_matrix
            VkPhysicalDeviceCooperativeMatrixFeaturesNV queryCooperativeMatrixFeatures;
            <<vkGetPhysicalDeviceFeatures2KHR(physicalDevice, &queryFeatures);
            ret = vkGetPhysicalDeviceCooperativeMatrixPropertiesNV(physicalDevice, &propertyCount, 0);
            ret = vkGetPhysicalDeviceCooperativeMatrixPropertiesNV(physicalDevice, &propertyCount, properties.data());
            const VkCooperativeMatrixPropertiesNV& cmp = properties[j]; //j==5
            --> gpu_info.support_cooperative_matrix_16_8_8 = true;
            **NCNN_LOGE
            // the default gpu device
            g_default_gpu_index = find_default_vulkan_device_index();
            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/glslang/glslang/MachineIndependent/ShaderLang.cpp:1740 */
            bool InitializeProcess() {
                return ShInitialize() != 0;
                /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/glslang/glslang/MachineIndependent/ShaderLang.cpp:1332 */
                // ShInitialize() should be called exactly once per process, not per thread.
                int ShInitialize() {
                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/glslang/glslang/OSDependent/Unix/ossource.cpp:139 */
                    void InitGlobalLock()
                }
            }
        }
    }
    g_default_vkdev[device_index] = new VulkanDevice(device_index);
    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:2028 */
    VulkanDevice::VulkanDevice(int device_index)
    : info(get_gpu_info(device_index)), d(new VulkanDevicePrivate(this)) {
        std::vector<const char*> enabledExtensions;
        info.support_VK_KHR_8bit_storage() --> enabledExtensions.push_back("VK_KHR_8bit_storage");
        info.support_VK_KHR_16bit_storage() --> enabledExtensions.push_back("VK_KHR_16bit_storage");
        info.support_VK_KHR_bind_memory2() --> enabledExtensions.push_back("VK_KHR_bind_memory2");
        info.support_VK_KHR_buffer_device_address() --> enabledExtensions.push_back("VK_KHR_buffer_device_address");
        info.support_VK_KHR_create_renderpass2() --> enabledExtensions.push_back("VK_KHR_create_renderpass2");
        info.support_VK_KHR_dedicated_allocation() --> enabledExtensions.push_back("VK_KHR_dedicated_allocation");
        ...
        >>> print *(enabledExtensions._M_impl._M_start)@enabledExtensions.size()
        $62 = {[0] = 0xfffff7da57e0 "VK_KHR_8bit_storage", [1] = 0xfffff7da57f8 "VK_KHR_16bit_storage", [2] = 0xfffff7da5810 "VK_KHR_bind_memory2", [3] = 0xfffff7da5828 "VK_KHR_buffer_device_address", [4] = 0xfffff7da5848 "VK_KHR_create_renderpass2", [5] = 0xfffff7da5868 "VK_KHR_dedicated_allocation", [6] = 0xfffff7da5888 "VK_KHR_descriptor_update_template", [7] = 0xfffff7da58b0 "VK_KHR_external_memory", [8] = 0xfffff7da58c8 "VK_KHR_get_memory_requirements2", [9] = 0xfffff7da58e8 "VK_KHR_maintenance1", [10] = 0xfffff7da5900 "VK_KHR_maintenance2", [11] = 0xfffff7da5918 "VK_KHR_maintenance3", [12] = 0xfffff7da5930 "VK_KHR_multiview", [13] = 0xfffff7da5968 "VK_KHR_push_descriptor", [14] = 0xfffff7da5980 "VK_KHR_sampler_ycbcr_conversion", [15] = 0xfffff7da59a0 "VK_KHR_shader_float16_int8", [16] = 0xfffff7da59c0 "VK_KHR_shader_float_controls", [17] = 0xfffff7da59e0 "VK_KHR_storage_buffer_storage_class", [18] = 0xfffff7da5a08 "VK_KHR_swapchain", [19] = 0xfffff7da5a40 "VK_EXT_descriptor_indexing", [20] = 0xfffff7da5a60 "VK_EXT_memory_budget", [21] = 0xfffff7da5a90 "VK_EXT_queue_family_foreign", [22] = 0xfffff7da5ad0 "VK_NV_cooperative_matrix"}
        // enable int8 storage
        VkPhysicalDevice8BitStorageFeaturesKHR enabled8BitStorageFeatures;
        // enable fp16/int16 storage
        VkPhysicalDevice16BitStorageFeaturesKHR enabled16BitStorageFeatures;
        // enable fp16/int8 arithmetic
        VkPhysicalDeviceFloat16Int8FeaturesKHR enabledFloat16Int8Features;
        // enable ycbcr conversion
        VkPhysicalDeviceSamplerYcbcrConversionFeaturesKHR querySamplerYcbcrConversionFeatures;
        // enable cooperative matrix
        VkPhysicalDeviceCooperativeMatrixFeaturesNV queryCooperativeMatrixFeatures;
        VkDeviceQueueCreateInfo deviceComputeQueueCreateInfo;
        VkDeviceQueueCreateInfo deviceGraphicsQueueCreateInfo;
        VkDeviceQueueCreateInfo deviceTransferQueueCreateInfo;
        VkResult ret = <<vkCreateDevice(info.physical_device(), &deviceCreateInfo, 0, &d->device);
        init_device_extension();
        /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:3198 */
        <<vkGetDeviceQueue(d->device, info.compute_queue_family_index(), i, &d->compute_queues[i]);
        <<vkGetDeviceQueue(d->device, info.graphics_queue_family_index(), i, &d->graphics_queues[i]);
        <<vkGetDeviceQueue(d->device, info.transfer_queue_family_index(), i, &d->transfer_queues[i]);
        // prepare immutable texelfetch sampler
        VkSamplerCreateInfo samplerCreateInfo;
        ret = vkCreateSampler(d->device, &samplerCreateInfo, 0, &d->texelfetch_sampler);
        int cret = d->create_dummy_buffer_image();
        /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:1858 */
        int VulkanDevicePrivate::create_dummy_buffer_image() {
            dummy_allocator = new VkDummyAllocator(vkdev);
            /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/gpu.cpp:1765 */
            class VkDummyAllocator : public VkBlobAllocator {
                VkBlobAllocator(_vkdev, 16 * 1024)
                /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:594 */
                VkBlobAllocator::VkBlobAllocator(const VulkanDevice* _vkdev, size_t preferred_block_size) {
                    VkAllocator(_vkdev), d(new VkBlobAllocatorPrivate)
                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:362 */
                    VkAllocator::VkAllocator(const VulkanDevice* _vkdev)
                }
                dummy_buffer.create(1, 4u, dummy_allocator);
                /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/mat.cpp:552 */
                void VkMat::create(int _w, size_t _elemsize, VkAllocator* _allocator) {
                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:675 */
                    VkBufferMemory* VkBlobAllocator::fastMalloc(size_t size)
                }
                dummy_image.create(1, 4u, dummy_allocator);
                /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/mat.cpp:855 */
                void VkImageMat::create(int _w, size_t _elemsize, VkAllocator* _allocator) {
                    /* /media/loongson/phd19/home/zhou/graduate9/work/ncnn/src/allocator.cpp:860 */
                    VkImageMemory* VkBlobAllocator::fastMalloc(int w, int h, int c, size_t elemsize, int elempack)
                }
            }
        }
    }
}
```