Below are the list of security strategies followed by the embedded world to the address the security vulnerabilities, and still there will be always an open hole left uncovered.

**High Assurance Boot(IMX):**<br />
There are lot of acronyms used across the embedded world for the hardware assisted root of trust, being the ROM as the base foundation of the entire board bringup, any security compromise (or) illegal indirection will hamper the entire board security, with the same seriousness in mind, the Boot ROM is made highly robust are enabled with security libraries and hardware mechanisms(such as eFuses) to validate the authenticity of the device, each vendor has a unique way of implementing the details

**Flattened Image Tree:**<br />
**_VerifiedBoot_:**
This can be achieved by digitally signing the u-boot and combo( Linux,RootFs,Configuration), the u-boot verify the digital signature on the next layer before it is loaded and executed. If verification fails, the boot process is halted. The public signature verification keys needed for this can be stored inside the u-boot itself, as the signature on a u-boot also protects the integrity of the key stored in it. 

**_Secured Boot_:**
The very first bootloader component must be stored in and executed from unmodifiable ROM memory and it must use a public signature verification key that is stored in physically write-protected memory (e.g., a one-time programmable memory where to key is written during device initialization in a secure environment) or whose protection can be traced backed to the hardware root of trust

As an example, the raspberry Pie, can act both Verified Boot and Secured Boot:
http://www.cse.chalmers.se/~chrpro/VerifiedBoot.pdf
https://www.op-tee.org/docs/rpi3/

**TrustZone Environment:**<br />
To execute sensitive security function in a trust zone environment, a dedicated co-processor was introduced to delegate the sensitive operations

**Process Integrity Checking:**<br />
As the embedded system unlike a desktop version runs limited amount of processes, Hash values of each process that get loading into the memory should be calculated and prepare a white list of intended process and expected memory consumption, below is the document source from Qualcomm to explain the implementation
https://www.qualcomm.com/media/documents/files/secure-boot-and-image-authentication-technical-overview.pdf

**Secured Communications:**<br />
A public key that is copied to the SSH server(s). Anyone with a copy of the public key can encrypt data which can then only be read by the person who holds the corresponding private key. Once an SSH server receives a public key from a user and considers the key trustworthy, the server marks the key as authorized

A private key that remains (only) with the user. The possession of this key is proof of the user's identity. Only a user in possession of a private key that corresponds to the public key at the server will be able to authenticate successfully