# librlimit

librlimit: set rlimit restrictions for any process

# DESCRIPTION

librlimit sets rlimit process restrictions on dynamically
linked executables. The resource limits are enforced using
[`setrlimit(2)`](https://man.iscode.ca/setrlimit.2)
after the executable has loaded any shared libraries.

The shell [`ulimit`](https://man.iscode.ca/bash.1#ulimit-hs-a)
or daemontools
[`softlimit(8)`](https://man.iscode.ca/softlimit.8)
apply to the process lifetime from fork() to exec(). The process will
typically need to perform operations like opening a file descriptor to
linked libraries:

* fork a subprocess
* load shared libraries
* nsswitch: read configuration files

For example:

* ulimit

```bash
$ (ulimit -n 0; ls)
ls: error while loading shared libraries: libselinux.so.1: cannot open shared object file: Error 24
```

* softlimit

```bash
$ softlimit -o 0 ls
ls: error while loading shared libraries: libselinux.so.1: cannot open shared object file: Error 24
```

* librlimit

```bash
LD_PRELOAD=librlimit.so RLIMIT_NOFILE=0 ls
ls: cannot open directory '.': Too many open files
```

# EXAMPLES

```bash
$ LD_PRELOAD=librlimit.so RLIMIT_FSIZE=0 yes > test
File size limit exceeded (core dumped)

$ LD_PRELOAD=librlimit.so RLIMIT_NPROC=0 sh -c "sleep 60 & sleep 60 & sleep 60 & sleep 60"
sh: 0: Cannot fork

$ LD_PRELOAD=librlimit.so RLIMIT_NOFILE=0 cat -n
abc
     1  abc
```

# ENVIRONMENT VARIABLES

LIBRLIMIT_OPT
: set options for the library behaviour (default: 1)
* 0: ignore setrlimit(2) errors
* 1: exit with status 111 on setrlimit(2) errors
* 2: warn on setrlimit(2) errors
* 3: warn on setrlimit(2) errors and exit with status 111

## Resource Limits

Supported resources are platform dependent. See `setrlimit(3)`.

[RLIMIT_AS](https://man.iscode.ca/setrlimit.2#rlimit_as)
: maximum size of process virtual memory (address space)

[RLIMIT_CORE](https://man.iscode.ca/setrlimit.2#rlimit_core)
: maximum size of a core file

[RLIMIT_CPU](https://man.iscode.ca/setrlimit.2#rlimit_cpu)
: limit in seconds on CPU time

[RLIMIT_DATA](https://man.iscode.ca/setrlimit.2#rlimit_data)
: maximum size of the process data segment

[RLIMIT_FSIZE](https://man.iscode.ca/setrlimit.2#rlimit_fsize)
: maximum file size in bytes

[RLIMIT_LOCKS](https://man.iscode.ca/setrlimit.2#rlimit_locks)
: limits the number of `flock(2)` locks and `fcntl(2)` leases

[RLIMIT_MEMLOCK](https://man.iscode.ca/setrlimit.2#rlimit_memlock)
: maximum number of bytes available to be locked into memory

[RLIMIT_MSGQUEUE](https://man.iscode.ca/setrlimit.2#rlimit_msgqueue)
: maximum of bytes allocated for POSIX message queues

[RLIMIT_NICE](https://man.iscode.ca/setrlimit.2#rlimit_nice)
: limits priority of process

[RLIMIT_NOFILE](https://man.iscode.ca/setrlimit.2#rlimit_nofile)
: maximum number of file descriptors

[RLIMIT_NPROC](https://man.iscode.ca/setrlimit.2#rlimit_nproc)
: maximum number of processes

[RLIMIT_RSS](https://man.iscode.ca/setrlimit.2#rlimit_rss)
: maximum number of bytes for a process resident set size

[RLIMIT_RTPRIO](https://man.iscode.ca/setrlimit.2#rlimit_rtprio)
: maximum real-time priority of process

[RLIMIT_RTTIME](https://man.iscode.ca/setrlimit.2#rlimit_rttime)
: limit in microseconds for real-time scheduled CPU time

[RLIMIT_SIGPENDING](https://man.iscode.ca/setrlimit.2#rlimit_sigpending)
: maximum number of queued signals

[RLIMIT_STACK](https://man.iscode.ca/setrlimit.2#rlimit_stack)
: maximum size of process stack

[RLIMIT_SBSIZE](https://man.iscode.ca/freebsd/setrlimit.2#rlimit_sbsize)
: maximum size of all socket buffers (FreeBSD)

[RLIMIT_VMEM](https://man.iscode.ca/freebsd/setrlimit.2#rlimit_vmem)
: virtual process size (incl. mmap) (equivalent to RLIMIT_AS) (FreeBSD)

[RLIMIT_NPTS](https://man.iscode.ca/freebsd/setrlimit.2#rlimit_npts)
: pseudo-terminals (FreeBSD)

[RLIMIT_SWAP](https://man.iscode.ca/freebsd/setrlimit.2#rlimit_swap)
: swap used (FreeBSD)

[RLIMIT_KQUEUES](https://man.iscode.ca/freebsd/setrlimit.2#rlimit_kqueues)
: kqueues allocated (FreeBSD)

[RLIMIT_UMTXP](https://man.iscode.ca/freebsd/setrlimit.2#rlimit_umtxp)
: process-shared umtx (FreeBSD)
