# Overview
The primary purpose of this project is educational: to gain hands-on experience designing, implementing, and extending an interrupt-driven embedded Linux system that interfaces directly with hardware events, rather than relying on software polling or high-level abstractions.

The project is intentionally structured to start with a simple hardware input and progressively increase system complexity, allowing deeper exploration of Linux kernel internals, hardware interrupt handling, and kernel-to-userspace communication.
 
## Software interactions
<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/e0972bb8-16c0-4a07-b4be-3e6d0b07cfde" />

## Use case diagram
<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/92be0363-7c31-4a2a-a39e-6af47baadaa0" />



# Target Build System
This project will be using Buildroot as the team is more comfortable with that build system.

# Hardware Platform
The team will be integrating this project onto an RPI 5 to start with plans to port it to another platform in the future.

The team owns the hardware components so we will be providing our own equipment.

# Open Source Projects Used
N/A

# Previously Discussed Content
The team will be referencing previous work done in the course and may take inspiration from it but we don't have plans to use any of that code.

# New Content
The team is excited about learning more about boot loaders and how to integrate that into a embedded system. Additionally, dealing with hardware driven interrupts will be another exciting topic of interest.

# Shared Material
As mentioned earlier, the team may reference work done in other Buildroot assignments for setup and may use the scripts from those repositories to ensure smooth use of the build tools.

# Source Code Organization

Buildroot or Yocto Repository will be hosted at https://github.com/Coreyboy1820/assignment-finalproject-coreyboy1820

Application1 code for the kernel interrupt driver will be hosted in a repository at https://github.com/Coreyboy1820/RPI-4-Linux-Kernel-hardware-driven-interrupt-driver

Application2 code for the user space interrupt counter will be hosted in a repository at https://github.com/Coreyboy1820/RPI-4-User-Space-Interrupt-Event-Counter.

We request 2 additional repositories for application 1 and 2.

# Team project members:
Corey Kelley ([coreyboy1820](https://github.com/Coreyboy1820)): Developer

# Schedule Page
[Schedule](https://github.com/users/Coreyboy1820/projects/3)