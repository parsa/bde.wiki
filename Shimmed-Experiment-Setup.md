```python
import os
import shutil
import subprocess
from pathlib import Path
from IPython.display import display, Markdown
```


```python
if not Path("bde-config.h").is_file():
    os.chdir("..")
    assert Path("bde-config.h").is_file(), "bde-config.h not found"
```


```python
for group_dir in ("bdlma", "bslma", "bslstl"):
    modded_group_dir = Path(group_dir)
    orig_group_dir = Path("bde/groups/")

    for modded_file in modded_group_dir.iterdir():
        orig_file = orig_group_dir / modded_file.parent.name[:3] / modded_file
        assert orig_file.is_file(), f"{orig_file} is not a file"
        display(Markdown(f"* Does `{modded_file.name}` exist? {orig_file.is_file()}"))
```


* Does `bdlma_bufferedsequentialallocator.h` exist? True



* Does `bdlma_buffermanager.cpp` exist? True



* Does `bdlma_concurrentpool.h` exist? True



* Does `bdlma_concurrentpool.cpp` exist? True



* Does `bdlma_buffermanager.h` exist? True



* Does `bdlma_bufferedsequentialallocator.cpp` exist? True



* Does `bslma_sequentialallocator.h` exist? True



* Does `bslstl_simplepool.h` exist? True



```python
subprocess.run(["git", "status"], cwd="bde", text=True)
```

    On branch cheap_experimental
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git restore <file>..." to discard changes in working directory)
    	modified:   groups/bsl/bslmf/bslmf_functionpointertraits_cpp03.h
    	modified:   groups/bsl/bslmf/bslmf_invokeresult_cpp03.h
    	modified:   groups/bsl/bslmf/bslmf_nthparameter_cpp03.h
    	modified:   groups/bsl/bslstl/bslstl_function_cpp03.h
    	modified:   groups/bsl/bslstl/bslstl_function_invokerutil_cpp03.h
    
    no changes added to commit (use "git add" and/or "git commit -a")





    CompletedProcess(args=['git', 'status'], returncode=0)




```python
display(Markdown(f"### Copy modded files to `bde/groups/`"))
for group_dir in ("bdlma", "bslma", "bslstl"):
    modded_group_dir = Path(group_dir)
    orig_group_dir = Path("bde/groups/")

    for modded_file in modded_group_dir.iterdir():
        orig_file = orig_group_dir / modded_file.parent.name[:3] / modded_file
        display(Markdown(f"  * Copy `{modded_file.name}` to `{orig_file.parent}`"))
        shutil.copy2(modded_file, orig_file)
```


### Copy modded files to `bde/groups/`



  * Copy `bdlma_bufferedsequentialallocator.h` to `bde/groups/bdl/bdlma`



  * Copy `bdlma_buffermanager.cpp` to `bde/groups/bdl/bdlma`



  * Copy `bdlma_concurrentpool.h` to `bde/groups/bdl/bdlma`



  * Copy `bdlma_concurrentpool.cpp` to `bde/groups/bdl/bdlma`



  * Copy `bdlma_buffermanager.h` to `bde/groups/bdl/bdlma`



  * Copy `bdlma_bufferedsequentialallocator.cpp` to `bde/groups/bdl/bdlma`



  * Copy `bslma_sequentialallocator.h` to `bde/groups/bsl/bslma`



  * Copy `bslstl_simplepool.h` to `bde/groups/bsl/bslstl`



```python
git_status_output = subprocess.check_output(
    ["git", "status", "--short"], cwd="bde", text=True
)
modded_files = [
    Path(l[1].strip())
    for l in (l.strip().split() for l in git_status_output.splitlines())
]
display(Markdown("### Modded files"))
for modded_file in modded_files:
    display(Markdown(f"* {modded_file.name}"))
display(Markdown("### C++03 files"))
modded_03_files = [f for f in modded_files if "cpp03" in f.name]
if len(modded_03_files) > 1:
    for f in modded_03_files:
        display(Markdown(f"* {f.name}"))

    for f in modded_03_files:
        git_reset_output = subprocess.check_output(
            ["git", "checkout", "--", f.as_posix()], cwd="bde", text=True
        )
    print(git_reset_output)
else:
    display(Markdown("* No C++03 files to reset"))
```


### Modded files



* bslmf_functionpointertraits_cpp03.h



* bslmf_invokeresult_cpp03.h



* bslmf_nthparameter_cpp03.h



* bslstl_function_cpp03.h



* bslstl_function_invokerutil_cpp03.h



### C++03 files



* bslmf_functionpointertraits_cpp03.h



* bslmf_invokeresult_cpp03.h



* bslmf_nthparameter_cpp03.h



* bslstl_function_cpp03.h



* bslstl_function_invokerutil_cpp03.h


    



```python
subprocess.run(["git", "status"], cwd="bde", text=True)
```

    On branch cheap_experimental
    nothing to commit, working tree clean





    CompletedProcess(args=['git', 'status'], returncode=0)




```python
bde_tools = Path("bde-tools/bin").resolve()
assert bde_tools.is_dir(), f"{bde_tools} is not a directory"
if not shutil.which("cmake_build.py"):
    display(Markdown("### Add `bde-tools` to `PATH`"))
    os.environ["PATH"] = bde_tools.as_posix() + os.pathsep + os.environ["PATH"]
```


### Add `bde-tools` to `PATH`



```python
display(Markdown("### Prune `PATH`"))
seen = set()
seen_add = seen.add
os.environ["PATH"] = os.pathsep.join(
    p
    for p in os.environ["PATH"].split(os.pathsep)
    if os.path.isdir(p) and not (p in seen or seen_add(p))
)
```


### Prune `PATH`



```python
display(Markdown("### BDE Environment Variables"))
exported_vars_output = subprocess.check_output(
    [
        "bde_build_env.py",
        "--build-dir=_build",
        "--build-type=Release",
        "--compiler=clang-12",
    ],
    cwd="bde",
    text=True,
).splitlines()
exported_vars = {
    l[0]: l[1].strip('"')
    for l in (l.split(maxsplit=1)[1].split("=", 1) for l in exported_vars_output)
}
exported_vars = exported_vars | {
    "CXXFLAGS": "-I/home/parsa/experiments/allocators-tsbm"
}
display(Markdown(f"```{exported_vars}```"))
```


### BDE Environment Variables


    Using compiler: clang-12.0.0
    Using ufid: opt_exc_mt_64_cpp17
    Using install directory: /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_install



```{'BDE_CMAKE_UPLID': 'unix-linux-x86_64-4.18.0-clang-12.0.0', 'BDE_CMAKE_UFID': 'opt_exc_mt_64_cpp17', 'BDE_CMAKE_BUILD_DIR': '_build', 'CXX': '/opt/apps/llvm/12.0.0/bin/clang++', 'CC': '/opt/apps/llvm/12.0.0/bin/clang', 'BDE_CMAKE_TOOLCHAIN': 'toolchains/linux/clang-default', 'BDE_CMAKE_INSTALL_DIR': '/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_install', 'CXXFLAGS': '-I/home/parsa/experiments/allocators-tsbm'}```



