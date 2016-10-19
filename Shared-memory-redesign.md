# The Problem

At this state OP-TEE uses static memory region for interaction between Secure World and Normal World. On most platforms this regions have size of 1M. This is a problem even now, because full GlobalPlatfrom test suite requires about 2M to run.

It also will be a problem if there will be virtualization. Because we'll need to split this region between different guests. 

# Proposed Solution

There are no special requirements for shared memory. It is insecure by design. Normal World OS can allocate buffers on its own and provide them to OP-TEE. The problem is that OP-TEE have very limited support for dynamic VM management. There are list of changes to be done:

* Rework OP-TEE MMU subsystem so we can map and unmap pages in runtime
* Implement new tee_shm_pool in linux driver. It will use plain `kmalloc`/`kfree` instead of `gen_pool`
* Rework RPC API so we can provide list of physical pages on `OPTEE_MSG_RPC_CMD_SHM_ALLOC`
* Get rid of static SHM buffers in OP-TEE platform files

At this moment OP-TEE have only `core_mmu_add_mapping` function which maps physically continuous region of memory. It uses static array to store mappings, so amount of such mappings is very limited. Also, there are no `core_mmu_remove_mapping` so we can't remove mappings. Additionally, there can be cases when memory region is not physically continuous. We need to implement something like kernel's `vmalloc`. 