```console
ninja: no work to do.
[1/5] Linking CXX executable bdlma_sequentialallocator.t
FAILED: bdlma_sequentialallocator.t 
: && /opt/apps/llvm/12.0.0/bin/clang++ -I/home/parsa/experiments/allocators-tsbm -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG  CMakeFiles/bdlma_sequentialallocator.t.dir/groups/bdl/bdlma/bdlma_sequentialallocator.t.cpp.o -o bdlma_sequentialallocator.t  libbdlma.a  libbdlb.a  libbdlf.a  libbdlscm.a  libbsl.a  -lrt  -lstdc++  -lpthread  libinteldfp.a  libpcre2.a && :
CMakeFiles/bdlma_sequentialallocator.t.dir/groups/bdl/bdlma/bdlma_sequentialallocator.t.cpp.o: In function `main':
bdlma_sequentialallocator.t.cpp:(.text+0x1c5a): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x1f1d): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x2582): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x2858): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x7475): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x77c4): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x786d): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x7a19): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x7a4e): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialallocator.t.cpp:(.text+0x7bf6): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
clang-12: error: linker command failed with exit code 1 (use -v to see invocation)
[2/5] Linking CXX executable bdlma_sequentialpool.t
FAILED: bdlma_sequentialpool.t 
: && /opt/apps/llvm/12.0.0/bin/clang++ -I/home/parsa/experiments/allocators-tsbm -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG  CMakeFiles/bdlma_sequentialpool.t.dir/groups/bdl/bdlma/bdlma_sequentialpool.t.cpp.o -o bdlma_sequentialpool.t  libbdlma.a  libbdlb.a  libbdlf.a  libbdlscm.a  libbsl.a  -lrt  -lstdc++  -lpthread  libinteldfp.a  libpcre2.a && :
CMakeFiles/bdlma_sequentialpool.t.dir/groups/bdl/bdlma/bdlma_sequentialpool.t.cpp.o: In function `main':
bdlma_sequentialpool.t.cpp:(.text+0x3946): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0x3c31): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0x4b0b): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0xd78f): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0xdb3f): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0xe079): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0xf4f6): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0xf52d): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
bdlma_sequentialpool.t.cpp:(.text+0xf702): undefined reference to `BloombergLP::bdlma::ShimBufferManager::truncate(void*, unsigned long, unsigned long)'
clang-12: error: linker command failed with exit code 1 (use -v to see invocation)
[3/5] Linking CXX executable balst_stacktraceutil.t
FAILED: balst_stacktraceutil.t 
: && /opt/apps/llvm/12.0.0/bin/clang++ -I/home/parsa/experiments/allocators-tsbm -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG  CMakeFiles/balst_stacktraceutil.t.dir/groups/bal/balst/balst_stacktraceutil.t.cpp.o -o balst_stacktraceutil.t  libbalst.a  libbalscm.a  libs_baltst.a  libbdl.a  libinteldfp.a  libpcre2.a  libbsl.a  -lrt  -lstdc++  -lpthread && :
CMakeFiles/balst_stacktraceutil.t.dir/groups/bal/balst/balst_stacktraceutil.t.cpp.o: In function `BloombergLP::bdlma::SequentialAllocator::allocateAndExpand(unsigned long*)':
balst_stacktraceutil.t.cpp:(.text._ZN11BloombergLP5bdlma19SequentialAllocator17allocateAndExpandEPm[_ZN11BloombergLP5bdlma19SequentialAllocator17allocateAndExpandEPm]+0x13d): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
clang-12: error: linker command failed with exit code 1 (use -v to see invocation)
[4/5] Building CXX object CMakeFiles/bdlma_buffermanager.t.dir/groups/bdl/bdlma/bdlma_buffermanager.t.cpp.o
FAILED: CMakeFiles/bdlma_buffermanager.t.dir/groups/bdl/bdlma/bdlma_buffermanager.t.cpp.o 
/opt/apps/llvm/12.0.0/bin/clang++ -DBDE_BUILD_TARGET_CPP17 -DBDE_BUILD_TARGET_EXC -DBDE_BUILD_TARGET_MT -DBDE_BUILD_TARGET_OPT -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bsl+bslhdrs -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bsla -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslalg -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bsldoc -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslfwd -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslh -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslim -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslma -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmf -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmt -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bsls -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslscm -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslstl -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslstp -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bsltf -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslx -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/src -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlscm -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlf -I/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlb -I/home/parsa/experiments/allocators-tsbm -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG -fexceptions -Waddress -Wall -Wcast-align -Wcast-qual -Wconversion -Wextra -Wformat -Wformat-security -Wformat-y2k -Winit-self -Wlarger-than-100000 -Woverflow -Wpacked -Wparentheses -Wpointer-arith -Wsign-compare -Wstrict-overflow=1 -Wtype-limits -Wvla -Wvolatile-register-var -Wwrite-strings -Wno-char-subscripts -Wno-long-long -Wno-sign-conversion -Wno-string-conversion -Wno-unknown-pragmas -Wno-unused-value -std=c++17 -MD -MT CMakeFiles/bdlma_buffermanager.t.dir/groups/bdl/bdlma/bdlma_buffermanager.t.cpp.o -MF CMakeFiles/bdlma_buffermanager.t.dir/groups/bdl/bdlma/bdlma_buffermanager.t.cpp.o.d -o CMakeFiles/bdlma_buffermanager.t.dir/groups/bdl/bdlma/bdlma_buffermanager.t.cpp.o -c /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.t.cpp
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.t.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.t.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:309:26: error: cannot initialize a parameter of type 'void *' with an lvalue of type 'const my_Class *'
        _allocVector.deallocate(object);
                                ^~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.t.cpp:932:16: note: in instantiation of function template specialization 'BloombergLP::bdlma::ShimBufferManager::deleteObjectRaw<my_Class>' requested here
            mX.deleteObjectRaw(obj);
               ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:87:32: note: passing argument to parameter here
  inline void deallocate(void *)
                               ^
1 warning and 1 error generated.
ninja: build stopped: cannot make progress due to previous errors.
Test project /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_build
        Start   1: balb_controlmanager.t
        Start   2: balb_filecleanerconfiguration.t
        Start   3: balb_filecleanerutil.t
        Start   4: balb_performancemonitor.t
        Start   5: balb_pipecontrolchannel.t
        Start   6: balb_testmessages.t
        Start   7: balber_berconstants.t
        Start   8: balber_berdecoder.t
        Start   9: balber_berdecoderoptions.t
        Start  10: balber_berencoder.t
        Start  11: balber_berencoderoptions.t
        Start  12: balber_beruniversaltagnumber.t
        Start  13: balber_berutil.t
        Start  14: balcl_commandline.t
        Start  15: balcl_constraint.t
        Start  16: balcl_occurrenceinfo.t
        Start  17: balcl_option.t
        Start  18: balcl_optioninfo.t
        Start  19: balcl_optiontype.t
        Start  20: balcl_optionvalue.t
        Start  21: balcl_typeinfo.t
        Start  22: baljsn_datumdecoderoptions.t
        Start  23: baljsn_datumencoderoptions.t
        Start  24: baljsn_datumutil.t
        Start  25: baljsn_decoder.t
        Start  26: baljsn_decoderoptions.t
        Start  27: baljsn_encoder.t
        Start  28: baljsn_encoder_testtypes.t
        Start  29: baljsn_encoderoptions.t
        Start  30: baljsn_encodingstyle.t
        Start  31: baljsn_formatter.t
        Start  32: baljsn_parserutil.t
        Start  33: baljsn_printutil.t
        Start  34: baljsn_simpleformatter.t
        Start  35: baljsn_tokenizer.t
        Start  36: ball_administration.t
        Start  37: ball_asyncfileobserver.t
        Start  38: ball_attribute.t
        Start  39: ball_attributecollectorregistry.t
        Start  40: ball_attributecontainer.t
  1/932 Test   #6: balb_testmessages.t ................................   Passed    0.11 sec
        Start  41: ball_attributecontainerlist.t
  2/932 Test   #7: balber_berconstants.t ..............................   Passed    0.12 sec
        Start  42: ball_attributecontext.t
  3/932 Test   #9: balber_berdecoderoptions.t .........................   Passed    0.12 sec
        Start  43: ball_broadcastobserver.t
  4/932 Test  #12: balber_beruniversaltagnumber.t .....................   Passed    0.13 sec
        Start  44: ball_category.t
  5/932 Test  #10: balber_berencoder.t ................................   Passed    0.14 sec
        Start  45: ball_categorymanager.t
  6/932 Test  #18: balcl_optioninfo.t .................................   Passed    0.13 sec
        Start  46: ball_context.t
  7/932 Test  #22: baljsn_datumdecoderoptions.t .......................   Passed    0.13 sec
        Start  47: ball_countingallocator.t
  8/932 Test   #2: balb_filecleanerconfiguration.t ....................   Passed    0.17 sec
        Start  48: ball_defaultattributecontainer.t
  9/932 Test  #19: balcl_optiontype.t .................................   Passed    0.15 sec
        Start  49: ball_fileobserver.t
 10/932 Test  #15: balcl_constraint.t .................................   Passed    0.16 sec
        Start  50: ball_fileobserver2.t
 11/932 Test  #30: baljsn_encodingstyle.t .............................   Passed    0.14 sec
        Start  51: ball_filteringobserver.t
 12/932 Test   #3: balb_filecleanerutil.t .............................   Passed    0.19 sec
        Start  52: ball_fixedsizerecordbuffer.t
 13/932 Test  #23: baljsn_datumencoderoptions.t .......................   Passed    0.17 sec
        Start  53: ball_log.t
 14/932 Test  #16: balcl_occurrenceinfo.t .............................   Passed    0.18 sec
        Start  54: ball_logfilecleanerutil.t
 15/932 Test  #20: balcl_optionvalue.t ................................   Passed    0.18 sec
        Start  55: ball_loggercategoryutil.t
 16/932 Test  #24: baljsn_datumutil.t .................................   Passed    0.18 sec
        Start  56: ball_loggerfunctorpayloads.t
 17/932 Test  #31: baljsn_formatter.t .................................   Passed    0.17 sec
        Start  57: ball_loggermanager.t
 18/932 Test  #29: baljsn_encoderoptions.t ............................   Passed    0.17 sec
        Start  58: ball_loggermanagerconfiguration.t
 19/932 Test  #21: balcl_typeinfo.t ...................................   Passed    0.19 sec
        Start  59: ball_loggermanagerdefaults.t
 20/932 Test  #34: baljsn_simpleformatter.t ...........................   Passed    0.17 sec
        Start  60: ball_logthrottle.t
 21/932 Test  #28: baljsn_encoder_testtypes.t .........................   Passed    0.19 sec
        Start  61: ball_managedattribute.t
 22/932 Test  #36: ball_administration.t ..............................   Passed    0.18 sec
        Start  62: ball_managedattributeset.t
 23/932 Test  #26: baljsn_decoderoptions.t ............................   Passed    0.20 sec
        Start  63: ball_multiplexobserver.t
 24/932 Test  #33: baljsn_printutil.t .................................   Passed    0.19 sec
        Start  64: ball_observer.t
 25/932 Test  #40: ball_attributecontainer.t ..........................   Passed    0.19 sec
        Start  65: ball_observeradapter.t
 26/932 Test  #11: balber_berencoderoptions.t .........................   Passed    0.24 sec
        Start  66: ball_patternutil.t
 27/932 Test  #39: ball_attributecollectorregistry.t ..................   Passed    0.20 sec
        Start  67: ball_predicate.t
 28/932 Test  #27: baljsn_encoder.t ...................................   Passed    0.23 sec
        Start  68: ball_predicateset.t
 29/932 Test  #32: baljsn_parserutil.t ................................   Passed    0.23 sec
        Start  69: ball_record.t
 30/932 Test  #35: baljsn_tokenizer.t .................................***Failed    0.23 sec
[14:19:37] TEST START
[14:19:37] CASE  1: SUCCESS
[14:19:37] CASE  2: SUCCESS
[14:19:37] CASE  3: SUCCESS
[14:19:37] CASE  4: SUCCESS
[14:19:37] CASE  5: SUCCESS
[14:19:37] CASE  6: SUCCESS
[14:19:37] CASE  8: SUCCESS
[14:19:37] CASE  7: SUCCESS
[14:19:37] CASE  9: SUCCESS
[14:19:37] CASE 11: SUCCESS
[14:19:37] CASE 10: FAILURE (rc 5)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_tokenizer.t.cpp CASE 10
LINE: 2374	TEXT.size(): 8192
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_tokenizer.t.cpp(2427): ta.numBlocksTotal() > 0    (failed)
LINE: 2377	TEXT.size(): 8204
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_tokenizer.t.cpp(2427): ta.numBlocksTotal() > 0    (failed)
LINE: 2373	TEXT.size(): 8189
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_tokenizer.t.cpp(2427): ta.numBlocksTotal() > 0    (failed)
LINE: 2374	TEXT.size(): 8192
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_tokenizer.t.cpp(2427): ta.numBlocksTotal() > 0    (failed)
LINE: 2377	TEXT.size(): 8204
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_tokenizer.t.cpp(2427): ta.numBlocksTotal() > 0    (failed)
Error, non-zero test status = 5.

[14:19:37] CASE 13: SUCCESS
[14:19:37] CASE 12: SUCCESS
[14:19:37] CASE 15: SUCCESS
[14:19:37] CASE 14: SUCCESS
[14:19:37] CASE 16: SUCCESS
[14:19:37] CASE 17: SUCCESS
[14:19:37] CASE 18: SUCCESS

        Start  70: ball_recordattributes.t
 31/932 Test  #38: ball_attribute.t ...................................   Passed    0.23 sec
        Start  71: ball_recordbuffer.t
 32/932 Test  #41: ball_attributecontainerlist.t ......................   Passed    0.17 sec
        Start  72: ball_recordjsonformatter.t
 33/932 Test  #44: ball_category.t ....................................   Passed    0.16 sec
        Start  73: ball_recordstringformatter.t
 34/932 Test  #43: ball_broadcastobserver.t ...........................   Passed    0.17 sec
        Start  74: ball_rule.t
 35/932 Test  #46: ball_context.t .....................................   Passed    0.16 sec
        Start  75: ball_ruleset.t
 36/932 Test  #47: ball_countingallocator.t ...........................   Passed    0.16 sec
        Start  76: ball_scopedattribute.t
 37/932 Test  #51: ball_filteringobserver.t ...........................   Passed    0.14 sec
        Start  77: ball_scopedattributes.t
 38/932 Test  #25: baljsn_decoder.t ...................................   Passed    0.30 sec
        Start  78: ball_severity.t
 39/932 Test  #45: ball_categorymanager.t .............................   Passed    0.18 sec
        Start  79: ball_severityutil.t
 40/932 Test  #48: ball_defaultattributecontainer.t ...................   Passed    0.17 sec
        Start  80: ball_streamobserver.t
 41/932 Test  #56: ball_loggerfunctorpayloads.t .......................   Passed    0.20 sec
        Start  81: ball_testobserver.t
 42/932 Test  #55: ball_loggercategoryutil.t ..........................   Passed    0.21 sec
        Start  82: ball_thresholdaggregate.t
 43/932 Test  #42: ball_attributecontext.t ............................   Passed    0.29 sec
        Start  83: ball_transmission.t
 44/932 Test  #52: ball_fixedsizerecordbuffer.t .......................   Passed    0.24 sec
        Start  84: ball_userfields.t
 45/932 Test  #58: ball_loggermanagerconfiguration.t ..................   Passed    0.23 sec
        Start  85: ball_userfieldtype.t
 46/932 Test  #59: ball_loggermanagerdefaults.t .......................   Passed    0.24 sec
        Start  86: ball_userfieldvalue.t
 47/932 Test  #62: ball_managedattributeset.t .........................   Passed    0.24 sec
        Start  87: balm_category.t
 48/932 Test  #63: ball_multiplexobserver.t ...........................   Passed    0.24 sec
        Start  88: balm_collector.t
 49/932 Test  #64: ball_observer.t ....................................   Passed    0.24 sec
        Start  89: balm_collectorrepository.t
 50/932 Test  #65: ball_observeradapter.t .............................   Passed    0.24 sec
        Start  90: balm_configurationutil.t
 51/932 Test  #67: ball_predicate.t ...................................   Passed    0.22 sec
        Start  91: balm_defaultmetricsmanager.t
 52/932 Test  #69: ball_record.t ......................................   Passed    0.21 sec
        Start  92: balm_integercollector.t
 53/932 Test  #71: ball_recordbuffer.t ................................   Passed    0.21 sec
        Start  93: balm_integermetric.t
 54/932 Test  #66: ball_patternutil.t .................................   Passed    0.25 sec
        Start  94: balm_metric.t
 55/932 Test   #8: balber_berdecoder.t ................................   Passed    0.50 sec
        Start  95: balm_metricdescription.t
 56/932 Test  #73: ball_recordstringformatter.t .......................***Failed    0.20 sec
[14:19:37] TEST START
[14:19:37] CASE  1: SUCCESS
[14:19:37] CASE  2: SUCCESS
[14:19:37] CASE  3: SUCCESS
[14:19:37] CASE  4: SUCCESS
[14:19:37] CASE  5: SUCCESS
[14:19:37] CASE  7: SUCCESS
[14:19:37] CASE  8: SUCCESS
[14:19:37] CASE  6: SUCCESS
[14:19:38] CASE 10: SUCCESS
[14:19:38] CASE 11: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordstringformatter.t.cpp CASE 11
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordstringformatter.t.cpp(1580): expectIncrease == dam.isMaxUp()    (failed)
Error, non-zero test status = 1.

[14:19:38] CASE  9: SUCCESS
[14:19:38] CASE 13: SUCCESS
[14:19:38] CASE 12: SUCCESS
[14:19:38] CASE 14: SUCCESS
[14:19:38] CASE 15: SUCCESS

        Start  96: balm_metricformat.t
 57/932 Test  #74: ball_rule.t ........................................   Passed    0.20 sec
        Start  97: balm_metricid.t
 58/932 Test  #78: ball_severity.t ....................................   Passed    0.18 sec
        Start  98: balm_metricrecord.t
 59/932 Test  #77: ball_scopedattributes.t ............................   Passed    0.19 sec
        Start  99: balm_metricregistry.t
 60/932 Test  #61: ball_managedattribute.t ............................   Passed    0.30 sec
        Start 100: balm_metrics.t
 61/932 Test  #70: ball_recordattributes.t ............................   Passed    0.27 sec
        Start 101: balm_metricsample.t
 62/932 Test  #76: ball_scopedattribute.t .............................   Passed    0.23 sec
        Start 102: balm_metricsmanager.t
 63/932 Test  #68: ball_predicateset.t ................................   Passed    0.28 sec
        Start 103: balm_publicationscheduler.t
 64/932 Test  #80: ball_streamobserver.t ..............................   Passed    0.22 sec
        Start 104: balm_publicationtype.t
 65/932 Test  #79: ball_severityutil.t ................................   Passed    0.23 sec
        Start 105: balm_publisher.t
 66/932 Test  #81: ball_testobserver.t ................................   Passed    0.16 sec
        Start 106: balm_stopwatchscopedguard.t
 67/932 Test  #82: ball_thresholdaggregate.t ..........................   Passed    0.16 sec
        Start 107: balm_streampublisher.t
 68/932 Test  #84: ball_userfields.t ..................................   Passed    0.15 sec
        Start 108: balscm_version.t
 69/932 Test  #85: ball_userfieldtype.t ...............................   Passed    0.14 sec
        Start 109: balscm_versiontag.t
 70/932 Test  #83: ball_transmission.t ................................   Passed    0.18 sec
        Start 110: balst_objectfileformat.t
 71/932 Test  #90: balm_configurationutil.t ...........................   Passed    0.13 sec
        Start 111: balst_stacktrace.t
 72/932 Test  #87: balm_category.t ....................................   Passed    0.15 sec
        Start 112: balst_stacktraceframe.t
 73/932 Test  #53: ball_log.t .........................................   Passed    0.42 sec
        Start 113: balst_stacktraceprintutil.t
 74/932 Test  #88: balm_collector.t ...................................   Passed    0.15 sec
        Start 114: balst_stacktraceresolver_dwarfreader.t
 75/932 Test  #86: ball_userfieldvalue.t ..............................   Passed    0.17 sec
        Start 115: balst_stacktraceresolver_filehelper.t
 76/932 Test  #91: balm_defaultmetricsmanager.t .......................   Passed    0.15 sec
        Start 116: balst_stacktraceresolverimpl_dladdr.t
 77/932 Test  #94: balm_metric.t ......................................   Passed    0.14 sec
        Start 117: balst_stacktraceresolverimpl_elf.t
 78/932 Test  #92: balm_integercollector.t ............................   Passed    0.16 sec
        Start 118: balst_stacktraceresolverimpl_windows.t
 79/932 Test  #93: balm_integermetric.t ...............................   Passed    0.16 sec
        Start 119: balst_stacktraceresolverimpl_xcoff.t
 80/932 Test  #95: balm_metricdescription.t ...........................   Passed    0.16 sec
        Start 120: balst_stacktracetestallocator.t
 81/932 Test  #96: balm_metricformat.t ................................   Passed    0.15 sec
        Start 121: balst_stacktraceutil.t
 82/932 Test  #97: balm_metricid.t ....................................   Passed    0.16 sec
        Start 122: baltzo_datafileloader.t
 83/932 Test  #98: balm_metricrecord.t ................................   Passed    0.16 sec
        Start 123: baltzo_defaultzoneinfocache.t
 84/932 Test #105: balm_publisher.t ...................................   Passed    0.11 sec
        Start 124: baltzo_dstpolicy.t
 85/932 Test #107: balm_streampublisher.t .............................   Passed    0.11 sec
        Start 125: baltzo_errorcode.t
 86/932 Test #104: balm_publicationtype.t .............................   Passed    0.12 sec
        Start 126: baltzo_loader.t
 87/932 Test #101: balm_metricsample.t ................................   Passed    0.14 sec
        Start 127: baltzo_localdatetime.t
 88/932 Test #108: balscm_version.t ...................................   Passed    0.11 sec
        Start 128: baltzo_localtimedescriptor.t
 89/932 Test #109: balscm_versiontag.t ................................   Passed    0.11 sec
        Start 129: baltzo_localtimeoffsetutil.t
 90/932 Test  #75: ball_ruleset.t .....................................   Passed    0.39 sec
        Start 130: baltzo_localtimeperiod.t
 91/932 Test  #99: balm_metricregistry.t ..............................   Passed    0.19 sec
        Start 131: baltzo_localtimevalidity.t
 92/932 Test #110: balst_objectfileformat.t ...........................   Passed    0.11 sec
        Start 132: baltzo_testloader.t
 93/932 Test  #89: balm_collectorrepository.t .........................   Passed    0.24 sec
        Start 133: baltzo_timezoneutil.t
 94/932 Test #114: balst_stacktraceresolver_dwarfreader.t .............   Passed    0.10 sec
        Start 134: baltzo_timezoneutilimp.t
 95/932 Test #116: balst_stacktraceresolverimpl_dladdr.t ..............   Passed    0.09 sec
        Start 135: baltzo_windowstimezoneutil.t
 96/932 Test #113: balst_stacktraceprintutil.t ........................   Passed    0.11 sec
        Start 136: baltzo_zoneinfo.t
 97/932 Test #118: balst_stacktraceresolverimpl_windows.t .............   Passed    0.09 sec
        Start 137: baltzo_zoneinfobinaryheader.t
 98/932 Test #121: balst_stacktraceutil.t .............................***Failed    0.08 sec
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_build/balst_stacktraceutil.t does not exist

        Start 138: baltzo_zoneinfobinaryreader.t
 99/932 Test #115: balst_stacktraceresolver_filehelper.t ..............   Passed    0.11 sec
        Start 139: baltzo_zoneinfocache.t
100/932 Test #119: balst_stacktraceresolverimpl_xcoff.t ...............   Passed    0.10 sec
        Start 140: baltzo_zoneinfoutil.t
101/932 Test #112: balst_stacktraceframe.t ............................   Passed    0.14 sec
        Start 141: balxml_base64parser.t
102/932 Test #117: balst_stacktraceresolverimpl_elf.t .................   Passed    0.12 sec
        Start 142: balxml_configschema.t
103/932 Test   #1: balb_controlmanager.t ..............................   Passed    0.77 sec
        Start 143: balxml_decoder.t
104/932 Test #100: balm_metrics.t .....................................   Passed    0.25 sec
        Start 144: balxml_decoderoptions.t
105/932 Test #126: baltzo_loader.t ....................................   Passed    0.09 sec
        Start 145: balxml_elementattribute.t
106/932 Test #111: balst_stacktrace.t .................................   Passed    0.18 sec
        Start 146: balxml_encoder.t
107/932 Test #124: baltzo_dstpolicy.t .................................   Passed    0.11 sec
        Start 147: balxml_encoderoptions.t
108/932 Test #125: baltzo_errorcode.t .................................   Passed    0.11 sec
        Start 148: balxml_encodingstyle.t
109/932 Test #122: baltzo_datafileloader.t ............................   Passed    0.13 sec
        Start 149: balxml_errorinfo.t
110/932 Test #128: baltzo_localtimedescriptor.t .......................   Passed    0.11 sec
        Start 150: balxml_formatter.t
111/932 Test #129: baltzo_localtimeoffsetutil.t .......................   Passed    0.11 sec
        Start 151: balxml_hexparser.t
112/932 Test #131: baltzo_localtimevalidity.t .........................   Passed    0.11 sec
        Start 152: balxml_listparser.t
113/932 Test #127: baltzo_localdatetime.t .............................   Passed    0.13 sec
        Start 153: balxml_minireader.t
114/932 Test #132: baltzo_testloader.t ................................   Passed    0.11 sec
        Start 154: balxml_namespaceregistry.t
115/932 Test #130: baltzo_localtimeperiod.t ...........................   Passed    0.13 sec
        Start 155: balxml_prefixstack.t
116/932 Test #135: baltzo_windowstimezoneutil.t .......................   Passed    0.12 sec
        Start 156: balxml_reader.t
117/932 Test #133: baltzo_timezoneutil.t ..............................   Passed    0.13 sec
        Start 157: balxml_typesparserutil.t
118/932 Test #134: baltzo_timezoneutilimp.t ...........................   Passed    0.13 sec
        Start 158: balxml_typesprintutil.t
119/932 Test #123: baltzo_defaultzoneinfocache.t ......................***Failed    0.19 sec
[14:19:38] TEST START
[14:19:38] CASE  2: SUCCESS
[14:19:38] CASE  3: SUCCESS
[14:19:38] CASE  4: SUCCESS
[14:19:38] CASE  5: SUCCESS
[14:19:38] CASE  6: SUCCESS
[14:19:38] CASE  1: FAILURE (rc -11)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baltzo/baltzo_defaultzoneinfocache.t.cpp CASE 1
ERROR /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baltzo/baltzo_zoneinfobinaryreader.cpp:235 Unable to read Zoneinfo header.
ERROR /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baltzo/baltzo_zoneinfocache.cpp:92 Unexpected error code loading time zone America/New_York : -1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baltzo/baltzo_defaultzoneinfocache.t.cpp(1211): 0 != TZ    (failed)


        Start 159: balxml_util.t
120/932 Test #137: baltzo_zoneinfobinaryheader.t ......................   Passed    0.13 sec
        Start 160: balxml_validatingreader.t
121/932 Test #140: baltzo_zoneinfoutil.t ..............................   Passed    0.12 sec
        Start 161: bblb_schedulegenerationutil.t
122/932 Test #142: balxml_configschema.t ..............................   Passed    0.11 sec
        Start 162: bbldc_basicactual360.t
123/932 Test #141: balxml_base64parser.t ..............................   Passed    0.12 sec
        Start 163: bbldc_basicactual365fixed.t
124/932 Test #138: baltzo_zoneinfobinaryreader.t ......................   Passed    0.14 sec
        Start 164: bbldc_basicbasicdaycountadapter.t
125/932 Test #144: balxml_decoderoptions.t ............................   Passed    0.11 sec
        Start 165: bbldc_basicdaterangedaycountadapter.t
126/932 Test #145: balxml_elementattribute.t ..........................   Passed    0.11 sec
        Start 166: bbldc_basicdaycount.t
127/932 Test #148: balxml_encodingstyle.t .............................   Passed    0.10 sec
        Start 167: bbldc_basicdaycountutil.t
128/932 Test #147: balxml_encoderoptions.t ............................   Passed    0.11 sec
        Start 168: bbldc_basicisdaactualactual.t
129/932 Test #143: balxml_decoder.t ...................................   Passed    0.14 sec
        Start 169: bbldc_basicisma30360.t
130/932 Test #149: balxml_errorinfo.t .................................   Passed    0.11 sec
        Start 170: bbldc_basicnl365.t
131/932 Test #151: balxml_hexparser.t .................................   Passed    0.10 sec
        Start 171: bbldc_basicpsa30360eom.t
132/932 Test #152: balxml_listparser.t ................................   Passed    0.10 sec
        Start 172: bbldc_basicsia30360eom.t
133/932 Test #146: balxml_encoder.t ...................................   Passed    0.14 sec
        Start 173: bbldc_basicsia30360neom.t
134/932 Test #154: balxml_namespaceregistry.t .........................   Passed    0.11 sec
        Start 174: bbldc_calendarbus252.t
135/932 Test #155: balxml_prefixstack.t ...............................   Passed    0.11 sec
        Start 175: bbldc_calendardaterangedaycountadapter.t
136/932 Test #156: balxml_reader.t ....................................   Passed    0.10 sec
        Start 176: bbldc_calendardaycountutil.t
137/932 Test #157: balxml_typesparserutil.t ...........................   Passed    0.11 sec
        Start 177: bbldc_daterangedaycount.t
138/932 Test #159: balxml_util.t ......................................   Passed    0.10 sec
        Start 178: bbldc_daycountconvention.t
139/932 Test #160: balxml_validatingreader.t ..........................   Passed    0.10 sec
        Start 179: bbldc_perioddaterangedaycountadapter.t
140/932 Test #162: bbldc_basicactual360.t .............................   Passed    0.10 sec
        Start 180: bbldc_perioddaycountutil.t
141/932 Test #158: balxml_typesprintutil.t ............................   Passed    0.12 sec
        Start 181: bbldc_periodicmaactualactual.t
142/932 Test #163: bbldc_basicactual365fixed.t ........................   Passed    0.10 sec
        Start 182: bbldc_terminatedbasicdaycountadapter.t
143/932 Test #164: bbldc_basicbasicdaycountadapter.t ..................   Passed    0.10 sec
        Start 183: bbldc_terminateddaterangedaycountadapter.t
144/932 Test #136: baltzo_zoneinfo.t ..................................   Passed    0.26 sec
        Start 184: bbldc_terminateddaycountutil.t
145/932 Test #161: bblb_schedulegenerationutil.t ......................   Passed    0.13 sec
        Start 185: bbldc_terminatedisda30360eom.t
146/932 Test #165: bbldc_basicdaterangedaycountadapter.t ..............   Passed    0.11 sec
        Start 186: bblscm_version.t
147/932 Test #168: bbldc_basicisdaactualactual.t ......................   Passed    0.11 sec
        Start 187: bblscm_versiontag.t
148/932 Test #167: bbldc_basicdaycountutil.t ..........................   Passed    0.12 sec
        Start 188: bdlat_arrayfunctions.t
149/932 Test #120: balst_stacktracetestallocator.t ....................   Passed    0.36 sec
        Start 189: bdlat_arrayiterators.t
150/932 Test #170: bbldc_basicnl365.t .................................   Passed    0.11 sec
        Start 190: bdlat_attributeinfo.t
151/932 Test #171: bbldc_basicpsa30360eom.t ...........................   Passed    0.11 sec
        Start 191: bdlat_bdeatoverrides.t
152/932 Test #166: bbldc_basicdaycount.t ..............................   Passed    0.13 sec
        Start 192: bdlat_choicefunctions.t
153/932 Test #169: bbldc_basicisma30360.t .............................   Passed    0.12 sec
        Start 193: bdlat_customizedtypefunctions.t
154/932 Test #173: bbldc_basicsia30360neom.t ..........................   Passed    0.10 sec
        Start 194: bdlat_enumeratorinfo.t
155/932 Test #172: bbldc_basicsia30360eom.t ...........................   Passed    0.11 sec
        Start 195: bdlat_enumfunctions.t
156/932 Test #174: bbldc_calendarbus252.t .............................   Passed    0.10 sec
        Start 196: bdlat_formattingmode.t
157/932 Test #139: baltzo_zoneinfocache.t .............................   Passed    0.30 sec
        Start 197: bdlat_nullablevaluefunctions.t
158/932 Test #175: bbldc_calendardaterangedaycountadapter.t ...........   Passed    0.11 sec
        Start 198: bdlat_selectioninfo.t
159/932 Test #177: bbldc_daterangedaycount.t ..........................   Passed    0.10 sec
        Start 199: bdlat_sequencefunctions.t
160/932 Test #176: bbldc_calendardaycountutil.t .......................   Passed    0.11 sec
        Start 200: bdlat_symbolicconverter.t
161/932 Test #178: bbldc_daycountconvention.t .........................   Passed    0.11 sec
        Start 201: bdlat_typecategory.t
162/932 Test #180: bbldc_perioddaycountutil.t .........................   Passed    0.10 sec
        Start 202: bdlat_typename.t
163/932 Test #179: bbldc_perioddaterangedaycountadapter.t .............   Passed    0.11 sec
        Start 203: bdlat_typetraits.t
164/932 Test #183: bbldc_terminateddaterangedaycountadapter.t .........   Passed    0.09 sec
        Start 204: bdlat_valuetypefunctions.t
165/932 Test #181: bbldc_periodicmaactualactual.t .....................   Passed    0.10 sec
        Start 205: bdlb_algorithmworkaroundutil.t
166/932 Test #182: bbldc_terminatedbasicdaycountadapter.t .............   Passed    0.10 sec
        Start 206: bdlb_arrayutil.t
167/932 Test #184: bbldc_terminateddaycountutil.t .....................   Passed    0.09 sec
        Start 207: bdlb_bigendian.t
168/932 Test #186: bblscm_version.t ...................................   Passed    0.09 sec
        Start 208: bdlb_bitmaskutil.t
169/932 Test #185: bbldc_terminatedisda30360eom.t .....................   Passed    0.10 sec
        Start 209: bdlb_bitstringimputil.t
170/932 Test #187: bblscm_versiontag.t ................................   Passed    0.09 sec
        Start 210: bdlb_bitstringutil.t
171/932 Test #188: bdlat_arrayfunctions.t .............................   Passed    0.09 sec
        Start 211: bdlb_bitutil.t
172/932 Test #189: bdlat_arrayiterators.t .............................   Passed    0.09 sec
        Start 212: bdlb_chartype.t
173/932 Test #191: bdlat_bdeatoverrides.t .............................   Passed    0.09 sec
        Start 213: bdlb_cstringequalto.t
174/932 Test #192: bdlat_choicefunctions.t ............................   Passed    0.09 sec
        Start 214: bdlb_cstringhash.t
175/932 Test #193: bdlat_customizedtypefunctions.t ....................   Passed    0.09 sec
        Start 215: bdlb_cstringless.t
176/932 Test #190: bdlat_attributeinfo.t ..............................   Passed    0.10 sec
        Start 216: bdlb_float.t
177/932 Test #150: balxml_formatter.t .................................   Passed    0.32 sec
        Start 217: bdlb_functionoutputiterator.t
178/932 Test #194: bdlat_enumeratorinfo.t .............................   Passed    0.10 sec
        Start 218: bdlb_guid.t
179/932 Test #195: bdlat_enumfunctions.t ..............................   Passed    0.10 sec
        Start 219: bdlb_guidutil.t
180/932 Test #196: bdlat_formattingmode.t .............................   Passed    0.11 sec
        Start 220: bdlb_hashutil.t
181/932 Test #197: bdlat_nullablevaluefunctions.t .....................   Passed    0.10 sec
        Start 221: bdlb_indexspan.t
182/932 Test #198: bdlat_selectioninfo.t ..............................   Passed    0.10 sec
        Start 222: bdlb_indexspanstringutil.t
183/932 Test #199: bdlat_sequencefunctions.t ..........................   Passed    0.10 sec
        Start 223: bdlb_indexspanutil.t
184/932 Test #202: bdlat_typename.t ...................................   Passed    0.09 sec
        Start 224: bdlb_literalutil.t
185/932 Test #153: balxml_minireader.t ................................   Passed    0.35 sec
        Start 225: bdlb_nullableallocatedvalue.t
186/932 Test #203: bdlat_typetraits.t .................................   Passed    0.10 sec
        Start 226: bdlb_nullablevalue.t
187/932 Test #205: bdlb_algorithmworkaroundutil.t .....................   Passed    0.09 sec
        Start 227: bdlb_nullablevalue_cpp03.t
188/932 Test #200: bdlat_symbolicconverter.t ..........................   Passed    0.12 sec
        Start 228: bdlb_nullopt.t
189/932 Test #208: bdlb_bitmaskutil.t .................................   Passed    0.09 sec
        Start 229: bdlb_nulloutputiterator.t
190/932 Test #106: balm_stopwatchscopedguard.t ........................   Passed    0.62 sec
        Start 230: bdlb_numericparseutil.t
191/932 Test #204: bdlat_valuetypefunctions.t .........................   Passed    0.12 sec
        Start 231: bdlb_pcgrandomgenerator.t
192/932 Test #201: bdlat_typecategory.t ...............................   Passed    0.13 sec
        Start 232: bdlb_print.t
193/932 Test #206: bdlb_arrayutil.t ...................................   Passed    0.12 sec
        Start 233: bdlb_printmethods.t
194/932 Test #209: bdlb_bitstringimputil.t ............................   Passed    0.11 sec
        Start 234: bdlb_random.t
195/932 Test #207: bdlb_bigendian.t ...................................   Passed    0.12 sec
        Start 235: bdlb_randomdevice.t
196/932 Test #211: bdlb_bitutil.t .....................................   Passed    0.11 sec
        Start 236: bdlb_scopeexit.t
197/932 Test #214: bdlb_cstringhash.t .................................   Passed    0.10 sec
        Start 237: bdlb_string.t
198/932 Test #212: bdlb_chartype.t ....................................   Passed    0.11 sec
        Start 238: bdlb_stringrefutil.t
199/932 Test #213: bdlb_cstringequalto.t ..............................   Passed    0.11 sec
        Start 239: bdlb_stringviewutil.t
200/932 Test #216: bdlb_float.t .......................................   Passed    0.10 sec
        Start 240: bdlb_testinputiterator.t
201/932 Test #217: bdlb_functionoutputiterator.t ......................   Passed    0.10 sec
        Start 241: bdlb_tokenizer.t
202/932 Test #218: bdlb_guid.t ........................................   Passed    0.12 sec
        Start 242: bdlb_topologicalsortutil.t
203/932 Test #223: bdlb_indexspanutil.t ...............................   Passed    0.09 sec
        Start 243: bdlb_transformiterator.t
204/932 Test #215: bdlb_cstringless.t .................................   Passed    0.13 sec
        Start 244: bdlb_variant.t
205/932 Test #221: bdlb_indexspan.t ...................................   Passed    0.11 sec
        Start 245: bdlbb_blob.t
206/932 Test #224: bdlb_literalutil.t .................................   Passed    0.10 sec
        Start 246: bdlbb_blobstreambuf.t
207/932 Test #227: bdlb_nullablevalue_cpp03.t .........................   Passed    0.10 sec
        Start 247: bdlbb_blobutil.t
208/932 Test #219: bdlb_guidutil.t ....................................   Passed    0.13 sec
        Start 248: bdlbb_pooledblobbufferfactory.t
209/932 Test #222: bdlb_indexspanstringutil.t .........................   Passed    0.12 sec
        Start 249: bdlbb_simpleblobbufferfactory.t
210/932 Test #220: bdlb_hashutil.t ....................................   Passed    0.14 sec
        Start 250: bdlc_bitarray.t
211/932 Test #225: bdlb_nullableallocatedvalue.t ......................   Passed    0.12 sec
        Start 251: bdlc_compactedarray.t
212/932 Test #228: bdlb_nullopt.t .....................................   Passed    0.11 sec
        Start 252: bdlc_flathashmap.t
213/932 Test #229: bdlb_nulloutputiterator.t ..........................   Passed    0.11 sec
        Start 253: bdlc_flathashset.t
214/932 Test #231: bdlb_pcgrandomgenerator.t ..........................   Passed    0.11 sec
        Start 254: bdlc_flathashtable.t
215/932 Test #234: bdlb_random.t ......................................   Passed    0.10 sec
        Start 255: bdlc_flathashtable_groupcontrol.t
216/932 Test #232: bdlb_print.t .......................................   Passed    0.11 sec
        Start 256: bdlc_hashtable.t
217/932 Test #230: bdlb_numericparseutil.t ............................   Passed    0.13 sec
        Start 257: bdlc_indexclerk.t
218/932 Test #233: bdlb_printmethods.t ................................   Passed    0.12 sec
        Start 258: bdlc_packedintarray.t
219/932 Test #236: bdlb_scopeexit.t ...................................   Passed    0.11 sec
        Start 259: bdlc_packedintarrayutil.t
220/932 Test #226: bdlb_nullablevalue.t ...............................   Passed    0.16 sec
        Start 260: bdlc_queue.t
221/932 Test #235: bdlb_randomdevice.t ................................   Passed    0.12 sec
        Start 261: bdlcc_boundedqueue.t
222/932 Test #238: bdlb_stringrefutil.t ...............................   Passed    0.11 sec
        Start 262: bdlcc_cache.t
223/932 Test #237: bdlb_string.t ......................................   Passed    0.12 sec
        Start 263: bdlcc_deque.t
224/932 Test #239: bdlb_stringviewutil.t ..............................   Passed    0.12 sec
        Start 264: bdlcc_fixedqueue.t
225/932 Test #240: bdlb_testinputiterator.t ...........................   Passed    0.12 sec
        Start 265: bdlcc_fixedqueueindexmanager.t
226/932 Test #241: bdlb_tokenizer.t ...................................   Passed    0.12 sec
        Start 266: bdlcc_multipriorityqueue.t
227/932 Test #242: bdlb_topologicalsortutil.t .........................   Passed    0.11 sec
        Start 267: bdlcc_objectcatalog.t
228/932 Test #243: bdlb_transformiterator.t ...........................   Passed    0.11 sec
        Start 268: bdlcc_objectpool.t
229/932 Test #246: bdlbb_blobstreambuf.t ..............................   Passed    0.11 sec
        Start 269: bdlcc_queue.t
230/932 Test #249: bdlbb_simpleblobbufferfactory.t ....................   Passed    0.10 sec
        Start 270: bdlcc_sharedobjectpool.t
231/932 Test #248: bdlbb_pooledblobbufferfactory.t ....................   Passed    0.12 sec
        Start 271: bdlcc_singleconsumerqueue.t
232/932 Test #244: bdlb_variant.t .....................................   Passed    0.18 sec
        Start 272: bdlcc_singleconsumerqueueimpl.t
233/932 Test #259: bdlc_packedintarrayutil.t ..........................   Passed    0.11 sec
        Start 273: bdlcc_singleproducersingleconsumerboundedqueue.t
234/932 Test #256: bdlc_hashtable.t ...................................   Passed    0.16 sec
        Start 274: bdlcc_singleproducerqueue.t
235/932 Test #253: bdlc_flathashset.t .................................   Passed    0.19 sec
        Start 275: bdlcc_singleproducerqueueimpl.t
236/932 Test #252: bdlc_flathashmap.t .................................   Passed    0.21 sec
        Start 276: bdlcc_skiplist.t
237/932 Test #258: bdlc_packedintarray.t ..............................   Passed    0.32 sec
        Start 277: bdlcc_stripedunorderedcontainerimpl.t
238/932 Test #267: bdlcc_objectcatalog.t ..............................   Passed    0.33 sec
        Start 278: bdlcc_stripedunorderedmap.t
239/932 Test  #13: balber_berutil.t ...................................   Passed    1.96 sec
        Start 279: bdlcc_stripedunorderedmultimap.t
240/932 Test #257: bdlc_indexclerk.t ..................................   Passed    0.75 sec
        Start 280: bdlcc_timequeue.t
241/932 Test #266: bdlcc_multipriorityqueue.t .........................   Passed    0.74 sec
        Start 281: bdld_datum.t
242/932 Test #260: bdlc_queue.t .......................................   Passed    1.05 sec
        Start 282: bdld_datumarraybuilder.t
243/932 Test #251: bdlc_compactedarray.t ..............................   Passed    1.24 sec
        Start 283: bdld_datumbinaryref.t
244/932 Test #281: bdld_datum.t .......................................   Passed    0.50 sec
        Start 284: bdld_datumerror.t
245/932 Test #210: bdlb_bitstringutil.t ...............................   Passed    1.62 sec
        Start 285: bdld_datumintmapbuilder.t
246/932 Test #282: bdld_datumarraybuilder.t ...........................   Passed    0.38 sec
        Start 286: bdld_datummaker.t
247/932 Test #283: bdld_datumbinaryref.t ..............................   Passed    0.27 sec
        Start 287: bdld_datummapbuilder.t
248/932 Test #284: bdld_datumerror.t ..................................   Passed    0.21 sec
        Start 288: bdld_datummapowningkeysbuilder.t
249/932 Test #268: bdlcc_objectpool.t .................................   Passed    1.46 sec
        Start 289: bdld_datumudt.t
250/932 Test #102: balm_metricsmanager.t ..............................   Passed    2.39 sec
        Start 290: bdld_manageddatum.t
251/932 Test #286: bdld_datummaker.t ..................................   Passed    0.17 sec
        Start 291: bdlde_base64decoder.t
252/932 Test  #72: ball_recordjsonformatter.t .........................   Passed    2.71 sec
        Start 292: bdlde_base64encoder.t
253/932 Test #287: bdld_datummapbuilder.t .............................   Passed    0.20 sec
        Start 293: bdlde_byteorder.t
254/932 Test #288: bdld_datummapowningkeysbuilder.t ...................   Passed    0.20 sec
        Start 294: bdlde_charconvertstatus.t
255/932 Test #285: bdld_datumintmapbuilder.t ..........................   Passed    0.29 sec
        Start 295: bdlde_charconvertucs2.t
256/932 Test #255: bdlc_flathashtable_groupcontrol.t ..................   Passed    1.78 sec
        Start 296: bdlde_charconvertutf16.t
257/932 Test   #5: balb_pipecontrolchannel.t ..........................   Passed    3.20 sec
        Start 297: bdlde_charconvertutf32.t
258/932 Test #293: bdlde_byteorder.t ..................................   Passed    0.27 sec
        Start 298: bdlde_crc32.t
259/932 Test #292: bdlde_base64encoder.t ..............................   Passed    0.34 sec
        Start 299: bdlde_crc32c.t
260/932 Test #294: bdlde_charconvertstatus.t ..........................   Passed    0.37 sec
        Start 300: bdlde_crc64.t
261/932 Test #289: bdld_datumudt.t ....................................   Passed    0.61 sec
        Start 301: bdlde_md5.t
262/932 Test  #57: ball_loggermanager.t ...............................   Passed    3.26 sec
        Start 302: bdlde_quotedprintabledecoder.t
263/932 Test #247: bdlbb_blobutil.t ...................................   Passed    2.41 sec
        Start 303: bdlde_quotedprintableencoder.t
264/932 Test #273: bdlcc_singleproducersingleconsumerboundedqueue.t ...   Passed    2.31 sec
        Start 304: bdlde_sha2.t
265/932 Test #290: bdld_manageddatum.t ................................   Passed    0.85 sec
        Start 305: bdlde_utf8util.t
266/932 Test #302: bdlde_quotedprintabledecoder.t .....................   Passed    0.34 sec
        Start 306: bdldfp_decimal.t
267/932 Test #297: bdlde_charconvertutf32.t ...........................   Passed    0.68 sec
        Start 307: bdldfp_decimalplatform.t
268/932 Test #303: bdlde_quotedprintableencoder.t .....................   Passed    0.36 sec
        Start 308: bdldfp_decimalconvertutil.t
269/932 Test #298: bdlde_crc32.t ......................................   Passed    0.83 sec
        Start 309: bdldfp_decimalconvertutil_inteldfp.t
270/932 Test #307: bdldfp_decimalplatform.t ...........................   Passed    0.24 sec
        Start 310: bdldfp_decimalformatconfig.t
271/932 Test #300: bdlde_crc64.t ......................................   Passed    0.85 sec
        Start 311: bdldfp_decimalimputil.t
272/932 Test #306: bdldfp_decimal.t ...................................   Passed    0.51 sec
        Start 312: bdldfp_decimalimputil_inteldfp.t
273/932 Test #304: bdlde_sha2.t .......................................   Passed    0.63 sec
        Start 313: bdldfp_decimalstorage.t
274/932 Test #309: bdldfp_decimalconvertutil_inteldfp.t ...............   Passed    0.26 sec
        Start 314: bdldfp_decimalutil.t
275/932 Test #310: bdldfp_decimalformatconfig.t .......................   Passed    0.29 sec
        Start 315: bdldfp_intelimpwrapper.t
276/932 Test #312: bdldfp_decimalimputil_inteldfp.t ...................   Passed    0.12 sec
        Start 316: bdldfp_uint128.t
277/932 Test #295: bdlde_charconvertucs2.t ............................   Passed    1.44 sec
        Start 317: bdlf_bind.00.t
278/932 Test #305: bdlde_utf8util.t ...................................   Passed    0.77 sec
        Start 318: bdlf_bind.01.t
279/932 Test #315: bdldfp_intelimpwrapper.t ...........................   Passed    0.15 sec
        Start 319: bdlf_bind.02.t
280/932 Test #296: bdlde_charconvertutf16.t ...........................   Passed    1.56 sec
        Start 320: bdlf_bind.03.t
281/932 Test #313: bdldfp_decimalstorage.t ............................   Passed    0.28 sec
        Start 321: bdlf_bind.04.t
282/932 Test #276: bdlcc_skiplist.t ...................................   Passed    3.19 sec
        Start 322: bdlf_bind.05.t
283/932 Test #316: bdldfp_uint128.t ...................................   Passed    0.42 sec
        Start 323: bdlf_bind.06.t
284/932 Test #317: bdlf_bind.00.t .....................................   Passed    0.39 sec
        Start 324: bdlf_bind.07.t
285/932 Test #318: bdlf_bind.01.t .....................................   Passed    0.35 sec
        Start 325: bdlf_bind.08.t
286/932 Test #321: bdlf_bind.04.t .....................................   Passed    0.26 sec
        Start 326: bdlf_bind.09.t
287/932 Test #319: bdlf_bind.02.t .....................................   Passed    0.42 sec
        Start 327: bdlf_bind.10.t
288/932 Test #291: bdlde_base64decoder.t ..............................   Passed    2.16 sec
        Start 328: bdlf_bind.11.t
289/932 Test #314: bdldfp_decimalutil.t ...............................   Passed    0.74 sec
        Start 329: bdlf_bind.12.t
290/932 Test #325: bdlf_bind.08.t .....................................   Passed    0.34 sec
        Start 330: bdlf_bind.13.t
291/932 Test #320: bdlf_bind.03.t .....................................   Passed    0.63 sec
        Start 331: bdlf_bind.14.t
292/932 Test #323: bdlf_bind.06.t .....................................   Passed    0.40 sec
        Start 332: bdlf_bind.15.t
293/932 Test #324: bdlf_bind.07.t .....................................   Passed    0.41 sec
        Start 333: bdlf_bind.16.t
294/932 Test #327: bdlf_bind.10.t .....................................   Passed    0.30 sec
        Start 334: bdlf_memfn.t
295/932 Test #328: bdlf_bind.11.t .....................................   Passed    0.25 sec
        Start 335: bdlf_placeholder.t
296/932 Test #278: bdlcc_stripedunorderedmap.t ........................   Passed    3.72 sec
        Start 336: bdlma_alignedallocator.t
297/932 Test #326: bdlf_bind.09.t .....................................   Passed    0.48 sec
        Start 337: bdlma_aligningallocator.t
298/932 Test #279: bdlcc_stripedunorderedmultimap.t ...................   Passed    3.49 sec
        Start 338: bdlma_autoreleaser.t
299/932 Test #322: bdlf_bind.05.t .....................................   Passed    0.76 sec
        Start 339: bdlma_blocklist.t
300/932 Test #331: bdlf_bind.14.t .....................................   Passed    0.20 sec
        Start 340: bdlma_bufferedsequentialallocator.t
301/932 Test #332: bdlf_bind.15.t .....................................   Passed    0.26 sec
        Start 341: bdlma_bufferedsequentialpool.t
302/932 Test #330: bdlf_bind.13.t .....................................   Passed    0.30 sec
        Start 342: bdlma_bufferimputil.t
303/932 Test #329: bdlf_bind.12.t .....................................   Passed    0.39 sec
        Start 343: bdlma_buffermanager.t
304/932 Test #333: bdlf_bind.16.t .....................................   Passed    0.32 sec
        Start 344: bdlma_concurrentallocatoradapter.t
305/932 Test #335: bdlf_placeholder.t .................................   Passed    0.30 sec
        Start 345: bdlma_concurrentfixedpool.t
306/932 Test #339: bdlma_blocklist.t ..................................   Passed    0.28 sec
        Start 346: bdlma_concurrentmultipool.t
307/932 Test #336: bdlma_alignedallocator.t ...........................   Passed    0.34 sec
        Start 347: bdlma_concurrentmultipoolallocator.t
308/932 Test #340: bdlma_bufferedsequentialallocator.t ................***Failed    0.27 sec
[14:19:43] TEST START
[14:19:43] CASE  1: FAILURE (rc 5)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp CASE 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(919): &buffer[0] == addr1    (failed)
(void *)&buffer[k_BUFFER_SIZE - 1]: 0x64ab0f	addr1: 0x1ee7f20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(924): &buffer[k_BUFFER_SIZE - 1] >= addr1    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(930): &buffer[k_BUFFER_SIZE - 1] >= addr2    (failed)
(void *)&buffer[8]: 0x64aa18	addr2: 0x1ee7f60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(935): &buffer[8] == addr2    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(957): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 5.

[14:19:43] CASE  2: FAILURE (rc 80)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp CASE 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(657): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(664): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(671): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(678): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(722): addrA == addrV    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(729): addrB == addrW    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(736): addrC == addrX    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(743): addrD == addrY    (failed)
Error, non-zero test status = 80.

[14:19:43] CASE  4: FAILURE (rc 2)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp CASE 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(504): 0 != objectAllocator.numBlocksInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(515): &buffer[0] <= addr    (failed)
Error, non-zero test status = 2.

[14:19:43] CASE  5: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp CASE 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(413): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 1.

[14:19:43] CASE  3: SUCCESS
[14:19:43] CASE  6: SUCCESS

        Start 348: bdlma_concurrentpool.t
309/932 Test #250: bdlc_bitarray.t ....................................   Passed    4.48 sec
        Start 349: bdlma_concurrentpoolallocator.t
310/932 Test #334: bdlf_memfn.t .......................................   Passed    0.48 sec
        Start 350: bdlma_countingallocator.t
311/932 Test #338: bdlma_autoreleaser.t ...............................   Passed    0.37 sec
        Start 351: bdlma_defaultdeleter.t
312/932 Test #342: bdlma_bufferimputil.t ..............................   Passed    0.29 sec
        Start 352: bdlma_deleter.t
313/932 Test #254: bdlc_flathashtable.t ...............................   Passed    4.55 sec
        Start 353: bdlma_factory.t
314/932 Test #299: bdlde_crc32c.t .....................................   Passed    2.52 sec
        Start 354: bdlma_guardingallocator.t
315/932 Test #343: bdlma_buffermanager.t ..............................***Failed    0.32 sec
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_build/bdlma_buffermanager.t does not exist

        Start 355: bdlma_heapbypassallocator.t
316/932 Test #341: bdlma_bufferedsequentialpool.t .....................***Failed    0.38 sec
[14:19:43] TEST START
[14:19:43] CASE  1: FAILURE (rc 6)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2034): &buffer[0] == addr1    (failed)
(void *)&buffer[u::k_BUFFER_SIZE - 1]: 0x6138ef	addr1: 0x1960f20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2039): &buffer[u::k_BUFFER_SIZE - 1] >= addr1    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2045): &buffer[u::k_BUFFER_SIZE - 1] >= addr2    (failed)
(void *)&buffer[8]: 0x6137f8	addr2: 0x1960f60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2050): &buffer[8] == addr2    (failed)
objectAllocator.numBlocksInUse(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2076): 3 == objectAllocator.numBlocksInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2087): sizeof(Obj) == 7 * sizeof(void *)    (failed)
Error, non-zero test status = 6.

[14:19:43] CASE  3: FAILURE (rc 12)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 3
(void *)&buffer[0]: 0x6137f0	addr: 0x1672f20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1610): &buffer[0] == addr    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1619): 0 != objectAllocator.numBytesInUse()    (failed)
(void *)&buffer[0]: 0x6137f0	addr: 0x1673070
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1641): &buffer[0] == addr    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1651): 0 != defaultAllocator.numBytesInUse()    (failed)
addr2: 0x6137f8	addr: 0x1672f20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1681): addr2 == addr    (failed)
addr2: 0x613800	addr: 0x1672f40
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1707): addr2 == addr    (failed)
addr2: 0x6137f4	addr: 0x1673090
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1733): addr2 == addr    (failed)
addr2: 0x6137f8	addr: 0x1673070
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1758): addr2 == addr    (failed)
u::k_BUFFER_SIZE * 2 + u::k_FOOTPRINT: 1080	defaultAllocator.numBytesInUse(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1774): u::k_BUFFER_SIZE * 2 + u::k_FOOTPRINT == defaultAllocator.numBytesInUse()    (failed)
u::blockSize(u::k_BUFFER_SIZE) + u::k_FOOTPRINT: 840	defaultAllocator.numBytesInUse(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1791): u::blockSize(u::k_BUFFER_SIZE) + u::k_FOOTPRINT == defaultAllocator.numBytesInUse()    (failed)
u::k_BUFFER_SIZE * 2 + u::k_FOOTPRINT: 1080	defaultAllocator.numBytesInUse(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1807): u::k_BUFFER_SIZE * 2 + u::k_FOOTPRINT == defaultAllocator.numBytesInUse()    (failed)
u::k_BUFFER_SIZE * 2 + u::k_FOOTPRINT: 1080	defaultAllocator.numBytesInUse(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1822): u::k_BUFFER_SIZE * 2 + u::k_FOOTPRINT == defaultAllocator.numBytesInUse()    (failed)
Error, non-zero test status = 12.

[14:19:43] CASE  2: SUCCESS
[14:19:43] CASE  4: FAILURE (rc 60)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1052): cBuffer == buffer    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1060): cBuffer == buffer    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1068): cBuffer == buffer    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1081): cBuffer == buffer    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1089): cBuffer == buffer    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1097): cBuffer == buffer    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1117): newSize == objectAllocator.numBytesInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1125): newSize == objectAllocator.numBytesInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1133): newSize == objectAllocator.numBytesInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1151): newSize == objectAllocator.numBytesInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1159): newSize == objectAllocator.numBytesInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1167): newSize == objectAllocator.numBytesInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1185): cBuffer == buffer    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1189): cBuffer == buffer + 63    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1200): newSize == objectAllocator.numBytesInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1208): cBuffer == tBuffer + 1    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1223): cBuffer == buffer    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1228): newSize == objectAllocator.numBytesInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1238): cBuffer == tBuffer + 1 + bsls::AlignmentUtil::calculateAlignmentOffset( tBuffer + 1, u::k_MAX_ALIGN)    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1247): cBuffer == tBuffer + 1 + bsls::AlignmentUtil::calculateAlignmentOffset( tBuffer + 1, u::k_MAX_ALIGN)    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1262): cBuffer == buffer    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1266): cBuffer == buffer + 63    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1271): newSize == objectAllocator.numBytesInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1278): cBuffer == tBuffer + 1    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1297): cBuffer == buffer    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1303): cBuffer == buffer + offset    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1307): cBuffer == buffer + offset    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1313): cBuffer == buffer + offset    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1331): cBuffer == buffer    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1358): newSize == objectAllocator.numBytesInUse()    (failed)
nA: 0	oldNA: 0	j: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1441): nA == oldNA + size    (failed)
nB: 0	oldNB: 0	j: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1442): nB == oldNB + size    (failed)
nC: 0	oldNC: 0	j: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1443): nC == oldNC + size    (failed)
nD: 0	oldND: 0	j: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1444): nD == oldND + size    (failed)
nA: 0	oldNA: 0	size: 144
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1465): nA == oldNA + size    (failed)
nA: 0	oldNA: 0	j: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1441): nA == oldNA + size    (failed)
nB: 0	oldNB: 0	j: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1442): nB == oldNB + size    (failed)
nC: 0	oldNC: 0	j: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1443): nC == oldNC + size    (failed)
nD: 0	oldND: 0	j: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1444): nD == oldND + size    (failed)
nA: 0	oldNA: 0	j: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1441): nA == oldNA + size    (failed)
nB: 0	oldNB: 0	j: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1442): nB == oldNB + size    (failed)
nC: 0	oldNC: 0	j: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1443): nC == oldNC + size    (failed)
nD: 0	oldND: 0	j: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1444): nD == oldND + size    (failed)
nA: 0	oldNA: 0	size: 272
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1465): nA == oldNA + size    (failed)
nA: 0	oldNA: 0	j: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1441): nA == oldNA + size    (failed)
nB: 0	oldNB: 0	j: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1442): nB == oldNB + size    (failed)
nC: 0	oldNC: 0	j: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1443): nC == oldNC + size    (failed)
nD: 0	oldND: 0	j: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1444): nD == oldND + size    (failed)
nA: 0	oldNA: 0	j: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1441): nA == oldNA + size    (failed)
nB: 0	oldNB: 0	j: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1442): nB == oldNB + size    (failed)
nC: 0	oldNC: 0	j: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1443): nC == oldNC + size    (failed)
nD: 0	oldND: 0	j: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1444): nD == oldND + size    (failed)
nA: 0	oldNA: 0	j: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1441): nA == oldNA + size    (failed)
nB: 0	oldNB: 0	j: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1442): nB == oldNB + size    (failed)
nC: 0	oldNC: 0	j: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1443): nC == oldNC + size    (failed)
nD: 0	oldND: 0	j: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1444): nD == oldND + size    (failed)
nA: 0	oldNA: 0	size: 528
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1465): nA == oldNA + size    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1486): size == objectAllocator.numBytesInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1503): size == objectAllocator.numBytesInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1521): size == objectAllocator.numBytesInUse()    (failed)
Error, non-zero test status = 60.

[14:19:43] CASE  5: FAILURE (rc 2)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(947): 1 < objectAllocator.numBlocksInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(958): &buffer[0] <= addr    (failed)
Error, non-zero test status = 2.

[14:19:43] CASE  7: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(805): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 1.

[14:19:43] CASE  6: SUCCESS
[14:19:43] CASE  8: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 8
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(724): reinterpret_cast<char *>(d) < buffer + u::k_BUFFER_SIZE    (failed)
Error, non-zero test status = 1.

[14:19:43] CASE  9: FAILURE (rc 101)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(686): address[allocationIndex] == mX.allocate(allocationSize[allocationIndex])    (failed)
Error, non-zero test status = 101.

[14:19:43] CASE 10: SUCCESS
[14:19:43] CASE 11: SUCCESS

        Start 356: bdlma_infrequentdeleteblocklist.t
317/932 Test #301: bdlde_md5.t ........................................   Passed    2.50 sec
        Start 357: bdlma_localsequentialallocator.t
318/932 Test #344: bdlma_concurrentallocatoradapter.t .................   Passed    0.31 sec
        Start 358: bdlma_managedallocator.t
319/932 Test #347: bdlma_concurrentmultipoolallocator.t ...............   Passed    0.23 sec
        Start 359: bdlma_memoryblockdescriptor.t
320/932 Test #346: bdlma_concurrentmultipool.t ........................   Passed    0.24 sec
        Start 360: bdlma_multipool.t
321/932 Test  #17: balcl_option.t .....................................   Passed    5.99 sec
        Start 361: bdlma_multipoolallocator.t
322/932 Test #277: bdlcc_stripedunorderedcontainerimpl.t ..............   Passed    4.47 sec
        Start 362: bdlma_pool.t
323/932 Test #355: bdlma_heapbypassallocator.t ........................   Passed    0.23 sec
        Start 363: bdlma_sequentialallocator.t
324/932 Test #274: bdlcc_singleproducerqueue.t ........................   Passed    4.65 sec
        Start 364: bdlma_sequentialpool.t
325/932 Test #351: bdlma_defaultdeleter.t .............................   Passed    0.32 sec
        Start 365: bdlmt_eventscheduler.t
326/932 Test #352: bdlma_deleter.t ....................................   Passed    0.31 sec
        Start 366: bdlmt_fixedthreadpool.t
327/932 Test #358: bdlma_managedallocator.t ...........................   Passed    0.25 sec
        Start 367: bdlmt_multiprioritythreadpool.t
328/932 Test #360: bdlma_multipool.t ..................................   Passed    0.25 sec
        Start 368: bdlmt_multiqueuethreadpool.t
329/932 Test #345: bdlma_concurrentfixedpool.t ........................   Passed    0.54 sec
        Start 369: bdlmt_signaler.t
330/932 Test #361: bdlma_multipoolallocator.t .........................   Passed    0.23 sec
        Start 370: bdlmt_threadmultiplexor.t
331/932 Test #353: bdlma_factory.t ....................................   Passed    0.48 sec
        Start 371: bdlmt_threadpool.t
332/932 Test #359: bdlma_memoryblockdescriptor.t ......................   Passed    0.39 sec
        Start 372: bdlmt_throttle.t
333/932 Test #362: bdlma_pool.t .......................................   Passed    0.31 sec
        Start 373: bdlmt_timereventscheduler.t
334/932 Test #364: bdlma_sequentialpool.t .............................***Failed    0.31 sec
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_build/bdlma_sequentialpool.t does not exist

        Start 374: bdlpcre_regex.t
335/932 Test #357: bdlma_localsequentialallocator.t ...................***Failed    0.49 sec
[14:19:43] TEST START
[14:19:43] CASE  2: SUCCESS
[14:19:43] CASE  1: FAILURE (rc 25)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp CASE 1
i: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(637): expectedAlignment == (addr2 - addr1)    (failed)
i: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
i: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(652): 0 != objectAllocator.numBlocksInUse()    (failed)
i: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(661): expectedAlignment == (addr2 - addr1)    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(676): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 25.

[14:19:43] CASE  3: SUCCESS
[14:19:43] CASE  4: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp CASE 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(391): 1 < objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 1.

[14:19:43] CASE  5: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp CASE 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(344): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 1.

[14:19:43] CASE  6: SUCCESS

        Start 375: bdls_fdstreambuf.t
336/932 Test #363: bdlma_sequentialallocator.t ........................***Failed    0.33 sec
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_build/bdlma_sequentialallocator.t does not exist

        Start 376: bdls_filedescriptorguard.t
337/932 Test #261: bdlcc_boundedqueue.t ...............................   Passed    5.13 sec
        Start 377: bdls_filesystemutil.t
338/932 Test #350: bdlma_countingallocator.t ..........................   Passed    0.64 sec
        Start 378: bdls_filesystemutil_uniximputil.t
339/932 Test #265: bdlcc_fixedqueueindexmanager.t .....................   Passed    5.12 sec
        Start 379: bdls_filesystemutil_unixplatform.t
340/932 Test #354: bdlma_guardingallocator.t ..........................   Passed    0.60 sec
        Start 380: bdls_filesystemutil_transitionaluniximputil.t
341/932 Test #349: bdlma_concurrentpoolallocator.t ....................***Failed    0.71 sec
[14:19:43] TEST START
[14:19:43] CASE  1: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.t.cpp CASE 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.t.cpp(1637): p2 == p5    (failed)
Error, non-zero test status = 1.

[14:19:43] CASE  2: SUCCESS
[14:19:43] CASE  4: SUCCESS
[14:19:43] CASE  5: SUCCESS
[14:19:43] CASE  6: FAILURE (rc -11)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.t.cpp CASE 6

[14:19:43] CASE  7: SUCCESS
[14:19:44] CASE  3: SUCCESS

        Start 381: bdls_filesystemutil_windowsimputil.t
342/932 Test #381: bdls_filesystemutil_windowsimputil.t ...............   Passed    0.11 sec
        Start 382: bdls_memoryutil.t
343/932 Test #378: bdls_filesystemutil_uniximputil.t ..................   Passed    0.13 sec
        Start 383: bdls_osutil.t
344/932 Test #380: bdls_filesystemutil_transitionaluniximputil.t ......   Passed    0.14 sec
        Start 384: bdls_pathutil.t
345/932 Test #375: bdls_fdstreambuf.t .................................   Passed    0.18 sec
        Start 385: bdls_pipeutil.t
346/932 Test #379: bdls_filesystemutil_unixplatform.t .................   Passed    0.18 sec
        Start 386: bdls_processutil.t
347/932 Test #376: bdls_filedescriptorguard.t .........................   Passed    0.23 sec
        Start 387: bdls_testutil.t
348/932 Test #272: bdlcc_singleconsumerqueueimpl.t ....................   Passed    5.27 sec
        Start 388: bdlsb_fixedmeminput.t
349/932 Test #383: bdls_osutil.t ......................................   Passed    0.13 sec
        Start 389: bdlsb_fixedmeminstreambuf.t
350/932 Test #384: bdls_pathutil.t ....................................   Passed    0.14 sec
        Start 390: bdlsb_fixedmemoutput.t
351/932 Test #356: bdlma_infrequentdeleteblocklist.t ..................   Passed    0.83 sec
        Start 391: bdlsb_fixedmemoutstreambuf.t
352/932 Test #311: bdldfp_decimalimputil.t ............................   Passed    2.51 sec
        Start 392: bdlsb_memoutstreambuf.t
353/932 Test #370: bdlmt_threadmultiplexor.t ..........................   Passed    0.50 sec
        Start 393: bdlsb_overflowmemoutput.t
354/932 Test #387: bdls_testutil.t ....................................   Passed    0.12 sec
        Start 394: bdlsb_overflowmemoutstreambuf.t
355/932 Test #386: bdls_processutil.t .................................   Passed    0.16 sec
        Start 395: bdlscm_version.t
356/932 Test #388: bdlsb_fixedmeminput.t ..............................   Passed    0.17 sec
        Start 396: bdlscm_versiontag.t
357/932 Test #389: bdlsb_fixedmeminstreambuf.t ........................   Passed    0.15 sec
        Start 397: bdlsta_linefit.t
358/932 Test #385: bdls_pipeutil.t ....................................   Passed    0.26 sec
        Start 398: bdlsta_moment.t
359/932 Test #390: bdlsb_fixedmemoutput.t .............................   Passed    0.15 sec
        Start 399: bdlt_calendar.t
360/932 Test #391: bdlsb_fixedmemoutstreambuf.t .......................   Passed    0.14 sec
        Start 400: bdlt_calendarcache.t
361/932 Test #395: bdlscm_version.t ...................................   Passed    0.08 sec
        Start 401: bdlt_calendarloader.t
362/932 Test #393: bdlsb_overflowmemoutput.t ..........................   Passed    0.13 sec
        Start 402: bdlt_calendarreverseiteratoradapter.t
363/932 Test #392: bdlsb_memoutstreambuf.t ............................   Passed    0.14 sec
        Start 403: bdlt_calendarutil.t
364/932 Test #394: bdlsb_overflowmemoutstreambuf.t ....................   Passed    0.15 sec
        Start 404: bdlt_currenttime.t
365/932 Test #396: bdlscm_versiontag.t ................................   Passed    0.09 sec
        Start 405: bdlt_date.t
366/932 Test #397: bdlsta_linefit.t ...................................   Passed    0.09 sec
        Start 406: bdlt_datetime.t
367/932 Test #398: bdlsta_moment.t ....................................   Passed    0.09 sec
        Start 407: bdlt_datetimeimputil.t
368/932 Test #269: bdlcc_queue.t ......................................   Passed    5.64 sec
        Start 408: bdlt_datetimeinterval.t
369/932 Test #401: bdlt_calendarloader.t ..............................   Passed    0.12 sec
        Start 409: bdlt_datetimeintervalutil.t
370/932 Test #402: bdlt_calendarreverseiteratoradapter.t ..............   Passed    0.12 sec
        Start 410: bdlt_datetimetz.t
371/932 Test #382: bdls_memoryutil.t ..................................   Passed    0.46 sec
        Start 411: bdlt_datetimeutil.t
372/932 Test #404: bdlt_currenttime.t .................................   Passed    0.12 sec
        Start 412: bdlt_datetz.t
373/932 Test #275: bdlcc_singleproducerqueueimpl.t ....................   Passed    5.61 sec
        Start 413: bdlt_dateutil.t
374/932 Test #405: bdlt_date.t ........................................   Passed    0.16 sec
        Start 414: bdlt_dayofweek.t
375/932 Test #406: bdlt_datetime.t ....................................   Passed    0.17 sec
        Start 415: bdlt_dayofweekset.t
376/932 Test #409: bdlt_datetimeintervalutil.t ........................   Passed    0.18 sec
        Start 416: bdlt_dayofweekutil.t
377/932 Test #408: bdlt_datetimeinterval.t ............................   Passed    0.23 sec
        Start 417: bdlt_defaultcalendarcache.t
378/932 Test #410: bdlt_datetimetz.t ..................................   Passed    0.23 sec
        Start 418: bdlt_defaulttimetablecache.t
379/932 Test #403: bdlt_calendarutil.t ................................   Passed    0.34 sec
        Start 419: bdlt_epochutil.t
380/932 Test #412: bdlt_datetz.t ......................................   Passed    0.20 sec
        Start 420: bdlt_fixutil.t
381/932 Test #337: bdlma_aligningallocator.t ..........................***Failed    1.84 sec
[14:19:43] TEST START
[14:19:43] CASE  1: FAILURE (rc 8)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp CASE 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(606): alignBits & (align - 1)    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(607): alignBits & (align / 2)    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(606): alignBits & (align - 1)    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(607): alignBits & (align / 2)    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(606): alignBits & (align - 1)    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(607): alignBits & (align / 2)    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(606): alignBits & (align - 1)    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp(607): alignBits & (align / 2)    (failed)
Error, non-zero test status = 8.

[14:19:43] CASE  2: SUCCESS
[14:19:43] CASE  3: SUCCESS
[14:19:43] CASE  5: SUCCESS
[14:19:44] CASE  4: SUCCESS

        Start 421: bdlt_fixutilconfiguration.t
382/932 Test #407: bdlt_datetimeimputil.t .............................   Passed    0.28 sec
        Start 422: bdlt_intervalconversionutil.t
383/932 Test #413: bdlt_dateutil.t ....................................   Passed    0.24 sec
        Start 423: bdlt_iso8601util.t
384/932 Test #411: bdlt_datetimeutil.t ................................   Passed    0.29 sec
        Start 424: bdlt_iso8601utilconfiguration.t
385/932 Test #419: bdlt_epochutil.t ...................................   Passed    0.10 sec
        Start 425: bdlt_localtimeoffset.t
386/932 Test #103: balm_publicationscheduler.t ........................   Passed    6.87 sec
        Start 426: bdlt_monthofyear.t
387/932 Test #414: bdlt_dayofweek.t ...................................   Passed    0.28 sec
        Start 427: bdlt_packedcalendar.t
388/932 Test #422: bdlt_intervalconversionutil.t ......................   Passed    0.17 sec
        Start 428: bdlt_posixdateimputil.t
389/932 Test #421: bdlt_fixutilconfiguration.t ........................   Passed    0.17 sec
        Start 429: bdlt_prolepticdateimputil.t
390/932 Test #416: bdlt_dayofweekutil.t ...............................   Passed    0.22 sec
        Start 430: bdlt_serialdateimputil.t
391/932 Test #420: bdlt_fixutil.t .....................................   Passed    0.19 sec
        Start 431: bdlt_time.t
392/932 Test #424: bdlt_iso8601utilconfiguration.t ....................   Passed    0.11 sec
        Start 432: bdlt_timetable.t
393/932 Test #399: bdlt_calendar.t ....................................   Passed    0.60 sec
        Start 433: bdlt_timetablecache.t
394/932 Test #415: bdlt_dayofweekset.t ................................   Passed    0.32 sec
        Start 434: bdlt_timetableloader.t
395/932 Test #423: bdlt_iso8601util.t .................................   Passed    0.17 sec
        Start 435: bdlt_timetz.t
396/932 Test #426: bdlt_monthofyear.t .................................   Passed    0.14 sec
        Start 436: bdlt_timeunitratio.t
397/932 Test #430: bdlt_serialdateimputil.t ...........................   Passed    0.14 sec
        Start 437: bdlt_timeutil.t
398/932 Test #271: bdlcc_singleconsumerqueue.t ........................   Passed    6.22 sec
        Start 438: bsla_annotations.t
399/932 Test #434: bdlt_timetableloader.t .............................   Passed    0.09 sec
        Start 439: bsla_deprecated.t
400/932 Test #428: bdlt_posixdateimputil.t ............................   Passed    0.19 sec
        Start 440: bsla_error.t
401/932 Test #429: bdlt_prolepticdateimputil.t ........................   Passed    0.19 sec
        Start 441: bsla_fallthrough.t
402/932 Test #431: bdlt_time.t ........................................   Passed    0.18 sec
        Start 442: bsla_format.t
403/932 Test #432: bdlt_timetable.t ...................................   Passed    0.19 sec
        Start 443: bsla_maybeunused.t
404/932 Test #425: bdlt_localtimeoffset.t .............................   Passed    0.30 sec
        Start 444: bsla_nodiscard.t
405/932 Test #435: bdlt_timetz.t ......................................   Passed    0.16 sec
        Start 445: bsla_nonnullarg.t
406/932 Test #438: bsla_annotations.t .................................   Passed    0.09 sec
        Start 446: bsla_noreturn.t
407/932 Test #270: bdlcc_sharedobjectpool.t ...........................***Failed    6.33 sec
[14:19:39] TEST START
[14:19:39] CASE  1: SUCCESS
[14:19:39] CASE  3: SUCCESS
[14:19:39] CASE  4: SUCCESS
[14:19:39] CASE  5: SUCCESS
[14:19:39] CASE  2: SUCCESS
[14:19:39] CASE  6: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_sharedobjectpool.t.cpp CASE 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_sharedobjectpool.t.cpp(969): 2 == slowAllocator.numAllocations()    (failed)
Error, non-zero test status = 1.

[14:19:39] CASE  8: SUCCESS
[14:19:45] CASE  7: SUCCESS

        Start 447: bsla_nullterminated.t
408/932 Test #437: bdlt_timeutil.t ....................................   Passed    0.11 sec
        Start 448: bsla_printf.t
409/932 Test #436: bdlt_timeunitratio.t ...............................   Passed    0.12 sec
        Start 449: bsla_scanf.t
410/932 Test #439: bsla_deprecated.t ..................................   Passed    0.11 sec
        Start 450: bsla_unreachable.t
411/932 Test #440: bsla_error.t .......................................   Passed    0.09 sec
        Start 451: bsla_unused.t
412/932 Test #441: bsla_fallthrough.t .................................   Passed    0.09 sec
        Start 452: bsla_used.t
413/932 Test #442: bsla_format.t ......................................   Passed    0.09 sec
        Start 453: bsla_warning.t
414/932 Test #443: bsla_maybeunused.t .................................   Passed    0.09 sec
        Start 454: bslalg_arraydestructionprimitives.t
415/932 Test #444: bsla_nodiscard.t ...................................   Passed    0.09 sec
        Start 455: bslalg_arrayprimitives.t
416/932 Test #445: bsla_nonnullarg.t ..................................   Passed    0.09 sec
        Start 456: bslalg_autoarraydestructor.t
417/932 Test #447: bsla_nullterminated.t ..............................   Passed    0.08 sec
        Start 457: bslalg_autoarraymovedestructor.t
418/932 Test #446: bsla_noreturn.t ....................................   Passed    0.09 sec
        Start 458: bslalg_autoscalardestructor.t
419/932 Test #448: bsla_printf.t ......................................   Passed    0.08 sec
        Start 459: bslalg_bidirectionallink.t
420/932 Test #449: bsla_scanf.t .......................................   Passed    0.10 sec
        Start 460: bslalg_bidirectionallinklistutil.t
421/932 Test #450: bsla_unreachable.t .................................   Passed    0.10 sec
        Start 461: bslalg_bidirectionalnode.t
422/932 Test #451: bsla_unused.t ......................................   Passed    0.10 sec
        Start 462: bslalg_constructorproxy.t
423/932 Test #452: bsla_used.t ........................................   Passed    0.09 sec
        Start 463: bslalg_containerbase.t
424/932 Test #453: bsla_warning.t .....................................   Passed    0.09 sec
        Start 464: bslalg_dequeimputil.t
425/932 Test #454: bslalg_arraydestructionprimitives.t ................   Passed    0.09 sec
        Start 465: bslalg_dequeiterator.t
426/932 Test #456: bslalg_autoarraydestructor.t .......................   Passed    0.10 sec
        Start 466: bslalg_dequeprimitives.t
427/932 Test #457: bslalg_autoarraymovedestructor.t ...................   Passed    0.10 sec
        Start 467: bslalg_functoradapter.t
428/932 Test #427: bdlt_packedcalendar.t ..............................   Passed    0.44 sec
        Start 468: bslalg_hashtableanchor.t
429/932 Test #459: bslalg_bidirectionallink.t .........................   Passed    0.09 sec
        Start 469: bslalg_hashtablebucket.t
430/932 Test #458: bslalg_autoscalardestructor.t ......................   Passed    0.11 sec
        Start 470: bslalg_hashtableimputil.t
431/932 Test #460: bslalg_bidirectionallinklistutil.t .................   Passed    0.10 sec
        Start 471: bslalg_hashutil.t
432/932 Test #455: bslalg_arrayprimitives.t ...........................   Passed    0.16 sec
        Start 472: bslalg_hasstliterators.t
433/932 Test #464: bslalg_dequeimputil.t ..............................   Passed    0.10 sec
        Start 473: bslalg_hastrait.t
434/932 Test #463: bslalg_containerbase.t .............................   Passed    0.10 sec
        Start 474: bslalg_numericformatterutil.t
435/932 Test #462: bslalg_constructorproxy.t ..........................   Passed    0.11 sec
        Start 475: bslalg_nothrowmovablewrapper.t
436/932 Test #465: bslalg_dequeiterator.t .............................   Passed    0.10 sec
        Start 476: bslalg_nothrowmovableutil.t
437/932 Test #461: bslalg_bidirectionalnode.t .........................   Passed    0.12 sec
        Start 477: bslalg_rangecompare.t
438/932 Test #374: bdlpcre_regex.t ....................................   Passed    1.51 sec
        Start 478: bslalg_rbtreeanchor.t
439/932 Test #467: bslalg_functoradapter.t ............................   Passed    0.09 sec
        Start 479: bslalg_rbtreenode.t
440/932 Test #468: bslalg_hashtableanchor.t ...........................   Passed    0.11 sec
        Start 480: bslalg_rbtreeutil.t
441/932 Test #470: bslalg_hashtableimputil.t ..........................   Passed    0.10 sec
        Start 481: bslalg_scalardestructionprimitives.t
442/932 Test #469: bslalg_hashtablebucket.t ...........................   Passed    0.11 sec
        Start 482: bslalg_scalarprimitives.t
443/932 Test #471: bslalg_hashutil.t ..................................   Passed    0.09 sec
        Start 483: bslalg_selecttrait.t
444/932 Test #472: bslalg_hasstliterators.t ...........................   Passed    0.10 sec
        Start 484: bslalg_swaputil.t
445/932 Test #473: bslalg_hastrait.t ..................................   Passed    0.10 sec
        Start 485: bslalg_typetraitbitwisecopyable.t
446/932 Test #475: bslalg_nothrowmovablewrapper.t .....................   Passed    0.11 sec
        Start 486: bslalg_typetraitbitwiseequalitycomparable.t
447/932 Test #476: bslalg_nothrowmovableutil.t ........................   Passed    0.11 sec
        Start 487: bslalg_typetraitbitwisemoveable.t
448/932 Test #478: bslalg_rbtreeanchor.t ..............................   Passed    0.10 sec
        Start 488: bslalg_typetraithaspointersemantics.t
449/932 Test #477: bslalg_rangecompare.t ..............................   Passed    0.12 sec
        Start 489: bslalg_typetraithasstliterators.t
450/932 Test #479: bslalg_rbtreenode.t ................................   Passed    0.11 sec
        Start 490: bslalg_typetraithastrivialdefaultconstructor.t
451/932 Test #481: bslalg_scalardestructionprimitives.t ...............   Passed    0.09 sec
        Start 491: bslalg_typetraitnil.t
452/932 Test #486: bslalg_typetraitbitwiseequalitycomparable.t ........   Passed    0.08 sec
        Start 492: bslalg_typetraitpair.t
453/932 Test #487: bslalg_typetraitbitwisemoveable.t ..................   Passed    0.08 sec
        Start 493: bslalg_typetraits.t
454/932 Test #483: bslalg_selecttrait.t ...............................   Passed    0.12 sec
        Start 494: bslalg_typetraitusesbslmaallocator.t
455/932 Test #485: bslalg_typetraitbitwisecopyable.t ..................   Passed    0.12 sec
        Start 495: bsldoc_glossary.t
456/932 Test #484: bslalg_swaputil.t ..................................   Passed    0.13 sec
        Start 496: bslfwd_bslma_allocator.t
457/932 Test #488: bslalg_typetraithaspointersemantics.t ..............   Passed    0.10 sec
        Start 497: bslfwd_bslma_default.t
458/932 Test #482: bslalg_scalarprimitives.t ..........................   Passed    0.14 sec
        Start 498: bslfwd_bslma_defaultallocatorguard.t
459/932 Test #489: bslalg_typetraithasstliterators.t ..................   Passed    0.12 sec
        Start 499: bslfwd_bslmf_nil.t
460/932 Test #491: bslalg_typetraitnil.t ..............................   Passed    0.09 sec
        Start 500: bslfwd_bsls_asserttestexception.t
461/932 Test #490: bslalg_typetraithastrivialdefaultconstructor.t .....   Passed    0.11 sec
        Start 501: bslfwd_bsls_stopwatch.t
462/932 Test #492: bslalg_typetraitpair.t .............................   Passed    0.10 sec
        Start 502: bslfwd_bsls_types.t
463/932 Test #493: bslalg_typetraits.t ................................   Passed    0.10 sec
        Start 503: bslfwd_buildtarget.t
464/932 Test #494: bslalg_typetraitusesbslmaallocator.t ...............   Passed    0.10 sec
        Start 504: bslh_defaulthashalgorithm.t
465/932 Test #496: bslfwd_bslma_allocator.t ...........................   Passed    0.09 sec
        Start 505: bslh_defaultseededhashalgorithm.t
466/932 Test #497: bslfwd_bslma_default.t .............................   Passed    0.09 sec
        Start 506: bslh_fibonaccibadhashwrapper.t
467/932 Test #498: bslfwd_bslma_defaultallocatorguard.t ...............   Passed    0.09 sec
        Start 507: bslh_hash.t
468/932 Test #495: bsldoc_glossary.t ..................................   Passed    0.11 sec
        Start 508: bslh_hashoptional.t
469/932 Test #499: bslfwd_bslmf_nil.t .................................   Passed    0.09 sec
        Start 509: bslh_hashvariant.t
470/932 Test #367: bdlmt_multiprioritythreadpool.t ....................   Passed    2.07 sec
        Start 510: bslh_seededhash.t
471/932 Test #500: bslfwd_bsls_asserttestexception.t ..................   Passed    0.11 sec
        Start 511: bslh_seedgenerator.t
472/932 Test #502: bslfwd_bsls_types.t ................................   Passed    0.09 sec
        Start 512: bslh_siphashalgorithm.t
473/932 Test #501: bslfwd_bsls_stopwatch.t ............................   Passed    0.13 sec
        Start 513: bslh_spookyhashalgorithm.t
474/932 Test #503: bslfwd_buildtarget.t ...............................   Passed    0.11 sec
        Start 514: bslh_spookyhashalgorithmimp.t
475/932 Test #506: bslh_fibonaccibadhashwrapper.t .....................   Passed    0.10 sec
        Start 515: bslim_bslstandardheadertest.t
476/932 Test #504: bslh_defaulthashalgorithm.t ........................   Passed    0.11 sec
        Start 516: bslim_formatguard.t
477/932 Test #505: bslh_defaultseededhashalgorithm.t ..................   Passed    0.12 sec
        Start 517: bslim_gtestutil.t
478/932 Test #507: bslh_hash.t ........................................   Passed    0.12 sec
        Start 518: bslim_printer.t
479/932 Test #508: bslh_hashoptional.t ................................   Passed    0.12 sec
        Start 519: bslim_testutil.t
480/932 Test #509: bslh_hashvariant.t .................................   Passed    0.14 sec
        Start 520: bslma_allocator.t
481/932 Test #510: bslh_seededhash.t ..................................   Passed    0.13 sec
        Start 521: bslma_allocatoradaptor.t
482/932 Test #511: bslh_seedgenerator.t ...............................   Passed    0.12 sec
        Start 522: bslma_allocatortraits.t
483/932 Test #514: bslh_spookyhashalgorithmimp.t ......................   Passed    0.11 sec
        Start 523: bslma_autodeallocator.t
484/932 Test #512: bslh_siphashalgorithm.t ............................   Passed    0.14 sec
        Start 524: bslma_autodestructor.t
485/932 Test #516: bslim_formatguard.t ................................   Passed    0.11 sec
        Start 525: bslma_autorawdeleter.t
486/932 Test #513: bslh_spookyhashalgorithm.t .........................   Passed    0.14 sec
        Start 526: bslma_bufferallocator.t
487/932 Test #515: bslim_bslstandardheadertest.t ......................   Passed    0.13 sec
        Start 527: bslma_constructionutil.t
488/932 Test #517: bslim_gtestutil.t ..................................   Passed    0.11 sec
        Start 528: bslma_constructionutil_cpp03.t
489/932 Test #520: bslma_allocator.t ..................................   Passed    0.11 sec
        Start 529: bslma_deallocatorguard.t
490/932 Test #521: bslma_allocatoradaptor.t ...........................   Passed    0.14 sec
        Start 530: bslma_deallocatorproctor.t
491/932 Test #518: bslim_printer.t ....................................   Passed    0.18 sec
        Start 531: bslma_default.t
492/932 Test #519: bslim_testutil.t ...................................   Passed    0.19 sec
        Start 532: bslma_defaultallocatorguard.t
493/932 Test #522: bslma_allocatortraits.t ............................   Passed    0.14 sec
        Start 533: bslma_deleterhelper.t
494/932 Test #525: bslma_autorawdeleter.t .............................   Passed    0.13 sec
        Start 534: bslma_destructionutil.t
495/932 Test #523: bslma_autodeallocator.t ............................   Passed    0.15 sec
        Start 535: bslma_destructorguard.t
496/932 Test #528: bslma_constructionutil_cpp03.t .....................   Passed    0.13 sec
        Start 536: bslma_destructorproctor.t
497/932 Test #524: bslma_autodestructor.t .............................   Passed    0.15 sec
        Start 537: bslma_exceptionguard.t
498/932 Test #526: bslma_bufferallocator.t ............................   Passed    0.15 sec
        Start 538: bslma_infrequentdeleteblocklist.t
499/932 Test #527: bslma_constructionutil.t ...........................   Passed    0.18 sec
        Start 539: bslma_mallocfreeallocator.t
500/932 Test #529: bslma_deallocatorguard.t ...........................   Passed    0.14 sec
        Start 540: bslma_managedallocator.t
501/932 Test #530: bslma_deallocatorproctor.t .........................   Passed    0.12 sec
        Start 541: bslma_managedptr.t
502/932 Test #531: bslma_default.t ....................................   Passed    0.14 sec
        Start 542: bslma_managedptr_factorydeleter.t
503/932 Test #534: bslma_destructionutil.t ............................   Passed    0.11 sec
        Start 543: bslma_managedptr_members.t
504/932 Test #532: bslma_defaultallocatorguard.t ......................   Passed    0.15 sec
        Start 544: bslma_managedptr_pairproxy.t
505/932 Test #533: bslma_deleterhelper.t ..............................   Passed    0.14 sec
        Start 545: bslma_managedptrdeleter.t
506/932 Test #537: bslma_exceptionguard.t .............................   Passed    0.11 sec
        Start 546: bslma_newdeleteallocator.t
507/932 Test #535: bslma_destructorguard.t ............................   Passed    0.14 sec
        Start 547: bslma_rawdeleterguard.t
508/932 Test #536: bslma_destructorproctor.t ..........................   Passed    0.14 sec
        Start 548: bslma_rawdeleterproctor.t
509/932 Test #539: bslma_mallocfreeallocator.t ........................   Passed    0.10 sec
        Start 549: bslma_sequentialallocator.t
510/932 Test #538: bslma_infrequentdeleteblocklist.t ..................   Passed    0.13 sec
        Start 550: bslma_sequentialpool.t
511/932 Test #540: bslma_managedallocator.t ...........................   Passed    0.15 sec
        Start 551: bslma_sharedptrinplacerep.t
512/932 Test #466: bslalg_dequeprimitives.t ...........................   Passed    0.94 sec
        Start 552: bslma_sharedptroutofplacerep.t
513/932 Test #542: bslma_managedptr_factorydeleter.t ..................   Passed    0.12 sec
        Start 553: bslma_sharedptrrep.t
514/932 Test #543: bslma_managedptr_members.t .........................   Passed    0.12 sec
        Start 554: bslma_stdallocator.t
515/932 Test #544: bslma_managedptr_pairproxy.t .......................   Passed    0.12 sec
        Start 555: bslma_stdtestallocator.t
516/932 Test #545: bslma_managedptrdeleter.t ..........................   Passed    0.13 sec
        Start 556: bslma_testallocator.t
517/932 Test #546: bslma_newdeleteallocator.t .........................   Passed    0.12 sec
        Start 557: bslma_testallocatorexception.t
518/932 Test #548: bslma_rawdeleterproctor.t ..........................   Passed    0.12 sec
        Start 558: bslma_testallocatormonitor.t
519/932 Test #547: bslma_rawdeleterguard.t ............................   Passed    0.13 sec
        Start 559: bslma_usesbslmaallocator.t
520/932 Test #549: bslma_sequentialallocator.t ........................   Passed    0.11 sec
        Start 560: bslmf_addconst.t
521/932 Test #552: bslma_sharedptroutofplacerep.t .....................   Passed    0.12 sec
        Start 561: bslmf_addcv.t
522/932 Test #551: bslma_sharedptrinplacerep.t ........................   Passed    0.14 sec
        Start 562: bslmf_addlvaluereference.t
523/932 Test #555: bslma_stdtestallocator.t ...........................   Passed    0.13 sec
        Start 563: bslmf_addpointer.t
524/932 Test #553: bslma_sharedptrrep.t ...............................   Passed    0.14 sec
        Start 564: bslmf_addreference.t
525/932 Test #557: bslma_testallocatorexception.t .....................   Passed    0.11 sec
        Start 565: bslmf_addrvaluereference.t
526/932 Test #550: bslma_sequentialpool.t .............................   Passed    0.17 sec
        Start 566: bslmf_addvolatile.t
527/932 Test #559: bslma_usesbslmaallocator.t .........................   Passed    0.11 sec
        Start 567: bslmf_allocatorargt.t
528/932 Test #560: bslmf_addconst.t ...................................   Passed    0.11 sec
        Start 568: bslmf_arraytopointer.t
529/932 Test #558: bslma_testallocatormonitor.t .......................   Passed    0.12 sec
        Start 569: bslmf_assert.t
530/932 Test #554: bslma_stdallocator.t ...............................   Passed    0.17 sec
        Start 570: bslmf_conditional.t
531/932 Test #561: bslmf_addcv.t ......................................   Passed    0.11 sec
        Start 571: bslmf_decay.t
532/932 Test #563: bslmf_addpointer.t .................................   Passed    0.09 sec
        Start 572: bslmf_detectnestedtrait.t
533/932 Test #566: bslmf_addvolatile.t ................................   Passed    0.09 sec
        Start 573: bslmf_enableif.t
534/932 Test  #14: balcl_commandline.t ................................   Passed    9.07 sec
        Start 574: bslmf_forwardingtype.t
535/932 Test #562: bslmf_addlvaluereference.t .........................   Passed    0.11 sec
        Start 575: bslmf_functionpointertraits.t
536/932 Test #564: bslmf_addreference.t ...............................   Passed    0.11 sec
        Start 576: bslmf_haspointersemantics.t
537/932 Test #556: bslma_testallocator.t ..............................   Passed    0.24 sec
        Start 577: bslmf_if.t
538/932 Test #565: bslmf_addrvaluereference.t .........................   Passed    0.12 sec
        Start 578: bslmf_integersequence.t
539/932 Test #569: bslmf_assert.t .....................................   Passed    0.10 sec
        Start 579: bslmf_integralconstant.t
540/932 Test #570: bslmf_conditional.t ................................   Passed    0.10 sec
        Start 580: bslmf_invokeresult.t
541/932 Test #567: bslmf_allocatorargt.t ..............................   Passed    0.13 sec
        Start 581: bslmf_invokeresult_cpp03.t
542/932 Test #568: bslmf_arraytopointer.t .............................   Passed    0.15 sec
        Start 582: bslmf_isarithmetic.t
543/932 Test #571: bslmf_decay.t ......................................   Passed    0.10 sec
        Start 583: bslmf_isarray.t
544/932 Test #541: bslma_managedptr.t .................................   Passed    0.49 sec
        Start 584: bslmf_isbitwiseequalitycomparable.t
545/932 Test #574: bslmf_forwardingtype.t .............................   Passed    0.10 sec
        Start 585: bslmf_isbitwisemoveable.t
546/932 Test #572: bslmf_detectnestedtrait.t ..........................   Passed    0.12 sec
        Start 586: bslmf_isclass.t
547/932 Test #575: bslmf_functionpointertraits.t ......................   Passed    0.11 sec
        Start 587: bslmf_isconst.t
548/932 Test #577: bslmf_if.t .........................................   Passed    0.10 sec
        Start 588: bslmf_isconvertible.t
549/932 Test #573: bslmf_enableif.t ...................................   Passed    0.13 sec
        Start 589: bslmf_isconvertibletoany.t
550/932 Test #576: bslmf_haspointersemantics.t ........................   Passed    0.12 sec
        Start 590: bslmf_iscopyconstructible.t
551/932 Test #579: bslmf_integralconstant.t ...........................   Passed    0.11 sec
        Start 591: bslmf_isempty.t
552/932 Test #578: bslmf_integersequence.t ............................   Passed    0.12 sec
        Start 592: bslmf_isenum.t
553/932 Test #581: bslmf_invokeresult_cpp03.t .........................   Passed    0.10 sec
        Start 593: bslmf_isfloatingpoint.t
554/932 Test #580: bslmf_invokeresult.t ...............................   Passed    0.11 sec
        Start 594: bslmf_isfunction.t
555/932 Test #582: bslmf_isarithmetic.t ...............................   Passed    0.10 sec
        Start 595: bslmf_isfundamental.t
556/932 Test #583: bslmf_isarray.t ....................................   Passed    0.10 sec
        Start 596: bslmf_isintegral.t
557/932 Test #585: bslmf_isbitwisemoveable.t ..........................   Passed    0.09 sec
        Start 597: bslmf_islvaluereference.t
558/932 Test #584: bslmf_isbitwiseequalitycomparable.t ................   Passed    0.10 sec
        Start 598: bslmf_ismemberfunctionpointer.t
559/932 Test #587: bslmf_isconst.t ....................................   Passed    0.09 sec
        Start 599: bslmf_ismemberobjectpointer.t
560/932 Test #586: bslmf_isclass.t ....................................   Passed    0.10 sec
        Start 600: bslmf_ismemberpointer.t
561/932 Test #589: bslmf_isconvertibletoany.t .........................   Passed    0.10 sec
        Start 601: bslmf_isnothrowmoveconstructible.t
562/932 Test #590: bslmf_iscopyconstructible.t ........................   Passed    0.10 sec
        Start 602: bslmf_ispair.t
563/932 Test #588: bslmf_isconvertible.t ..............................   Passed    0.11 sec
        Start 603: bslmf_ispointer.t
564/932 Test #593: bslmf_isfloatingpoint.t ............................   Passed    0.09 sec
        Start 604: bslmf_ispolymorphic.t
565/932 Test #591: bslmf_isempty.t ....................................   Passed    0.10 sec
        Start 605: bslmf_isreference.t
566/932 Test #592: bslmf_isenum.t .....................................   Passed    0.10 sec
        Start 606: bslmf_isreferencewrapper.t
567/932 Test #594: bslmf_isfunction.t .................................   Passed    0.10 sec
        Start 607: bslmf_isrvaluereference.t
568/932 Test #595: bslmf_isfundamental.t ..............................   Passed    0.11 sec
        Start 608: bslmf_issame.t
569/932 Test #596: bslmf_isintegral.t .................................   Passed    0.09 sec
        Start 609: bslmf_istransparentpredicate.t
570/932 Test #597: bslmf_islvaluereference.t ..........................   Passed    0.09 sec
        Start 610: bslmf_istriviallycopyable.t
571/932 Test #599: bslmf_ismemberobjectpointer.t ......................   Passed    0.09 sec
        Start 611: bslmf_istriviallydefaultconstructible.t
572/932 Test #598: bslmf_ismemberfunctionpointer.t ....................   Passed    0.09 sec
        Start 612: bslmf_isvoid.t
573/932 Test #602: bslmf_ispair.t .....................................   Passed    0.07 sec
        Start 613: bslmf_isvolatile.t
574/932 Test #600: bslmf_ismemberpointer.t ............................   Passed    0.09 sec
        Start 614: bslmf_makeintegersequence.t
575/932 Test #601: bslmf_isnothrowmoveconstructible.t .................   Passed    0.09 sec
        Start 615: bslmf_matchanytype.t
576/932 Test #604: bslmf_ispolymorphic.t ..............................   Passed    0.08 sec
        Start 616: bslmf_matcharithmetictype.t
577/932 Test #606: bslmf_isreferencewrapper.t .........................   Passed    0.08 sec
        Start 617: bslmf_memberfunctionpointertraits.t
578/932 Test #603: bslmf_ispointer.t ..................................   Passed    0.09 sec
        Start 618: bslmf_metaint.t
579/932 Test #605: bslmf_isreference.t ................................   Passed    0.09 sec
        Start 619: bslmf_movableref.t
580/932 Test #607: bslmf_isrvaluereference.t ..........................   Passed    0.09 sec
        Start 620: bslmf_nestedtraitdeclaration.t
581/932 Test #608: bslmf_issame.t .....................................   Passed    0.08 sec
        Start 621: bslmf_nil.t
582/932 Test #609: bslmf_istransparentpredicate.t .....................***Failed    0.09 sec
[14:19:47] TEST START
[14:19:47] CASE  2: SUCCESS
[14:19:47] CASE  1: FAILURE (rc 3)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmf/bslmf_istransparentpredicate.t.cpp CASE 1
NameOf<TYPE>(): "AmbiguousChildOfTransparentType"
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmf/bslmf_istransparentpredicate.t.cpp(597): (!IsTransparentPredicate<TYPE, int>::value)    (failed)
NameOf<TYPE>(): "const AmbiguousChildOfTransparentType"
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmf/bslmf_istransparentpredicate.t.cpp(597): (!IsTransparentPredicate<TYPE, int>::value)    (failed)
NameOf<TYPE>(): "volatile AmbiguousChildOfTransparentType"
Error, non-zero test status = 3.
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmf/bslmf_istransparentpredicate.t.cpp(597): (!IsTransparentPredicate<TYPE, int>::value)    (failed)


        Start 622: bslmf_nthparameter.t
583/932 Test #474: bslalg_numericformatterutil.t ......................***Failed    1.51 sec
[14:19:45] TEST START
[14:19:45] CASE  1: SUCCESS
[14:19:45] CASE  2: FAILURE (rc 2)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslalg/bslalg_numericformatterutil.t.cpp CASE 2
LINE: 1066
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslalg/bslalg_numericformatterutil.t.cpp(1449): !std::strcmp(sprintfBuffer, toCharsBuffer)    (failed)
LINE: 1132
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslalg/bslalg_numericformatterutil.t.cpp(1449): !std::strcmp(sprintfBuffer, toCharsBuffer)    (failed)
Error, non-zero test status = 2.

[14:19:45] CASE  3: SUCCESS
[14:19:46] CASE  4: SUCCESS
[14:19:46] CASE  6: SUCCESS
[14:19:47] CASE  5: SUCCESS

        Start 623: bslmf_nthparameter_cpp03.t
584/932 Test #611: bslmf_istriviallydefaultconstructible.t ............   Passed    0.08 sec
        Start 624: bslmf_removeconst.t
585/932 Test #610: bslmf_istriviallycopyable.t ........................   Passed    0.09 sec
        Start 625: bslmf_removecv.t
586/932 Test #612: bslmf_isvoid.t .....................................   Passed    0.09 sec
        Start 626: bslmf_removecvq.t
587/932 Test #614: bslmf_makeintegersequence.t ........................   Passed    0.08 sec
        Start 627: bslmf_removeextent.t
588/932 Test #615: bslmf_matchanytype.t ...............................   Passed    0.08 sec
        Start 628: bslmf_removepointer.t
589/932 Test #613: bslmf_isvolatile.t .................................   Passed    0.10 sec
        Start 629: bslmf_removereference.t
590/932 Test #616: bslmf_matcharithmetictype.t ........................   Passed    0.08 sec
        Start 630: bslmf_removevolatile.t
591/932 Test #618: bslmf_metaint.t ....................................   Passed    0.08 sec
        Start 631: bslmf_resulttype.t
592/932 Test #617: bslmf_memberfunctionpointertraits.t ................   Passed    0.09 sec
        Start 632: bslmf_selecttrait.t
593/932 Test #620: bslmf_nestedtraitdeclaration.t .....................   Passed    0.08 sec
        Start 633: bslmf_switch.t
594/932 Test #619: bslmf_movableref.t .................................   Passed    0.09 sec
        Start 634: bslmf_tag.t
595/932 Test #621: bslmf_nil.t ........................................   Passed    0.08 sec
        Start 635: bslmf_typelist.t
596/932 Test #623: bslmf_nthparameter_cpp03.t .........................   Passed    0.08 sec
        Start 636: bslmf_usesallocator.t
597/932 Test #624: bslmf_removeconst.t ................................   Passed    0.08 sec
        Start 637: bslmf_usesallocatorargt.t
598/932 Test #622: bslmf_nthparameter.t ...............................   Passed    0.09 sec
        Start 638: bslmf_util.t
599/932 Test #626: bslmf_removecvq.t ..................................   Passed    0.08 sec
        Start 639: bslmf_voidtype.t
600/932 Test #625: bslmf_removecv.t ...................................   Passed    0.09 sec
        Start 640: bslmt_barrier.t
601/932 Test #627: bslmf_removeextent.t ...............................   Passed    0.08 sec
        Start 641: bslmt_chronoutil.t
602/932 Test #628: bslmf_removepointer.t ..............................   Passed    0.08 sec
        Start 642: bslmt_condition.t
603/932 Test #629: bslmf_removereference.t ............................   Passed    0.08 sec
        Start 643: bslmt_conditionimpl_pthread.t
604/932 Test #630: bslmf_removevolatile.t .............................   Passed    0.09 sec
        Start 644: bslmt_conditionimpl_win32.t
605/932 Test #631: bslmf_resulttype.t .................................   Passed    0.08 sec
        Start 645: bslmt_configuration.t
606/932 Test #632: bslmf_selecttrait.t ................................   Passed    0.09 sec
        Start 646: bslmt_entrypointfunctoradapter.t
607/932 Test #633: bslmf_switch.t .....................................   Passed    0.09 sec
        Start 647: bslmt_fastpostsemaphore.t
608/932 Test #634: bslmf_tag.t ........................................   Passed    0.09 sec
        Start 648: bslmt_fastpostsemaphoreimpl.t
609/932 Test #635: bslmf_typelist.t ...................................   Passed    0.08 sec
        Start 649: bslmt_latch.t
610/932 Test #636: bslmf_usesallocator.t ..............................   Passed    0.08 sec
        Start 650: bslmt_lockguard.t
611/932 Test #637: bslmf_usesallocatorargt.t ..........................   Passed    0.08 sec
        Start 651: bslmt_meteredmutex.t
612/932 Test #638: bslmf_util.t .......................................   Passed    0.08 sec
        Start 652: bslmt_mutex.t
613/932 Test #639: bslmf_voidtype.t ...................................   Passed    0.09 sec
        Start 653: bslmt_mutexassert.t
614/932 Test #644: bslmt_conditionimpl_win32.t ........................   Passed    0.07 sec
        Start 654: bslmt_muteximpl_pthread.t
615/932 Test #645: bslmt_configuration.t ..............................   Passed    0.08 sec
        Start 655: bslmt_muteximpl_win32.t
616/932 Test #646: bslmt_entrypointfunctoradapter.t ...................   Passed    0.08 sec
        Start 656: bslmt_once.t
617/932 Test #650: bslmt_lockguard.t ..................................   Passed    0.09 sec
        Start 657: bslmt_platform.t
618/932 Test #655: bslmt_muteximpl_win32.t ............................   Passed    0.07 sec
        Start 658: bslmt_qlock.t
619/932 Test #653: bslmt_mutexassert.t ................................   Passed    0.09 sec
        Start 659: bslmt_readerwriterlock.t
620/932 Test #657: bslmt_platform.t ...................................   Passed    0.07 sec
        Start 660: bslmt_readerwriterlockassert.t
621/932 Test #659: bslmt_readerwriterlock.t ...........................   Passed    0.11 sec
        Start 661: bslmt_readerwritermutex.t
622/932 Test #660: bslmt_readerwriterlockassert.t .....................   Passed    0.08 sec
        Start 662: bslmt_readerwritermuteximpl.t
623/932 Test #652: bslmt_mutex.t ......................................   Passed    0.28 sec
        Start 663: bslmt_readlockguard.t
624/932 Test #654: bslmt_muteximpl_pthread.t ..........................   Passed    0.27 sec
        Start 664: bslmt_recursivemutex.t
625/932 Test #662: bslmt_readerwritermuteximpl.t ......................   Passed    0.09 sec
        Start 665: bslmt_recursivemuteximpl_pthread.t
626/932 Test #663: bslmt_readlockguard.t ..............................   Passed    0.09 sec
        Start 666: bslmt_recursivemuteximpl_win32.t
627/932 Test #666: bslmt_recursivemuteximpl_win32.t ...................   Passed    0.07 sec
        Start 667: bslmt_rwmutex.t
628/932 Test #664: bslmt_recursivemutex.t .............................   Passed    0.17 sec
        Start 668: bslmt_saturatedtimeconversionimputil.t
629/932 Test #667: bslmt_rwmutex.t ....................................   Passed    0.07 sec
        Start 669: bslmt_semaphore.t
630/932 Test #665: bslmt_recursivemuteximpl_pthread.t .................   Passed    0.22 sec
        Start 670: bslmt_semaphoreimpl_counted.t
631/932 Test #668: bslmt_saturatedtimeconversionimputil.t .............   Passed    0.08 sec
        Start 671: bslmt_semaphoreimpl_darwin.t
632/932 Test #670: bslmt_semaphoreimpl_counted.t ......................   Passed    0.07 sec
        Start 672: bslmt_semaphoreimpl_pthread.t
633/932 Test #245: bdlbb_blob.t .......................................   Passed    8.97 sec
        Start 673: bslmt_semaphoreimpl_win32.t
634/932 Test #671: bslmt_semaphoreimpl_darwin.t .......................   Passed    0.08 sec
        Start 674: bslmt_sluice.t
635/932 Test  #54: ball_logfilecleanerutil.t ..........................   Passed   10.10 sec
        Start 675: bslmt_testutil.t
636/932 Test #673: bslmt_semaphoreimpl_win32.t ........................   Passed    0.08 sec
        Start 676: bslmt_threadattributes.t
637/932 Test #676: bslmt_threadattributes.t ...........................   Passed    0.08 sec
        Start 677: bslmt_threadgroup.t
638/932 Test #661: bslmt_readerwritermutex.t ..........................   Passed    0.66 sec
        Start 678: bslmt_threadlocalvariable.t
639/932 Test #651: bslmt_meteredmutex.t ...............................   Passed    0.90 sec
        Start 679: bslmt_threadutil.t
640/932 Test #677: bslmt_threadgroup.t ................................   Passed    0.14 sec
        Start 680: bslmt_threadutilimpl_pthread.t
641/932 Test #680: bslmt_threadutilimpl_pthread.t .....................   Passed    0.07 sec
        Start 681: bslmt_threadutilimpl_win32.t
642/932 Test #681: bslmt_threadutilimpl_win32.t .......................   Passed    0.07 sec
        Start 682: bslmt_throughputbenchmark.t
643/932 Test #480: bslalg_rbtreeutil.t ................................   Passed    2.71 sec
        Start 683: bslmt_throughputbenchmarkresult.t
644/932 Test #675: bslmt_testutil.t ...................................   Passed    0.42 sec
        Start 684: bslmt_timedsemaphore.t
645/932 Test #678: bslmt_threadlocalvariable.t ........................   Passed    0.27 sec
        Start 685: bslmt_timedsemaphoreimpl_posixadv.t
646/932 Test #683: bslmt_throughputbenchmarkresult.t ..................   Passed    0.30 sec
        Start 686: bslmt_timedsemaphoreimpl_pthread.t
647/932 Test #669: bslmt_semaphore.t ..................................   Passed    1.09 sec
        Start 687: bslmt_timedsemaphoreimpl_win32.t
648/932 Test #686: bslmt_timedsemaphoreimpl_pthread.t .................   Passed    0.26 sec
        Start 688: bslmt_turnstile.t
649/932 Test #687: bslmt_timedsemaphoreimpl_win32.t ...................   Passed    0.34 sec
        Start 689: bslmt_writelockguard.t
650/932 Test #641: bslmt_chronoutil.t .................................   Passed    2.10 sec
        Start 690: bsls_alignedbuffer.t
651/932 Test #690: bsls_alignedbuffer.t ...............................   Passed    0.13 sec
        Start 691: bsls_alignment.t
652/932 Test #689: bslmt_writelockguard.t .............................   Passed    0.28 sec
        Start 692: bsls_alignmentfromtype.t
653/932 Test #691: bsls_alignment.t ...................................   Passed    0.10 sec
        Start 693: bsls_alignmentimp.t
654/932 Test #692: bsls_alignmentfromtype.t ...........................   Passed    0.08 sec
        Start 694: bsls_alignmenttotype.t
655/932 Test #693: bsls_alignmentimp.t ................................   Passed    0.09 sec
        Start 695: bsls_alignmentutil.t
656/932 Test #694: bsls_alignmenttotype.t .............................   Passed    0.09 sec
        Start 696: bsls_annotation.t
657/932 Test #695: bsls_alignmentutil.t ...............................   Passed    0.11 sec
        Start 697: bsls_assert.t
658/932 Test #696: bsls_annotation.t ..................................   Passed    0.09 sec
        Start 698: bsls_assert_macroreset.t
659/932 Test #643: bslmt_conditionimpl_pthread.t ......................   Passed    2.59 sec
        Start 699: bsls_assertimputil.t
660/932 Test #698: bsls_assert_macroreset.t ...........................   Passed    0.10 sec
        Start 700: bsls_asserttest.t
661/932 Test #685: bslmt_timedsemaphoreimpl_posixadv.t ................   Passed    1.48 sec
        Start 701: bsls_asserttest_macroreset.t
662/932 Test #697: bsls_assert.t ......................................   Passed    0.16 sec
        Start 702: bsls_asserttestexception.t
663/932 Test #701: bsls_asserttest_macroreset.t .......................   Passed    0.09 sec
        Start 703: bsls_atomic.t
664/932 Test #699: bsls_assertimputil.t ...............................   Passed    0.21 sec
        Start 704: bsls_atomicoperations.t
665/932 Test #417: bdlt_defaultcalendarcache.t ........................   Passed    5.10 sec
        Start 705: bsls_atomicoperations_all_all_clangintrinsics.t
666/932 Test #418: bdlt_defaulttimetablecache.t .......................   Passed    5.11 sec
        Start 706: bsls_atomicoperations_all_all_gccintrinsics.t
667/932 Test #702: bsls_asserttestexception.t .........................   Passed    0.12 sec
        Start 707: bsls_atomicoperations_arm_all_gcc.t
668/932 Test #705: bsls_atomicoperations_all_all_clangintrinsics.t ....   Passed    0.09 sec
        Start 708: bsls_atomicoperations_default.t
669/932 Test #280: bdlcc_timequeue.t ..................................   Passed   10.39 sec
        Start 709: bsls_atomicoperations_ia64_hp_acc.t
670/932 Test #707: bsls_atomicoperations_arm_all_gcc.t ................   Passed    0.09 sec
        Start 710: bsls_atomicoperations_powerpc32_aix_xlc.t
671/932 Test #706: bsls_atomicoperations_all_all_gccintrinsics.t ......   Passed    0.12 sec
        Start 711: bsls_atomicoperations_powerpc64_aix_xlc.t
672/932 Test #700: bsls_asserttest.t ..................................   Passed    0.34 sec
        Start 712: bsls_atomicoperations_powerpc_aix_xlc_default.t
673/932 Test #709: bsls_atomicoperations_ia64_hp_acc.t ................   Passed    0.11 sec
        Start 713: bsls_atomicoperations_powerpc_all_gcc.t
674/932 Test #710: bsls_atomicoperations_powerpc32_aix_xlc.t ..........   Passed    0.12 sec
        Start 714: bsls_atomicoperations_sparc32_sun_cc.t
675/932 Test #708: bsls_atomicoperations_default.t ....................   Passed    0.16 sec
        Start 715: bsls_atomicoperations_sparc64_sun_cc.t
676/932 Test #704: bsls_atomicoperations.t ............................   Passed    0.28 sec
        Start 716: bsls_atomicoperations_sparc_sun_cc_default.t
677/932 Test #711: bsls_atomicoperations_powerpc64_aix_xlc.t ..........   Passed    0.14 sec
        Start 717: bsls_atomicoperations_x64_all_gcc.t
678/932 Test #713: bsls_atomicoperations_powerpc_all_gcc.t ............   Passed    0.11 sec
        Start 718: bsls_atomicoperations_x64_win_msvc.t
679/932 Test #712: bsls_atomicoperations_powerpc_aix_xlc_default.t ....   Passed    0.13 sec
        Start 719: bsls_atomicoperations_x86_all_gcc.t
680/932 Test #714: bsls_atomicoperations_sparc32_sun_cc.t .............   Passed    0.11 sec
        Start 720: bsls_atomicoperations_x86_win_msvc.t
681/932 Test #715: bsls_atomicoperations_sparc64_sun_cc.t .............   Passed    0.10 sec
        Start 721: bsls_blockgrowth.t
682/932 Test #716: bsls_atomicoperations_sparc_sun_cc_default.t .......   Passed    0.10 sec
        Start 722: bsls_bsldeprecationinformation.t
683/932 Test #717: bsls_atomicoperations_x64_all_gcc.t ................   Passed    0.11 sec
        Start 723: bsls_bslexceptionutil.t
684/932 Test #718: bsls_atomicoperations_x64_win_msvc.t ...............   Passed    0.10 sec
        Start 724: bsls_bsllock.t
685/932 Test #719: bsls_atomicoperations_x86_all_gcc.t ................   Passed    0.11 sec
        Start 725: bsls_bsllockimpl_win32.t
686/932 Test #720: bsls_atomicoperations_x86_win_msvc.t ...............   Passed    0.11 sec
        Start 726: bsls_bsllockimpl_pthread.t
687/932 Test #722: bsls_bsldeprecationinformation.t ...................   Passed    0.10 sec
        Start 727: bsls_bslonce.t
688/932 Test #721: bsls_blockgrowth.t .................................   Passed    0.11 sec
        Start 728: bsls_bsltestutil.t
689/932 Test #723: bsls_bslexceptionutil.t ............................   Passed    0.09 sec
        Start 729: bsls_buildtarget.t
690/932 Test #725: bsls_bsllockimpl_win32.t ...........................   Passed    0.14 sec
        Start 730: bsls_byteorder.t
691/932 Test #729: bsls_buildtarget.t .................................   Passed    0.12 sec
        Start 731: bsls_byteorderutil.t
692/932 Test #728: bsls_bsltestutil.t .................................   Passed    0.13 sec
        Start 732: bsls_byteorderutil_impl.t
693/932 Test #672: bslmt_semaphoreimpl_pthread.t ......................   Passed    2.80 sec
        Start 733: bsls_compilerfeatures.t
694/932 Test #730: bsls_byteorder.t ...................................   Passed    0.08 sec
        Start 734: bsls_cpp11.t
695/932 Test #731: bsls_byteorderutil.t ...............................   Passed    0.08 sec
        Start 735: bsls_deprecate.t
696/932 Test #727: bsls_bslonce.t .....................................   Passed    0.21 sec
        Start 736: bsls_exceptionutil.t
697/932 Test #732: bsls_byteorderutil_impl.t ..........................   Passed    0.09 sec
        Start 737: bsls_ident.t
698/932 Test #400: bdlt_calendarcache.t ...............................   Passed    6.25 sec
        Start 738: bsls_int64.t
699/932 Test #737: bsls_ident.t .......................................   Passed    0.09 sec
        Start 739: bsls_keyword.t
700/932 Test #736: bsls_exceptionutil.t ...............................   Passed    0.12 sec
        Start 740: bsls_libraryfeatures.t
701/932 Test #735: bsls_deprecate.t ...................................   Passed    0.14 sec
        Start 741: bsls_linkcoercion.t
702/932 Test #733: bsls_compilerfeatures.t ............................   Passed    0.18 sec
        Start 742: bsls_log.t
703/932 Test #734: bsls_cpp11.t .......................................   Passed    0.16 sec
        Start 743: bsls_logseverity.t
704/932 Test #738: bsls_int64.t .......................................   Passed    0.10 sec
        Start 744: bsls_macroincrement.t
705/932 Test #740: bsls_libraryfeatures.t .............................   Passed    0.11 sec
        Start 745: bsls_macrorepeat.t
706/932 Test #739: bsls_keyword.t .....................................   Passed    0.13 sec
        Start 746: bsls_nameof.t
707/932 Test #743: bsls_logseverity.t .................................   Passed    0.12 sec
        Start 747: bsls_nativestd.t
708/932 Test #742: bsls_log.t .........................................   Passed    0.14 sec
        Start 748: bsls_nullptr.t
709/932 Test #741: bsls_linkcoercion.t ................................   Passed    0.15 sec
        Start 749: bsls_objectbuffer.t
710/932 Test #744: bsls_macroincrement.t ..............................   Passed    0.13 sec
        Start 750: bsls_outputredirector.t
711/932 Test #745: bsls_macrorepeat.t .................................   Passed    0.12 sec
        Start 751: bsls_performancehint.t
712/932 Test #746: bsls_nameof.t ......................................   Passed    0.11 sec
        Start 752: bsls_platform.t
713/932 Test #748: bsls_nullptr.t .....................................   Passed    0.10 sec
        Start 753: bsls_platformutil.t
714/932 Test #749: bsls_objectbuffer.t ................................   Passed    0.10 sec
        Start 754: bsls_pointercastutil.t
715/932 Test #747: bsls_nativestd.t ...................................   Passed    0.12 sec
        Start 755: bsls_protocoltest.t
716/932 Test  #60: ball_logthrottle.t .................................   Passed   13.28 sec
        Start 756: bsls_review.t
717/932 Test #750: bsls_outputredirector.t ............................   Passed    0.11 sec
        Start 757: bsls_review_macroreset.t
718/932 Test #752: bsls_platform.t ....................................   Passed    0.10 sec
        Start 758: bsls_spinlock.t
719/932 Test #753: bsls_platformutil.t ................................   Passed    0.10 sec
        Start 759: bsls_stackaddressutil.t
720/932 Test #754: bsls_pointercastutil.t .............................   Passed    0.10 sec
        Start 760: bsls_stopwatch.t
721/932 Test #755: bsls_protocoltest.t ................................   Passed    0.10 sec
        Start 761: bsls_systemclocktype.t
722/932 Test #756: bsls_review.t ......................................   Passed    0.13 sec
        Start 762: bsls_systemtime.t
723/932 Test #757: bsls_review_macroreset.t ...........................   Passed    0.12 sec
        Start 763: bsls_timeinterval.t
724/932 Test #761: bsls_systemclocktype.t .............................   Passed    0.09 sec
        Start 764: bsls_timeutil.t
725/932 Test #763: bsls_timeinterval.t ................................   Passed    0.27 sec
        Start 765: bsls_types.t
726/932 Test #262: bdlcc_cache.t ......................................   Passed   12.61 sec
        Start 766: bsls_unspecifiedbool.t
727/932 Test #766: bsls_unspecifiedbool.t .............................   Passed    0.09 sec
        Start 767: bsls_util.t
728/932 Test #765: bsls_types.t .......................................   Passed    0.14 sec
        Start 768: bslscm_patchversion.t
729/932 Test #764: bsls_timeutil.t ....................................   Passed    0.40 sec
        Start 769: bslscm_version.t
730/932 Test #767: bsls_util.t ........................................   Passed    0.15 sec
        Start 770: bslscm_versiontag.t
731/932 Test #769: bslscm_version.t ...................................   Passed    0.16 sec
        Start 771: bslstl_algorithm.t
732/932 Test #768: bslscm_patchversion.t ..............................   Passed    0.19 sec
        Start 772: bslstl_algorithmworkaround.t
733/932 Test #770: bslscm_versiontag.t ................................   Passed    0.20 sec
        Start 773: bslstl_allocator.t
734/932 Test #772: bslstl_algorithmworkaround.t .......................   Passed    0.16 sec
        Start 774: bslstl_allocatortraits.t
735/932 Test #773: bslstl_allocator.t .................................   Passed    0.12 sec
        Start 775: bslstl_array.t
736/932 Test #771: bslstl_algorithm.t .................................   Passed    0.38 sec
        Start 776: bslstl_badfunctioncall.t
737/932 Test #774: bslstl_allocatortraits.t ...........................   Passed    0.21 sec
        Start 777: bslstl_badoptionalaccess.t
738/932 Test #758: bsls_spinlock.t ....................................   Passed    1.11 sec
        Start 778: bslstl_badweakptr.t
739/932 Test #776: bslstl_badfunctioncall.t ...........................   Passed    0.13 sec
        Start 779: bslstl_bidirectionaliterator.t
740/932 Test #777: bslstl_badoptionalaccess.t .........................   Passed    0.15 sec
        Start 780: bslstl_bidirectionalnodepool.t
741/932 Test #775: bslstl_array.t .....................................   Passed    0.27 sec
        Start 781: bslstl_bitset.t
742/932 Test #778: bslstl_badweakptr.t ................................   Passed    0.22 sec
        Start 782: bslstl_boyermoorehorspoolsearcher.t
743/932 Test #780: bslstl_bidirectionalnodepool.t .....................   Passed    0.17 sec
        Start 783: bslstl_charconv.t
744/932 Test #647: bslmt_fastpostsemaphore.t ..........................   Passed    5.41 sec
        Start 784: bslstl_chrono.t
745/932 Test #779: bslstl_bidirectionaliterator.t .....................   Passed    0.33 sec
        Start 785: bslstl_complex.t
746/932 Test #781: bslstl_bitset.t ....................................   Passed    0.35 sec
        Start 786: bslstl_defaultsearcher.t
747/932 Test #782: bslstl_boyermoorehorspoolsearcher.t ................   Passed    0.27 sec
        Start 787: bslstl_deque.0.t
748/932 Test #784: bslstl_chrono.t ....................................   Passed    0.18 sec
        Start 788: bslstl_deque.1.t
749/932 Test #785: bslstl_complex.t ...................................   Passed    0.19 sec
        Start 789: bslstl_deque.2.t
750/932 Test #787: bslstl_deque.0.t ...................................   Passed    0.22 sec
        Start 790: bslstl_deque.3.t
751/932 Test #786: bslstl_defaultsearcher.t ...........................   Passed    0.33 sec
        Start 791: bslstl_equalto.t
752/932 Test #433: bdlt_timetablecache.t ..............................   Passed    8.12 sec
        Start 792: bslstl_errc.t
753/932 Test #649: bslmt_latch.t ......................................   Passed    6.09 sec
        Start 793: bslstl_error.t
754/932 Test #791: bslstl_equalto.t ...................................   Passed    0.30 sec
        Start 794: bslstl_forwarditerator.t
755/932 Test #792: bslstl_errc.t ......................................   Passed    0.26 sec
        Start 795: bslstl_function.t
756/932 Test #726: bsls_bsllockimpl_pthread.t .........................   Passed    3.13 sec
        Start 796: bslstl_function_cpp03.t
757/932 Test #794: bslstl_forwarditerator.t ...........................   Passed    0.22 sec
        Start 797: bslstl_function_invokerutil.t
758/932 Test #793: bslstl_error.t .....................................   Passed    0.38 sec
        Start 798: bslstl_function_invokerutil_cpp03.t
759/932 Test #796: bslstl_function_cpp03.t ............................   Passed    0.14 sec
        Start 799: bslstl_function_isreferencecompatible.t
760/932 Test #790: bslstl_deque.3.t ...................................   Passed    0.82 sec
        Start 800: bslstl_function_rep.t
761/932 Test #762: bsls_systemtime.t ..................................   Passed    2.63 sec
        Start 801: bslstl_function_smallobjectoptimization.t
762/932 Test #788: bslstl_deque.1.t ...................................   Passed    1.07 sec
        Start 802: bslstl_function_test.t
763/932 Test #797: bslstl_function_invokerutil.t ......................***Failed    0.27 sec
[14:19:53] TEST START
[14:19:53] CASE  2: SUCCESS
[14:19:53] CASE  1: SUCCESS
[14:19:53] CASE  3: SUCCESS
[14:19:53] CASE  4: SUCCESS
[14:19:53] CASE  5: SUCCESS
[14:19:53] CASE  6: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslstl/bslstl_function_invokerutil.t.cpp CASE 6
LINE: 1481
Error, non-zero test status = 1.
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslstl/bslstl_function_invokerutil.t.cpp(1034): (Util::IsFuncInvocable<PROTOTYPE, FUNC>::value)    (failed)


        Start 803: bslstl_hash.t
764/932 Test #795: bslstl_function.t ..................................   Passed    0.46 sec
        Start 804: bslstl_hashtable.t
765/932 Test #798: bslstl_function_invokerutil_cpp03.t ................   Passed    0.32 sec
        Start 805: bslstl_hashtable_test1.t
766/932 Test #751: bsls_performancehint.t .............................   Passed    3.10 sec
        Start 806: bslstl_hashtable_test2.t
767/932 Test #800: bslstl_function_rep.t ..............................   Passed    0.34 sec
        Start 807: bslstl_hashtablebucketiterator.t
768/932 Test #801: bslstl_function_smallobjectoptimization.t ..........   Passed    0.34 sec
        Start 808: bslstl_hashtableiterator.t
769/932 Test #802: bslstl_function_test.t .............................   Passed    0.39 sec
        Start 809: bslstl_inplace.t
770/932 Test #803: bslstl_hash.t ......................................   Passed    0.32 sec
        Start 810: bslstl_iosfwd.t
771/932 Test #799: bslstl_function_isreferencecompatible.t ............   Passed    0.55 sec
        Start 811: bslstl_iserrorcodeenum.t
772/932 Test #640: bslmt_barrier.t ....................................   Passed    7.18 sec
        Start 812: bslstl_iserrorconditionenum.t
773/932 Test #369: bdlmt_signaler.t ...................................   Passed   10.50 sec
        Start 813: bslstl_istringstream.t
774/932 Test #806: bslstl_hashtable_test2.t ...........................   Passed    0.29 sec
        Start 814: bslstl_iterator.t
775/932 Test #807: bslstl_hashtablebucketiterator.t ...................   Passed    0.29 sec
        Start 815: bslstl_iteratorutil.t
776/932 Test #809: bslstl_inplace.t ...................................   Passed    0.33 sec
        Start 816: bslstl_list.0.t
777/932 Test #810: bslstl_iosfwd.t ....................................   Passed    0.37 sec
        Start 817: bslstl_list.1.t
778/932 Test #811: bslstl_iserrorcodeenum.t ...........................   Passed    0.38 sec
        Start 818: bslstl_list.2.t
779/932 Test #812: bslstl_iserrorconditionenum.t ......................   Passed    0.45 sec
        Start 819: bslstl_map.t
780/932 Test #808: bslstl_hashtableiterator.t .........................   Passed    0.58 sec
        Start 820: bslstl_map_test1.t
781/932 Test #813: bslstl_istringstream.t .............................   Passed    0.43 sec
        Start 821: bslstl_map_test2.t
782/932 Test #815: bslstl_iteratorutil.t ..............................   Passed    0.37 sec
        Start 822: bslstl_map_test3.t
783/932 Test #816: bslstl_list.0.t ....................................   Passed    0.27 sec
        Start 823: bslstl_mapcomparator.t
784/932 Test #814: bslstl_iterator.t ..................................   Passed    0.54 sec
        Start 824: bslstl_multimap.t
785/932 Test #823: bslstl_mapcomparator.t .............................   Passed    0.28 sec
        Start 825: bslstl_multimap_test.t
786/932 Test #783: bslstl_charconv.t ..................................   Passed    2.65 sec
        Start 826: bslstl_multiset.t
787/932 Test #377: bdls_filesystemutil.t ..............................***Failed   11.55 sec
[14:19:44] TEST START
[14:19:44] CASE  1: SUCCESS
[14:19:44] CASE  3: SUCCESS
[14:19:44] CASE  4: SUCCESS
[14:19:44] CASE  5: SUCCESS
[14:19:44] CASE  6: SUCCESS
[14:19:44] CASE  7: SUCCESS
[14:19:44] CASE  8: SUCCESS
[14:19:44] CASE  9: SUCCESS
[14:19:44] CASE 10: SUCCESS
[14:19:44] CASE  2: FAILURE (rc 3)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp CASE 2
LINE: 6240	fd: -1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(6304): Obj::k_INVALID_FD != fd    (failed)
LINE: 6392	fd: -1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(6461): Obj::k_INVALID_FD != fd    (failed)
LINE: 6588	EXP_SUCCESS: 1	fd: -1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(6675): EXP_SUCCESS == (Obj::k_INVALID_FD != fd)    (failed)
Error, non-zero test status = 3.

[14:19:44] CASE 11: SUCCESS
[14:19:44] CASE 13: SUCCESS
[14:19:44] CASE 14: SUCCESS
[14:19:45] CASE 12: SUCCESS
[14:19:45] CASE 16: SUCCESS
[14:19:45] CASE 17: SUCCESS
[14:19:45] CASE 15: SUCCESS
[14:19:45] CASE 18: SUCCESS
[14:19:45] CASE 19: SUCCESS
[14:19:45] CASE 20: SUCCESS
[14:19:45] CASE 22: SUCCESS
[14:19:45] CASE 21: SUCCESS
[14:19:45] CASE 24: FAILURE (rc 10)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp CASE 24
LINE: 2094	MOD_TIME_PRECISION: +0_00:00:01.000000	modTimeSkew: +59150_20:45:53.000000
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(2168): MOD_TIME_PRECISION >= modTimeSkew    (failed)
LINE: 2095	MOD_TIME_PRECISION: +0_00:00:01.000000	modTimeSkew: +59150_20:45:53.000001
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(2168): MOD_TIME_PRECISION >= modTimeSkew    (failed)
LINE: 2096	MOD_TIME_PRECISION: +0_00:00:01.000000	modTimeSkew: +59150_20:45:53.001000
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(2168): MOD_TIME_PRECISION >= modTimeSkew    (failed)
LINE: 2097	MOD_TIME_PRECISION: +0_00:00:01.000000	modTimeSkew: +59150_20:45:54.000000
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(2168): MOD_TIME_PRECISION >= modTimeSkew    (failed)
LINE: 2098	MOD_TIME_PRECISION: +0_00:00:01.000000	modTimeSkew: +59150_20:46:53.000000
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(2168): MOD_TIME_PRECISION >= modTimeSkew    (failed)
LINE: 2099	MOD_TIME_PRECISION: +0_00:00:01.000000	modTimeSkew: +59150_21:45:53.000000
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(2168): MOD_TIME_PRECISION >= modTimeSkew    (failed)
LINE: 2100	MOD_TIME_PRECISION: +0_00:00:01.000000	modTimeSkew: +59151_20:45:53.000000
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(2168): MOD_TIME_PRECISION >= modTimeSkew    (failed)
LINE: 2101	MOD_TIME_PRECISION: +0_00:00:01.000000	modTimeSkew: +59181_20:45:53.000000
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(2168): MOD_TIME_PRECISION >= modTimeSkew    (failed)
LINE: 2102	MOD_TIME_PRECISION: +0_00:00:01.000000	modTimeSkew: +59150_22:45:52.999999
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(2168): MOD_TIME_PRECISION >= modTimeSkew    (failed)
LINE: 2103	MOD_TIME_PRECISION: +0_00:00:01.000000	modTimeSkew: +59515_20:45:52.999999
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(2168): MOD_TIME_PRECISION >= modTimeSkew    (failed)
Error, non-zero test status = 10.

[14:19:45] CASE 25: SUCCESS
[14:19:45] CASE 23: SUCCESS
[14:19:55] CASE 26: SUCCESS

        Start 827: bslstl_multiset_test.t
788/932 Test #822: bslstl_map_test3.t .................................   Passed    0.88 sec
        Start 828: bslstl_optional.t
789/932 Test #817: bslstl_list.1.t ....................................   Passed    1.25 sec
        Start 829: bslstl_optional_cpp03.t
790/932 Test #829: bslstl_optional_cpp03.t ............................   Passed    0.29 sec
        Start 830: bslstl_ostringstream.t
791/932 Test #828: bslstl_optional.t ..................................   Passed    0.51 sec
        Start 831: bslstl_ownerless.t
792/932 Test #830: bslstl_ostringstream.t .............................   Passed    0.14 sec
        Start 832: bslstl_pair.t
793/932 Test #831: bslstl_ownerless.t .................................   Passed    0.21 sec
        Start 833: bslstl_priorityqueue.t
794/932 Test #724: bsls_bsllock.t .....................................   Passed    6.14 sec
        Start 834: bslstl_queue.t
795/932 Test #824: bslstl_multimap.t ..................................   Passed    1.61 sec
        Start 835: bslstl_queue_cpp03.t
796/932 Test #832: bslstl_pair.t ......................................   Passed    0.27 sec
        Start 836: bslstl_randomaccessiterator.t
797/932 Test #789: bslstl_deque.2.t ...................................   Passed    3.71 sec
        Start 837: bslstl_ratio.t
798/932 Test #835: bslstl_queue_cpp03.t ...............................   Passed    0.24 sec
        Start 838: bslstl_referencewrapper.t
799/932 Test #836: bslstl_randomaccessiterator.t ......................   Passed    0.21 sec
        Start 839: bslstl_set.t
800/932 Test #819: bslstl_map.t .......................................   Passed    2.12 sec
        Start 840: bslstl_set_test.t
801/932 Test #826: bslstl_multiset.t ..................................   Passed    1.68 sec
        Start 841: bslstl_setcomparator.t
802/932 Test #837: bslstl_ratio.t .....................................   Passed    0.27 sec
        Start 842: bslstl_sharedptr.t
803/932 Test #838: bslstl_referencewrapper.t ..........................   Passed    0.35 sec
        Start 843: bslstl_sharedptrallocateinplacerep.t
804/932 Test #688: bslmt_turnstile.t ..................................   Passed    8.31 sec
        Start 844: bslstl_sharedptrallocateoutofplacerep.t
805/932 Test #834: bslstl_queue.t .....................................   Passed    0.66 sec
        Start 845: bslstl_simplepool.t
806/932 Test #841: bslstl_setcomparator.t .............................   Passed    0.32 sec
        Start 846: bslstl_stack.t
807/932 Test #821: bslstl_map_test2.t .................................   Passed    2.48 sec
        Start 847: bslstl_stdexceptutil.t
808/932 Test #842: bslstl_sharedptr.t .................................   Passed    0.54 sec
        Start 848: bslstl_string.t
809/932 Test #368: bdlmt_multiqueuethreadpool.t .......................   Passed   13.68 sec
        Start 849: bslstl_string_test.t
810/932 Test #844: bslstl_sharedptrallocateoutofplacerep.t ............   Passed    0.32 sec
        Start 850: bslstl_stringbuf.t
811/932 Test #845: bslstl_simplepool.t ................................   Passed    0.34 sec
        Start 851: bslstl_stringref.t
812/932 Test #833: bslstl_priorityqueue.t .............................   Passed    1.07 sec
        Start 852: bslstl_stringrefdata.t
813/932 Test #847: bslstl_stdexceptutil.t .............................   Passed    0.33 sec
        Start 853: bslstl_stringstream.t
814/932 Test #843: bslstl_sharedptrallocateinplacerep.t ...............   Passed    0.51 sec
        Start 854: bslstl_stringview.t
815/932 Test #852: bslstl_stringrefdata.t .............................   Passed    0.27 sec
        Start 855: bslstl_systemerror.t
816/932 Test #853: bslstl_stringstream.t ..............................   Passed    0.27 sec
        Start 856: bslstl_treeiterator.t
817/932 Test #851: bslstl_stringref.t .................................   Passed    0.38 sec
        Start 857: bslstl_treenode.t
818/932 Test #850: bslstl_stringbuf.t .................................   Passed    0.43 sec
        Start 858: bslstl_treenodepool.t
819/932 Test #855: bslstl_systemerror.t ...............................   Passed    0.19 sec
        Start 859: bslstl_typeindex.t
820/932 Test #854: bslstl_stringview.t ................................   Passed    0.48 sec
        Start 860: bslstl_unorderedmap.t
821/932 Test #856: bslstl_treeiterator.t ..............................   Passed    0.31 sec
        Start 861: bslstl_unorderedmap_test.t
822/932 Test #857: bslstl_treenode.t ..................................   Passed    0.34 sec
        Start 862: bslstl_unorderedmapkeyconfiguration.t
823/932 Test #858: bslstl_treenodepool.t ..............................   Passed    0.31 sec
        Start 863: bslstl_unorderedmultimap.t
824/932 Test #840: bslstl_set_test.t ..................................   Passed    1.49 sec
        Start 864: bslstl_unorderedmultimap_test.t
825/932 Test #859: bslstl_typeindex.t .................................   Passed    0.34 sec
        Start 865: bslstl_unorderedmultiset.t
826/932 Test #862: bslstl_unorderedmapkeyconfiguration.t ..............   Passed    0.24 sec
        Start 866: bslstl_unorderedmultiset_test.t
827/932 Test #805: bslstl_hashtable_test1.t ...........................   Passed    4.88 sec
        Start 867: bslstl_unorderedset.t
828/932 Test #658: bslmt_qlock.t ......................................   Passed   12.03 sec
        Start 868: bslstl_unorderedset_test.t
829/932 Test #759: bsls_stackaddressutil.t ............................   Passed    8.23 sec
        Start 869: bslstl_unorderedsetkeyconfiguration.t
830/932 Test #684: bslmt_timedsemaphore.t .............................   Passed   11.09 sec
        Start 870: bslstl_vector.0.t
831/932 Test #869: bslstl_unorderedsetkeyconfiguration.t ..............   Passed    0.23 sec
        Start 871: bslstl_vector.1.t
832/932 Test #870: bslstl_vector.0.t ..................................   Passed    0.24 sec
        Start 872: bslstl_vector.2.t
833/932 Test #674: bslmt_sluice.t .....................................   Passed   12.09 sec
        Start 873: bslstl_vector.3.t
834/932 Test #848: bslstl_string.t ....................................   Passed    2.92 sec
        Start 874: bslstp_alloc.t
835/932 Test #846: bslstl_stack.t .....................................   Passed    3.30 sec
        Start 875: bslstp_exalgorithm.t
836/932 Test #874: bslstp_alloc.t .....................................   Passed    0.16 sec
        Start 876: bslstp_exfunctional.t
837/932 Test #875: bslstp_exalgorithm.t ...............................   Passed    0.20 sec
        Start 877: bslstp_hash.t
838/932 Test #876: bslstp_exfunctional.t ..............................   Passed    0.20 sec
        Start 878: bslstp_hashmap.t
839/932 Test #877: bslstp_hash.t ......................................   Passed    0.12 sec
        Start 879: bslstp_hashset.t
840/932 Test #682: bslmt_throughputbenchmark.t ........................   Passed   12.61 sec
        Start 880: bslstp_hashtable.t
841/932 Test #880: bslstp_hashtable.t .................................   Passed    0.08 sec
        Start 881: bslstp_iterator.t
842/932 Test #878: bslstp_hashmap.t ...................................   Passed    0.18 sec
        Start 882: bslstp_slist.t
843/932 Test #879: bslstp_hashset.t ...................................   Passed    0.21 sec
        Start 883: bslstp_slistbase.t
844/932 Test #264: bdlcc_fixedqueue.t .................................   Passed   22.15 sec
        Start 884: bslstp_util.t
845/932 Test #881: bslstp_iterator.t ..................................   Passed    0.14 sec
        Start 885: bsltf_allocargumenttype.t
846/932 Test #882: bslstp_slist.t .....................................   Passed    0.14 sec
        Start 886: bsltf_allocbitwisemoveabletesttype.t
847/932 Test #263: bdlcc_deque.t ......................................   Passed   22.22 sec
        Start 887: bsltf_allocemplacabletesttype.t
848/932 Test #883: bslstp_slistbase.t .................................   Passed    0.08 sec
        Start 888: bsltf_alloctesttype.t
849/932 Test #884: bslstp_util.t ......................................   Passed    0.14 sec
        Start 889: bsltf_argumenttype.t
850/932 Test #885: bsltf_allocargumenttype.t ..........................   Passed    0.14 sec
        Start 890: bsltf_bitwisecopyabletesttype.t
851/932 Test #886: bsltf_allocbitwisemoveabletesttype.t ...............   Passed    0.14 sec
        Start 891: bsltf_bitwisemoveabletesttype.t
852/932 Test #888: bsltf_alloctesttype.t ..............................   Passed    0.14 sec
        Start 892: bsltf_convertiblevaluewrapper.t
853/932 Test #887: bsltf_allocemplacabletesttype.t ....................   Passed    0.25 sec
        Start 893: bsltf_degeneratefunctor.t
854/932 Test #889: bsltf_argumenttype.t ...............................   Passed    0.17 sec
        Start 894: bsltf_emplacabletesttype.t
855/932 Test #892: bsltf_convertiblevaluewrapper.t ....................   Passed    0.13 sec
        Start 895: bsltf_enumeratedtesttype.t
856/932 Test #891: bsltf_bitwisemoveabletesttype.t ....................   Passed    0.17 sec
        Start 896: bsltf_evilbooleantype.t
857/932 Test #839: bslstl_set.t .......................................   Passed    4.61 sec
        Start 897: bsltf_movablealloctesttype.t
858/932 Test #890: bsltf_bitwisecopyabletesttype.t ....................   Passed    0.21 sec
        Start 898: bsltf_movabletesttype.t
859/932 Test #893: bsltf_degeneratefunctor.t ..........................   Passed    0.11 sec
        Start 899: bsltf_moveonlyalloctesttype.t
860/932 Test #894: bsltf_emplacabletesttype.t .........................   Passed    0.13 sec
        Start 900: bsltf_movestate.t
861/932 Test #896: bsltf_evilbooleantype.t ............................   Passed    0.13 sec
        Start 901: bsltf_nonassignabletesttype.t
862/932 Test #895: bsltf_enumeratedtesttype.t .........................   Passed    0.16 sec
        Start 902: bsltf_noncopyconstructibletesttype.t
863/932 Test #898: bsltf_movabletesttype.t ............................   Passed    0.14 sec
        Start 903: bsltf_nondefaultconstructibletesttype.t
864/932 Test #897: bsltf_movablealloctesttype.t .......................   Passed    0.16 sec
        Start 904: bsltf_nonequalcomparabletesttype.t
865/932 Test #899: bsltf_moveonlyalloctesttype.t ......................   Passed    0.14 sec
        Start 905: bsltf_nonoptionalalloctesttype.t
866/932 Test #900: bsltf_movestate.t ..................................   Passed    0.11 sec
        Start 906: bsltf_nontypicaloverloadstesttype.t
867/932 Test #901: bsltf_nonassignabletesttype.t ......................   Passed    0.13 sec
        Start 907: bsltf_simpletesttype.t
868/932 Test #904: bsltf_nonequalcomparabletesttype.t .................   Passed    0.12 sec
        Start 908: bsltf_stdallocatoradaptor.t
869/932 Test #903: bsltf_nondefaultconstructibletesttype.t ............   Passed    0.14 sec
        Start 909: bsltf_stdalloctesttype.t
870/932 Test #902: bsltf_noncopyconstructibletesttype.t ...............   Passed    0.17 sec
        Start 910: bsltf_stdstatefulallocator.t
871/932 Test #906: bsltf_nontypicaloverloadstesttype.t ................   Passed    0.13 sec
        Start 911: bsltf_stdtestallocator.t
872/932 Test #905: bsltf_nonoptionalalloctesttype.t ...................   Passed    0.15 sec
        Start 912: bsltf_streamutil.t
873/932 Test #907: bsltf_simpletesttype.t .............................   Passed    0.15 sec
        Start 913: bsltf_templatetestfacility.t
874/932 Test #908: bsltf_stdallocatoradaptor.t ........................   Passed    0.12 sec
        Start 914: bsltf_testvaluesarray.t
875/932 Test #909: bsltf_stdalloctesttype.t ...........................   Passed    0.12 sec
        Start 915: bsltf_uniontesttype.t
876/932 Test #912: bsltf_streamutil.t .................................   Passed    0.09 sec
        Start 916: bsltf_wellbehavedmoveonlyalloctesttype.t
877/932 Test #910: bsltf_stdstatefulallocator.t .......................   Passed    0.14 sec
        Start 917: bslx_byteinstream.t
878/932 Test #873: bslstl_vector.3.t ..................................   Passed    2.00 sec
        Start 918: bslx_byteoutstream.t
879/932 Test #911: bsltf_stdtestallocator.t ...........................   Passed    0.14 sec
        Start 919: bslx_genericinstream.t
880/932 Test #913: bsltf_templatetestfacility.t .......................   Passed    0.11 sec
        Start 920: bslx_genericoutstream.t
881/932 Test #915: bsltf_uniontesttype.t ..............................   Passed    0.12 sec
        Start 921: bslx_instreamfunctions.t
882/932 Test #916: bsltf_wellbehavedmoveonlyalloctesttype.t ...........   Passed    0.13 sec
        Start 922: bslx_marshallingutil.t
883/932 Test #917: bslx_byteinstream.t ................................   Passed    0.16 sec
        Start 923: bslx_outstreamfunctions.t
884/932 Test #918: bslx_byteoutstream.t ...............................   Passed    0.15 sec
        Start 924: bslx_streambufinstream.t
885/932 Test #919: bslx_genericinstream.t .............................   Passed    0.16 sec
        Start 925: bslx_streambufoutstream.t
886/932 Test #921: bslx_instreamfunctions.t ...........................   Passed    0.10 sec
        Start 926: bslx_testinstreamexception.t
887/932 Test #920: bslx_genericoutstream.t ............................   Passed    0.15 sec
        Start 927: bslx_testinstream.t
888/932 Test #818: bslstl_list.2.t ....................................   Passed    7.45 sec
        Start 928: bslx_testoutstream.t
889/932 Test #914: bsltf_testvaluesarray.t ............................   Passed    0.27 sec
        Start 929: bslx_typecode.t
890/932 Test #923: bslx_outstreamfunctions.t ..........................   Passed    0.09 sec
        Start 930: bslx_versionfunctions.t
891/932 Test #922: bslx_marshallingutil.t .............................   Passed    0.14 sec
        Start 931: s_baltst_featuretestmessageutil.t
892/932 Test #925: bslx_streambufoutstream.t ..........................   Passed    0.09 sec
        Start 932: s_baltst_test.t
893/932 Test #926: bslx_testinstreamexception.t .......................   Passed    0.10 sec
894/932 Test #924: bslx_streambufinstream.t ...........................   Passed    0.13 sec
895/932 Test #928: bslx_testoutstream.t ...............................   Passed    0.13 sec
896/932 Test #927: bslx_testinstream.t ................................   Passed    0.15 sec
897/932 Test #929: bslx_typecode.t ....................................   Passed    0.11 sec
898/932 Test #930: bslx_versionfunctions.t ............................   Passed    0.09 sec
899/932 Test #931: s_baltst_featuretestmessageutil.t ..................   Passed    0.09 sec
900/932 Test #866: bslstl_unorderedmultiset_test.t ....................   Passed    3.74 sec
901/932 Test #932: s_baltst_test.t ....................................   Passed    0.08 sec
902/932 Test #868: bslstl_unorderedset_test.t .........................   Passed    2.95 sec
903/932 Test #760: bsls_stopwatch.t ...................................   Passed   11.17 sec
904/932 Test #861: bslstl_unorderedmap_test.t .........................   Passed    4.54 sec
905/932 Test #372: bdlmt_throttle.t ...................................   Passed   18.89 sec
906/932 Test #642: bslmt_condition.t ..................................   Passed   16.08 sec
907/932 Test #871: bslstl_vector.1.t ..................................   Passed    3.94 sec
908/932 Test #864: bslstl_unorderedmultimap_test.t ....................   Passed    5.52 sec
909/932 Test #872: bslstl_vector.2.t ..................................   Passed    4.27 sec
910/932 Test #849: bslstl_string_test.t ...............................   Passed    6.45 sec
911/932 Test #366: bdlmt_fixedthreadpool.t ............................   Passed   20.26 sec
912/932 Test #820: bslstl_map_test1.t .................................   Passed    9.71 sec
913/932 Test #371: bdlmt_threadpool.t .................................   Passed   20.93 sec
914/932 Test #648: bslmt_fastpostsemaphoreimpl.t ......................   Passed   17.82 sec
915/932 Test #679: bslmt_threadutil.t .................................   Passed   17.42 sec
916/932 Test #827: bslstl_multiset_test.t .............................   Passed    9.98 sec
917/932 Test #860: bslstl_unorderedmap.t ..............................   Passed    8.43 sec
918/932 Test #373: bdlmt_timereventscheduler.t ........................   Passed   22.66 sec
919/932 Test #867: bslstl_unorderedset.t ..............................   Passed    8.14 sec
920/932 Test #863: bslstl_unorderedmultimap.t .........................   Passed    8.78 sec
921/932 Test #308: bdldfp_decimalconvertutil.t ........................   Passed   25.95 sec
922/932 Test #825: bslstl_multimap_test.t .............................   Passed   12.55 sec
923/932 Test  #49: ball_fileobserver.t ................................   Passed   30.16 sec
924/932 Test #865: bslstl_unorderedmultiset.t .........................   Passed    9.70 sec
925/932 Test  #37: ball_asyncfileobserver.t ...........................   Passed   34.82 sec
926/932 Test #365: bdlmt_eventscheduler.t .............................   Passed   30.66 sec
927/932 Test  #50: ball_fileobserver2.t ...............................   Passed   36.69 sec
928/932 Test #804: bslstl_hashtable.t .................................   Passed   33.46 sec
929/932 Test #656: bslmt_once.t .......................................   Passed   42.32 sec
930/932 Test #703: bsls_atomic.t ......................................   Passed   52.84 sec
931/932 Test   #4: balb_performancemonitor.t ..........................   Passed  106.80 sec
932/932 Test #348: bdlma_concurrentpool.t .............................***Timeout 600.06 sec
[14:19:43] TEST START
[14:19:43] CASE  1: FAILURE (rc 6)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp CASE 1
di: 0	EXP: 160	objectSize: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1785): EXP == objectSize    (failed)
di: 1	EXP: 160	objectSize: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1785): EXP == objectSize    (failed)
di: 2	EXP: 160	objectSize: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1785): EXP == objectSize    (failed)
di: 3	EXP: 160	objectSize: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1785): EXP == objectSize    (failed)
di: 4	EXP: 48	objectSize: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1785): EXP == objectSize    (failed)
di: 6	EXP: 64	objectSize: 48
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1785): EXP == objectSize    (failed)
Error, non-zero test status = 6.

[14:19:43] CASE  2: FAILURE (rc 4)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp CASE 2
di: 4	oi: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1714): EXP == size    (failed)
di: 4	oi: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1714): EXP == size    (failed)
di: 6	oi: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1714): EXP == size    (failed)
di: 6	oi: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1714): EXP == size    (failed)
Error, non-zero test status = 4.

[14:19:43] CASE  3: FAILURE (rc 24)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp CASE 3
di: 0	ri: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1659): TA.numAllocations() == numAllocations + 1    (failed)
di: 0	ri: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1660): TA.lastAllocatedNumBytes() == EXP    (failed)
di: 0	ri: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1659): TA.numAllocations() == numAllocations + 1    (failed)
di: 0	ri: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1660): TA.lastAllocatedNumBytes() == EXP    (failed)
di: 0	ri: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1659): TA.numAllocations() == numAllocations + 1    (failed)
di: 0	ri: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1660): TA.lastAllocatedNumBytes() == EXP    (failed)
di: 1	ri: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1659): TA.numAllocations() == numAllocations + 1    (failed)
di: 1	ri: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1660): TA.lastAllocatedNumBytes() == EXP    (failed)
di: 1	ri: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1659): TA.numAllocations() == numAllocations + 1    (failed)
di: 1	ri: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1660): TA.lastAllocatedNumBytes() == EXP    (failed)
di: 1	ri: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1659): TA.numAllocations() == numAllocations + 1    (failed)
di: 1	ri: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1660): TA.lastAllocatedNumBytes() == EXP    (failed)
di: 2	ri: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1659): TA.numAllocations() == numAllocations + 1    (failed)
di: 2	ri: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1660): TA.lastAllocatedNumBytes() == EXP    (failed)
di: 2	ri: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1659): TA.numAllocations() == numAllocations + 1    (failed)
di: 2	ri: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1660): TA.lastAllocatedNumBytes() == EXP    (failed)
di: 2	ri: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1659): TA.numAllocations() == numAllocations + 1    (failed)
di: 2	ri: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1660): TA.lastAllocatedNumBytes() == EXP    (failed)
di: 3	ri: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1659): TA.numAllocations() == numAllocations + 1    (failed)
di: 3	ri: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1660): TA.lastAllocatedNumBytes() == EXP    (failed)
di: 3	ri: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1659): TA.numAllocations() == numAllocations + 1    (failed)
di: 3	ri: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1660): TA.lastAllocatedNumBytes() == EXP    (failed)
di: 3	ri: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1659): TA.numAllocations() == numAllocations + 1    (failed)
di: 3	ri: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1660): TA.lastAllocatedNumBytes() == EXP    (failed)
Error, non-zero test status = 24.

[14:19:43] CASE  4: FAILURE (rc 101)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp CASE 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 1	EXP_SIZE: 48	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 1	EXP_SIZE: 48	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 1	EXP_SIZE: 48	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 1	EXP_SIZE: 48	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 1	EXP_SIZE: 48	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 2	EXP_SIZE: 80	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 4	EXP_SIZE: 144	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 5	EXP_SIZE: 176	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 5	EXP_SIZE: 176	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 5	EXP_SIZE: 176	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 1	EXP_SIZE: 48	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 2	EXP_SIZE: 80	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 4	EXP_SIZE: 144	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 8	EXP_SIZE: 272	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 15	EXP_SIZE: 496	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 15	EXP_SIZE: 496	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 15	EXP_SIZE: 496	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 1	EXP_SIZE: 48	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 2	EXP_SIZE: 80	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 4	EXP_SIZE: 144	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 8	EXP_SIZE: 272	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 16	EXP_SIZE: 528	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 16	EXP_SIZE: 528	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 16	EXP_SIZE: 528	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 16	EXP_SIZE: 528	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 1	EXP_SIZE: 48	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 2	EXP_SIZE: 80	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 4	EXP_SIZE: 144	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 8	EXP_SIZE: 272	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 16	EXP_SIZE: 528	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 17	EXP_SIZE: 560	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 17	EXP_SIZE: 560	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 17	EXP_SIZE: 560	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 1	EXP_SIZE: 48	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 2	EXP_SIZE: 80	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 4	EXP_SIZE: 144	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 8	EXP_SIZE: 272	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 16	EXP_SIZE: 528	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 31	EXP_SIZE: 1008	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 31	EXP_SIZE: 1008	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 31	EXP_SIZE: 1008	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 1	EXP_SIZE: 48	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 2	EXP_SIZE: 80	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 4	EXP_SIZE: 144	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 8	EXP_SIZE: 272	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 16	EXP_SIZE: 528	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 32	EXP_SIZE: 1040	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 32	EXP_SIZE: 1040	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 32	EXP_SIZE: 1040	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 32	EXP_SIZE: 1040	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 1	EXP_SIZE: 48	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 2	EXP_SIZE: 80	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 4	EXP_SIZE: 144	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 8	EXP_SIZE: 272	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 16	EXP_SIZE: 528	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 32	EXP_SIZE: 1040	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 33	EXP_SIZE: 1072	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 33	EXP_SIZE: 1072	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1585): numAllocations == TA.numAllocations()    (failed)
blocksPerChunk: 33	EXP_SIZE: 1072	TA.lastAllocatedNumBytes(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1591): EXP_SIZE == TA.lastAllocatedNumBytes()    (failed)
Error, non-zero test status = 101.

[14:19:43] CASE  5: SUCCESS
[14:19:43] CASE  6: FAILURE (rc 101)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp CASE 6
LINE: 1392	di: 0	aj: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 8
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 10
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 11
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 12
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 13
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 14
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 15
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 16
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 17
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 18
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 19
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 21
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 22
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 23
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 24
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 25
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 26
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 27
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 28
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 29
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 30
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 31
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 33
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 34
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 35
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 36
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 37
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 38
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 39
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 40
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 41
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 42
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 43
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 44
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 45
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 46
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 47
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 48
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 49
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 50
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 51
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 52
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 53
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 54
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 55
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 56
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 57
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 58
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 59
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 61
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 62
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 63
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 64
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 65
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 66
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 67
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 68
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 69
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 70
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 71
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 72
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 73
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 74
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 75
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 76
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 77
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 78
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 79
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 80
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 81
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 82
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 83
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 84
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 85
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 86
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 87
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 88
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 89
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 90
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 91
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 92
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 93
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 94
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 95
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 96
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 97
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 98
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1392	di: 0	aj: 99
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 8
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 10
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 11
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 12
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 13
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 14
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 15
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 16
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 17
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 18
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 19
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 21
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 22
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 23
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 24
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 25
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 26
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 27
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 28
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 29
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 30
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 31
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 33
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 34
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 35
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 36
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 37
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 38
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 39
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 40
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 41
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 42
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 43
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 44
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 45
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 46
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 47
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 48
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 49
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 50
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 51
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 52
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 53
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 54
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 55
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 56
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 57
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 58
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 59
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 61
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 62
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 63
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 64
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 65
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 66
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 67
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 68
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 69
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 70
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 71
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 72
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 73
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 74
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 75
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 76
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 77
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 78
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 79
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 80
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 81
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 82
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 83
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 84
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 85
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 86
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 87
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 88
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 89
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 90
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 91
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 92
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 93
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 94
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 95
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 96
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 97
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 98
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1393	di: 1	aj: 99
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 8
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 10
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 11
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 12
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 13
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 14
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 15
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 16
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 17
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 18
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 19
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 21
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 22
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 23
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 24
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 25
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 26
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 27
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 28
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 29
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 30
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 31
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 33
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 34
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 35
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 36
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 37
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 38
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 39
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 40
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 41
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 42
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 43
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 44
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 45
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 46
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 47
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 48
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 49
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 50
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 51
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 52
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 53
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 54
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 55
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 56
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 57
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 58
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 59
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 61
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 62
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 63
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 64
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 65
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 66
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 67
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 68
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 69
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 70
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 71
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 72
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 73
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 74
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 75
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 76
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 77
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 78
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 79
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 80
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 81
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 82
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 83
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 84
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 85
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 86
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 87
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 88
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 89
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 90
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 91
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 92
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 93
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 94
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 95
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 96
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 97
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 98
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1394	di: 2	aj: 99
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 8
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 10
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 11
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 12
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 13
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 14
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 15
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 16
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 17
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 18
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 19
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 21
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 22
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 23
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 24
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 25
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 26
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 27
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 28
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 29
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 30
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 31
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 33
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 34
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 35
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 36
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 37
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 38
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 39
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 40
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 41
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 42
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 43
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 44
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 45
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 46
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 47
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 48
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 49
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 50
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 51
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 52
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 53
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 54
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 55
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 56
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 57
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 58
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 59
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 61
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 62
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 63
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 64
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 65
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 66
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 67
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 68
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 69
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 70
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 71
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 72
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 73
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 74
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 75
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 76
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 77
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 78
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 79
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 80
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 81
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 82
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 83
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 84
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 85
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 86
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 87
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 88
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 89
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 90
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 91
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 92
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 93
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 94
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 95
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 96
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 97
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 98
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1395	di: 3	aj: 99
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 8
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 10
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 11
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 12
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 13
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 14
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 15
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 16
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 17
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 18
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 19
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 21
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 22
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 23
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 24
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 25
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 26
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 27
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 28
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 29
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 30
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 31
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 33
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 34
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 35
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 36
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 37
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 38
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 39
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 40
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 41
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 42
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 43
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 44
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 45
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 46
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 47
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 48
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 49
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 50
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 51
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 52
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 53
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 54
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 55
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 56
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 57
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 58
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 59
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 61
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 62
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 63
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 64
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 65
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 66
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 67
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 68
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 69
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 70
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 71
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 72
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 73
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 74
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 75
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 76
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 77
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 78
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 79
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 80
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 81
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 82
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 83
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 84
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 85
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 86
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 87
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 88
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 89
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 90
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 91
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 92
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 93
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 94
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 95
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 96
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 97
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 98
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1396	di: 4	aj: 99
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 8
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 10
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 11
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 12
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 13
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 14
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 15
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 16
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 17
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 18
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 19
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 21
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 22
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 23
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 24
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 25
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 26
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 27
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 28
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 29
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 30
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 31
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 33
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 34
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 35
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 36
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 37
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 38
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 39
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 40
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 41
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 42
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 43
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 44
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 45
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 46
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 47
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 48
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 49
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 50
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 51
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 52
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 53
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 54
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 55
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 56
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 57
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 58
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 59
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 61
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 62
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 63
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 64
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 65
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 66
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 67
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 68
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 69
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 70
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 71
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 72
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 73
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 74
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 75
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 76
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 77
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 78
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 79
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 80
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 81
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 82
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 83
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 84
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 85
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 86
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 87
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 88
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 89
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 90
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 91
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 92
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 93
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 94
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 95
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 96
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 97
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 98
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1397	di: 5	aj: 99
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 8
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 10
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 11
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 12
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 13
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 14
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 15
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 16
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 17
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 18
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 19
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 21
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 22
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 23
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 24
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 25
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 26
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 27
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 28
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 29
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 30
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 31
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 33
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 34
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 35
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 36
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 37
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 38
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 39
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 40
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 41
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 42
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 43
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 44
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 45
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 46
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 47
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 48
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 49
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 50
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 51
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 52
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 53
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 54
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 55
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 56
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 57
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 58
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 59
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 61
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 62
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 63
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 64
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 65
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 66
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 67
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 68
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 69
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 70
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 71
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 72
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 73
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 74
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 75
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 76
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 77
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 78
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 79
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 80
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 81
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 82
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 83
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 84
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 85
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 86
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 87
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 88
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 89
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 90
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 91
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 92
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 93
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 94
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 95
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 96
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 97
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 98
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1398	di: 6	aj: 99
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 8
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 10
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 11
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 12
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 13
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 14
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 15
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 16
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 17
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 18
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 19
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 21
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 22
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 23
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 24
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 25
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 26
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 27
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 28
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 29
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 30
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 31
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 33
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 34
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 35
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 36
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 37
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 38
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 39
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 40
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 41
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 42
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 43
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 44
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 45
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 46
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 47
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 48
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 49
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 50
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 51
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 52
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 53
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 54
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 55
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 56
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 57
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 58
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 59
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 61
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 62
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 63
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 64
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 65
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 66
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 67
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 68
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 69
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 70
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 71
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 72
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 73
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 74
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 75
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 76
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 77
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 78
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 79
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 80
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 81
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 82
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 83
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 84
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 85
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 86
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 87
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 88
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 89
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 90
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 91
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 92
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 93
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 94
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 95
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 96
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 97
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 98
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1399	di: 7	aj: 99
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 8
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 10
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 11
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 12
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 13
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 14
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 15
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 16
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 17
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 18
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 19
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 21
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 22
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 23
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 24
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 25
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 26
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 27
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 28
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 29
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 30
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 31
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 33
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 34
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 35
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 36
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 37
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 38
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 39
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 40
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 41
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 42
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 43
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 44
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 45
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 46
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 47
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 48
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 49
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 50
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 51
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 52
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 53
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 54
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 55
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 56
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 57
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 58
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 59
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 61
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 62
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 63
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 64
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 65
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 66
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 67
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 68
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 69
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 70
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 71
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 72
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 73
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 74
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 75
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 76
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 77
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 78
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 79
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 80
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 81
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 82
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 83
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 84
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 85
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 86
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 87
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 88
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 89
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 90
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 91
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 92
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 93
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 94
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 95
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 96
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 97
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 98
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1400	di: 8	aj: 99
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 2
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 3
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 8
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 10
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 11
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 12
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 13
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 14
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 15
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 16
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 17
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 18
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 19
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 21
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 22
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 23
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 24
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 25
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 26
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 27
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 28
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 29
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 30
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 31
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 32
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 33
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 34
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 35
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 36
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 37
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 38
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 39
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 40
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 41
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 42
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 43
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 44
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 45
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 46
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 47
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 48
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 49
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 50
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 51
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 52
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 53
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 54
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 55
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 56
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 57
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 58
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 59
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 61
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 62
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 63
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 64
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 65
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 66
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 67
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 68
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 69
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 70
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 71
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 72
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 73
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 74
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 75
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 76
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 77
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 78
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 79
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 80
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 81
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 82
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 83
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 84
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 85
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 86
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 87
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 88
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 89
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 90
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 91
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 92
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 93
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 94
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 95
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 96
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 97
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 98
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
LINE: 1401	di: 9	aj: 99
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1435): p[aj] == mX.allocate()    (failed)
Error, non-zero test status = 101.

[14:19:43] CASE  8: SUCCESS
[14:19:43] CASE  7: SUCCESS
[14:19:43] CASE  9: FAILURE (rc -11)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp CASE 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1083): A.numAllocations() == 1    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1088): A.numAllocations() == 1    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1090): A.numAllocations() == 1    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1103): A.numAllocations() == 2    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1108): A.numAllocations() == 2    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1110): A.numAllocations() == 2    (failed)

[14:19:43] CASE 11: SUCCESS
[14:19:43] CASE 12: SUCCESS
[14:19:43] CASE 13: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp CASE 13
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(858): &sa == X.allocator()    (failed)
Error, non-zero test status = 1.

[14:19:43] CASE 14: SUCCESS
[14:19:44] CASE 15: SUCCESS
[14:19:44] CASE 16: SUCCESS


98% tests passed, 18 tests failed out of 932

Total Test time (real) = 605.95 sec

The following tests FAILED:
	 35 - baljsn_tokenizer.t (Failed)
	 73 - ball_recordstringformatter.t (Failed)
	121 - balst_stacktraceutil.t (Failed)
	123 - baltzo_defaultzoneinfocache.t (Failed)
	270 - bdlcc_sharedobjectpool.t (Failed)
	337 - bdlma_aligningallocator.t (Failed)
	340 - bdlma_bufferedsequentialallocator.t (Failed)
	341 - bdlma_bufferedsequentialpool.t (Failed)
	343 - bdlma_buffermanager.t (Failed)
	348 - bdlma_concurrentpool.t (Timeout)
	349 - bdlma_concurrentpoolallocator.t (Failed)
	357 - bdlma_localsequentialallocator.t (Failed)
	363 - bdlma_sequentialallocator.t (Failed)
	364 - bdlma_sequentialpool.t (Failed)
	377 - bdls_filesystemutil.t (Failed)
	474 - bslalg_numericformatterutil.t (Failed)
	609 - bslmf_istransparentpredicate.t (Failed)
	797 - bslstl_function_invokerutil.t (Failed)
Errors while running CTest
```