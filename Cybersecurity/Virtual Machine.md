# Virtual Machine

A **Virtual Machine (VM)** is a virtual computer running inside another computer.

A VM acts like a separate computer with its own operating system (like Windows or Ubuntu).

It runs using the hardware resources (CPU, RAM, storage) of the main computer, called the **host**.

The operating system inside the VM is called the **guest OS**.

You can run multiple VMs on one computer, each with different operating systems.

Many services now use **cloud VMs**, where virtual machines run on remote servers instead of your personal computer.

---

## Example

You can run **Ubuntu Linux inside Windows** using a VM without installing Linux on your main system.

---

# 1. What is a Hypervisor?

A **hypervisor** is software that lets you run multiple virtual machines (VMs) on one physical computer.

### Example

One computer can run different operating systems like:

* Windows
* Linux
* Kali Linux

at the same time, each inside its own virtual machine.

The hypervisor creates and manages these VMs.

---

# 2. Types of Hypervisors

There are two types:

| Type   | Name       | Runs On              |
| ------ | ---------- | -------------------- |
| Type 1 | Bare Metal | Directly on hardware |
| Type 2 | Hosted     | On top of an OS      |

---

# 3. Type 1 Hypervisor (Bare Metal)

This hypervisor runs directly on the hardware without an operating system.

### Structure

Hardware
↓
Hypervisor
↓
Virtual Machines

### Advantages

* High performance
* Better security
* Used in data centers and enterprise systems

### Examples

* VMware ESXi
* Microsoft Hyper-V
* Xen

---

# 4. Type 2 Hypervisor (Hosted)

This hypervisor runs on top of an existing operating system.

### Structure

Hardware
↓
Operating System
↓
Hypervisor
↓
Virtual Machines

### Advantages

* Easy to install
* Free or cheaper
* Good for learning and personal use

### Examples

* VMware Workstation
* VMware Player
* Oracle VM VirtualBox

---

# 5. Key Difference

| Feature     | Type 1             | Type 2            |
| ----------- | ------------------ | ----------------- |
| Runs on     | Hardware           | Operating System  |
| Performance | Higher             | Lower             |
| Use         | Companies, servers | Personal learning |

---

# 6. Malware Analysis with VMs

**Malware analysis** means studying malicious software such as viruses, ransomware, etc.

Running malware on a real computer is dangerous, so researchers run it inside a **virtual machine** created using tools like **Oracle VM VirtualBox**.

### Benefits

* Keeps the real computer safe
* Allows monitoring malware behavior
* Collects Indicators of Compromise (IOCs) such as file names, IP addresses, and hashes
* Findings help security tools detect and block malware

---

# 7. Snapshots

A **snapshot** saves the state of a virtual machine.

### Example

Clean VM
↓
Take Snapshot
↓
Run Malware
↓
Restore Snapshot → VM becomes clean again

This avoids reinstalling the system every time.

---

## In Simple Terms

Virtual machines allow researchers to safely run and study malware without risking their real computer.

---

# VMs for Penetration Testing

Penetration testers (ethical hackers) use **Virtual Machines (VMs)** to run security tools safely without affecting their main computer.

Tools for hacking and security testing are usually installed inside a VM running **Kali Linux**, which already includes hundreds of tools like **Nmap** and **Metasploit Framework**.

### Using a VM helps because:

1️⃣ Keeps the host system clean – All tools stay inside the virtual machine.

2️⃣ Easy access to many tools – Kali Linux provides hundreds of security tools in one system.

3️⃣ Avoids corporate security blocks – Some organizations block hacking tools on normal systems, but running them inside a VM avoids this issue.

4️⃣ Easy reset – If something breaks, you can restore the VM using snapshots.

VMs are usually created using software like **Oracle VM VirtualBox**.

### In Simple Words

A VM acts like a safe lab inside your computer where pentesters can test security tools without risking their main system.

---

# VMs for Personal Preference

Sometimes people want to use a different operating system than the one installed on their computer.

For example, most computers come with **Microsoft Windows**, but a user may prefer using **Linux** or another OS.

Normally, to use another OS you would have to replace the current operating system, which can be risky or not allowed—especially on company (corporate) computers.

A **Virtual Machine (VM)** solves this problem.

Using VM software like **Oracle VM VirtualBox**, you can run another operating system inside your existing system.

### Example

Your Computer (Windows or macOS)
│
└── Virtual Machine
        └── Another OS (Linux, Ubuntu, etc.)

### This allows you to:

* Use different operating systems without removing your main OS
* Try new systems safely
* Choose the OS that feels more comfortable or productive

### In Simple Terms

Virtual machines let you run any operating system you like without changing your real system, improving your work experience and productivity.
