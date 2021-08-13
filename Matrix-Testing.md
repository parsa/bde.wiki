```python
import filecmp
import os
import shutil
import subprocess
from pathlib import Path
from IPython.display import display, Markdown
```


```python
nb_dir = Path().resolve()
# we expect for the nb to be in the the cheap/experimental/bde.wiki/ directory
cheapx_dir = nb_dir.parent
# bde-config.h must be in cheap/experimental/
bde_cfg_h = cheapx_dir / "bde-config.h"
assert bde_cfg_h.is_file(), "[[ ! -f bde-config.h ]]"
# BDE directory
bde_dir = cheapx_dir / "bde"
assert bde_dir.is_dir(), "[[ ! -d bde/ ]]"
# BDE build directory
bde_build_dir = bde_dir / "_build"
# BDE tools directory
bde_tools_dir = cheapx_dir / "bde-tools"
assert bde_tools_dir.is_dir(), "[[ ! -d bde-tools ]]"
```


```python
def strip_output(text):
    return text.replace(bde_dir.as_posix(), "$BDE").replace(cheapx_dir.as_posix(), "$CHEAPX")
```


```python
def clean_bde_build():
    """Remove all files from the BDE build directory"""
    if bde_build_dir.is_dir():
        print("+ rm -rf bde/_build")
        shutil.rmtree(bde_build_dir, ignore_errors=True)
    else:
        print("+ [[ ! -d bde/_build ]]")
```


```python
def list_existing_modded_files(bde_dir):
    bde_groups_dir = bde_dir / "groups"
    filecopy_list = list()
    for bde_l1group in bde_groups_dir.iterdir():
        for bde_l2group in bde_l1group.iterdir():
            mod_group_dir = cheapx_dir / bde_l2group.name
            if mod_group_dir.is_dir():
                for f in mod_group_dir.iterdir():
                    f_orig = bde_l2group / f.name
                    assert f_orig.is_file(), f"{f_orig} not found"
                    filecopy_list.append(
                        (
                            f,
                            f_orig,
                        )
                    )
    return filecopy_list


def copy_modded_files(bde_dir):
    for f_src, f_target in filecopy_list:
        # If they have identical contents, don't copy
        if filecmp.cmp(f_src, f_target):
            print(
                f"- cmp {f_src.relative_to(cheapx_dir)} {f_target.relative_to(cheapx_dir)}: 0"
            )
        else:
            print(
                f"+ cp {f_src.relative_to(cheapx_dir)} {f_target.relative_to(cheapx_dir)}"
            )
            shutil.copy2(f_src, f_target)


def query_git_modded_files(bde_dir):
    git_status_output = subprocess.check_output(
        ["git", "status", "--short"], cwd=bde_dir, text=True
    )
    modded_files = [
        Path(l[1].strip())
        for l in (l.strip().split() for l in git_status_output.splitlines())
    ]
    return modded_files
```


