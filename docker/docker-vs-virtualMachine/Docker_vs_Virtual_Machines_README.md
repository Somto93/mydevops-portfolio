# Docker Containers vs Virtual Machines

> **DevOps Bootcamp — Docker Lecture Notes**  
> Based on the supplied lecture transcript. This README follows the tutor's explanations and identifies technical clarifications separately.

## Learning objectives

- Understand how an operating system's kernel and application layer relate to containers and virtual machines.
- Explain what Docker containers and virtual machines virtualize.
- Compare image size, startup time and operating-system compatibility.
- Understand how Docker Desktop allows Linux containers to run on Windows and macOS.

## 1. Why compare Docker and virtual machines?

The tutor begins with a common question: **if virtual machines have existed for a long time, why did Docker become so popular?** Both technologies provide forms of isolation, but they work at different layers of the operating system. That architectural difference affects their size, startup behaviour and compatibility.

## 2. The two operating-system layers

The lecture describes an operating system using two main layers:

1. **Kernel:** The core layer responsible for communicating with and managing hardware resources, including CPU and memory.
2. **Application layer (user space):** The programs and supporting components that run using services provided by the kernel.

```text
+----------------------------------+
| Applications and user-space tools|
+----------------------------------+
| Operating system kernel          |
+----------------------------------+
| Hardware (CPU, RAM, storage)     |
+----------------------------------+
```

The tutor uses Linux distributions such as **Ubuntu**, **Debian** and **Linux Mint** to illustrate that different systems can share the Linux kernel while providing different tools, programs and desktop experiences above it.

## 3. What does Docker virtualize?

**Docker containers isolate applications and their user-space dependencies while using the host environment's kernel.** A Linux-based Docker image includes the application and the files it needs in user space; it does **not** boot a complete, separate Linux kernel for every container.

```text
+--------------------+  +--------------------+
| Container A        |  | Container B        |
| App + dependencies |  | App + dependencies |
+--------------------+  +--------------------+
|        Container runtime          |
+-----------------------------------+
|            Host kernel            |
+-----------------------------------+
|              Hardware             |
+-----------------------------------+
```

**Main takeaway:** Containers share a kernel instead of requiring a full guest OS for each application instance.

## 4. What does a virtual machine virtualize?

A **virtual machine (VM)** has its own guest operating system, including a guest kernel and application layer. It runs on virtualized hardware provided by a hypervisor.

```text
+--------------------+  +--------------------+
| VM A               |  | VM B               |
| Applications       |  | Applications       |
| Guest OS + kernel  |  | Guest OS + kernel  |
+--------------------+  +--------------------+
|              Hypervisor           |
+-----------------------------------+
|         Host / physical hardware  |
+-----------------------------------+
```

The tutor uses **VirtualBox** as a familiar example of VM software.

> **Technical clarification:** Some hypervisors run directly on physical hardware, while others run on top of a host operating system. The essential difference is that a VM has its own guest kernel.

## 5. Docker vs virtual machines: key differences

| Comparison | Docker container | Virtual machine |
|---|---|---|
| **What is isolated** | Applications and their user-space environment | A full guest operating system |
| **Kernel** | Shares the kernel of the environment hosting the container | Has its own guest OS kernel |
| **Image size** | Often smaller | Commonly larger because a full guest OS is included |
| **Startup** | Generally fast; starts the containerized process | Typically slower; boots a guest operating system |
| **OS compatibility** | Requires a compatible kernel for the container's OS family | Can run different guest operating systems when supported by the hypervisor and hardware |
| **Typical benefit** | Lightweight, fast application environments | Full operating-system isolation and flexibility |

### Image size

The tutor explains that Docker images are generally smaller because they do not include a separately bootable OS kernel. VM images often occupy gigabytes, while some container images are only megabytes.

> **Technical clarification:** These are typical tendencies, not fixed size rules. Container images can also become very large depending on their contents.

### Startup speed

Containers generally start faster because Docker does not need to boot a complete guest operating system each time. A VM normally needs to start its guest operating system first.

## 6. Operating-system compatibility

The tutor gives this example:

**Question:** Can a Linux-based Docker image run *directly* on a Windows kernel?

**Answer:** No. A Linux container requires Linux kernel functionality, while a Windows host uses the Windows kernel. They are not directly interchangeable.

```text
Linux container image
          ↓
   Requires Linux kernel
          ↓
Windows kernel alone is not enough
```

A VM differs because it can boot its own compatible guest operating system, provided the virtualization platform supports it.

## 7. How Docker Desktop solves the problem

The tutor explains that Docker was originally developed for Linux. **Docker Desktop** later made it practical for developers using Windows and macOS to run Linux containers.

For Linux containers, Docker Desktop uses a **lightweight Linux virtualized environment** that supplies the Linux kernel they need.

```text
+------------------------------------+
| Windows or macOS                   |
|                                    |
|  Docker Desktop                    |
|  +------------------------------+  |
|  | Lightweight Linux VM         |  |
|  | Linux kernel                 |  |
|  | Docker Engine                |  |
|  | +-------------+              |  |
|  | | Linux       |              |  |
|  | | containers  |              |  |
|  | +-------------+              |  |
|  +------------------------------+  |
+------------------------------------+
```

The tutor's point is that developers on Windows and macOS can use widely available Linux-based images—such as databases and other backend services—without installing those services directly into the host OS.

> **Technical clarification:** Implementation details differ by platform and configuration. Docker Desktop on Windows commonly integrates with WSL 2; the lecture describes the general principle of a lightweight Linux environment providing the required kernel.

## 8. Why Docker became popular

Based on the lecture, the important advantages are:

- **Smaller packaging overhead:** An application can be packaged without an entire guest OS.
- **Faster starts:** Containers do not normally need a separate OS boot.
- **Convenient local development:** Developers can run Linux-based applications and services even when their computers run Windows or macOS through Docker Desktop.

These explain why containers are useful alongside—not necessarily instead of—virtual machines.

## 9. Revision questions

**Q1. What are the two main operating-system layers described in the lecture?**  
The kernel and the applications/user-space layer.

**Q2. Does each Docker container boot its own kernel?**  
No. Linux containers use the kernel of their host environment.

**Q3. Why are VMs generally heavier than containers?**  
VMs include and boot a complete guest operating system.

**Q4. Why can't a Linux container run directly on the Windows kernel?**  
It needs Linux kernel functionality that the Windows kernel does not provide directly.

**Q5. How does Docker Desktop help on Windows and macOS?**  
It provides a Linux environment with the kernel required to run Linux containers.

## 10. Key takeaways

1. **A container packages an application and dependencies, using a shared kernel.**
2. **A virtual machine runs its own guest operating system and kernel.**
3. Containers are generally lighter and faster to start than full VMs.
4. Kernel compatibility matters for container execution.
5. Docker Desktop enables Linux-container development on Windows and macOS using a Linux virtualized environment.

---

**Lecture scope:** This transcript is conceptual. It does not demonstrate Docker CLI commands, container deployment, or VM creation, so none have been invented as lecture steps.