```python
display(Markdown("### Configure BDE (SLURM - Medusa)"))
subprocess.run(
    [
        "srun", "-p", "medusa",
        "cmake_build.py", "configure",
    ],
    cwd="bde",
    text=True,
    env=dict(os.environ | exported_vars),
)
```


### Configure BDE (SLURM - Medusa)


    Configuration cmd:
    cmake /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde -G Ninja -DCMAKE_MODULE_PATH:PATH=/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde-tools/cmake -DUFID:STRING=opt_exc_mt_64_cpp17 -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DBDE_LOG_LEVEL=QUIET -DBUILD_BITNESS=64 -DBDE_USE_WAFSTYLEOUT=OFF -DBDE_CPP11_VERIFY_NO_CHANGE=OFF -DCMAKE_INSTALL_PREFIX=/opt/bb -DCMAKE_INSTALL_LIBDIR=lib64 -DBDE_TEST_REGEX:STRING= -DCMAKE_TOOLCHAIN_FILE=/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde-tools/cmake/toolchains/linux/clang-default.cmake -DCMAKE_PREFIX_PATH:PATH=///opt/bb
    -- The C compiler identification is Clang 12.0.0
    -- The CXX compiler identification is Clang 12.0.0
    -- Detecting C compiler ABI info
    -- Detecting C compiler ABI info - done
    -- Check for working C compiler: /opt/apps/llvm/12.0.0/bin/clang - skipped
    -- Detecting C compile features
    -- Detecting C compile features - done
    -- Detecting CXX compiler ABI info
    -- Detecting CXX compiler ABI info - done
    -- Check for working CXX compiler: /opt/apps/llvm/12.0.0/bin/clang++ - skipped
    -- Detecting CXX compile features
    -- Detecting CXX compile features - done
    -- Found PkgConfig: /usr/bin/pkg-config (found version "1.4.2") 
    -- Found Perl: /usr/bin/perl (found version "5.26.3") 
    -- Found sim_cpp11_features.pl in /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde-tools/contrib/sim_cpp11/sim_cpp11_features.pl
    -- Found PythonInterp: /home/parsa/.local/bin/python (found version "3.9.6") 
    -- Looking for pthread.h
    -- Looking for pthread.h - found
    -- Performing Test CMAKE_HAVE_LIBC_PTHREAD
    -- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Failed
    -- Looking for pthread_create in pthreads
    -- Looking for pthread_create in pthreads - not found
    -- Looking for pthread_create in pthread
    -- Looking for pthread_create in pthread - found
    -- Found Threads: TRUE  
    -- Configuring done
    -- Generating done
    -- Build files have been written to: /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_build





    CompletedProcess(args=['srun', '-p', 'medusa', 'cmake_build.py', 'configure'], returncode=0)



* In: `cheap/experimental/bde/groups/bsl/bslstl/bslstl_simplepool.h`
```cpp
#if BDE_USE_ORIGINAL_SIMPLEPOOL
template <typename... Args>
using SimplePool = SimplePool_REAL<Args...>;
#else
template <typename... Args>
using SimplePool = ShimSimplePool<Args...>;
#endif
```


```python
display(Markdown("### Build BDE Core (SLURM - Medusa)"))
build_proc = subprocess.run(
    [
        "srun", "-p", "medusa",
        "cmake_build.py", "build",
    ],
    cwd="bde",
    text=True,
    env=dict(os.environ | exported_vars),
    capture_output=True,
)
display(Markdown(f"Return code: {build_proc.returncode}"))
build_output_lines = build_proc.stdout.splitlines()
build_output_lines = [l for l in build_output_lines if not "] Building" in l and not "/Carp.pm" in l and not "/sim_cpp11_features.pl" in l and not "] Generating" in l]
build_output = "\n".join(build_output_lines)
display(Markdown(f"```console\n{build_output}\n```"))
Path('bde.wiki/Build.log').write_text(build_output)
```


### Build BDE Core (SLURM - Medusa)



Return code: 0