```python
filecopy_list = list_existing_modded_files(bde_dir)
print(f"- cp <modded_files> <bde_dir>")
copy_modded_files(bde_dir)

modded_files = query_git_modded_files(bde_dir)
print("- echo <modded_files>")
for modded_file in modded_files:
    print(f"- {modded_file.name}")
print("- echo <cpp03_files>")
modded_03_files = [f for f in modded_files if "cpp03" in f.name]
if len(modded_03_files) > 1:
    for f in modded_03_files:
        print(f"- {f.name}")

    for f in modded_03_files:
        git_reset_output = subprocess.check_output(
            ["git", "checkout", "--", f.as_posix()], cwd=bde_dir, text=True
        )
    print(git_reset_output)
else:
    print("- wc -l <cpp03_files>: 0")


subprocess.run(["git", "status"], cwd=bde_dir, text=True)
```

    - cp <modded_files> <bde_dir>
    - cmp bslma/bslma_sequentialallocator.h bde/groups/bsl/bslma/bslma_sequentialallocator.h: 0
    - cmp bslstl/bslstl_simplepool.h bde/groups/bsl/bslstl/bslstl_simplepool.h: 0
    - cmp bdlma/bdlma_bufferedsequentialallocator.h bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.h: 0
    - cmp bdlma/bdlma_buffermanager.cpp bde/groups/bdl/bdlma/bdlma_buffermanager.cpp: 0
    - cmp bdlma/bdlma_concurrentpool.h bde/groups/bdl/bdlma/bdlma_concurrentpool.h: 0
    - cmp bdlma/bdlma_concurrentpool.cpp bde/groups/bdl/bdlma/bdlma_concurrentpool.cpp: 0
    - cmp bdlma/bdlma_buffermanager.h bde/groups/bdl/bdlma/bdlma_buffermanager.h: 0
    - cmp bdlma/bdlma_bufferedsequentialallocator.cpp bde/groups/bdl/bdlma/bdlma_bufferedsequentialallocator.cpp: 0
    - echo <modded_files>
    - bslmf_functionpointertraits_cpp03.h
    - bslmf_invokeresult_cpp03.h
    - bslmf_nthparameter_cpp03.h
    - bslstl_function_cpp03.h
    - bslstl_function_invokerutil_cpp03.h
    - bslstl_simplepool.h
    - echo <cpp03_files>
    - bslmf_functionpointertraits_cpp03.h
    - bslmf_invokeresult_cpp03.h
    - bslmf_nthparameter_cpp03.h
    - bslstl_function_cpp03.h
    - bslstl_function_invokerutil_cpp03.h
    
    On branch cheap_experimental
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git restore <file>..." to discard changes in working directory)
    	modified:   groups/bsl/bslstl/bslstl_simplepool.h
    
    no changes added to commit (use "git add" and/or "git commit -a")





    CompletedProcess(args=['git', 'status'], returncode=0)




```python
def put_bde_tools_to_path():
    if not shutil.which("cmake_build.py"):
        bde_tools_bin_dir = (bde_tools_dir / "bin").resolve()
        print("- PATH+=bde-tools/bin")
        os.environ["PATH"] = (
            bde_tools_bin_dir.as_posix() + os.pathsep + os.environ["PATH"]
        )

    print("- PATH=uniq $PATH")
    seen = set()
    seen_add = seen.add
    os.environ["PATH"] = os.pathsep.join(
        p
        for p in os.environ["PATH"].split(os.pathsep)
        if os.path.isdir(p) and not (p in seen or seen_add(p))
    )


put_bde_tools_to_path()
```

    - PATH+=bde-tools/bin
    - PATH=uniq $PATH



```python
relevant_test_targets = [
    # Irrelevent tests
    # "baljsn_tokenizer.t",
    # "baltzo_defaultzoneinfocache.t",
    # "bdls_filesystemutil.t",
    # "bslalg_numericformatterutil.t",
    # "bslmf_istransparentpredicate.t",
    # "bslstl_function_invokerutil.t",
    # Related to BufferManager
    "ball_recordstringformatter.t",
    "balst_stacktraceutil.t",
    "bdlma_aligningallocator.t",
    "bdlma_bufferedsequentialallocator.t",
    "bdlma_bufferedsequentialpool.t",
    "bdlma_buffermanager.t",
    "bdlma_localsequentialallocator.t",
    "bdlma_sequentialallocator.t",
    "bdlma_sequentialpool.t",
    # Related to ConcurrentPool
    "bdlcc_sharedobjectpool.t",
    "bdlma_concurrentmultipool.t",
    "bdlma_concurrentpool.t",
    "bdlma_concurrentpoolallocator.t",
    # Related to SimplePool
    "bslstl_simplepool.t",
    "bslstl_treenodepool.t",
    "bslstl_bidirectionalnodepool.t",
]
```


