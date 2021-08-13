```console
+ cmake_build.py build
[227/1330] Linking CXX static library libbslscm.a
$BDE/groups/bsl/bsls/bsls_outputredirector.cpp:305:49: warning: result of comparison 'unsigned long' > 18446744073709551615 is always false [-Wtautological-type-limit-compare]
    if (static_cast<unsigned long>(incremented) >
        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^
1 warning generated.
[351/1330] Linking CXX static library libbsla.a
$BDE/groups/bsl/bsls/bsls_timeinterval.cpp:50:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::bsls::TimeInterval::(anonymous enum at $BDE/groups/bsl/bsls/bsls_timeinterval.h:258:5)' [-Wenum-float-conversion]
             (static_cast<double>(d_seconds) - seconds) * k_NANOSECS_PER_SEC;
             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~~~~~~~~
$BDE/groups/bsl/bsls/bsls_timeinterval.cpp:69:59: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::bsls::TimeInterval::(anonymous enum at $BDE/groups/bsl/bsls/bsls_timeinterval.h:258:5)' [-Wenum-float-conversion]
               (seconds - static_cast<double>(d_seconds)) * k_NANOSECS_PER_SEC;
               ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~~~~~~~~
2 warnings generated.
[362/1330] Linking CXX static library libbsls.a
[465/1330] Linking CXX static library libbslh.a
[467/1330] Linking CXX static library libbslmf.a
[523/1330] Linking CXX static library libbslma.a
[566/1330] Linking CXX static library libbsltf.a
[590/1330] Linking C static library libinteldfp.a
[616/1330] Linking CXX static library libbslalg.a
$BDE/groups/bsl/bslx/bslx_testinstream.cpp:27:18: warning: unused variable 'k_SIZEOF_VERSION' [-Wunused-const-variable]
static const int k_SIZEOF_VERSION = Util::k_SIZEOF_INT8;   // size of version
                 ^
1 warning generated.
[816/1330] Linking CXX static library libbslstp.a
[825/1330] Linking CXX static library libbdlscm.a
$BDE/groups/bsl/bslmt/bslmt_turnstile.cpp:38:61: warning: arithmetic between enumeration type 'BloombergLP::(anonymous namespace)::(anonymous enum at $BDE/groups/bsl/bslmt/bslmt_turnstile.cpp:17:1)' and floating-point type 'double' [-Wenum-float-conversion]
    d_interval  = static_cast<Int64>(k_MICROSECS_PER_SECOND / rate);
                                     ~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~
1 warning generated.
[861/1330] Linking CXX static library libbdlf.a
[865/1330] Linking CXX static library libbslim.a
[868/1330] Linking CXX static library libbslstl.a
[869/1330] Linking CXX static library libbsl.a
[871/1330] Linking C static library libpcre2.a
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentmultipool.cpp:15:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.cpp:10:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpoolallocator.cpp:10:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlbb/bdlbb_pooledblobbufferfactory.cpp:10:
In file included from $BDE/groups/bdl/bdlbb/bdlbb_pooledblobbufferfactory.h:53:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlcc/bdlcc_multipriorityqueue.cpp:10:
In file included from $BDE/groups/bdl/bdlcc/bdlcc_multipriorityqueue.h:408:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balb/balb_performancemonitor.cpp:10:
In file included from $BDE/groups/bal/balb/balb_performancemonitor.h:171:
In file included from $BDE/groups/bdl/bdlmt/bdlmt_timereventscheduler.h:317:
In file included from $BDE/groups/bdl/bdlcc/bdlcc_timequeue.h:602:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlcc/bdlcc_timequeue.cpp:10:
In file included from $BDE/groups/bdl/bdlcc/bdlcc_timequeue.h:602:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/balm/balm_metrics.cpp:10:
In file included from $BDE/groups/bal/balm/balm_metrics.h:513:
$BDE/groups/bal/balm/balm_stopwatchscopedguard.h:420:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::balm::StopwatchScopedGuard::Units' [-Wenum-float-conversion]
        d_collector_p->update(d_stopwatch.elapsedTime() * d_timeUnits);
                              ~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~
1 warning generated.
In file included from $BDE/groups/bal/balm/balm_configurationutil.cpp:18:
In file included from $BDE/groups/bal/balm/balm_metrics.h:513:
$BDE/groups/bal/balm/balm_stopwatchscopedguard.h:420:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::balm::StopwatchScopedGuard::Units' [-Wenum-float-conversion]
        d_collector_p->update(d_stopwatch.elapsedTime() * d_timeUnits);
                              ~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~
1 warning generated.
In file included from $BDE/groups/bal/balm/balm_stopwatchscopedguard.cpp:10:
$BDE/groups/bal/balm/balm_stopwatchscopedguard.h:420:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::balm::StopwatchScopedGuard::Units' [-Wenum-float-conversion]
        d_collector_p->update(d_stopwatch.elapsedTime() * d_timeUnits);
                              ~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~
1 warning generated.
In file included from $BDE/groups/bal/balm/balm_publicationscheduler.cpp:10:
In file included from $BDE/groups/bal/balm/balm_publicationscheduler.h:143:
In file included from $BDE/groups/bdl/bdlmt/bdlmt_timereventscheduler.h:317:
In file included from $BDE/groups/bdl/bdlcc/bdlcc_timequeue.h:602:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlmt/bdlmt_multiprioritythreadpool.cpp:10:
In file included from $BDE/groups/bdl/bdlmt/bdlmt_multiprioritythreadpool.h:393:
In file included from $BDE/groups/bdl/bdlcc/bdlcc_multipriorityqueue.h:408:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bdl/bdlmt/bdlmt_timereventscheduler.cpp:10:
In file included from $BDE/groups/bdl/bdlmt/bdlmt_timereventscheduler.h:317:
In file included from $BDE/groups/bdl/bdlcc/bdlcc_timequeue.h:602:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
[1283/1330] Linking CXX static library libbdl.a
[1286/1330] Linking CXX static library libbbl.a
[1289/1330] Linking CXX static library libs_baltst.a
In file included from $BDE/groups/bal/ball/ball_attributecontext.cpp:16:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_administration.cpp:9:
In file included from $BDE/groups/bal/ball/ball_loggermanager.h:900:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_logthrottle.cpp:2:
In file included from $BDE/groups/bal/ball/ball_logthrottle.h:602:
In file included from $BDE/groups/bal/ball/ball_log.h:930:
In file included from $BDE/groups/bal/ball/ball_loggermanager.h:900:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_log.cpp:10:
In file included from $BDE/groups/bal/ball/ball_log.h:930:
In file included from $BDE/groups/bal/ball/ball_loggermanager.h:900:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_loggerfunctorpayloads.cpp:8:
In file included from $BDE/groups/bal/ball/ball_loggermanager.h:900:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_fileobserver.cpp:8:
In file included from $BDE/groups/bal/ball/ball_log.h:930:
In file included from $BDE/groups/bal/ball/ball_loggermanager.h:900:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_loggercategoryutil.cpp:16:
In file included from $BDE/groups/bal/ball/ball_loggermanager.h:900:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_asyncfileobserver.cpp:7:
In file included from $BDE/groups/bal/ball/ball_log.h:930:
In file included from $BDE/groups/bal/ball/ball_loggermanager.h:900:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_fileobserver2.cpp:13:
In file included from $BDE/groups/bal/ball/ball_log.h:930:
In file included from $BDE/groups/bal/ball/ball_loggermanager.h:900:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from $BDE/groups/bal/ball/ball_recordjsonformatter.cpp:2:
$BDE/groups/bal/ball/ball_recordjsonformatter.h:546:9: warning: unused variable 'rc' [-Wunused-variable]
    int rc = setFormat(d_formatSpec);
        ^
$BDE/groups/bal/ball/ball_recordjsonformatter.h:573:13: warning: unused variable 'rc' [-Wunused-variable]
        int rc = setFormat(d_formatSpec);
            ^
$BDE/groups/bal/ball/ball_recordjsonformatter.h:592:17: warning: unused variable 'rc' [-Wunused-variable]
            int rc = setFormat(MoveUtil::access(rhs).d_formatSpec);
                ^
$BDE/groups/bal/ball/ball_recordjsonformatter.cpp:1303:50: warning: unused parameter 'v' [-Wunused-parameter]
int AttributesFormatter::parse(bdld::DatumMapRef v)
                                                 ^
$BDE/groups/bal/ball/ball_recordjsonformatter.cpp:1460:9: warning: unused variable 'rc' [-Wunused-variable]
    int rc = setFormat(k_DEFAULT_FORMAT_SPEC);
        ^
$BDE/groups/bal/ball/ball_recordjsonformatter.cpp:1499:13: warning: unused variable 'rc' [-Wunused-variable]
        int rc = setFormat(rhs.d_formatSpec);
            ^
6 warnings generated.
In file included from $BDE/groups/bal/ball/ball_loggermanager.cpp:2:
In file included from $BDE/groups/bal/ball/ball_loggermanager.h:900:
In file included from $BDE/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from $CHEAPX/shim_concurrentpool.hpp:9:
In file included from $CHEAPX/simpool.hpp:6:
$CHEAPX/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
[1330/1330] Linking CXX static library libbal.a
```