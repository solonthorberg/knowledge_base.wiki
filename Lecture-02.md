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


-