```python
print("+ bde_build_env.py --build-dir=_build --build-type=Release")
exported_vars_output = subprocess.check_output(
    [
        "bde_build_env.py",
        "--build-dir=_build",
        "--build-type=Release",
        "--compiler=clang-12",
    ],
    cwd=bde_dir,
    text=True,
).splitlines()
exported_vars = {
    l[0]: l[1].strip('"')
    for l in (l.split(maxsplit=1)[1].split("=", 1) for l in exported_vars_output)
}
exported_vars = exported_vars | {
    "CXXFLAGS": f"-I{cheapx_dir.parents[1]} -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual",
    "CFLAGS": "-Wno-constant-conversion",
}
for k, v in exported_vars.items():
    print(f"export {k}={v}")
```

    + bde_build_env.py --build-dir=_build --build-type=Release
    export BDE_CMAKE_UPLID=unix-linux-x86_64-4.18.0-clang-12.0.0
    export BDE_CMAKE_UFID=opt_exc_mt_64_cpp17
    export BDE_CMAKE_BUILD_DIR=_build
    export CXX=/opt/apps/llvm/12.0.0/bin/clang++
    export CC=/opt/apps/llvm/12.0.0/bin/clang
    export BDE_CMAKE_TOOLCHAIN=toolchains/linux/clang-default
    export BDE_CMAKE_INSTALL_DIR=/home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_install
    export CXXFLAGS=-I/home/parsa/experiments/allocators-tsbm -Wno-unused-parameter -Wno-unused-variable -Wno-cast-qual
    export CFLAGS=-Wno-constant-conversion


    Using compiler: clang-12.0.0
    Using ufid: opt_exc_mt_64_cpp17
    Using install directory: /home/parsa/experiments/allocators-tsbm/cheap/experimental/bde/_install



```python
def run_on_bde(*cmd):
    cmd_str = " ".join(cmd)
    print(f"+ {cmd_str}")
    
    proc = subprocess.run(
        cmd,
        cwd=bde_dir,
        text=True,
        stderr=subprocess.STDOUT,
        stdout=subprocess.PIPE,
        env=dict(os.environ | exported_vars),
    )
    print(f"- return code: {proc.returncode}")
    return proc

    
def slurm_run_on_bde(*cmd):
    return run_on_bde("srun", "-p", "medusa", *cmd)
```


```python
def nb_log(name, s):
    text = "```console\n" + strip_output(s) + "\n```"
    (nb_dir / f"{name}-Log.md").write_text(text)
```


