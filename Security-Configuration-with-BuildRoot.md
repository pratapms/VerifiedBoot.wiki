# BuildRoot Security Options

Following is the Detailed security options available within the Buildroot in coherence with the kernel

**BR2_SSP_STRONG:**<br />
This includes functions that call alloca, and functions with buffers larger than 8 bytes. The guards are initialized when a function is entered and then checked when the function exits. If a guard check fails, an error message is printed and the program exits.

**BR2_RELRO_FULL:**<br />
This option includes the partial configuration, but also marks the GOT as read-only at the cost of initialization time during program loading, i.e every time an executable is started

**BR2_TARGET_GENERIC_PASSWD_SHA256:**<br />
Very strong, but not ubiquitous, although available in glibc for some time now. Choose only if you are sure your C library understands SHA256 passwords

**BR2_TOOLCHAIN_BUILDROOT_USE_SSP=y:**<br />
Toolchain support for the SSP support

---

# Kernel Security Options
Following were the general security options provided part of the kernel compilation process, to better fortify the 
kernel for the user programs 

**Page tables have safe permissions:**<br />
- CONFIG_DEBUG_KERNEL=N
- CONFIG_DEBUG_RODATA=y
- CONFIG_STRICT_KERNEL_RWX=y

**Memory permissions (not available on all archs):**<br />
- CONFIG_DEBUG_WX=y

**Protections against SYN flooding:**<br />
- CONFIG_SYN_COOKIES=y

**Validation of various targeted structures:**<br />
- CONFIG_DEBUG_CREDENTIALS=y
- CONFIG_DEBUG_NOTIFIERS=y
- CONFIG_DEBUG_LIST=y
- CONFIG_DEBUG_SG=y
- CONFIG_BUG_ON_DATA_CORRUPTION=y
- CONFIG_SCHED_STACK_END_CHECK=y

**userspace with seccomp:**<br />
- CONFIG_SECCOMP=y
- CONFIG_SECCOMP_FILTER=y

**userspace with ptrace:**<br />
- CONFIG_SECURITY=y
- CONFIG_SECURITY_YAMA=y

**User Copy Bound Checking:**<br />
- CONFIG_HARDENED_USERCOPY=y

**Randomize allocator:**<br />
- CONFIG_SLAB_FREELIST_RANDOM=y
- CONFIG_SLAB_FREELIST_HARDENED=y

**Allow allocator validation:**<br />
- CONFIG_SLUB_DEBUG=y

**Wipe higher-level memory:**<br />
- CONFIG_PAGE_POISONING=y
- CONFIG_PAGE_POISONING_NO_SANITY=n
- CONFIG_PAGE_POISONING_ZERO=y

**Guard Page Stack:**<br />
- CONFIG_VMAP_STACK=y

**Perform extensive checks on reference counting:**<br />
- CONFIG_REFCOUNT_FULL=y

**Reboot devices over Oops:**<br />
- CONFIG_PANIC_ON_OOPS=y
- CONFIG_PANIC_TIMEOUT=-1

**Restrict first 32k of memory:**<br />
- CONFIG_DEFAULT_MMAP_MIN_ADDR=32768

**PAN emulation Check:**<br />
- CONFIG_ARM64_SW_TTBR0_PAN=y