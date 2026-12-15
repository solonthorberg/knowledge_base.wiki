# Lecture 02


**What is virtualization?**
Virtualization allows physical computer resources (CPU, RAM, disk, network) to be shared between multiple virtual environments.

**Why use virtualization?**
- Isolation: Contains threats and crashes.
- Sandboxing: Tests unknown files or programs in an isolated environment.
- Multi-tenancy: Different users share the same hardware while remaining separated.
- Cost savings: Better use of physical resources.

**Whos who?**
- Host: The physical computer running the virtual environment.
- Guest: A virtual machine running inside the host.
- Hypervisor (VMM): Software that creates, runs and manages virtual machines. Acts as an intermediary between VMs and physical hardware.
- Orchestrator: Automates container deployment, scaling and networking. Example: Kubernetes.
- Virtual Machine (VM): A virtual computer with its own OS, virtual CPU, RAM, disk and network.

**Types of Hypervisors**
Type 1 Hypervisor (Bare-Metal Hypervisor)
- Runs directly on the host hardware, without an underlying operating system.
- Examples: VMware ESXi, Microsoft Hyper-V, Citrix XenServer, (KVM).
Type 2 Hypervisor (Hosted Hypervisor)
- Runs as an application on top of a conventional host operating system.
- Examples: Oracle VirtualBox, VMware Workstation, (KVM).
Main difference: Type 1 runs directly on hardware, while Type 2 requires a host operating system.


**Virtualization Methods**
**Full Virtualization**
- The hypervisor simulates hardware components for the guest OS.
- The guest OS runs unmodified, believing it has direct access to physical hardware.

Disadvantages:
- Higher overhead without hardware assistance.
- Higher CPU and RAM usage compared to lighter methods.

Hardware-Assisted Virtualization
- Uses special CPU instructions to accelerate virtualization.
- Reduces the virtualization workload of the hypervisor.
- Significantly improves performance.
- Examples: Intel VT-x and AMD-V.

**Paravirtualization / Hybrid Virtualization**
- The guest OS is modified or uses special drivers to be aware that it is running in a virtualized environment.
- Uses special hypercalls to communicate directly with the hypervisor instead of issuing hardware instructions.
- The guest OS and hypervisor cooperate to achieve better performance.

Disadvantages:
- Requires modifications or special drivers for the guest OS kernel.
- Reduced compatibility.
- Largely superseded by hardware-assisted full virtualization.

**OS-Level Virtualization (Containerization)**
- Shared kernel, isolated user space.
- Isolates applications and their dependencies instead of entire operating systems.
- Starts in milliseconds.
- Container images can be moved between machines.
- Examples: Docker, Podman, LXC, Apple Container, WSL Containers.

Disadvantages:
- Less isolation than VMs.
- The shared kernel is a single point of failure or vulnerability.
- All containers must run on the same host OS kernel.

**Emulation**
- Completely simulates the hardware and instruction set of a different system.
- Guest instructions are translated on the fly to run on the host's native architecture.
- Allows software designed for one type of hardware to run on entirely different hardware.

Disadvantage:
- Very high performance overhead due to constant instruction translation.



**Security Issues**

**Virtualization: A New Layer of Risk**
- Virtualization introduces new attack vectors.
- Multiple VMs and containers share a single physical host.
- A security breach can have a wider impact than on isolated physical machines.

**Security Challenges: Inside a Guest**
- VM/Container Escape: Breaking out of the guest and gaining access to the host.
- Hypervisor Vulnerabilities: One vulnerability in the shared hypervisor can affect every guest.
- Resource Exhaustion: One guest consumes resources that should be shared, potentially causing a DoS.

**Security Challenges: Outside a Guest**
- Management Plane: Compromising the management console can give access to the host.
- Insecure Images and Templates: A guest can already be compromised when deployed because of its base image.

**Side Channels: Nothing Has to Break**
- Isolation is logical, but physical hardware is shared.
- Shared resources include CPU caches, branch predictors, vector units and memory controllers.
- Measuring shared resources can reveal information about another guest.
- Nothing is overwritten, and there may be no crash or log entry.
- In cloud environments, users cannot choose or audit who shares their hardware.

**Side Channels: What Has Been Found**
- CPU (Downfall): Recovers data from other users sharing the CPU through vector units.
- GPU (LeftoverLocals): Allows access to another user's or application's local GPU memory.
- Hypervisor: Memory deduplication can reveal another guest's memory address layout.

**Mitigations:**
- Disable memory deduplication.
- Disable or partition SMT.
- Avoid sharing hardware accelerators.
- These measures come at a cost to the provider.

**Security by Method**

Ranked by shared attack surface (smallest to largest):

1. Physical Machine: Physical isolation, but expensive.
2. Type 1 (Bare Metal): A vulnerability in the shared hypervisor can affect every VM.
3. Type 2 (Hosted): Vulnerabilities in the host OS can affect the guests.
4. Containers: All containers share one kernel. A kernel exploit can affect every container. The orchestrator is a high-value target.

Emulation: Strong isolation from the host, but typically not built with security in mind.

**Mitigating Virtualization Security Risks**
- Patch Management: Keep hypervisors, hosts, guests and containers up to date.
- Secure Configuration:
  - Apply the principle of least privilege.
  - Disable unused features and ports.
  - Enforce strong access controls.
- Network Segmentation: Isolate management, guest and host networks.
- Secure Image/Template Management: Scan for vulnerabilities and use trusted sources.
- Monitoring and Logging: Detect unusual activity, VM escapes and resource abuse.
- Guest Hardening.
- Hypervisor/Host Hardening.



**What a Guest VM Is Made Of**
- Disk Image: Contains the guest's partitions and filesystems.
- Config: Virtual CPUs, RAM size, devices, MAC address, etc.
- Firmware State: UEFI variables and boot order.
- Memory State: Present when the guest is paused or saved.

**The Disk Is a File**
- A disk contains blocks, partitions and filesystems.
- A disk image stores these blocks inside a single file.
- Different hypervisors use different formats (RAW, QCOW2, VMDK, VDI).
- The qemu-img tool can convert between different disk image formats.
- Sparse Files: A 20 GB virtual disk can occupy only 2 GB on the host if it is mostly empty.

**Snapshots**
- Disk Snapshot: Old disk blocks are kept, and new writes are stored separately in a delta.
- Memory Snapshot (Saved State): Saves RAM and device state, allowing the VM to resume exactly where it stopped.
- Crash-Consistent: A snapshot of a running guest is like suddenly cutting its power unless pending writes are flushed first.
- Restore is Rollback: Undoes changes but does not repair the system.
- Not a Backup: A snapshot sits on the same disk as the guest and can suffer from the same corruption.

**Where the Guest's Memory Is**
- Running: In the host's RAM and/or a file controlled by the hypervisor.
- Paused or Saved: Inside the saved-state file on the host.
- Host Swap: Parts of the guest's RAM can be stored in the host's swap file.
- Guest Swap: Inside the guest's own disk image.

Whoever controls the hypervisor can read the guest's memory from outside the guest.

**What is a Container?**
A process running on the host's kernel with a restricted view of the system.

- Filesystem: Container image, writable layer and mapped folders from the host.
- Network: Virtual network interfaces, IP addresses and ports.
- Users: User and group IDs. A process inside the container might believe it is root.
- Control Groups (cgroups): Limit resources such as CPU and memory.

----------------------------------------------------------------------------------------------

Further Studies