```python
# Prepend "#define BDE_USE_ORIGINAL_" and set value to 0 or 1
shim_cfg_keys = [
    "BufferManager",
    "ConcurrentPool",
    "SimplePool",
    "BufferAllocator",
    "BufferedSequentialAllocator",
    "SequentialAllocator",
]

bde_cfg_h_orig = bde_cfg_h.read_text()
try:
    for k in shim_cfg_keys:
        cfgd = {k: True for k in shim_cfg_keys}
        cfgd[k] = False
        cfg = "".join([f"#define BDE_USE_ORIGINAL_{k.upper()} {int(v)}\n" for k, v in cfgd.items()])
        ################
        print(f"### Shimmed {k} ###")
        bde_cfg_h.write_text(cfg)
        ################
        clean_bde_build()
        ################
        build_proc = slurm_run_on_bde("cmake_build.py", "configure")
        ################
        build_proc = slurm_run_on_bde("cmake_build.py", "build")
        build_output_lines = [l for l in build_proc.stdout.splitlines() if not "] Building" in l and not "/Carp.pm" in l and not "/sim_cpp11_features.pl" in l and not "] Generating" in l]
        nb_log(f"{k}-Build", "\n".join(build_output_lines))
        ################
        build_proc = slurm_run_on_bde(
            "cmake_build.py",
            "--targets", ",".join(relevant_test_targets),
            "build",
            "--tests", "run",
            "--timeout=30",
            "--keep-going",
        )
        nb_log(f"{k}-Failing-Tests", build_proc.stdout)
finally:
    bde_cfg_h.write_text(bde_cfg_h_orig)
```

    ### Shimmed BufferManager ###
    + rm -rf bde/_build
    + srun -p medusa cmake_build.py configure
    - return code: 0
    + srun -p medusa cmake_build.py build
    - return code: 0
    + srun -p medusa cmake_build.py --targets ball_recordstringformatter.t,balst_stacktraceutil.t,bdlma_aligningallocator.t,bdlma_bufferedsequentialallocator.t,bdlma_bufferedsequentialpool.t,bdlma_buffermanager.t,bdlma_localsequentialallocator.t,bdlma_sequentialallocator.t,bdlma_sequentialpool.t,bdlcc_sharedobjectpool.t,bdlma_concurrentmultipool.t,bdlma_concurrentpool.t,bdlma_concurrentpoolallocator.t,bslstl_simplepool.t,bslstl_treenodepool.t,bslstl_bidirectionalnodepool.t build --tests run --timeout=30 --keep-going
    - return code: 0
    ### Shimmed ConcurrentPool ###
    + rm -rf bde/_build
    + srun -p medusa cmake_build.py configure
    - return code: 0
    + srun -p medusa cmake_build.py build
    - return code: 0
    + srun -p medusa cmake_build.py --targets ball_recordstringformatter.t,balst_stacktraceutil.t,bdlma_aligningallocator.t,bdlma_bufferedsequentialallocator.t,bdlma_bufferedsequentialpool.t,bdlma_buffermanager.t,bdlma_localsequentialallocator.t,bdlma_sequentialallocator.t,bdlma_sequentialpool.t,bdlcc_sharedobjectpool.t,bdlma_concurrentmultipool.t,bdlma_concurrentpool.t,bdlma_concurrentpoolallocator.t,bslstl_simplepool.t,bslstl_treenodepool.t,bslstl_bidirectionalnodepool.t build --tests run --timeout=30 --keep-going
    - return code: 0
    ### Shimmed SimplePool ###
    + rm -rf bde/_build
    + srun -p medusa cmake_build.py configure
    - return code: 0
    + srun -p medusa cmake_build.py build
    - return code: 0
    + srun -p medusa cmake_build.py --targets ball_recordstringformatter.t,balst_stacktraceutil.t,bdlma_aligningallocator.t,bdlma_bufferedsequentialallocator.t,bdlma_bufferedsequentialpool.t,bdlma_buffermanager.t,bdlma_localsequentialallocator.t,bdlma_sequentialallocator.t,bdlma_sequentialpool.t,bdlcc_sharedobjectpool.t,bdlma_concurrentmultipool.t,bdlma_concurrentpool.t,bdlma_concurrentpoolallocator.t,bslstl_simplepool.t,bslstl_treenodepool.t,bslstl_bidirectionalnodepool.t build --tests run --timeout=30 --keep-going
    - return code: 0
    ### Shimmed BufferAllocator ###
    + rm -rf bde/_build
    + srun -p medusa cmake_build.py configure
    - return code: 0
    + srun -p medusa cmake_build.py build
    - return code: 0
    + srun -p medusa cmake_build.py --targets ball_recordstringformatter.t,balst_stacktraceutil.t,bdlma_aligningallocator.t,bdlma_bufferedsequentialallocator.t,bdlma_bufferedsequentialpool.t,bdlma_buffermanager.t,bdlma_localsequentialallocator.t,bdlma_sequentialallocator.t,bdlma_sequentialpool.t,bdlcc_sharedobjectpool.t,bdlma_concurrentmultipool.t,bdlma_concurrentpool.t,bdlma_concurrentpoolallocator.t,bslstl_simplepool.t,bslstl_treenodepool.t,bslstl_bidirectionalnodepool.t build --tests run --timeout=30 --keep-going