```console
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_bid.c:438:61: warning: implicit conversion from 'long long' to 'UX_SIGN_TYPE' (aka 'int') changes value from 2147483648 to -2147483648 [-Wconstant-conversion]
        UX_SET_SIGN_EXP_MSD( &unpacked_y, order == LT ? 0 : UX_SIGN_BIT,
        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:126:37: note: expanded from macro 'UX_SIGN_BIT'
#define UX_SIGN_BIT           ((WORD) 1 << 31)
                                        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:142:52: note: expanded from macro 'UX_SET_SIGN_EXP_MSD'
#define UX_SET_SIGN_EXP_MSD(p,s,e,m)    ( P_UX_SIGN(p,s),       \
                                          ~~~~~~~~~~~~^~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:114:55: note: expanded from macro 'P_UX_SIGN'
#define P_UX_SIGN(x,v)             ((((UX_FLOAT*)(x))->sign)=(v))
                                                            ~ ^
1 warning generated.
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_erf.c:316:34: warning: implicit conversion from 'long long' to 'UX_SIGN_TYPE' (aka 'int') changes value from 2147483648 to -2147483648 [-Wconstant-conversion]
             P_UX_SIGN( &tmp[1], UX_SIGN_BIT);
             ~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:126:37: note: expanded from macro 'UX_SIGN_BIT'
#define UX_SIGN_BIT           ((WORD) 1 << 31)
                                        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:114:55: note: expanded from macro 'P_UX_SIGN'
#define P_UX_SIGN(x,v)             ((((UX_FLOAT*)(x))->sign)=(v))
                                                            ~ ^
1 warning generated.
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_inv_trig.c:657:34: warning: implicit conversion from 'long long' to 'UX_SIGN_TYPE' (aka 'int') changes value from 2147483648 to -2147483648 [-Wconstant-conversion]
     P_UX_SIGN( unpacked_result, G_T_FROM_ASIN_MAP(index));
     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_inv_trig.c:571:41: note: expanded from macro 'G_T_FROM_ASIN_MAP'
#define G_T_FROM_ASIN_MAP(m)    ((m & 8) ? UX_SIGN_BIT : 0 )
                                           ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:126:37: note: expanded from macro 'UX_SIGN_BIT'
#define UX_SIGN_BIT           ((WORD) 1 << 31)
                                        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:114:55: note: expanded from macro 'P_UX_SIGN'
#define P_UX_SIGN(x,v)             ((((UX_FLOAT*)(x))->sign)=(v))
                                                            ~ ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_inv_trig.c:667:34: warning: implicit conversion from 'long long' to 'UX_SIGN_TYPE' (aka 'int') changes value from 2147483648 to -2147483648 [-Wconstant-conversion]
     P_UX_SIGN( unpacked_result, G_S_FROM_ASIN_MAP(index) );
     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_inv_trig.c:570:41: note: expanded from macro 'G_S_FROM_ASIN_MAP'
#define G_S_FROM_ASIN_MAP(m)    ((m & 4) ? UX_SIGN_BIT : 0 )
                                           ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:126:37: note: expanded from macro 'UX_SIGN_BIT'
#define UX_SIGN_BIT           ((WORD) 1 << 31)
                                        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:114:55: note: expanded from macro 'P_UX_SIGN'
#define P_UX_SIGN(x,v)             ((((UX_FLOAT*)(x))->sign)=(v))
                                                            ~ ^
2 warnings generated.
[219/1330] Linking CXX static library libbslscm.a
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_pow.c:478:20: warning: implicit conversion from 'long long' to 'UX_SIGN_TYPE' (aka 'int') changes value from 2147483648 to -2147483648 [-Wconstant-conversion]
            sign = UX_SIGN_BIT;
                 ~ ^~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:126:37: note: expanded from macro 'UX_SIGN_BIT'
#define UX_SIGN_BIT           ((WORD) 1 << 31)
                               ~~~~~~~~~^~~~~
1 warning generated.
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_bessel.c:696:44: warning: implicit conversion from 'long long' to 'UX_SIGN_TYPE' (aka 'int') changes value from 2147483648 to -2147483648 [-Wconstant-conversion]
        UX_OVERFLOW_EXPONENT == exponent ? UX_SIGN_BIT : 0,
        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:126:37: note: expanded from macro 'UX_SIGN_BIT'
#define UX_SIGN_BIT           ((WORD) 1 << 31)
                                        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:142:52: note: expanded from macro 'UX_SET_SIGN_EXP_MSD'
#define UX_SET_SIGN_EXP_MSD(p,s,e,m)    ( P_UX_SIGN(p,s),       \
                                          ~~~~~~~~~~~~^~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:114:55: note: expanded from macro 'P_UX_SIGN'
#define P_UX_SIGN(x,v)             ((((UX_FLOAT*)(x))->sign)=(v))
                                                            ~ ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_bessel.c:1131:19: warning: implicit conversion from 'long long' to 'UX_SIGN_TYPE' (aka 'int') changes value from 2147483648 to -2147483648 [-Wconstant-conversion]
    sign_toggle = UX_SIGN_BIT;
                ~ ^~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:126:37: note: expanded from macro 'UX_SIGN_BIT'
#define UX_SIGN_BIT           ((WORD) 1 << 31)
                               ~~~~~~~~~^~~~~
2 warnings generated.
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_ops.c:99:20: warning: implicit conversion from 'long long' to 'UX_SIGN_TYPE' (aka 'int') changes value from 2147483648 to -2147483648 [-Wconstant-conversion]
            sign = UX_SIGN_BIT;
                 ~ ^~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:126:37: note: expanded from macro 'UX_SIGN_BIT'
#define UX_SIGN_BIT           ((WORD) 1 << 31)
                               ~~~~~~~~~^~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_ops.c:230:29: warning: implicit conversion from 'long long' to 'UX_SIGN_TYPE' (aka 'int') changes value from 2147483648 to -2147483648 [-Wconstant-conversion]
        P_UX_SIGN(&ux_save, UX_SIGN_BIT);
        ~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:126:37: note: expanded from macro 'UX_SIGN_BIT'
#define UX_SIGN_BIT           ((WORD) 1 << 31)
                                        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:114:55: note: expanded from macro 'P_UX_SIGN'
#define P_UX_SIGN(x,v)             ((((UX_FLOAT*)(x))->sign)=(v))
                                                            ~ ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_ops.c:375:37: warning: implicit conversion from 'long long' to 'UX_SIGN_TYPE' (aka 'int') changes value from 2147483648 to -2147483648 [-Wconstant-conversion]
                P_UX_SIGN(&ux_save, UX_SIGN_BIT);
                ~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:126:37: note: expanded from macro 'UX_SIGN_BIT'
#define UX_SIGN_BIT           ((WORD) 1 << 31)
                                        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:114:55: note: expanded from macro 'P_UX_SIGN'
#define P_UX_SIGN(x,v)             ((((UX_FLOAT*)(x))->sign)=(v))
                                                            ~ ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_ops.c:981:41: warning: implicit conversion from 'long long' to 'UX_SIGN_TYPE' (aka 'int') changes value from 2147483648 to -2147483648 [-Wconstant-conversion]
    P_UX_SIGN(result, (op == ADD) ? 0 : UX_SIGN_BIT );
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:126:37: note: expanded from macro 'UX_SIGN_BIT'
#define UX_SIGN_BIT           ((WORD) 1 << 31)
                                        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:114:55: note: expanded from macro 'P_UX_SIGN'
#define P_UX_SIGN(x,v)             ((((UX_FLOAT*)(x))->sign)=(v))
                                                            ~ ^
4 warnings generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_trig.c:164:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux_radian_reduce.c:1059:51: warning: implicit conversion from 'long long' to 'UX_SIGN_TYPE' (aka 'int') changes value from 2147483648 to -2147483648 [-Wconstant-conversion]
    sign =  ((SIGNED_DIGIT_TYPE) TMP_DIGIT) < 0 ? UX_SIGN_BIT : 0;
         ~                                        ^~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/thirdparty/inteldfp/LIBRARY/float128/dpml_ux.h:126:37: note: expanded from macro 'UX_SIGN_BIT'
#define UX_SIGN_BIT           ((WORD) 1 << 31)
                               ~~~~~~~~~^~~~~
1 warning generated.
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bsls/bsls_outputredirector.cpp:305:49: warning: result of comparison 'unsigned long' > 18446744073709551615 is always false [-Wtautological-type-limit-compare]
    if (static_cast<unsigned long>(incremented) >
        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^
1 warning generated.
[352/1330] Linking CXX static library libbsla.a
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bsls/bsls_timeinterval.cpp:50:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::bsls::TimeInterval::(anonymous enum at /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bsls/bsls_timeinterval.h:258:5)' [-Wenum-float-conversion]
             (static_cast<double>(d_seconds) - seconds) * k_NANOSECS_PER_SEC;
             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bsls/bsls_timeinterval.cpp:69:59: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::bsls::TimeInterval::(anonymous enum at /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bsls/bsls_timeinterval.h:258:5)' [-Wenum-float-conversion]
               (seconds - static_cast<double>(d_seconds)) * k_NANOSECS_PER_SEC;
               ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~~~~~~~~
2 warnings generated.
[362/1330] Linking CXX static library libbsls.a
[466/1330] Linking CXX static library libbslh.a
[467/1330] Linking CXX static library libbslmf.a
[523/1330] Linking CXX static library libbslma.a
[566/1330] Linking CXX static library libbsltf.a
[571/1330] Linking C static library libinteldfp.a
[616/1330] Linking CXX static library libbslalg.a
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslx/bslx_testinstream.cpp:27:18: warning: unused variable 'k_SIZEOF_VERSION' [-Wunused-const-variable]
static const int k_SIZEOF_VERSION = Util::k_SIZEOF_INT8;   // size of version
                 ^
1 warning generated.
[822/1330] Linking CXX static library libbslstp.a
[825/1330] Linking CXX static library libbdlscm.a
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmt/bslmt_turnstile.cpp:38:61: warning: arithmetic between enumeration type 'BloombergLP::(anonymous namespace)::(anonymous enum at /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmt/bslmt_turnstile.cpp:17:1)' and floating-point type 'double' [-Wenum-float-conversion]
    d_interval  = static_cast<Int64>(k_MICROSECS_PER_SECOND / rate);
                                     ~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~
1 warning generated.
[862/1330] Linking CXX static library libbdlf.a
[866/1330] Linking CXX static library libbslim.a
[868/1330] Linking CXX static library libbslstl.a
[869/1330] Linking CXX static library libbsl.a
[871/1330] Linking C static library libpcre2.a
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_aligningallocator.cpp:7:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentmultipool.cpp:15:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_multipool.cpp:7:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_multipoolallocator.cpp:7:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_sequentialallocator.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_sequentialallocator.h:201:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_sequentialpool.h:291:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_sequentialpool.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_sequentialpool.h:291:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlbb/bdlbb_pooledblobbufferfactory.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlbb/bdlbb_pooledblobbufferfactory.h:53:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_tokenizer.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_tokenizer.h:132:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_decoder.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_decoder.h:147:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_tokenizer.h:132:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_parserutil.cpp:7:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balb/balb_filecleanerutil.cpp:7:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_datumutil.cpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_tokenizer.h:132:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_multipriorityqueue.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_multipriorityqueue.h:408:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balb/balb_performancemonitor.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balb/balb_performancemonitor.h:171:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlmt/bdlmt_timereventscheduler.h:317:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_timequeue.h:602:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_timequeue.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_timequeue.h:602:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balxml/balxml_encoder.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balxml/balxml_encoder.h:130:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balxml/balxml_formatter.h:204:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balxml/balxml_formatter.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balxml/balxml_formatter.h:204:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balm/balm_metrics.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balm/balm_metrics.h:513:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balm/balm_stopwatchscopedguard.h:420:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::balm::StopwatchScopedGuard::Units' [-Wenum-float-conversion]
        d_collector_p->update(d_stopwatch.elapsedTime() * d_timeUnits);
                              ~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balm/balm_configurationutil.cpp:18:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balm/balm_metrics.h:513:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balm/balm_stopwatchscopedguard.h:420:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::balm::StopwatchScopedGuard::Units' [-Wenum-float-conversion]
        d_collector_p->update(d_stopwatch.elapsedTime() * d_timeUnits);
                              ~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balm/balm_stopwatchscopedguard.cpp:10:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balm/balm_stopwatchscopedguard.h:420:57: warning: arithmetic between floating-point type 'double' and enumeration type 'BloombergLP::balm::StopwatchScopedGuard::Units' [-Wenum-float-conversion]
        d_collector_p->update(d_stopwatch.elapsedTime() * d_timeUnits);
                              ~~~~~~~~~~~~~~~~~~~~~~~~~ ^ ~~~~~~~~~~~
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balm/balm_publicationscheduler.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balm/balm_publicationscheduler.h:143:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlmt/bdlmt_timereventscheduler.h:317:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_timequeue.h:602:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlmt/bdlmt_multiprioritythreadpool.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlmt/bdlmt_multiprioritythreadpool.h:393:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_multipriorityqueue.h:408:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlmt/bdlmt_timereventscheduler.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlmt/bdlmt_timereventscheduler.h:317:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_timequeue.h:602:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
[1281/1330] Linking CXX static library libbdl.a
[1282/1330] Linking CXX static library libbbl.a
[1283/1330] Linking CXX static library libs_baltst.a
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_attributecontext.cpp:16:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_administration.cpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_loggermanager.h:900:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_logthrottle.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_logthrottle.h:602:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_log.h:930:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_loggermanager.h:900:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_loggerfunctorpayloads.cpp:8:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_loggermanager.h:900:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_log.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_log.h:930:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_loggermanager.h:900:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_loggercategoryutil.cpp:16:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_loggermanager.h:900:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_fileobserver.cpp:8:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_log.h:930:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_loggermanager.h:900:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_asyncfileobserver.cpp:7:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_log.h:930:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_loggermanager.h:900:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_fileobserver2.cpp:13:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_log.h:930:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_loggermanager.h:900:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordjsonformatter.cpp:2:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordjsonformatter.h:546:9: warning: unused variable 'rc' [-Wunused-variable]
    int rc = setFormat(d_formatSpec);
        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordjsonformatter.h:573:13: warning: unused variable 'rc' [-Wunused-variable]
        int rc = setFormat(d_formatSpec);
            ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordjsonformatter.h:592:17: warning: unused variable 'rc' [-Wunused-variable]
            int rc = setFormat(MoveUtil::access(rhs).d_formatSpec);
                ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordjsonformatter.cpp:1303:50: warning: unused parameter 'v' [-Wunused-parameter]
int AttributesFormatter::parse(bdld::DatumMapRef v)
                                                 ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordjsonformatter.cpp:1460:9: warning: unused variable 'rc' [-Wunused-variable]
    int rc = setFormat(k_DEFAULT_FORMAT_SPEC);
        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordjsonformatter.cpp:1499:13: warning: unused variable 'rc' [-Wunused-variable]
        int rc = setFormat(rhs.d_formatSpec);
            ^
6 warnings generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordstringformatter.cpp:24:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_loggermanager.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_loggermanager.h:900:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
[1330/1330] Linking CXX static library libbal.a
```





    51857



