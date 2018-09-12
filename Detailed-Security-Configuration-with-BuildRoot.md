# BuildRoot Security Options

Following is the Detailed security options available within the Buildroot in coherence with the kernel
**BR2_SSP_STRONG:**<br />
This includes functions that call alloca, and functions with buffers larger than 8 bytes. The guards are initialized when a function is entered and then checked when the function exits. If a guard check fails, an error message is printed and the program exits.

**BR2_RELRO_FULL:**<br />
This option includes the partial configuration, but also marks the GOT as read-only at the cost of initialization time during program loading, i.e every time an executable is started

**BR2_FORTIFY_SOURCE_2:**<br />
This option sets _FORTIFY_SOURCES set to 2 and some more checking is added, but some conforming programs might fail Also adds checks at run-time (detected buffer overflow terminates the program)

**BR2_TARGET_GENERIC_PASSWD_SHA256:**<br />
Very strong, but not ubiquitous, although available in glibc for some time now. Choose only if you are sure your C library understands SHA256 passwords

---

# Kernel Security Options
Following were the general security options provided part of the kernel compilation process, to better fortify the 
kernel for the user programs 

**Make sure kernel page tables have safe permissions:**<br />
CONFIG_DEBUG_KERNEL=N
CONFIG_DEBUG_RODATA=y
CONFIG_STRICT_KERNEL_RWX=y

Report any dangerous memory permissions (not available on all archs):<br />
CONFIG_DEBUG_WX=y

**Provides some protections against SYN flooding:**<br />
CONFIG_SYN_COOKIES=y

**Perform additional validation of various commonly targeted structures:**<br />
CONFIG_DEBUG_CREDENTIALS=y
CONFIG_DEBUG_NOTIFIERS=y
CONFIG_DEBUG_LIST=y
CONFIG_DEBUG_SG=y
CONFIG_BUG_ON_DATA_CORRUPTION=y
CONFIG_SCHED_STACK_END_CHECK=y

**Provide userspace with seccomp BPF API for syscall attack surface reduction:**<br />
CONFIG_SECCOMP=y
CONFIG_SECCOMP_FILTER=y

**Provide userspace with ptrace ancestry protections:**<br />
CONFIG_SECURITY=y
CONFIG_SECURITY_YAMA=y

**Perform usercopy bounds checking:**<br />
CONFIG_HARDENED_USERCOPY=y

**Randomize allocator freelists, harden metadata:**<br />
CONFIG_SLAB_FREELIST_RANDOM=y
CONFIG_SLAB_FREELIST_HARDENED=y

**Allow allocator validation checking to be enabled (see “slub_debug=P” below):**<br />
CONFIG_SLUB_DEBUG=y

**Wipe higher-level memory allocations when they are freed (needs “page_poison=1” command line below):**<br />
CONFIG_PAGE_POISONING=y
CONFIG_PAGE_POISONING_NO_SANITY=n
CONFIG_PAGE_POISONING_ZERO=y

**Adds guard pages to kernel stacks (not all architectures support this yet):**<br />
CONFIG_VMAP_STACK=y

**Perform extensive checks on reference counting:**<br />
CONFIG_REFCOUNT_FULL=y

**Reboot devices immediately if kernel experiences an Oops:**<br />
CONFIG_PANIC_ON_OOPS=y
CONFIG_PANIC_TIMEOUT=-1

**Disallow allocating the first 32k of memory (cannot be 64k due to ARM loader):**<br />
CONFIG_DEFAULT_MMAP_MIN_ADDR=32768

**Make sure PAN emulation is enabled:**<br />
CONFIG_ARM64_SW_TTBR0_PAN=y