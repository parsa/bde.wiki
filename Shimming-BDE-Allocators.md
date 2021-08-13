### BufferManager
* Full Name: `BloombergLP::bdlma::BufferManager`
* Test: `bde/groups/bdl/bdlma/bdlma_buffermanager.t.cpp`
* Status: 9 tests fail
    * Linker Error
        * Tests:
            * `bde/groups/bal/balst/balst_stacktraceutil.t.cpp`
            * `bde/groups/bdl/bdlma/bdlma_buffermanager.t.cpp`
            * `bde/groups/bdl/bdlma/bdlma_sequentialallocator.t.cpp`
            * `bde/groups/bdl/bdlma/bdlma_sequentialpool.t.cpp`
        * Symbol
            * `undefined reference to 'BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'`
            * `undefined reference to 'BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'`
    * Tests Error
        * `bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp` L637
        * `bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp` case 4 L504 L515, case 5 L413
        * `bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp` case 4 L1465 L1486 L1503 L1521, case 5 L947 L958, case 7 L805, case 8 L724, case 9 L686
        * `bde/groups/bal/ball/ball_recordstringformatter.t.cpp` case 11 L1580
        * `bde/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp` case 1 L606 L607

### ConcurrentPool
* Full Name: `BloombergLP::bdlma::ConcurrentPool`
* Files:
    * `bdlma/bdlma_concurrentpool.h` -> `bde/groups/bdl/bdlma/bdlma_concurrentpool.h`
    * `bdlma/bdlma_concurrentpool.cpp` -> `bde/groups/bdl/bdlma/bdlma_concurrentpool.cpp`
    * `bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.cpp`?
* Tests:
    * `bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp`
    * `bde/groups/bdl/bdlcc/bdlcc_sharedobjectpool.t.cpp` L969
    * `bde/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp`
    * `bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.t.cpp` L1637
* Status: 2 tests fail

### SimplePool
* Full Name: `template <class VALUE> BloombergLP::bslstl::SimplePool<VALUE, bsl::allocator<VALUE>>`
* Files:
    * `bslstl/bslstl_simplepool.h` -> `bde/groups/bsl/bslstl/bslstl_simplepool.h`
* Tests:
    * `test-shim-simplepool.cpp`
    * `bde/groups/bsl/bslstl/bslstl_simplepool.t.cpp`
    * `bde/groups/bsl/bslstl/bslstl_treenodepool.t.cpp` L2014
    * `bslstl_bidirectionalnodepool.t.cpp` L2355
* Status: ?

### BufferAllocator
* Full Name: `BloombergLP::bslma::BufferAllocator`
* Status: ?

### BufferedSequentialAllocator
* Full Name: `BloombergLP::bdlma::BufferedSequentialAllocator`
* Status: ?

### SequentialAllocator
* Full Name: `BloombergLP::bslma::SequentialAllocator`
* Files:
    * `bde/groups/bdl/bdlma/bdlma_sequentialallocator.h`
    * `bde/groups/bdl/bdlb/bdlb_numericparseutil.cpp`
    * `bde/groups/bsl/bslma/bslma_sequentialallocator.h`
    * `bslma/bslma_sequentialallocator.h`
* Tests:
    * `bde/groups/bal/balst/balst_stacktraceprintutil.t.cpp`
    * `bde/groups/bal/balst/balst_stacktraceutil.t.cpp`
    * `bde/groups/bdl/bdlma/bdlma_sequentialallocator.t.cpp`
    * `bde/groups/bsl/bslma/bslma_sequentialallocator.t.cpp`
* Status: ?

### `Pool`
* Full Name: `BloombergLP::bdlma::Pool`
* Files:
    * `bde/groups/bdl/bdlma/bdlma_pool.h`
    * `bde/groups/bdl/bdlma/bdlma_pool.cpp`
    * `bde/groups/bdl/bdlma/bdlma_concurrentpool.h`?
    * `bde/groups/bdl/bdlma/bdlma_multipool.h`?
    * `bde/groups/bdl/bdlma/bdlma_multipoolallocator.h`?
* Tests:
    * `bde/groups/bdl/bdlma/bdlma_pool.t.cpp`
    * `bde/groups/bdl/bdlma/bdlma_multipool.t.cpp`
    * `bde/groups/bdl/bdlma/bdlma_concurrentmultipool.t.cpp`
* Status: ?