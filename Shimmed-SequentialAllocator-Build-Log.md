```console
+ cmake_build.py build
[224/1330] Linking CXX static library libbslscm.a
$BDE/groups/bsl/bsls/bsls_outputredirector.cpp:305:49: warning: result of comparison 'unsigned long' > 18446744073709551615 is always false [-Wtautological-type-limit-compare]
    if (static_cast<unsigned long>(incremented) >
        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^
1 warning generated.
[353/1330] Linking CXX static library libbsla.a
$BDE/groups/bsl/bsls/bsls_timeinterval.cpp:50:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::bsls::TimeInterval::(anonymous enum at $BDE/groups/bsl/bsls/bsls_timeinterval.h:258:5)' [-Wenum-float-conversion]
             (static_cast<double>(d_seconds) - seconds) * k_NANOSECS_PER_SEC;
             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~~~~~~~~
$BDE/groups/bsl/bsls/bsls_timeinterval.cpp:69:59: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::bsls::TimeInterval::(anonymous enum at $BDE/groups/bsl/bsls/bsls_timeinterval.h:258:5)' [-Wenum-float-conversion]
               (seconds - static_cast<double>(d_seconds)) * k_NANOSECS_PER_SEC;
               ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~~~~~~~~
2 warnings generated.
[362/1330] Linking CXX static library libbsls.a
[466/1330] Linking CXX static library libbslh.a
[467/1330] Linking CXX static library libbslmf.a
[523/1330] Linking CXX static library libbslma.a
[566/1330] Linking CXX static library libbsltf.a
[588/1330] Linking C static library libinteldfp.a
[616/1330] Linking CXX static library libbslalg.a
$BDE/groups/bsl/bslx/bslx_testinstream.cpp:27:18: warning: unused variable 'k_SIZEOF_VERSION' [-Wunused-const-variable]
static const int k_SIZEOF_VERSION = Util::k_SIZEOF_INT8;   // size of version
                 ^
1 warning generated.
[818/1330] Linking CXX static library libbslstp.a
[825/1330] Linking CXX static library libbdlscm.a
$BDE/groups/bsl/bslmt/bslmt_turnstile.cpp:38:61: warning: arithmetic between enumeration type 'BloombergLP::(anonymous namespace)::(anonymous enum at $BDE/groups/bsl/bslmt/bslmt_turnstile.cpp:17:1)' and floating-point type 'double' [-Wenum-float-conversion]
    d_interval  = static_cast<Int64>(k_MICROSECS_PER_SECOND / rate);
                                     ~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~
1 warning generated.
[860/1330] Linking CXX static library libbdlf.a
[865/1330] Linking CXX static library libbslim.a
[868/1330] Linking CXX static library libbslstl.a
[869/1330] Linking CXX static library libbsl.a
[871/1330] Linking C static library libpcre2.a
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
[1284/1330] Linking CXX static library libbdl.a
[1287/1330] Linking CXX static library libbbl.a
[1288/1330] Linking CXX static library libs_baltst.a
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
[1330/1330] Linking CXX static library libbal.a
```