* It takes 693.5 seconds to run the failing tests one by one.
* `baljsn_tokenizer.t` takes 0.3 seconds until it fails.
* `ball_recordstringformatter.t` takes 0.1 seconds until it fails.
* `balst_stacktraceutil.t` fails to compile.
* `baltzo_defaultzoneinfocache.t` passed?!
* `bdlcc_sharedobjectpool.t` takes 6.26 seconds until it fails.
* `bdlma_aligningallocator.t` takes 1.18 seconds until it fails.
* `bdlma_bufferedsequentialallocator.t` takes 0.07 seconds until it fails.
* `bdlma_bufferedsequentialpool.t` takes 0.08 seconds until it fails.
* `bdlma_buffermanager.t` fails to compile.
* `bdlma_concurrentpool.t` takes **600.2** seconds until it timeouts.
    * Add `--timeout=2`.
* `bdlma_concurrentpoolallocator.t` takes 0.16 seconds until it fails.
* `bdlma_localsequentialallocator.t` takes 0.08 seconds until it fails.
* `bdlma_sequentialallocator.t` fails to compile.
* `bdlma_sequentialpool.t` fails to compile.
* `bdls_filesystemutil.t` takes 11.24 seconds until it fails.
* `bslalg_numericformatterutil.t` takes 1.26 seconds until it fails.
* `bslmf_istransparentpredicate.t` takes 0.07 seconds until it fails.
* `bslstl_function_invokerutil.t` takes 0.07 seconds until it fails.


