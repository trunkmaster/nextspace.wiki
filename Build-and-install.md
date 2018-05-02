## Core technologies the project is based on
* [CentOS Linux 7](https://www.centos.org) and its technologies (systemd, UDisks2, Xorg, etc.): stable, well supported enterprise level OS.
* Compiler: [Clang](http://www.llvm.org/) 3.8.1
* Objective-C runtime: [libobjc2](https://github.com/gnustep/libobjc2) by David Chisnall.
* Multithreading: [libdispatch](https://github.com/apple/swift-corelibs-libdispatch) by Apple.
* [OpenStep](https://en.wikipedia.org/wiki/OpenStep) implementation: [GNUstep](http://www.gnustep.org). This is where I started from back in 2001. Additional functionality and fixes will go upstream when it will be ready.
* [WindowMaker](https://windowmaker.org/): great window manager. It is still alive and in active development. All changes I'm packaging as a set of patches (to the original 0.95.7 version) which can be pushed upstream project later.

## Available packages

To start acquaintance with project I've prepared packages that are not part of NEXTSPACE. 
They are mandatory to compile NEXTSPACE sources. Here is a brief description of them:
* llvm and clang 3.8.1(llvm-libs, llvm, clang-libs, clang) - compiler
  Note: CentOS Extras repository contains outdated version of clang - 3.4.2
* libdispatch - Grand Central Dispatch multithreading library from Apple. Compiled from sources from https://github.com/apple/swift-corelibs-libdispatch some time ago most probably the 1.3 version.
* libobjc2 - Objective-C runtime with support of Objective-C 2.0 features (https://github.com/gnustep/libobjc2).
* nextspace-core - contains system related files configuration files:
  /etc: Xorg, linker (ld.so.conf.d), user shell profile (profile.d), UDisks2 (polkit and udev), home directory skeleton for newly created user;
  /Library/Preferences: GNUstep configuration file
  /root: additional files for 'root' user. Essential for running Login application.
  /usr/NextSpace: initial NEXTSPACE directory hierarchy with some configuration files.
* nextspace-core-devel - contains prepared GNUstep Make.
* nextspace-gnustep (-devel) - contains patched GNUstep libraries. Version of GNUstep components listed in package name. For example, package nextspace-gnustep-1.24.8_0.24.1-10.el7.centos.x86_64.rpm contains GNUstep Base 1.24.8, GNUstep GUI and Back 0.24.1.

Installation order of prepared packages:

1. llvm-libs, llvm, clang-libs, clang

    `# yum install https://github.com/trunkmaster/nextspace/releases/download/0.8/llvm-libs-3.8.1-1.el7.centos.x86_64.rpm`

    `# yum install https://github.com/trunkmaster/nextspace/releases/download/0.8/llvm-3.8.1-1.el7.centos.x86_64.rpm`

    `# yum install https://github.com/trunkmaster/nextspace/releases/download/0.8/clang-libs-3.8.1-1.el7.centos.x86_64.rpm`

    `# yum install https://github.com/trunkmaster/nextspace/releases/download/0.8/clang-3.8.1-1.el7.centos.x86_64.rpm`

2. libdispatch

    `# yum install https://github.com/trunkmaster/nextspace/releases/download/0.8/libdispatch-1.3-1.el7.centos.x86_64.rpm`

    `# yum install https://github.com/trunkmaster/nextspace/releases/download/0.8/libdispatch-devel-1.3-1.el7.centos.x86_64.rpm`

3. libobjc2

    `# yum install https://github.com/trunkmaster/nextspace/releases/download/0.8/libobjc2-1.8.2-1.el7.centos.x86_64.rpm`

    `# yum install https://github.com/trunkmaster/nextspace/releases/download/0.8/libobjc2-devel-1.8.2-1.el7.centos.x86_64.rpm`

4. nextspace-core

    `# yum install https://github.com/trunkmaster/nextspace/releases/download/0.8/nextspace-core-0.9-1.el7.centos.x86_64.rpm`

    `# yum install https://github.com/trunkmaster/nextspace/releases/download/0.8/nextspace-core-devel-0.9-1.el7.centos.x86_64.rpm`

5. nextspace-gnustep

    `# yum install https://github.com/trunkmaster/nextspace/releases/download/0.8/nextspace-gnustep-1.24.8_0.24.1-10.el7.centos.x86_64.rpm`

    `# yum install https://github.com/trunkmaster/nextspace/releases/download/0.8/nextspace-gnustep-devel-1.24.8_0.24.1-10.el7.centos.x86_64.rpm#

## Build instructions

In general to prepare working NEXTSPACE you need:

1. Install CentOS 7 (virtual machine is OK)
2. Create user you plan to use NEXTSPACE with.
   
   `# adduser <username>`
   
   `# passwd <username>`
3. Install packages listed in pervious section "Available packages"
4. Fetch sources from github:

    `$ git clone https://github.com/trunkmaster/nextspace.git`
    
    `$ cd nextspace`
5. Install devel packages (Build-Requires) listed in 'nextspace-frameworks.spec' inside Frameworks subdir:
   
   `# cd Frameworks`
   
   `# yum install `grep "BuildRequires" nextspace-frameworks.spec | awk -c '{print $2}'``
6. Build frameworks (cd Frameworks; make; make install)

    `$ make && make install`
7. Install devel packages (Build-Requires) listed in 'nextspace-desktop.spec' inside Applications subdir:
   
   `# cd Applications`
   
   `# yum install `grep "BuildRequires" nextspace-desktop.spec | awk -c '{print $2}'``
8. Build applications:

    `$ make && make install`
9. Add login panel service to systemd and start it 

    `# systemctl enable /usr/NextSpace/Apps/Login.app/Resources/loginwindow.service`

    `# systemctl start loginwindow`
10. Done!