```python
failing_tests = [
    "baljsn_tokenizer.t",
    "ball_recordstringformatter.t",
    "balst_stacktraceutil.t",
    "baltzo_defaultzoneinfocache.t",
    "bdlcc_sharedobjectpool.t",
    "bdlma_aligningallocator.t",
    "bdlma_bufferedsequentialallocator.t",
    "bdlma_bufferedsequentialpool.t",
    "bdlma_buffermanager.t",
    "bdlma_concurrentpool.t",
    "bdlma_concurrentpoolallocator.t",
    "bdlma_localsequentialallocator.t",
    "bdlma_sequentialallocator.t",
    "bdlma_sequentialpool.t",
    "bdls_filesystemutil.t",
    "bslalg_numericformatterutil.t",
    "bslmf_istransparentpredicate.t",
    "bslstl_function_invokerutil.t",
]

build_proc = subprocess.run(
    [
        "srun", "-p", "medusa",
        "cmake_build.py",
        "--targets", ",".join(failing_tests),
        "build",
        "--tests", "run",
        "--timeout=2",
        "--keep-going",
    ],
    cwd="bde",
    text=True,
    env=dict(os.environ | exported_vars),
    stdout=subprocess.PIPE,
    stderr=subprocess.STDOUT,
)
build_output = build_proc.stdout
display(Markdown(f"```console\n{build_output}\n```"))
Path(f'bde.wiki/Failing-Tests.log').write_text(build_output)
```


```console
[1/6] Linking CXX static library libbalscm.a
[2/6] Linking CXX static library libbalb.a
[3/6] Linking CXX static library libbalxml.a
[4/6] Linking CXX static library libbaljsn.a
[5/6] Building CXX object CMakeFiles/baljsn_tokenizer.t.dir/groups/bal/baljsn/baljsn_tokenizer.t.cpp.o
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_tokenizer.t.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/baljsn/baljsn_tokenizer.h:132:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[6/6] Linking CXX executable baljsn_tokenizer.t
[1/3] Linking CXX static library libball.a
[2/3] Building CXX object CMakeFiles/ball_recordstringformatter.t.dir/groups/bal/ball/ball_recordstringformatter.t.cpp.o
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordstringformatter.t.cpp:1817:19: warning: explicitly assigning value of variable of type 'Obj' (aka 'BloombergLP::ball::RecordStringFormatter') to itself [-Wself-assign-overloaded]
                u = u;
                ~ ^ ~
1 warning generated.
[3/3] Linking CXX executable ball_recordstringformatter.t
[1/3] Linking CXX static library libbalst.a
[2/3] Building CXX object CMakeFiles/balst_stacktraceutil.t.dir/groups/bal/balst/balst_stacktraceutil.t.cpp.o
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balst/balst_stacktraceutil.t.cpp:18:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_sequentialallocator.h:201:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_sequentialpool.h:291:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balst/balst_stacktraceutil.t.cpp:478:31: warning: use of logical '&&' with constant operand [-Wconstant-logical-operand]
        else if (FORMAT_XCOFF && DEBUG_ON) {
                              ^  ~~~~~~~~
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balst/balst_stacktraceutil.t.cpp:478:31: note: use '&' for a bitwise operation
        else if (FORMAT_XCOFF && DEBUG_ON) {
                              ^~
                              &
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/balst/balst_stacktraceutil.t.cpp:478:31: note: remove constant to silence this warning
        else if (FORMAT_XCOFF && DEBUG_ON) {
                             ~^~~~~~~~~~~
2 warnings generated.
[3/3] Linking CXX executable balst_stacktraceutil.t
FAILED: balst_stacktraceutil.t 
: && /opt/apps/llvm/12.0.0/bin/clang++ -I/home/parsa/experiments/allocators-tsbm -m64 -march=westmere -fno-strict-aliasing -fdiagnostics-show-option  -O2 -DNDEBUG  CMakeFiles/balst_stacktraceutil.t.dir/groups/bal/balst/balst_stacktraceutil.t.cpp.o -o balst_stacktraceutil.t  libbalst.a  libbalscm.a  libs_baltst.a  libbdl.a  libinteldfp.a  libpcre2.a  libbsl.a  -lrt  -lstdc++  -lpthread && :
CMakeFiles/balst_stacktraceutil.t.dir/groups/bal/balst/balst_stacktraceutil.t.cpp.o: In function `BloombergLP::bdlma::SequentialAllocator::allocateAndExpand(unsigned long*)':
balst_stacktraceutil.t.cpp:(.text._ZN11BloombergLP5bdlma19SequentialAllocator17allocateAndExpandEPm[_ZN11BloombergLP5bdlma19SequentialAllocator17allocateAndExpandEPm]+0x13d): undefined reference to `BloombergLP::bdlma::ShimBufferManager::expand(void*, unsigned long)'
clang-12: error: linker command failed with exit code 1 (use -v to see invocation)
ninja: build stopped: cannot make progress due to previous errors.
[1/3] Linking CXX static library libbaltzo.a
[2/3] Building CXX object CMakeFiles/baltzo_defaultzoneinfocache.t.dir/groups/bal/baltzo/baltzo_defaultzoneinfocache.t.cpp.o
[3/3] Linking CXX executable baltzo_defaultzoneinfocache.t
[1/8] Linking CXX static library libbdlsb.a
[2/8] Linking CXX static library libbdlc.a
[3/8] Linking CXX static library libbdlcc.a
[4/8] Linking CXX static library libbdlma.a
[5/8] Linking CXX static library libbdlb.a
[6/8] Linking CXX static library libbdlt.a
[7/8] Building CXX object CMakeFiles/bdlcc_sharedobjectpool.t.dir/groups/bdl/bdlcc/bdlcc_sharedobjectpool.t.cpp.o
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_sharedobjectpool.t.cpp:19:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_sharedobjectpool.t.cpp:641:58: warning: arithmetic on a null pointer treated as a cast from integer to pointer is a GNU extension [-Wnull-pointer-arithmetic]
                                  static_cast<char *>(0) + i);
                                  ~~~~~~~~~~~~~~~~~~~~~~ ^
2 warnings generated.
[8/8] Linking CXX executable bdlcc_sharedobjectpool.t
[1/2] Building CXX object CMakeFiles/bdlma_aligningallocator.t.dir/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp.o
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_aligningallocator.t.cpp:5:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[2/2] Linking CXX executable bdlma_aligningallocator.t
[1/2] Building CXX object CMakeFiles/bdlma_bufferedsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp.o
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[2/2] Linking CXX executable bdlma_bufferedsequentialallocator.t
[1/2] Building CXX object CMakeFiles/bdlma_bufferedsequentialpool.t.dir/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp.o
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[2/2] Linking CXX executable bdlma_bufferedsequentialpool.t
[1/2] Building CXX object CMakeFiles/bdlma_buffermanager.t.dir/groups/bdl/bdlma/bdlma_buffermanager.t.cpp.o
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
[1/2] Building CXX object CMakeFiles/bdlma_concurrentpool.t.dir/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp.o
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp:552:9: warning: private field 'x' is not used [-Wunused-private-field]
    int x;
        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp:559:9: warning: private field 'x' is not used [-Wunused-private-field]
    int x;
        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp:566:9: warning: private field 'x' is not used [-Wunused-private-field]
    int x;
        ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp:573:9: warning: private field 'x' is not used [-Wunused-private-field]
    int x;
        ^
5 warnings generated.
[2/2] Linking CXX executable bdlma_concurrentpool.t
[1/2] Building CXX object CMakeFiles/bdlma_concurrentpoolallocator.t.dir/groups/bdl/bdlma/bdlma_concurrentpoolallocator.t.cpp.o
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.t.cpp:11:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.h:569:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_concurrentpool.hpp:9:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/simpool.hpp:6:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/dllist.h:60:22: warning: cast from 'const HL::DLList::Entry *' to 'HL::DLList::Entry *' drops const qualifier [-Wcast-qual]
    return (Entry *) e;
                     ^
1 warning generated.
[2/2] Linking CXX executable bdlma_concurrentpoolallocator.t
[1/2] Building CXX object CMakeFiles/bdlma_localsequentialallocator.t.dir/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp.o
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.h:167:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h:198:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.h:308:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[2/2] Linking CXX executable bdlma_localsequentialallocator.t
[1/2] Building CXX object CMakeFiles/bdlma_sequentialallocator.t.dir/groups/bdl/bdlma/bdlma_sequentialallocator.t.cpp.o
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_sequentialallocator.t.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_sequentialallocator.h:201:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_sequentialpool.h:291:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[2/2] Linking CXX executable bdlma_sequentialallocator.t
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
ninja: build stopped: cannot make progress due to previous errors.
[1/2] Building CXX object CMakeFiles/bdlma_sequentialpool.t.dir/groups/bdl/bdlma/bdlma_sequentialpool.t.cpp.o
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_sequentialpool.t.cpp:2:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_sequentialpool.h:291:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_buffermanager.h:10:
In file included from /home/parsa/experiments/allocators-tsbm/cheap/experimental/shim_buffermanager.hpp:22:
/home/parsa/experiments/allocators-tsbm/cheap/experimental/simregion.hpp:27:26: warning: unused parameter 'SIZE' [-Wunused-parameter]
  SimRegion(unsigned int SIZE = 0)
                         ^
1 warning generated.
[2/2] Linking CXX executable bdlma_sequentialpool.t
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
ninja: build stopped: cannot make progress due to previous errors.
[1/4] Linking CXX static library libbdls.a
[2/4] Linking CXX static library libbdlde.a
[3/4] Building CXX object CMakeFiles/bdls_filesystemutil.t.dir/groups/bdl/bdls/bdls_filesystemutil.t.cpp.o
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp:2785:61: warning: suspicious concatenation of string literals in an array initialization; did you mean to separate the elements with a comma? [-Wstring-concatenation]
                                                            L"\u0300u\u0301",
                                                            ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp:2784:13: note: place parentheses around the string literal to silence warning
            L"a\u0303a\u030ae\u0300e\u0301i\u0302i\u0308o\u0302o\u0303u"
            ^
1 warning generated.
[4/4] Linking CXX executable bdls_filesystemutil.t
[1/2] Building CXX object CMakeFiles/bslalg_numericformatterutil.t.dir/groups/bsl/bslalg/bslalg_numericformatterutil.t.cpp.o
[2/2] Linking CXX executable bslalg_numericformatterutil.t
[1/2] Building CXX object CMakeFiles/bslmf_istransparentpredicate.t.dir/groups/bsl/bslmf/bslmf_istransparentpredicate.t.cpp.o
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmf/bslmf_istransparentpredicate.t.cpp:639:1: warning: unused function 'verifyTransparency<const volatile (anonymous namespace)::is_transparent>' [-Wunused-function]
InvertTransparencyTest(is_transparent)
^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmf/bslmf_istransparentpredicate.t.cpp:621:5: note: expanded from macro 'InvertTransparencyTest'
    InvertTransparencyTestImpl(const volatile TYPE)
    ^
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmf/bslmf_istransparentpredicate.t.cpp:606:10: note: expanded from macro 'InvertTransparencyTestImpl'
    void verifyTransparency<TYPE>()                                           \
         ^
1 warning generated.
[2/2] Linking CXX executable bslmf_istransparentpredicate.t
[1/2] Building CXX object CMakeFiles/bslstl_function_invokerutil.t.dir/groups/bsl/bslstl/bslstl_function_invokerutil.t.cpp.o
[2/2] Linking CXX executable bslstl_function_invokerutil.t
Test project /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_build
      Start  35: baljsn_tokenizer.t
      Start  73: ball_recordstringformatter.t
      Start 121: balst_stacktraceutil.t
      Start 123: baltzo_defaultzoneinfocache.t
      Start 270: bdlcc_sharedobjectpool.t
      Start 337: bdlma_aligningallocator.t
      Start 340: bdlma_bufferedsequentialallocator.t
      Start 341: bdlma_bufferedsequentialpool.t
      Start 343: bdlma_buffermanager.t
      Start 348: bdlma_concurrentpool.t
      Start 349: bdlma_concurrentpoolallocator.t
      Start 357: bdlma_localsequentialallocator.t
      Start 363: bdlma_sequentialallocator.t
      Start 364: bdlma_sequentialpool.t
      Start 377: bdls_filesystemutil.t
      Start 474: bslalg_numericformatterutil.t
      Start 609: bslmf_istransparentpredicate.t
      Start 797: bslstl_function_invokerutil.t
 1/18 Test #364: bdlma_sequentialpool.t ................***Failed    0.08 sec
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_build/bdlma_sequentialpool.t does not exist

 2/18 Test #121: balst_stacktraceutil.t ................***Failed    0.10 sec
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_build/balst_stacktraceutil.t does not exist

 3/18 Test #343: bdlma_buffermanager.t .................***Failed    0.09 sec
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_build/bdlma_buffermanager.t does not exist

 4/18 Test #363: bdlma_sequentialallocator.t ...........***Failed    0.09 sec
/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_build/bdlma_sequentialallocator.t does not exist

 5/18 Test #609: bslmf_istransparentpredicate.t ........***Failed    0.09 sec
[23:14:06] TEST START
[23:14:06] CASE  1: FAILURE (rc 3)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmf/bslmf_istransparentpredicate.t.cpp CASE 1
NameOf<TYPE>(): "AmbiguousChildOfTransparentType"
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmf/bslmf_istransparentpredicate.t.cpp(597): (!IsTransparentPredicate<TYPE, int>::value)    (failed)
NameOf<TYPE>(): "const AmbiguousChildOfTransparentType"
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmf/bslmf_istransparentpredicate.t.cpp(597): (!IsTransparentPredicate<TYPE, int>::value)    (failed)
NameOf<TYPE>(): "volatile AmbiguousChildOfTransparentType"
Error, non-zero test status = 3.
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslmf/bslmf_istransparentpredicate.t.cpp(597): (!IsTransparentPredicate<TYPE, int>::value)    (failed)

[23:14:06] CASE  2: SUCCESS

 6/18 Test #357: bdlma_localsequentialallocator.t ......***Failed    0.10 sec
[23:14:06] TEST START
[23:14:06] CASE  1: FAILURE (rc 25)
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

[23:14:06] CASE  2: SUCCESS
[23:14:06] CASE  3: SUCCESS
[23:14:06] CASE  4: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp CASE 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(391): 1 < objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 1.

[23:14:06] CASE  5: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp CASE 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_localsequentialallocator.t.cpp(344): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 1.

[23:14:06] CASE  6: SUCCESS

 7/18 Test #797: bslstl_function_invokerutil.t .........***Failed    0.09 sec
[23:14:06] TEST START
[23:14:06] CASE  1: SUCCESS
[23:14:06] CASE  2: SUCCESS
[23:14:06] CASE  3: SUCCESS
[23:14:06] CASE  4: SUCCESS
[23:14:06] CASE  5: SUCCESS
[23:14:06] CASE  6: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslstl/bslstl_function_invokerutil.t.cpp CASE 6
LINE: 1481
Error, non-zero test status = 1.
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslstl/bslstl_function_invokerutil.t.cpp(1034): (Util::IsFuncInvocable<PROTOTYPE, FUNC>::value)    (failed)


 8/18 Test #340: bdlma_bufferedsequentialallocator.t ...***Failed    0.12 sec
[23:14:06] TEST START
[23:14:06] CASE  1: FAILURE (rc 5)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp CASE 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(919): &buffer[0] == addr1    (failed)
(void *)&buffer[k_BUFFER_SIZE - 1]: 0x64ab0f	addr1: 0x1b7bf20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(924): &buffer[k_BUFFER_SIZE - 1] >= addr1    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(930): &buffer[k_BUFFER_SIZE - 1] >= addr2    (failed)
(void *)&buffer[8]: 0x64aa18	addr2: 0x1b7bf60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(935): &buffer[8] == addr2    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(957): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 5.

[23:14:06] CASE  2: FAILURE (rc 80)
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

[23:14:06] CASE  3: SUCCESS
[23:14:06] CASE  4: FAILURE (rc 2)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp CASE 4
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(504): 0 != objectAllocator.numBlocksInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(515): &buffer[0] <= addr    (failed)
Error, non-zero test status = 2.

[23:14:06] CASE  5: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp CASE 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.t.cpp(413): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 1.

[23:14:06] CASE  6: SUCCESS

 9/18 Test #341: bdlma_bufferedsequentialpool.t ........***Failed    0.12 sec
[23:14:06] TEST START
[23:14:06] CASE  2: SUCCESS
[23:14:06] CASE  1: FAILURE (rc 6)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2034): &buffer[0] == addr1    (failed)
(void *)&buffer[u::k_BUFFER_SIZE - 1]: 0x6138ef	addr1: 0xce7f20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2039): &buffer[u::k_BUFFER_SIZE - 1] >= addr1    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2045): &buffer[u::k_BUFFER_SIZE - 1] >= addr2    (failed)
(void *)&buffer[8]: 0x6137f8	addr2: 0xce7f60
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2050): &buffer[8] == addr2    (failed)
objectAllocator.numBlocksInUse(): 0
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2076): 3 == objectAllocator.numBlocksInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(2087): sizeof(Obj) == 7 * sizeof(void *)    (failed)
Error, non-zero test status = 6.

[23:14:06] CASE  3: FAILURE (rc 12)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 3
(void *)&buffer[0]: 0x6137f0	addr: 0x11c2f20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1610): &buffer[0] == addr    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1619): 0 != objectAllocator.numBytesInUse()    (failed)
(void *)&buffer[0]: 0x6137f0	addr: 0x11c3070
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1641): &buffer[0] == addr    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1651): 0 != defaultAllocator.numBytesInUse()    (failed)
addr2: 0x6137f8	addr: 0x11c2f20
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1681): addr2 == addr    (failed)
addr2: 0x613800	addr: 0x11c2f40
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1707): addr2 == addr    (failed)
addr2: 0x6137f4	addr: 0x11c3090
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(1733): addr2 == addr    (failed)
addr2: 0x6137f8	addr: 0x11c3070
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

[23:14:06] CASE  4: FAILURE (rc 60)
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

[23:14:06] CASE  5: FAILURE (rc 2)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 5
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(947): 1 < objectAllocator.numBlocksInUse()    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(958): &buffer[0] <= addr    (failed)
Error, non-zero test status = 2.

[23:14:06] CASE  6: SUCCESS
[23:14:06] CASE  7: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 7
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(805): 0 != objectAllocator.numBlocksInUse()    (failed)
Error, non-zero test status = 1.

[23:14:06] CASE  8: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp CASE 8
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_bufferedsequentialpool.t.cpp(724): reinterpret_cast<char *>(d) < buffer + u::k_BUFFER_SIZE    (failed)
Error, non-zero test status = 1.

[23:14:06] CASE  9: FAILURE (rc 101)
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

[23:14:06] CASE 10: SUCCESS
[23:14:06] CASE 11: SUCCESS

10/18 Test #123: baltzo_defaultzoneinfocache.t .........   Passed    0.13 sec
11/18 Test  #73: ball_recordstringformatter.t ..........***Failed    0.14 sec
[23:14:06] TEST START
[23:14:06] CASE  1: SUCCESS
[23:14:06] CASE  2: SUCCESS
[23:14:06] CASE  3: SUCCESS
[23:14:06] CASE  4: SUCCESS
[23:14:06] CASE  5: SUCCESS
[23:14:06] CASE  7: SUCCESS
[23:14:06] CASE  8: SUCCESS
[23:14:06] CASE  6: SUCCESS
[23:14:06] CASE 10: SUCCESS
[23:14:06] CASE 11: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordstringformatter.t.cpp CASE 11
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bal/ball/ball_recordstringformatter.t.cpp(1580): expectIncrease == dam.isMaxUp()    (failed)
Error, non-zero test status = 1.

[23:14:06] CASE  9: SUCCESS
[23:14:06] CASE 12: SUCCESS
[23:14:06] CASE 13: SUCCESS
[23:14:06] CASE 14: SUCCESS
[23:14:06] CASE 15: SUCCESS

12/18 Test  #35: baljsn_tokenizer.t ....................***Failed    0.16 sec
[23:14:06] TEST START
[23:14:06] CASE  1: SUCCESS
[23:14:06] CASE  2: SUCCESS
[23:14:06] CASE  3: SUCCESS
[23:14:06] CASE  4: SUCCESS
[23:14:06] CASE  5: SUCCESS
[23:14:06] CASE  6: SUCCESS
[23:14:06] CASE  7: SUCCESS
[23:14:06] CASE  8: SUCCESS
[23:14:06] CASE  9: SUCCESS
[23:14:06] CASE 11: SUCCESS
[23:14:06] CASE 10: FAILURE (rc 5)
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

[23:14:06] CASE 12: SUCCESS
[23:14:06] CASE 13: SUCCESS
[23:14:06] CASE 14: SUCCESS
[23:14:06] CASE 15: SUCCESS
[23:14:06] CASE 16: SUCCESS
[23:14:06] CASE 17: SUCCESS
[23:14:06] CASE 18: SUCCESS

13/18 Test #349: bdlma_concurrentpoolallocator.t .......***Failed    0.21 sec
[23:14:06] TEST START
[23:14:06] CASE  2: SUCCESS
[23:14:06] CASE  1: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.t.cpp CASE 1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.t.cpp(1637): p2 == p5    (failed)
Error, non-zero test status = 1.

[23:14:06] CASE  4: SUCCESS
[23:14:06] CASE  5: SUCCESS
[23:14:06] CASE  3: SUCCESS
[23:14:06] CASE  7: SUCCESS
[23:14:06] CASE  6: FAILURE (rc -11)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpoolallocator.t.cpp CASE 6


14/18 Test #337: bdlma_aligningallocator.t .............***Failed    1.28 sec
[23:14:06] TEST START
[23:14:06] CASE  1: FAILURE (rc 8)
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

[23:14:06] CASE  2: SUCCESS
[23:14:06] CASE  3: SUCCESS
[23:14:06] CASE  5: SUCCESS
[23:14:07] CASE  4: SUCCESS

15/18 Test #474: bslalg_numericformatterutil.t .........***Failed    1.45 sec
[23:14:06] TEST START
[23:14:06] CASE  1: SUCCESS
[23:14:06] CASE  2: FAILURE (rc 2)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslalg/bslalg_numericformatterutil.t.cpp CASE 2
LINE: 1066
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslalg/bslalg_numericformatterutil.t.cpp(1449): !std::strcmp(sprintfBuffer, toCharsBuffer)    (failed)
LINE: 1132
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bsl/bslalg/bslalg_numericformatterutil.t.cpp(1449): !std::strcmp(sprintfBuffer, toCharsBuffer)    (failed)
Error, non-zero test status = 2.

[23:14:06] CASE  3: SUCCESS
[23:14:07] CASE  4: SUCCESS
[23:14:07] CASE  6: SUCCESS
[23:14:07] CASE  5: SUCCESS

16/18 Test #270: bdlcc_sharedobjectpool.t ..............***Timeout   2.03 sec
[23:14:06] TEST START
[23:14:06] CASE  1: SUCCESS
[23:14:06] CASE  2: SUCCESS
[23:14:06] CASE  3: SUCCESS
[23:14:06] CASE  4: SUCCESS
[23:14:06] CASE  6: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_sharedobjectpool.t.cpp CASE 6
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlcc/bdlcc_sharedobjectpool.t.cpp(969): 2 == slowAllocator.numAllocations()    (failed)
Error, non-zero test status = 1.

[23:14:06] CASE  5: SUCCESS
[23:14:06] CASE  8: SUCCESS

17/18 Test #348: bdlma_concurrentpool.t ................***Timeout   2.02 sec
[23:14:06] TEST START
[23:14:06] CASE  1: FAILURE (rc 6)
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

[23:14:06] CASE  2: FAILURE (rc 4)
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

[23:14:06] CASE  3: FAILURE (rc 24)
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

[23:14:06] CASE  4: FAILURE (rc 101)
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

[23:14:06] CASE  5: SUCCESS
[23:14:06] CASE  7: SUCCESS
[23:14:06] CASE  6: FAILURE (rc 101)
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

[23:14:06] CASE  8: SUCCESS
[23:14:06] CASE  9: FAILURE (rc -11)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp CASE 9
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1083): A.numAllocations() == 1    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1088): A.numAllocations() == 1    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1090): A.numAllocations() == 1    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1103): A.numAllocations() == 2    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1108): A.numAllocations() == 2    (failed)
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(1110): A.numAllocations() == 2    (failed)

[23:14:06] CASE 11: SUCCESS
[23:14:06] CASE 12: SUCCESS
[23:14:06] CASE 13: FAILURE (rc 1)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp CASE 13
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdlma/bdlma_concurrentpool.t.cpp(858): &sa == X.allocator()    (failed)
Error, non-zero test status = 1.

[23:14:06] CASE 14: SUCCESS
[23:14:08] CASE 15: SUCCESS
[23:14:08] CASE 16: SUCCESS

18/18 Test #377: bdls_filesystemutil.t .................***Timeout   2.01 sec
[23:14:06] TEST START
[23:14:06] CASE  1: SUCCESS
[23:14:06] CASE  3: SUCCESS
[23:14:06] CASE  4: SUCCESS
[23:14:06] CASE  5: SUCCESS
[23:14:06] CASE  6: SUCCESS
[23:14:06] CASE  7: SUCCESS
[23:14:06] CASE  8: SUCCESS
[23:14:06] CASE  9: SUCCESS
[23:14:06] CASE 10: SUCCESS
[23:14:06] CASE 11: SUCCESS
[23:14:06] CASE  2: FAILURE (rc 3)
TEST /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp CASE 2
LINE: 6240	fd: -1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(6304): Obj::k_INVALID_FD != fd    (failed)
LINE: 6392	fd: -1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(6461): Obj::k_INVALID_FD != fd    (failed)
LINE: 6588	EXP_SUCCESS: 1	fd: -1
Error /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/groups/bdl/bdls/bdls_filesystemutil.t.cpp(6675): EXP_SUCCESS == (Obj::k_INVALID_FD != fd)    (failed)
Error, non-zero test status = 3.

[23:14:06] CASE 13: SUCCESS
[23:14:06] CASE 14: SUCCESS
[23:14:07] CASE 12: SUCCESS
[23:14:07] CASE 16: SUCCESS
[23:14:07] CASE 17: SUCCESS
[23:14:07] CASE 18: SUCCESS
[23:14:07] CASE 19: SUCCESS
[23:14:07] CASE 20: SUCCESS
[23:14:07] CASE 21: SUCCESS
[23:14:07] CASE 22: SUCCESS
[23:14:07] CASE 23: SUCCESS
[23:14:07] CASE 15: SUCCESS
[23:14:07] CASE 24: FAILURE (rc 10)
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

[23:14:07] CASE 25: SUCCESS


6% tests passed, 17 tests failed out of 18

Total Test time (real) =   2.14 sec

The following tests FAILED:
	 35 - baljsn_tokenizer.t (Failed)
	 73 - ball_recordstringformatter.t (Failed)
	121 - balst_stacktraceutil.t (Failed)
	270 - bdlcc_sharedobjectpool.t (Timeout)
	337 - bdlma_aligningallocator.t (Failed)
	340 - bdlma_bufferedsequentialallocator.t (Failed)
	341 - bdlma_bufferedsequentialpool.t (Failed)
	343 - bdlma_buffermanager.t (Failed)
	348 - bdlma_concurrentpool.t (Timeout)
	349 - bdlma_concurrentpoolallocator.t (Failed)
	357 - bdlma_localsequentialallocator.t (Failed)
	363 - bdlma_sequentialallocator.t (Failed)
	364 - bdlma_sequentialpool.t (Failed)
	377 - bdls_filesystemutil.t (Timeout)
	474 - bslalg_numericformatterutil.t (Failed)
	609 - bslmf_istransparentpredicate.t (Failed)
	797 - bslstl_function_invokerutil.t (Failed)
Errors while running CTest

```





    399527


