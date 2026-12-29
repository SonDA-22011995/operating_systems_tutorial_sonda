- [Introducing the Linux operating system](#introducing-the-linux-operating-system)
  - [Core Concepts: OS, Kernel, and Unix](#core-concepts-os-kernel-and-unix)
  - [The "Linux" Identity: GNU + Linux](#the-linux-identity-gnu--linux)
  - [Why Linux Matters](#why-linux-matters)
- [Linux Distributions](#linux-distributions)
  - [What is a Linux Distribution](#what-is-a-linux-distribution)
  - [Common Linux distributions](#common-linux-distributions)
- [The Linux filesystem](#the-linux-filesystem)
  - [What is a File?](#what-is-a-file)
  - [Naming Files](#naming-files)
  - [File system hierachy](#file-system-hierachy)
  - [Understanding file paths](#understanding-file-paths)
    - [Absolute Paths](#absolute-paths)
    - [Relative Paths](#relative-paths)
  - [Understanding the File Commands](#understanding-the-file-commands)
  - [How Data is Stored: The Inode System](#how-data-is-stored-the-inode-system)
  - [The Unix Philosophy: "Everything is a File"](#the-unix-philosophy-everything-is-a-file)
    - [Identifying File Types in the Terminal](#identifying-file-types-in-the-terminal)
  - [Symbolic Links](#symbolic-links)
    - [Working with Symlinks via CLI](#working-with-symlinks-via-cli)
    - [Why use Symbolic Links:](#why-use-symbolic-links)
  - [Hard Links](#hard-links)
    - [What is hardlink?](#what-is-hardlink)
    - [How it Works](#how-it-works)
    - [Working with hard link via CLI](#working-with-hard-link-via-cli)
      - [Creating a Hard Link](#creating-a-hard-link)
      - [Identify a Symlink and View Destination](#identify-a-symlink-and-view-destination)
      - [Copy files with a hard link](#copy-files-with-a-hard-link)
      - [Deleting](#deleting)
        - [How to Completely Delete Data (Find all Hard Links).](#how-to-completely-delete-data-find-all-hard-links)
  - [Hard Links vs. Symbolic Links](#hard-links-vs-symbolic-links)
  - [Inode](#inode)
    - [What is an Inode?](#what-is-an-inode)
    - [Monitoring Inodes](#monitoring-inodes)
    - [Identify physical disk partitions or boundaries of a file](#identify-physical-disk-partitions-or-boundaries-of-a-file)
    - [The Problem: Reaching the Limit](#the-problem-reaching-the-limit)
    - [Solutions to Inode Exhaustion](#solutions-to-inode-exhaustion)
  - [The difference between Buffered and Unbuffered I/O](#the-difference-between-buffered-and-unbuffered-io)
    - [What is an I/O Device?](#what-is-an-io-device)
    - [Unbuffered I/O](#unbuffered-io)
    - [Buffered I/O](#buffered-io)
  - [How devices are handled within a Unix-based system](#how-devices-are-handled-within-a-unix-based-system)
    - [What is a Device?](#what-is-a-device)
    - [Main Types of Devices](#main-types-of-devices)
    - [Practical Interaction](#practical-interaction)
  - [Example pseudo devices](#example-pseudo-devices)
    - [The "Black Hole": `/dev/null`](#the-black-hole-devnull)
    - [Random Data Generators](#random-data-generators)
      - [`/dev/random` (The High-Security Version)](#devrandom-the-high-security-version)
      - [`/dev/urandom` (The Faster Version)](#devurandom-the-faster-version)
    - [Standard Streams: `stdin`, `stdout`, and `stderr`](#standard-streams-stdin-stdout-and-stderr)
  - [`/proc` directory](#proc-directory)
    - [`/proc/cpuinfo`](#proccpuinfo)
    - [`/proc/meminfo`](#procmeminfo)
    - [`/proc/version`](#procversion)
    - [`/proc/uptime`](#procuptime)
    - [`/proc/loadavg`](#procloadavg)
  - [Exploring the Linux filesystem from the command line](#exploring-the-linux-filesystem-from-the-command-line)
- [Managing Users and Groups](#managing-users-and-groups)
  - [Understanding sudo - Elevating privileges: `sudo`](#understanding-sudo---elevating-privileges-sudo)
  - [Temporary change privileges: `sudo`](#temporary-change-privileges-sudo)
    - [What does the sudo command do?](#what-does-the-sudo-command-do)
    - [Configuring sudo access](#configuring-sudo-access)
      - [Those are configured in the file `/etc/sudoers`](#those-are-configured-in-the-file-etcsudoers)
      - [Add user to the `sudo` group](#add-user-to-the-sudo-group)
    - [How can we use sudo in the Terminal ?](#how-can-we-use-sudo-in-the-terminal-)
    - [How to Use `sudo` to Switch Users](#how-to-use-sudo-to-switch-users)
  - [Managing users](#managing-users)
    - [Linux has different kind of users](#linux-has-different-kind-of-users)
    - [Groups](#groups)
    - [On Linux, user information is stored in various files](#on-linux-user-information-is-stored-in-various-files)
      - [Basic account info - `/etc/passwd`](#basic-account-info---etcpasswd)
      - [Find out information about your identity - `id`](#find-out-information-about-your-identity---id)
      - [Encrypted passwords and aging info - `/etc/shadow`](#encrypted-passwords-and-aging-info---etcshadow)
      - [List of groups and their members - `/etc/group`](#list-of-groups-and-their-members---etcgroup)
    - [Managing user](#managing-user)
      - [Creating the User: `useradd`](#creating-the-user-useradd)
      - [Managing Passwords: `passwd`](#managing-passwords-passwd)
      - [Modify user: `usermod`](#modify-user-usermod)
      - [Deleting users: `userdel`](#deleting-users-userdel)
      - [`adduser` / `deluser` (Debian/Ubuntu Specific):](#adduser--deluser-debianubuntu-specific)
  - [How do groups work?](#how-do-groups-work)
    - [Primary Group](#primary-group)
    - [Secondary Groups](#secondary-groups)
    - [Lists the group memberships for a specific user](#lists-the-group-memberships-for-a-specific-user)
    - [Existing groups in Ubuntu](#existing-groups-in-ubuntu)
  - [Managing groups](#managing-groups)
    - [Add a user to a group - `usermod`](#add-a-user-to-a-group---usermod)
      - [`-G`: Change secondary groups](#-g-change-secondary-groups)
      - [`-aG`: Add secondary group](#-ag-add-secondary-group)
    - [Create own groups - `groupadd`](#create-own-groups---groupadd)
    - [Modifying a Group: `groupmod`](#modifying-a-group-groupmod)
    - [Deleting a Group: `groupdel`](#deleting-a-group-groupdel)
  - [Switch user: `su`](#switch-user-su)
    - [Managing Root Access with `su`](#managing-root-access-with-su)
- [File Permissions](#file-permissions)
  - [Why do we need file permissions?](#why-do-we-need-file-permissions)
  - [The Fundamentals of Permissions](#the-fundamentals-of-permissions)
    - [Ownership Levels](#ownership-levels)
    - [Permission Types](#permission-types)
    - [Managing Permissions and Ownership](#managing-permissions-and-ownership)
      - [Changing Permissions - `chmod`](#changing-permissions---chmod)
      - [`chmod` with numeric value](#chmod-with-numeric-value)
      - [Changing Ownership `chown`](#changing-ownership-chown)
      - [How do file permissions work for directories?](#how-do-file-permissions-work-for-directories)
      - [Change permissions / ownership for a whole directory structure](#change-permissions--ownership-for-a-whole-directory-structure)
      - [Use case](#use-case)
  - [Advanced file permissions: `umask`](#advanced-file-permissions-umask)
    - [Why do we need a umask?](#why-do-we-need-a-umask)
    - [How does it work?](#how-does-it-work)
    - [Managing `umask`](#managing-umask)
  - [Sticky bit](#sticky-bit)
    - [For files](#for-files)
    - [For directories](#for-directories)
    - [How can we set the sticky bit?](#how-can-we-set-the-sticky-bit)
    - [How it Works](#how-it-works-1)
    - [Identifying the Sticky Bit](#identifying-the-sticky-bit)
  - [Set user Id (SUID) and Set group Id (SGID)](#set-user-id-suid-and-set-group-id-sgid)
    - [Understanding SUID and SGID](#understanding-suid-and-sgid)
    - [How to Inspect and Identify](#how-to-inspect-and-identify)
    - [Managing the Bits](#managing-the-bits)
    - [Be careful](#be-careful)
  - [Special permissions](#special-permissions)
- [Linux Processes](#linux-processes)
  - [What are processes?](#what-are-processes)
    - [Key Process Attributes](#key-process-attributes)
    - [Process Hierarchy \& Dependencies](#process-hierarchy--dependencies)
  - [The Role of the Kernel](#the-role-of-the-kernel)
  - [Viewing Processes - `ps` command](#viewing-processes---ps-command)
    - [The Basics of `ps`](#the-basics-of-ps)
    - [Viewing All Processes](#viewing-all-processes)
    - [Formatting and Detail](#formatting-and-detail)
    - [Hierarchy and Trees](#hierarchy-and-trees)
    - [Select by PID](#select-by-pid)
    - [Filtering and Navigation](#filtering-and-navigation)
    - [Common and Practical `ps` Commands](#common-and-practical-ps-commands)
  - [Monitoring system activity - `top` command](#monitoring-system-activity---top-command)
    - [Overview](#overview)
    - [Using the `top` command](#using-the-top-command)
    - [Interface \& Display Management](#interface--display-management)
    - [Process Management](#process-management)
    - [Configuration Persistence](#configuration-persistence)
    - [`top` information Fields](#top-information-fields)
  - [Monitoring system activity - `htop` command](#monitoring-system-activity---htop-command)
    - [Installation across Distributions](#installation-across-distributions)
    - [Function Key Shortcuts (The Lower Menu Bar)](#function-key-shortcuts-the-lower-menu-bar)
  - [How does multitasking work?](#how-does-multitasking-work)
  - [The Priority of a Process](#the-priority-of-a-process)
    - [What is Niceness?](#what-is-niceness)
    - [Setting Priority with `nice` and `renice`](#setting-priority-with-nice-and-renice)
  - [Getting the process Id for a program - `pgrep`](#getting-the-process-id-for-a-program---pgrep)
  - [Signal](#signal)
    - [What are Signals?](#what-are-signals)
    - [The Operating System Role](#the-operating-system-role)
    - [What kind of messages do signals deliver?](#what-kind-of-messages-do-signals-deliver)
    - [The signal: SIGINT (Ctrl+C)](#the-signal-sigint-ctrlc)
  - [The `kill` command](#the-kill-command)
  - [More signals we can send to a program](#more-signals-we-can-send-to-a-program)
    - [View all available signals on your system](#view-all-available-signals-on-your-system)
    - [The signal: SIGTERM](#the-signal-sigterm)
    - [The signal: SIGKILL](#the-signal-sigkill)
    - [The signal: SIGHUP (Signal Hangup)](#the-signal-sighup-signal-hangup)
    - [The signal: SIGSTOP (Signal Stop)](#the-signal-sigstop-signal-stop)
    - [The signal: SIGCONT (Signal Continue)](#the-signal-sigcont-signal-continue)
      - [Practical Case Study: Network Behavior with wget](#practical-case-study-network-behavior-with-wget)
    - [SIGTERM vs. SIGINT](#sigterm-vs-sigint)
  - [kill vs. /usr/bin/kill vs. /bin/kill (kill command vs kill program)](#kill-vs-usrbinkill-vs-binkill-kill-command-vs-kill-program)
    - [Shell Built-ins vs. System Executables](#shell-built-ins-vs-system-executables)
    - [Locating the System Executable](#locating-the-system-executable)
    - [Comparing `kill -l` (Built-in) vs. `usr/bin/kill -l` (Executable)](#comparing-kill--l-built-in-vs-usrbinkill--l-executable)
    - [Cross-Shell Variations](#cross-shell-variations)
  - [The killall command](#the-killall-command)
    - [Overview of the killall Command](#overview-of-the-killall-command)
    - [Sending Specific Signals](#sending-specific-signals)
  - [What Happens When a Process Exits?](#what-happens-when-a-process-exits)
    - [Understanding Exit Codes - `$?`](#understanding-exit-codes---)
  - [Orphan Processes](#orphan-processes)
  - [Zombie Processes](#zombie-processes)
    - [Why Do Zombies Happen?](#why-do-zombies-happen)
    - [The Danger of Zombie Processes](#the-danger-of-zombie-processes)
    - [Identifying and Resolving Zombies](#identifying-and-resolving-zombies)
  - [Process states](#process-states)
    - [Running State - R](#running-state---r)
    - [Sleeping / Interruptible Sleep State - S](#sleeping--interruptible-sleep-state---s)
    - [Uninterruptible Sleep State - D](#uninterruptible-sleep-state---d)
    - [Traced / Stopped State (T)](#traced--stopped-state-t)
    - [Zombie State - Z](#zombie-state---z)
- [Job control (Navigate Background and foreground operations)](#job-control-navigate-background-and-foreground-operations)
  - [What is a Job?](#what-is-a-job)
    - [Job vs. Process](#job-vs-process)
  - [Foreground Jobs](#foreground-jobs)
  - [Background Jobs](#background-jobs)
    - [Keyboard Inputs](#keyboard-inputs)
    - [Key Behaviors of Background Jobs:](#key-behaviors-of-background-jobs)
  - [Job management in Bash](#job-management-in-bash)
    - [Listing Background Jobs](#listing-background-jobs)
    - [Bringing Jobs to the Foreground](#bringing-jobs-to-the-foreground)
    - [Send a job to the background or Suspending a Foreground Job](#send-a-job-to-the-background-or-suspending-a-foreground-job)
    - [Resuming a Suspended Job](#resuming-a-suspended-job)
    - [Resume in the Background - `bg`](#resume-in-the-background---bg)
    - [Resume in the Foreground - `fg`](#resume-in-the-foreground---fg)
    - [How can we kill a job (Terminating Jobs)?- `kill`](#how-can-we-kill-a-job-terminating-jobs--kill)
      - [The Critical Role of the Percentage Sign (%)](#the-critical-role-of-the-percentage-sign-)
      - [Bash Built-in kill vs. System kill](#bash-built-in-kill-vs-system-kill)
    - [Stop jobs with output](#stop-jobs-with-output)
      - [The Problem: The Background Output Dilemma](#the-problem-the-background-output-dilemma)
      - [The Solution: The `stty` tostop Feature](#the-solution-the-stty-tostop-feature)
  - [Waiting for background jobs - `wait`](#waiting-for-background-jobs---wait)
    - [The Purpose of the `wait` Command](#the-purpose-of-the-wait-command)
    - [`wait` Command Syntax and Variations](#wait-command-syntax-and-variations)
    - [How to use `wait` command: Chaining Commands with Semicolons](#how-to-use-wait-command-chaining-commands-with-semicolons)
  - [Keep a program running - `nohup`](#keep-a-program-running---nohup)
    - [The Problem: The **SIGHUP** Signal](#the-problem-the-sighup-signal)
    - [The Solution: The `nohup` Command](#the-solution-the-nohup-command)
    - [Core Behaviors of `nohup`](#core-behaviors-of-nohup)
    - [The Anatomy of the Ultimate Background Command](#the-anatomy-of-the-ultimate-background-command)
      - [No Ampersand: `nohup ping google.com`](#no-ampersand-nohup-ping-googlecom)
      - [Ampersand Only: `ping google.com &`](#ampersand-only-ping-googlecom-)
      - [The Combined Approach: `nohup ping google.com &`](#the-combined-approach-nohup-ping-googlecom-)
    - [Under the Hood: Process Parenting and Orphan Adoption](#under-the-hood-process-parenting-and-orphan-adoption)
- [Linux Software Management](#linux-software-management)
  - [What is Package Management?](#what-is-package-management)
  - [Why Package Management is Crucial](#why-package-management-is-crucial)
  - [The DEB package’s anatomy](#the-deb-packages-anatomy)
    - [The Ubuntu \& Debian Relationship](#the-ubuntu--debian-relationship)
    - [dpkg: Debian Package Manager](#dpkg-debian-package-manager)
      - [What is dpkg?](#what-is-dpkg)
      - [Manual Installation](#manual-installation)
    - [Managing sofware packages: `apt` / `apt-get`](#managing-sofware-packages-apt--apt-get)
      - [dpkg vs. apt / apt-get](#dpkg-vs-apt--apt-get)
      - [A package source / repository in apt](#a-package-source--repository-in-apt)
      - [Updating the Package List](#updating-the-package-list)
      - [Managing Packages (Search/List/Install/Remove/Reconfiguring)](#managing-packages-searchlistinstallremovereconfiguring)
      - [Managing upgrades (Upgrading Software)](#managing-upgrades-upgrading-software)
        - [`apt` vs. `apt-get`](#apt-vs-apt-get)
      - [Auto-removing packages](#auto-removing-packages)
    - [How does the sources.list work?](#how-does-the-sourceslist-work)
      - [What is sources.list?](#what-is-sourceslist)
      - [Anatomy of a Repository Line](#anatomy-of-a-repository-line)
    - [Custom repositories](#custom-repositories)
      - [How Custom Repositories](#how-custom-repositories)
      - [The Practical Example: Installing Wine](#the-practical-example-installing-wine)
    - [Third party packages: Personal Package Archive](#third-party-packages-personal-package-archive)
    - [Verifying installation: `debsums`](#verifying-installation-debsums)
      - [What is the Tool?](#what-is-the-tool)
      - [Installation and Core Commands](#installation-and-core-commands)
    - [Dependency management](#dependency-management)
      - [How APT Manages Dependencies](#how-apt-manages-dependencies)
      - [Show dependencies](#show-dependencies)
      - [Conflict resolution](#conflict-resolution)
        - [What is a Dependency Conflict?](#what-is-a-dependency-conflict)
        - [Resolution](#resolution)
        - [Best Practices to Avoid Dependency Conflict](#best-practices-to-avoid-dependency-conflict)
    - [Reconfiguring packages](#reconfiguring-packages)
      - [Practical Example: Managing Locales](#practical-example-managing-locales)
  - [The RPM packages anatomy](#the-rpm-packages-anatomy)
    - [Manual Package Management via rpm](#manual-package-management-via-rpm)
      - [What is an RPM Package?](#what-is-an-rpm-package)
      - [Official CentOS Stream Repositories](#official-centos-stream-repositories)
      - [The Core Limitation: Dependency Hell](#the-core-limitation-dependency-hell)
      - [Manual Installation](#manual-installation-1)
    - [Managing sofware packages: dnf](#managing-sofware-packages-dnf)
      - [Understanding Package Management \& Formats](#understanding-package-management--formats)
      - [Setting Up Repositories](#setting-up-repositories)
      - [Searching for Package](#searching-for-package)
      - [Updating the System](#updating-the-system)
      - [Managing Software (Install/Remove)](#managing-software-installremove)
  - [Package management with snap](#package-management-with-snap)
    - [The Problem with APT (Traditional Package Management)](#the-problem-with-apt-traditional-package-management)
    - [What is SNAP?](#what-is-snap)
    - [The Trade-off](#the-trade-off)
    - [How to Find and Install Snaps](#how-to-find-and-install-snaps)
- [The System Boot Process and systemd](#the-system-boot-process-and-systemd)
  - [What is Boot?](#what-is-boot)
  - [The Bootloader](#the-bootloader)
    - [What is a Bootloader?](#what-is-a-bootloader)
    - [Configuring GRUB2](#configuring-grub2)
      - [Additional variables](#additional-variables)
    - [GRUB Features and System Recovery](#grub-features-and-system-recovery)
      - [Security Trade-offs: Accessibility vs. Hardening](#security-trade-offs-accessibility-vs-hardening)
  - [The Kernel](#the-kernel)
    - [What is the Linux Kernel?](#what-is-the-linux-kernel)
    - [Kernel Modules](#kernel-modules)
      - [What are kernel modules?](#what-are-kernel-modules)
      - [Guarding Updates: Locking the Kernel Version](#guarding-updates-locking-the-kernel-version)
        - [How to Lock the Kernel on Ubuntu (APT)](#how-to-lock-the-kernel-on-ubuntu-apt)
        - [How to Lock the Kernel on CentOS / RHEL (DNF)](#how-to-lock-the-kernel-on-centos--rhel-dnf)
      - [How do we communicate with the hardware?](#how-do-we-communicate-with-the-hardware)
  - [The systemd](#the-systemd)
    - [What is systemd?](#what-is-systemd)
    - [The Historical "init" Link](#the-historical-init-link)
    - [`systemd` is an extensive set of tools](#systemd-is-an-extensive-set-of-tools)
      - [Practical Automation Problems systemd Solves](#practical-automation-problems-systemd-solves)
  - [General structure - `systemd`](#general-structure---systemd)
    - [System mode](#system-mode)
    - [User Mode](#user-mode)
    - [System Mode vs. User Mode](#system-mode-vs-user-mode)
    - [Basic Building Blocks: Units \& Services](#basic-building-blocks-units--services)
    - [The format of a unit file](#the-format-of-a-unit-file)
      - [The Unit Section](#the-unit-section)
      - [The Service Section](#the-service-section)
      - [The Install Section](#the-install-section)
      - [The Timer Section](#the-timer-section)
        - [Monotonic Timers (Relative Time)](#monotonic-timers-relative-time)
        - [Realtime Timers (Calendar Time)](#realtime-timers-calendar-time)
        - [Important Helper Options](#important-helper-options)
        - [Helpful systemd Utilities](#helpful-systemd-utilities)
      - [The Service Slice](#the-service-slice)
        - [Key Attributes in systemd Slices](#key-attributes-in-systemd-slices)
    - [Systemd manages "Units"](#systemd-manages-units)
  - [What is a systemd Target?](#what-is-a-systemd-target)
    - [View current default target](#view-current-default-target)
    - [Change default target](#change-default-target)
    - [Listing Available Targets](#listing-available-targets)
  - [How do we manage a unit? - `systemd`](#how-do-we-manage-a-unit---systemd)
    - [A list of all directories from which unit files - `systemd-analyze unit-paths`](#a-list-of-all-directories-from-which-unit-files---systemd-analyze-unit-paths)
    - [Prints the source files of one or more units](#prints-the-source-files-of-one-or-more-units)
    - [List units](#list-units)
    - [How can we edit a unit](#how-can-we-edit-a-unit)
      - [Edit a unit manually](#edit-a-unit-manually)
      - [Edit a unit using built-in commands](#edit-a-unit-using-built-in-commands)
    - [Get the status of a unit](#get-the-status-of-a-unit)
    - [Change the status of a unit](#change-the-status-of-a-unit)
    - [How to enable / disable a unit](#how-to-enable--disable-a-unit)
      - [The Hook: How Units Bind to systemd targets](#the-hook-how-units-bind-to-systemd-targets)
      - [Enabling a unit](#enabling-a-unit)
        - [Behind the Scenes: The Symlink Machinery](#behind-the-scenes-the-symlink-machinery)
      - [Disabling a unit](#disabling-a-unit)
    - [Show all active timers](#show-all-active-timers)
    - [Editing and Restarting Timers](#editing-and-restarting-timers)
    - [Example](#example)
    - [Inspecting `systemctl status` Metadata](#inspecting-systemctl-status-metadata)
    - [Key Takeaway](#key-takeaway)
    - [Command Reference Table](#command-reference-table)
  - [Project: Let's launch our own program on boot!](#project-lets-launch-our-own-program-on-boot)
    - [The goal in this lecture](#the-goal-in-this-lecture)
    - [Create own unit file](#create-own-unit-file)
      - [Step 1: Create my-network-log.service](#step-1-create-my-network-logservice)
        - [The SElinux Gotcha (CentOS vs. Ubuntu)](#the-selinux-gotcha-centos-vs-ubuntu)
        - [`Requires=` vs. `After=`](#requires-vs-after)
        - [Command line](#command-line)
      - [Step 2: Enable a unit and reboot system](#step-2-enable-a-unit-and-reboot-system)
  - [Project: Schedule tasks for our own program](#project-schedule-tasks-for-our-own-program)
    - [Step 1: Disable my-network-log.service](#step-1-disable-my-network-logservice)
    - [Step 2: Create and enable a timer unit file](#step-2-create-and-enable-a-timer-unit-file)
  - [systemd and logging: journald](#systemd-and-logging-journald)
    - [Introduction](#introduction)
    - [Key features](#key-features)
    - [How Systemd Logging Flows](#how-systemd-logging-flows)
    - [Generating Custom Logs with `systemd-cat`](#generating-custom-logs-with-systemd-cat)
    - [The `journalctl` Command Reference](#the-journalctl-command-reference)
  - [What is a cgroup?](#what-is-a-cgroup)
    - [Core Concepts \& Overview](#core-concepts--overview)
    - [Key Advantages](#key-advantages)
    - [Core Features of Cgroups](#core-features-of-cgroups)
    - [Structural Concepts inside cgroup](#structural-concepts-inside-cgroup)
    - [Command Reference Table](#command-reference-table-1)
  - [Cgroup example: Limit Firefox to 100MB RAM](#cgroup-example-limit-firefox-to-100mb-ram)
    - [Configuration Paths](#configuration-paths)
    - [Step-by-Step Configuration Guide](#step-by-step-configuration-guide)
      - [Step 1: Create the Nested User Directories](#step-1-create-the-nested-user-directories)
      - [Step 2: Define the Slice Unit File](#step-2-define-the-slice-unit-file)
      - [Step 3: Reload the User Daemon](#step-3-reload-the-user-daemon)
      - [Step 4: Launching Applications within a Slice](#step-4-launching-applications-within-a-slice)
      - [Step 5: Troubleshooting Package Wrappers: Native vs. Snap](#step-5-troubleshooting-package-wrappers-native-vs-snap)
      - [How to Find and Target the Real Binary](#how-to-find-and-target-the-real-binary)
- [Cronjobs - Automate and Shedule Tasks](#cronjobs---automate-and-shedule-tasks)
  - [What is a Cron Job?](#what-is-a-cron-job)
  - [Why is Cron Still Important?](#why-is-cron-still-important)
    - [Portability](#portability)
    - [Cron is Widely Supported](#cron-is-widely-supported)
    - [Cron vs. systemd](#cron-vs-systemd)
  - [Cron Implementations](#cron-implementations)
    - [Why are there different cron implementations?](#why-are-there-different-cron-implementations)
    - [Some of the most popular implementations](#some-of-the-most-popular-implementations)
  - [How Cron Jobs Work](#how-cron-jobs-work)
    - [The Cron Daemon](#the-cron-daemon)
    - [The Cron Daemon reads in crontab files](#the-cron-daemon-reads-in-crontab-files)
      - [User-specific crontab files](#user-specific-crontab-files)
      - [System-wide crontab](#system-wide-crontab)
  - [Crontab Format and Scheduling Syntax](#crontab-format-and-scheduling-syntax)
    - [Environment Variables](#environment-variables)
    - [Basic Crontab Format](#basic-crontab-format)
    - [Advanced Scheduling Options](#advanced-scheduling-options)
      - [Minute, Hours, Day, Month](#minute-hours-day-month)
      - [Day of the Week](#day-of-the-week)
  - [How to Manage Crontab](#how-to-manage-crontab)
    - [Creating or Editing the crontab](#creating-or-editing-the-crontab)
    - [List the crontab](#list-the-crontab)
  - [Cron Job Output and Email Notifications on Ubuntu](#cron-job-output-and-email-notifications-on-ubuntu)
  - [Cron Job Output and Email Notifications on REHL (CentOS, Rocky Linux)](#cron-job-output-and-email-notifications-on-rehl-centos-rocky-linux)
  - [Using `flock` to Prevent Overlapping Cron Jobs](#using-flock-to-prevent-overlapping-cron-jobs)
  - [System-Wide Cron Jobs](#system-wide-cron-jobs)
    - [User-Based Cron Jobs](#user-based-cron-jobs)
    - [System-Wide Crontab](#system-wide-crontab-1)
    - [Security of `/etc/crontab`](#security-of-etccrontab)
    - [Format of `/etc/crontab`](#format-of-etccrontab)
    - [Why Use `/etc/crontab`?](#why-use-etccrontab)
  - [Anacron](#anacron)
    - [Why Use Anacron?](#why-use-anacron)
    - [Anacron vs Cron](#anacron-vs-cron)
    - [Anacron on Ubuntu](#anacron-on-ubuntu)
      - [How does anacron work?](#how-does-anacron-work)
        - [The easiest way](#the-easiest-way)
        - [Anacron configuration file](#anacron-configuration-file)
        - [Why are `cron.daily`,`cron.weekly`, and `cron.monthly` in `etc/crontab`](#why-are-crondailycronweekly-and-cronmonthly-in-etccrontab)
        - [How Anacron Executes Jobs](#how-anacron-executes-jobs)
        - [How does it detect low battery power?](#how-does-it-detect-low-battery-power)
    - [Anacron on CentOS](#anacron-on-centos)
      - [Install](#install)
      - [How does anacron work?](#how-does-anacron-work-1)
        - [The easiest way](#the-easiest-way-1)
        - [Anacron configuration file](#anacron-configuration-file-1)
        - [How Anacron Executes Jobs](#how-anacron-executes-jobs-1)
  - [Cron Job Best Practices](#cron-job-best-practices)
    - [Planning and Scheduling](#planning-and-scheduling)
    - [Logging and Error handling](#logging-and-error-handling)
    - [Security](#security)
    - [Test Cron Jobs Before Deployment](#test-cron-jobs-before-deployment)
    - [Different Cron Implementations](#different-cron-implementations)
- [Mounts and Volumes](#mounts-and-volumes)
  - [Storage device](#storage-device)
    - [What is a Storage Device?](#what-is-a-storage-device)
    - [What is it used for?](#what-is-it-used-for)
    - [Common Types of Storage Devices](#common-types-of-storage-devices)
  - [Storage Size Units (KB vs KiB, MB vs MiB, GB vs GiB)](#storage-size-units-kb-vs-kib-mb-vs-mib-gb-vs-gib)
    - [Bit and Byte](#bit-and-byte)
    - [Decimal Units (Base 10)](#decimal-units-base-10)
    - [Binary Units (Base 2)](#binary-units-base-2)
    - [Difference Between Decimal and Binary Units](#difference-between-decimal-and-binary-units)
      - [Example](#example-1)
    - [Historical Confusion](#historical-confusion)
  - [How data is stored](#how-data-is-stored)
  - [Partition Table](#partition-table)
    - [Viewing Partitions with GParted](#viewing-partitions-with-gparted)
      - [Ubuntu Partition Layout](#ubuntu-partition-layout)
  - [Partitioning Schemes](#partitioning-schemes)
    - [What are Partitioning Schemes?](#what-are-partitioning-schemes)
    - [What is partitioning scheme used for?](#what-is-partitioning-scheme-used-for)
    - [Common Partitioning Schemes](#common-partitioning-schemes)
  - [Sector](#sector)
    - [What is a Sector in a Storage Device?](#what-is-a-sector-in-a-storage-device)
    - [Physical Sector vs Logical Sector](#physical-sector-vs-logical-sector)
    - [Why do we need Logical Sectors?](#why-do-we-need-logical-sectors)
    - [Why Does Linux Start Partitions at Sector 2048?](#why-does-linux-start-partitions-at-sector-2048)
    - [How to Check Sector Sizes in Linux](#how-to-check-sector-sizes-in-linux)
  - [Filesystems](#filesystems)
    - [What is a Filesystem?](#what-is-a-filesystem)
    - [Common Linux Filesystems](#common-linux-filesystems)
      - [Ext3: Third extended FS developed](#ext3-third-extended-fs-developed)
      - [Ext4: Fourth version of the extended filesystem](#ext4-fourth-version-of-the-extended-filesystem)
      - [xfs](#xfs)
    - [Filesystems on Other Operating Systems](#filesystems-on-other-operating-systems)
      - [Windows](#windows)
      - [Apple](#apple)
  - [Managing partitions](#managing-partitions)
    - [Creating a New Partition with GParted](#creating-a-new-partition-with-gparted)
    - [Managing Partitions with `parted`](#managing-partitions-with-parted)
      - [Why Use `parted`?](#why-use-parted)
      - [Starting `parted`](#starting-parted)
      - [Selecting a Different Disk](#selecting-a-different-disk)
      - [Recreating the Partition Table](#recreating-the-partition-table)
      - [Creating a New Partition](#creating-a-new-partition)
      - [Naming a Partition](#naming-a-partition)
      - [Creating the Actual Filesystem](#creating-the-actual-filesystem)
      - [Running parted Without the Interactive Shell](#running-parted-without-the-interactive-shell)
  - [Mounting Volumes in Linux](#mounting-volumes-in-linux)
    - [What is a volume?](#what-is-a-volume)
      - [Volume vs Partition](#volume-vs-partition)
    - [What is a mount](#what-is-a-mount)
  - [Desktop Automatic Mounting](#desktop-automatic-mounting)
  - [Manually Mounting a Drive in Linux](#manually-mounting-a-drive-in-linux)
    - [Why Manually Mount a Drive?](#why-manually-mount-a-drive)
    - [List Available Drives](#list-available-drives)
    - [Create a Mount Point](#create-a-mount-point)
      - [Create a directory where the drive will appear](#create-a-directory-where-the-drive-will-appear)
      - [Mount the Drive](#mount-the-drive)
        - [Common options](#common-options)
        - [Mount Options for Filesystems Without Native Permissions (e.g., FAT32, exFAT)](#mount-options-for-filesystems-without-native-permissions-eg-fat32-exfat)
        - [Example Mount Options for ExFAT](#example-mount-options-for-exfat)
        - [Reference table](#reference-table)
      - [If Already Mounted](#if-already-mounted)
      - [Verify the Mount](#verify-the-mount)
      - [Unmount a Drive](#unmount-a-drive)
      - [Common error](#common-error)
  - [Mounting on boot: `/etc/fstab`](#mounting-on-boot-etcfstab)
    - [Why use `/etc/fstab`?](#why-use-etcfstab)
    - [What is `/etc/fstab` format?](#what-is-etcfstab-format)
    - [Example Configuration](#example-configuration)
  - [Mounting an FTP server](#mounting-an-ftp-server)
    - [Prerequisites](#prerequisites)
    - [What is FTP?](#what-is-ftp)
    - [FTP Security](#ftp-security)
    - [Install Required Software](#install-required-software)
    - [Mount an FTP Server](#mount-an-ftp-server)
    - [Allow all users to access](#allow-all-users-to-access)
    - [Storing the credentials in `.netrc` (user and password)](#storing-the-credentials-in-netrc-user-and-password)
      - [Problems:](#problems)
      - [Solution](#solution)
    - [Automatically mount ftp drive through `/etc/fstab`](#automatically-mount-ftp-drive-through-etcfstab)
      - [Step 1: edit `/etc/fstab`](#step-1-edit-etcfstab)
      - [Step 2: Reload the configuration or Reboot](#step-2-reload-the-configuration-or-reboot)
  - [Monitoring Disk Health with SMART `smartctl`](#monitoring-disk-health-with-smart-smartctl)
    - [What is SMART?](#what-is-smart)
    - [How to use SMART?](#how-to-use-smart)
    - [What SMART does and does NOT check](#what-smart-does-and-does-not-check)
  - [Checking File System Errors with `fsck`](#checking-file-system-errors-with-fsck)
    - [Why do file systems get errors?](#why-do-file-systems-get-errors)
    - [`fsck` checks the filesystem, not the physical disk](#fsck-checks-the-filesystem-not-the-physical-disk)
    - [Checking a filesystem](#checking-a-filesystem)
    - [Checking a root filesystem - `/`](#checking-a-root-filesystem---)
    - [Check the filesystem-check logs](#check-the-filesystem-check-logs)
  - [Checking File System Errors Automatically](#checking-file-system-errors-automatically)
    - [Check after an unclean shutdown](#check-after-an-unclean-shutdown)
      - [Genaral](#genaral)
      - [How to enable and disable](#how-to-enable-and-disable)
    - [Periodic filesystem checks](#periodic-filesystem-checks)
      - [General](#general)
      - [Check the filesystem configuration with `tune2fs`](#check-the-filesystem-configuration-with-tune2fs)
      - [Time based](#time-based)
      - [Mount-count based](#mount-count-based)
  - [Repairing a Broken Filesystem with `fsck`](#repairing-a-broken-filesystem-with-fsck)
  - [Resizing Filesystems and Partitions](#resizing-filesystems-and-partitions)
    - [Not every filesystem can be resized](#not-every-filesystem-can-be-resized)
    - [Filesystem and partition are different things](#filesystem-and-partition-are-different-things)
    - [Reducing Filesystems and Partitions](#reducing-filesystems-and-partitions)
      - [Changing filesystem if not support resizing](#changing-filesystem-if-not-support-resizing)
      - [Unmount the filesystem](#unmount-the-filesystem)
      - [Run `fsck` before resizing](#run-fsck-before-resizing)
      - [Shrink the filesystem](#shrink-the-filesystem)
      - [Resize the partition using `parted`](#resize-the-partition-using-parted)
      - [Mounting](#mounting)
    - [Expanding Filesystems and Partitions](#expanding-filesystems-and-partitions)
      - [Conditions for Expanding a Partition](#conditions-for-expanding-a-partition)
      - [Increase the partition size first](#increase-the-partition-size-first)
      - [Grow the ext4 file system](#grow-the-ext4-file-system)
- [Logical Volume Manager - LVM](#logical-volume-manager---lvm)
  - [The problem with traditional partitioning](#the-problem-with-traditional-partitioning)
  - [The idea behind LVM](#the-idea-behind-lvm)
  - [LVM Architecture and Terminology](#lvm-architecture-and-terminology)
    - [Traditional storage vs LVM](#traditional-storage-vs-lvm)
    - [Physical Volume (PV)](#physical-volume-pv)
    - [Volume Group (VG)](#volume-group-vg)
    - [Logical Volume (LV)](#logical-volume-lv)
  - [Initializing LVM Physical Volumes](#initializing-lvm-physical-volumes)
  - [Creating a Volume Group (VG)](#creating-a-volume-group-vg)
  - [Creating Logical Volumes (LVs)](#creating-logical-volumes-lvs)
  - [Modifying Physical Volumes (PVs)](#modifying-physical-volumes-pvs)
    - [Add a new Physical Volume to a Volume Group](#add-a-new-physical-volume-to-a-volume-group)
    - [Remove a Physical Volume from a Volume Group](#remove-a-physical-volume-from-a-volume-group)
      - [Use `pvmove` to move the data](#use-pvmove-to-move-the-data)
      - [Remove the PV from the Volume Group](#remove-the-pv-from-the-volume-group)
      - [Remove the Physical Volume itself](#remove-the-physical-volume-itself)
      - [What happens to the LVM flag?](#what-happens-to-the-lvm-flag)
  - [Extending and Reducing Logical Volumes](#extending-and-reducing-logical-volumes)
    - [Extending a Logical Volume](#extending-a-logical-volume)
      - [Adding space to the Volume Group is not enough](#adding-space-to-the-volume-group-is-not-enough)
      - [Extending a Logical Volume](#extending-a-logical-volume-1)
        - [Requirement](#requirement)
        - [Extend to a specific amount](#extend-to-a-specific-amount)
        - [Increase by a specific amount](#increase-by-a-specific-amount)
        - [What if `--resizefs` was forgotten?](#what-if---resizefs-was-forgotten)
    - [Reducing a Logical Volume](#reducing-a-logical-volume)
  - [Deleting the LVM Setup (Delete every thing)](#deleting-the-lvm-setup-delete-every-thing)
    - [Unmount the Logical Volumes first](#unmount-the-logical-volumes-first)
    - [Remove the Logical Volumes](#remove-the-logical-volumes)
    - [Remove the Volume Group](#remove-the-volume-group)
    - [Remove the Physical Volumes](#remove-the-physical-volumes)
  - [LVM - Addition feature](#lvm---addition-feature)
    - [Redundant Array of Independent Disks - RAID](#redundant-array-of-independent-disks---raid)
      - [Introduction](#introduction-1)
      - [What is the **Striping**?](#what-is-the-striping)
      - [What is the **Mirroring**?](#what-is-the-mirroring)
      - [What is the **Parity**?](#what-is-the-parity)
      - [RAID 0 — Striping](#raid-0--striping)
        - [Advantages](#advantages)
        - [Disadvantages](#disadvantages)
      - [RAID 1 — Mirroring](#raid-1--mirroring)
        - [Advantages](#advantages-1)
        - [Disadvantages](#disadvantages-1)
      - [RAID 5 — Striping with Distributed Parity](#raid-5--striping-with-distributed-parity)
        - [Advantages](#advantages-2)
        - [Disadvantages](#disadvantages-2)
      - [RAID 6 — Double Parity](#raid-6--double-parity)
        - [Advantages](#advantages-3)
        - [Disadvantages](#disadvantages-3)
      - [RAID 10 — Mirroring + Striping](#raid-10--mirroring--striping)
        - [Advantages](#advantages-4)
        - [Disadvantages](#disadvantages-4)
    - [LVM on top of RAID](#lvm-on-top-of-raid)
    - [Thin Volumes](#thin-volumes)
    - [LVM Snapshots](#lvm-snapshots)
- [Networking](#networking)
  - [What Is the Internet?](#what-is-the-internet)
  - [How Data Travels](#how-data-travels)
  - [IP Address](#ip-address)
  - [The `ip` command: Inspecting network configurations](#the-ip-command-inspecting-network-configurations)
    - [What is the `ip` Command?](#what-is-the-ip-command)
    - [Viewing Network Configuration](#viewing-network-configuration)
  - [Wireshark](#wireshark)
    - [What is Wireshark?](#what-is-wireshark)
    - [Installing Wireshark on Linux](#installing-wireshark-on-linux)
    - [Filtering Traffic](#filtering-traffic)
      - [Filtering by Protocol](#filtering-by-protocol)
      - [Filtering by IP Address](#filtering-by-ip-address)
      - [Filtering by Port](#filtering-by-port)
      - [Combining Filters](#combining-filters)
  - [The OSI Model](#the-osi-model)
    - [What is the OSI Model?](#what-is-the-osi-model)
    - [The 7 OSI Layers](#the-7-osi-layers)
      - [Layer 1 — Physical](#layer-1--physical)
      - [Layer 2 — Data Link](#layer-2--data-link)
      - [Layer 3 — Network](#layer-3--network)
      - [Layer 4 — Transport](#layer-4--transport)
      - [Layer 5 — Session](#layer-5--session)
      - [Layer 6 — Presentation](#layer-6--presentation)
      - [Layer 7 — Application](#layer-7--application)
  - [Physical Layer - Layer 1](#physical-layer---layer-1)
    - [What is the Physical Layer?](#what-is-the-physical-layer)
    - [Common Layer 1 Problems](#common-layer-1-problems)
    - [Controlling the Physical Layer with `ip` command](#controlling-the-physical-layer-with-ip-command)
      - [Network Interface](#network-interface)
        - [Physical Network Interface](#physical-network-interface)
        - [Virtual Network Interface](#virtual-network-interface)
      - [Identify the network interface](#identify-the-network-interface)
      - [Enabling and Disabling a Network Interface](#enabling-and-disabling-a-network-interface)
  - [Data Link Layer - Layer 2](#data-link-layer---layer-2)
    - [What is the Data Link Layer?](#what-is-the-data-link-layer)
    - [Responsibilities](#responsibilities)
    - [Data Link Layer Sublayers](#data-link-layer-sublayers)
    - [Ethernet (IEEE 802.3)](#ethernet-ieee-8023)
    - [Wi-Fi (IEEE 802.11)](#wi-fi-ieee-80211)
    - [What Is a MAC Address?](#what-is-a-mac-address)
      - [Practical Demonstration with Wireshark](#practical-demonstration-with-wireshark)
    - [Network devices](#network-devices)
  - [Network Layer - Layer 3](#network-layer---layer-3)
    - [Data Link Layer vs. Network Layer](#data-link-layer-vs-network-layer)
    - [What Is a Network?](#what-is-a-network)
    - [IP Addresses and Routing](#ip-addresses-and-routing)
      - [Useful Linux commands](#useful-linux-commands)
    - [Inspecting Network Packets with Wireshark](#inspecting-network-packets-with-wireshark)
      - [Layer 3 – Network](#layer-3--network-1)
      - [Layer 2 – Data link](#layer-2--data-link-1)
    - [Subnets](#subnets)
      - [What Is a Subnet?](#what-is-a-subnet)
      - [Why Do We Need Subnets?](#why-do-we-need-subnets)
    - [Subnet Masks and CIDR Notation](#subnet-masks-and-cidr-notation)
      - [What Is a Subnet Mask?](#what-is-a-subnet-mask)
      - [How Does a Subnet Mask Work?](#how-does-a-subnet-mask-work)
        - [Logical AND Rules](#logical-and-rules)
        - [Example: Destination on the Same Network](#example-destination-on-the-same-network)
      - [Subnet Mask in Binary](#subnet-mask-in-binary)
      - [CIDR Notation](#cidr-notation)
      - [How Does a Subnet Mask Determine Network Size?](#how-does-a-subnet-mask-determine-network-size)
      - [Inspecting the Subnet Mask on Linux](#inspecting-the-subnet-mask-on-linux)
    - [Network Communication](#network-communication)
      - [Communicating Within a Local Network](#communicating-within-a-local-network)
      - [Communicating With the Internet](#communicating-with-the-internet)
    - [How Devices Determine the Destination MAC Address](#how-devices-determine-the-destination-mac-address)
      - [IP Packets and Ethernet Frames](#ip-packets-and-ethernet-frames)
      - [How Does a Computer Find the Destination MAC Address?](#how-does-a-computer-find-the-destination-mac-address)
      - [ARP Cache](#arp-cache)
      - [ARP Broadcast Messages](#arp-broadcast-messages)
    - [Managing IP Addresses in Linux (Viewing/Adding/Removing IP Address)](#managing-ip-addresses-in-linux-viewingaddingremoving-ip-address)
      - [Viewing IP Addresses](#viewing-ip-addresses)
      - [Adding an IP Address](#adding-an-ip-address)
      - [Removing an IP Address](#removing-an-ip-address)
      - [Dynamic IP Addresses and DHCP](#dynamic-ip-addresses-and-dhcp)
      - [DHCP Reservation](#dhcp-reservation)
      - [Configure a Persistent Static IP Address Using Netplan](#configure-a-persistent-static-ip-address-using-netplan)
    - [Inspecting and Modifying Network Routes in Linux](#inspecting-and-modifying-network-routes-in-linux)
      - [What Is a Routing Table?](#what-is-a-routing-table)
      - [Inspecting the Routing Table](#inspecting-the-routing-table)
      - [Inspecting the Route to a Specific Destination](#inspecting-the-route-to-a-specific-destination)
      - [Adding a Route](#adding-a-route)
      - [Removing a Route](#removing-a-route)
      - [Why configure routes manually?](#why-configure-routes-manually)
        - [Scenario 1: A computer on the secondary LAN accesses the Internet](#scenario-1-a-computer-on-the-secondary-lan-accesses-the-internet)
        - [Scenario 2: A computer on the secondary LAN accesses a computer on the main LAN](#scenario-2-a-computer-on-the-secondary-lan-accesses-a-computer-on-the-main-lan)
        - [Scenario 3: A computer on the main LAN accesses the secondary LAN](#scenario-3-a-computer-on-the-main-lan-accesses-the-secondary-lan)
    - [Dynamic Host Configuration Protocol - DHCP](#dynamic-host-configuration-protocol---dhcp)
      - [What is DHCP?](#what-is-dhcp)
      - [Main Components of DHCP](#main-components-of-dhcp)
        - [DHCP Server](#dhcp-server)
        - [DHCP Client](#dhcp-client)
        - [DHCP Relay Agent](#dhcp-relay-agent)
      - [DHCP Process (DORA)](#dhcp-process-dora)
      - [DHCP Packet Analysis Using Wireshark](#dhcp-packet-analysis-using-wireshark)
        - [Why are only two messages (DHCP Request, DHCP Acknowledge) captured instead of four?](#why-are-only-two-messages-dhcp-request-dhcp-acknowledge-captured-instead-of-four)
      - [Inspecting DHCP Logs on Ubuntu](#inspecting-dhcp-logs-on-ubuntu)
        - [Using systemd-networkd.service](#using-systemd-networkdservice)
        - [Using NetworkManager.service](#using-networkmanagerservice)
    - [The Ping Application (ICMP)](#the-ping-application-icmp)
      - [What is Ping?](#what-is-ping)
      - [How to Use Ping](#how-to-use-ping)
      - [Understanding Ping Failures](#understanding-ping-failures)
      - [Practical Commands Cheat Sheet](#practical-commands-cheat-sheet)
    - [Traceroute – Network Diagnostic Tool](#traceroute--network-diagnostic-tool)
      - [What is Traceroute?](#what-is-traceroute)
      - [How to Use Traceroute](#how-to-use-traceroute)
      - [Understanding Traceroute Output](#understanding-traceroute-output)
      - [Different Network Paths](#different-network-paths)
      - [Routing Problems Traceroute Can Help Identify](#routing-problems-traceroute-can-help-identify)
      - [How Does Traceroute Work?](#how-does-traceroute-work)
        - [Understanding TTL (Time To Live)](#understanding-ttl-time-to-live)
        - [ICMP Time Exceeded](#icmp-time-exceeded)
        - [Step-by-Step: How Traceroute Discovers Routers](#step-by-step-how-traceroute-discovers-routers)
- [Introducing the Linux shell](#introducing-the-linux-shell)
  - [What is a shell?](#what-is-a-shell)
  - [Identifying Commands](#identifying-commands)
    - [Shell command types - `type`](#shell-command-types---type)
    - [Display an Executable’s Location - `which`](#display-an-executables-location---which)
  - [Explaining the command structure](#explaining-the-command-structure)
  - [Consulting the manual](#consulting-the-manual)
  - [Wildcards (File name expansion - Globbing)](#wildcards-file-name-expansion---globbing)
    - [The Asterisk (`*`) Wildcard](#the-asterisk--wildcard)
    - [The Single Character Wildcard (?)](#the-single-character-wildcard-)
    - [Square Brackets (\[\]) and Ranges](#square-brackets--and-ranges)
    - [The Globstar (`**`)](#the-globstar-)
    - [Wildcards](#wildcards)
    - [Commonly Used Character Classes](#commonly-used-character-classes)
    - [Pattern Examples](#pattern-examples)
  - [Pitfalls of Globbing](#pitfalls-of-globbing)
    - [The Problem: File Names as Commands](#the-problem-file-names-as-commands)
  - [Standard streams: stdin, stdout, stderr](#standard-streams-stdin-stdout-stderr)
    - [Redirecting Standard Output](#redirecting-standard-output)
    - [Why Redirection Sometimes "Fails"](#why-redirection-sometimes-fails)
  - [Redirect Standard Error](#redirect-standard-error)
    - [Why Redirect Standard Error?](#why-redirect-standard-error)
    - [Redirection Syntax](#redirection-syntax)
  - [Redirect stderr to stdout](#redirect-stderr-to-stdout)
    - [Why Redirect stderr to stdout?](#why-redirect-stderr-to-stdout)
    - [The Syntax](#the-syntax)
    - [Redirection is Sequential](#redirection-is-sequential)
      - [Case 1: The Successful Redirect (`> file 2>&1`)](#case-1-the-successful-redirect--file-21)
      - [Case 2: The Failed Redirect (`2>&1 > out.txt`)](#case-2-the-failed-redirect-21--outtxt)
      - [Summary](#summary)
  - [Disposing of Unwanted Output](#disposing-of-unwanted-output)
  - [What about stdin](#what-about-stdin)
  - [The Stdin Redirector (`<`)](#the-stdin-redirector-)
  - [Chaining Concepts](#chaining-concepts)
  - [Pipes - Data processing through command chaining](#pipes---data-processing-through-command-chaining)
    - [What is a Pipe?](#what-is-a-pipe)
    - [Practical Examples:](#practical-examples)
  - [Environment variables](#environment-variables-1)
    - [The Nature of Environment Variables](#the-nature-of-environment-variables)
    - [Definition and Conventions](#definition-and-conventions)
    - [Viewing Variables](#viewing-variables)
    - [Accessing Variables](#accessing-variables)
    - [`SHELL` variable](#shell-variable)
    - [`HOME` The Home Directory](#home-the-home-directory)
      - [Why Relying on $HOME is Often Safer](#why-relying-on-home-is-often-safer)
    - [`PWD` \& `OLDPWD` (The Path Tracking)](#pwd--oldpwd-the-path-tracking)
    - [`USER` The Unix Username](#user-the-unix-username)
    - [`PS1` variable](#ps1-variable)
    - [Creating and Deleting Environment Variables](#creating-and-deleting-environment-variables)
      - [Creating Variables - `export`](#creating-variables---export)
      - [Modifying Variables](#modifying-variables)
      - [Deleting Variables - `unset`](#deleting-variables---unset)
    - [`PATH` environment variable](#path-environment-variable)
      - [What is the `PATH` Variable?](#what-is-the-path-variable)
      - [How It Works](#how-it-works-2)
      - [Modiffy `PATH` variable](#modiffy-path-variable)
    - [Creating custom executable file](#creating-custom-executable-file)
      - [The Shebang - `#!`](#the-shebang---)
    - [Storing custom shell configurations](#storing-custom-shell-configurations)
      - [Interactive Login Shell](#interactive-login-shell)
      - [Interactive Non-Login Shell:](#interactive-non-login-shell)
      - [Non-Interactive Non-Login Shell](#non-interactive-non-login-shell)
      - [Non-Interactive Login Shell](#non-interactive-login-shell)
  - [Alias](#alias)
    - [What is an Alias?](#what-is-an-alias)
    - [Viewing Alias](#viewing-alias)
    - [Managing Aliases](#managing-aliases)
    - [Making Aliases Permanent](#making-aliases-permanent)
  - [Configure the Bash shell](#configure-the-bash-shell)
    - [`shopt` vs `set`: Why both?](#shopt-vs-set-why-both)
    - [`set` Command](#set-command)
      - [Key Feature: X-Trace](#key-feature-x-trace)
    - [`shopt` command](#shopt-command)
      - [Practical Examples](#practical-examples-1)
  - [Command substitution](#command-substitution)
  - [Style terminal line use `tput` and `infocmp` command](#style-terminal-line-use-tput-and-infocmp-command)
  - [Shell expansions](#shell-expansions)
    - [Filename expansion or Pathname Expansion](#filename-expansion-or-pathname-expansion)
    - [Tilde expansion - `~`](#tilde-expansion---)
    - [Variable expansion - `$`](#variable-expansion---)
    - [Shell Parameter Expansion](#shell-parameter-expansion)
    - [Arithmetic Expansion](#arithmetic-expansion)
    - [Word Splitting](#word-splitting)
      - [What is Word Splitting?](#what-is-word-splitting)
      - [The Role of IFS](#the-role-of-ifs)
      - [Disabling Splitting with Quotes - `' '`](#disabling-splitting-with-quotes----)
    - [No Quotes vs Single Quotes `''` vs Double Quotes `""`](#no-quotes-vs-single-quotes--vs-double-quotes-)
    - [Shell expensions: Be careful!](#shell-expensions-be-careful)
      - [The Danger of "Accidental" Commands](#the-danger-of-accidental-commands)
      - [Filenames as Flags (The "Minus" Problem)](#filenames-as-flags-the-minus-problem)
      - [The "Golden Rule" of Variables](#the-golden-rule-of-variables)
      - [Best practice](#best-practice)
    - [Escaping](#escaping)
      - [Handling Whitespace](#handling-whitespace)
      - [Printing Quotes](#printing-quotes)
      - [The "Single Quote" Exception](#the-single-quote-exception)
      - [The Conflict: Shell vs. Command (Escaped parentheses `()`)](#the-conflict-shell-vs-command-escaped-parentheses-)
    - [Brace expansion](#brace-expansion)
    - [Command substitution](#command-substitution-1)
    - [Process Substitution](#process-substitution)
      - [Output-to-Input Substitution](#output-to-input-substitution)
      - [Input-from-Output Substitution](#input-from-output-substitution)
  - [Choosing the Right Tool: Pipe vs. Substitutions](#choosing-the-right-tool-pipe-vs-substitutions)
    - [Use Pipe `|`](#use-pipe-)
    - [Use Process Substitution `<(command)`](#use-process-substitution-command)
    - [Use Command Substitution `$()`](#use-command-substitution-)
- [Bash Shell](#bash-shell)
  - [Shell autocompletion](#shell-autocompletion)
  - [How to execute several commands](#how-to-execute-several-commands)
  - [Ending a Terminal Session](#ending-a-terminal-session)
  - [Searching History](#searching-history)
  - [Essential Terminal Keyboard Shortcuts](#essential-terminal-keyboard-shortcuts)
    - [Command Editing Shortcuts](#command-editing-shortcuts)
  - [Other](#other)
    - [The `echo` command](#the-echo-command)
    - [The `date` command](#the-date-command)
      - [Common Format Placeholders](#common-format-placeholders)
      - [Adding/Subtracting Time from a Specific Date](#addingsubtracting-time-from-a-specific-date)
      - [Practical Problems \& Solutions](#practical-problems--solutions)
  - [Basic file operations](#basic-file-operations)
    - [The `pwd` command](#the-pwd-command)
    - [The `cd` command](#the-cd-command)
    - [Listing files - The `ls` Command](#listing-files---the-ls-command)
    - [Create files - The `touch` command](#create-files---the-touch-command)
    - [Creating directories - The `mkdir` Command](#creating-directories---the-mkdir-command)
    - [Moving and renaming files - The `mv` Command](#moving-and-renaming-files---the-mv-command)
    - [Copying and moving files - The `cp` Command](#copying-and-moving-files---the-cp-command)
    - [Deleting files - The `rm` Command](#deleting-files---the-rm-command)
    - [Deleting directories - The `rmdir` Command](#deleting-directories---the-rmdir-command)
    - [Disk Usage (`du` command)](#disk-usage-du-command)
    - [Read file Command (`cat`,`head`, `tail`)](#read-file-command-cathead-tail)
      - [The `cat` Command](#the-cat-command)
      - [`head` and `tail` Commands](#head-and-tail-commands)
      - [The `less` command](#the-less-command)
      - [The Word Count Program (`wc` command)](#the-word-count-program-wc-command)
  - [Commands for file properties](#commands-for-file-properties)
    - [The `stat` command](#the-stat-command)
  - [Commands for locating files](#commands-for-locating-files)
    - [The `which` command](#the-which-command)
    - [The `find` Command](#the-find-command)
      - [Operators](#operators)
      - [Predefined Actions](#predefined-actions)
      - [User-Defined Actions](#user-defined-actions)
      - [xargs](#xargs)
      - [Find file types](#find-file-types)
      - [Search by filename](#search-by-filename)
      - [Find Permission Mode](#find-permission-mode)
      - [Search by Group](#search-by-group)
      - [Search by User ID](#search-by-user-id)
      - [Find Size Units](#find-size-units)
      - [Search by modified or accessed or created time](#search-by-modified-or-accessed-or-created-time)
      - [Find Tests](#find-tests)
  - [How to edit files](#how-to-edit-files)
  - [Pipelines](#pipelines)
    - [The `tee` command](#the-tee-command)
    - [The `grep` Command](#the-grep-command)
  - [Text Processing](#text-processing)
    - [The `sort` command](#the-sort-command)
      - [Practical Use Case - Standard:](#practical-use-case---standard)
      - [Practical Use Case - Using Pipes:](#practical-use-case---using-pipes)
      - [Practical Use Case - Check a file is already sorted](#practical-use-case---check-a-file-is-already-sorted)
      - [Practical Use Case - Sorts the file and removes duplicates in a single step](#practical-use-case---sorts-the-file-and-removes-duplicates-in-a-single-step)
      - [Practical Use Case - Sorts by a specific column](#practical-use-case---sorts-by-a-specific-column)
      - [Multiple sort keys](#multiple-sort-keys)
      - [Offsets in `--key` or `-k`](#offsets-in---key-or--k)
      - [Some files don’t use tabs and spaces as field delimiters](#some-files-dont-use-tabs-and-spaces-as-field-delimiters)
      - [Practical Use Case - Finding the part of the line used to sort](#practical-use-case---finding-the-part-of-the-line-used-to-sort)
    - [The `uniq` command](#the-uniq-command)
    - [The `tr` command](#the-tr-command)
    - [The `rev` Command (Reverse Command)](#the-rev-command-reverse-command)
    - [The `cut` command](#the-cut-command)
      - [Cutting by Bytes (-b)](#cutting-by-bytes--b)
      - [Cutting by Characters (-c)](#cutting-by-characters--c)
      - [Cutting by Fields (-f)](#cutting-by-fields--f)
    - [The `sed` command](#the-sed-command)
      - [s (substitute) command.](#s-substitute-command)


# Introducing the Linux operating system

## Core Concepts: OS, Kernel, and Unix

- Operating System (OS): The system software that manages hardware and provides services (like UI and networking) for programs.

- Kernel: The "heart" of the OS. It is the specific layer responsible for managing the processor, memory, and hardware devices.

- Unix: A powerful, multi-user, and multitasking OS that serves as the architectural foundation for most modern systems (including macOS/iOS).

## The "Linux" Identity: GNU + Linux

**The term "Linux" as we use it today is actually a combination of two distinct projects:**

- The GNU Project (1983): Created by Richard Stallman with the goal of building a completely free and open-source Unix-like OS. It provided the utilities and tools (shell, compilers, etc.) but lacked a working kernel for a long time.

- The Linux Kernel (1991): Created by Linus Torvalds to manage hardware. It was released under the GPL (General Public License), ensuring the source code remains free and modifiable.

- Technical Distinction: Technically, what we use is GNU/Linux. The Linux kernel handles the hardware, while the GNU tools provide the user environment. In common language, we simply call the entire package "Linux."

## Why Linux Matters

- Versatility: It runs everything from massive data centers and cloud servers to Android smartphones and IoT devices.

- Unix-like: It replicates the power of the original proprietary Unix systems but remains open-source and free to modify.

- Multi-user/Multitasking: It inherently supports different permission levels and running multiple apps simultaneously, making it highly secure and efficient.

# Linux Distributions

## What is a Linux Distribution

- A Linux distribution (or "distro") is an operating system built on top of the GNU/Linux core (the Kernel plus GNU software).
  - **Customization**: Each distro adds specific software and default configurations to cater to different user groups.

  - **Software Overlap**: While many tools (like web servers) are available across all distros, the way they are configured or managed may vary slightly.

  - **Cost**: Most are free under open-source licenses, though some enterprise versions require a paid license for support and access.

## Common Linux distributions

- Fedora, CentOS Stream, Rocky Linux and RHEL
- Debian
- Ubuntu
- Linux Mint
- openSUSE

# The Linux filesystem

## What is a File?

- A file is defined as a container for storing and managing data, identified by a unique name and path. Every file possesses specific attributes (metadata), including:
  - Size: The amount of data stored in the file
  - Permissions: Who can read, write, or execute the file
  - Ownership: Which user and group owns the file
  - Timestamps: When the file was created, last accessed, or modified

## Naming Files

- To avoid confusion, it is recommended that you restrict any non-alphanumeric symbols in your Linux filenames to the dot `(.)`, the dash `(-)`, and the underscore `(_)`
- A few characters have special meaning and should never be used in filenames: asterisk `(*)`, question mark `(?)`, forward slash `(/)`, backslash `(\)`, quotation mark `(")`
- In fact, filenames can begin with a dot. These so-called **dot files (hidden files)** are **hidden** from view by most utilities that display files, so they’re popular for storing configuration files in your home directory 
  - Example: `.index.html`, this only means that `ls` will not list them unless you say `ls -a`
- Be aware the Linux filenames are case sensitive. For example, Filename.txt is different from filename.txt or FILENAME.TXT. All three fi les can exist in a single Linux directory, and they are treated as completely different fi les
- Linux has no concept of a “file extension” like some other operating systems. You may name files any way you like. The contents or purpose of a file is determined by other means. Although Unix-like operating systems don’t use file extensions to determine the contents/purpose of files, many application programs do.

## File system hierachy

- Linux uses a hierarchical filesystem structure. It is similar to an upside-down tree, with the root (`/`) at the base of the filesystem. From that point, all the branches (directories) spread throughout the filesystem.
- `/`: Root directory. The root for all other directories.
- `/bin`: Essential command binaries. The place where binary programs are stored.
  - Many modern distributions (like Ubuntu) are merging `/bin` into `/usr/bin`
  - In these cases, `/bin` is no longer a physical folder but a symbolic link (symlink) pointing to `/usr/bin` to simplify the structure
- `/boot`: Static files of the boot loader. The place where the kernel bootloader, and initramfs are stored
- `/dev`: Device files. Nodes to the device equipment, a kernel device list.
  - Examples:
    - `/dev/sda` (a hard drive)
    - `/dev/tty` (terminal devices)
    - `/dev/null` (a virtual "black hole" for data)
    - `/dev/random` (Random Data Generators-The High-Security Version)
    - `/dev/urandom` (Random Data Generators-The Faster Version)
    - `/dev/stdin` (Where the program reads its input, usually the keyboard)
    - `/dev/stdout` (Where the program sends its normal, data usually the terminal)
    - `/dev/stderr` (Where the program sends error messages)
- `/etc`: Host-specific system configuration. Essential config files for the system, boot time loading scripts, crontab, fstab device storage tables, passwd user accounts file.
  - These are typically plain text files that can be edited to change system behavior.
  - `/etc/shells`: the list of approved paths for shells on your system
  - `/etc/passwd`: Contains basic user account information
  - `/etc/shadow`: Stores encrypted user passwords and password aging information
  - `/etc/group`: Contains information about the groups, and their members
  - `/etc/sudoers`: Allow access for specific users or groups
- `/home`: user Home directory. The place where the user’s files are stored.
  - Structure: Each user has their own subfolder (e.g., /home/username).
  - Permissions: For security, users typically cannot access each other's home folders.
  - Content: Contains personal documents, downloads, and user-specific configuration files.
- `/lib`: Essential shared libraries and kernel modules. Shared libraries are similar to Dynamic Link Library (DLL) files in Windows.
  - Contains library files that supports the binaries located under `/bin` and `/sbin`
  - Depending on the system, we might also have additional lib folders for additional architectures. Example Example: `/lib32`, `/lib64`
  - Similar to `/bin`, these are increasingly becoming symbolic links to `/usr/lib` in modern distributions.
- `/media`: Mount point for removable media. For external devices and USB external media.
- `/mnt`: Mount point for mounting a filesystem temporarily. Used for legacy systems.
- `/opt`: Add-on application software packages. The place where optional software is installed.
- `/proc`: Virtual filesystem managed by the kernel. a special directory structure that contains files essential for the system.
  - `/proc/cpuinfo`
  - `/proc/meminfo`
  - `/proc/version` (Displays the Linux kernel version)
  - `/proc/uptime`
  - `/proc/loadavg`
- `/run`: Run-time data
  - Files here will be removed / emptied during boot, or will be discarded on shutdown
- `/sbin`: Essential system binaries. Vital programs for the system’s operation.
- `/srv`: Data for services provided by this system.
- `/sys`: Information about devices, drivers and kernel features
- `/tmp`: Temporary files.
  - Contains temporary files created by system and users
  - These files are typically deleted on reboot
  - To prevent apps from snooping on each other, modern Linux uses "private" temporary folders (often via systemd). While an app thinks it’s writing to `/tmp`, it is actually writing to a isolated sub-folde
- `/usr`: Despite the name, it doesn’t hold "user files" (those are in /home). Instead, it holds shareable, read-only system resources. In theory, if you lost this folder, your personal data would be safe, but the OS wouldn't function until you reinstalled the software packages.
- `/usr/bin` – system-executable files
- `/usr/lib` – shared libraries from `/usr/bin`
- `/usr/local` – source compiled programs not included in the distribution
- `/usr/sbin` – specific system administration programs
- `/usr/share` – data shared by the programs in /usr/bin such as config files, icons, wallpapers or sound files
- `/usr/share/doc` – documentation for the system-wide files
- `/var`: Variable data. Only data that is modifiable by the user is stored here, such as databases, printing spool files, user mail, and others. Backup Priority: This is arguably the most important folder to back up because it contains your unique data (databases, emails, web content).
  - `/var/log` – contains log files that register system activity
  - `/var/www` - Website files (for servers like Apache or Nginx).
  - `/var/lib` - Databases (like MySQL or PostgreSQL).

## Understanding file paths

### Absolute Paths

- Absolute paths define the complete address of a file or folder starting from the root of the system.
  - **Starting Point**: They always start with a forward slash (/), representing the root directory.

  - **Consistency**: They work from anywhere in the system, regardless of your current working directory.

  - **Special Shortcut**: The tilde (`~`) is also treated as an absolute path because the shell (Bash) automatically expands it to the full path of your home directory (e.g., /home/username) before running the command.

Examples:

- `/home/giannis/Desktop`
- `~/Desktop`
- `/etc/network`

### Relative Paths

- Relative paths define a location relative to your Current Working Directory (PWD).
  - Starting Point: They do not start with a slash. They start with a folder name or a special dot notation.

  - Dependency: Their success depends entirely on where you are currently "standing" in the terminal.

- Common Notations:
  - `Desktop/` or `./Desktop/`: Look for a folder named "Desktop" inside the current folder.

  - `../`: Move one level up to the parent directory.

  - `../Documents`: Move one level up, then look for a folder named "Documents".


## Understanding the File Commands

- More detail in [Basic file operations](#basic-file-operations)

## How Data is Stored: The Inode System

![How Data is Stored](static/images/image_0004.png)

- On most Linux file systems (like ext4), files are managed through a structure called an Inode:
  - Filename: The name we see (e.g., file.txt) points to an Inode.

  - Inode: This stores all metadata (permissions, size, etc.) and the physical location of the data on the disk, but not the filename itself.

  - Data Blocks: The actual content stored on the disk. For a folder, the "data" is simply a list of the files and Inodes it contains.

- Note: While older spinning hard drives (HDD - Hard Disk Drive) required "defragmentation" to keep data blocks together for speed, modern SSDs handle split data blocks efficiently without performance loss.

## The Unix Philosophy: "Everything is a File"

- In Unix, almost everything—including hardware—is represented as a file. There are several types:
  - Ordinary Files: Standard text or binary data.

  - Directories: Folders (which are technically special files containing a list of other files).

  - Links: Symbolic links (shortcuts).

  - Special Files: Hardware devices (character/block devices) , named pipes, and sockets for process communication.

### Identifying File Types in the Terminal

- To see file details, use the command `ls -l`. The first character of the output indicates the file type:
  - `-` : Ordinary file
  - `d` : Directory
  - `l` : Symbolic link
  - `c` : Character devices
  - `b` : block devices
  - `p` : pipes
  - `s` : Sockets
- Hidden Files: Any file or folder starting with a dot (e.g., `.bashrc`) is hidden by default. To view them, use the `ls -la` command.

![Identifying File Types](static/images/image_0005.png)

## Symbolic Links

- A symbolic link (Symlink or Softlink) is a special type of file that serves as a reference or a "shortcut" to another file or directory. Unlike Windows shortcuts, which are often just files recognized by the graphical interface, Unix symlinks are resolved at the system level, making them transparent to most applications.
- Key Characteristics
  - Path Reference: It stores the text of the destination path (target).
  - Runtime Resolution: The system resolves the link every time you access it. If the target is moved or deleted, the link becomes "broken."
  - Transparency: To the system and most applications, a symlink to a folder behaves exactly like a real folder.

### Working with Symlinks via CLI

- Create a Symlink: `ln -s [target_path] [symlink_name]`
  - The `target_path` and `symlink_name` should be absolute paths.You shouldn't use a dot `.` in the file path.
- Identify a Symlink and View Destination: `ls -l` (Look for `l `as the first character in the permissions string)
- Deleting a symbolic link (symlink) is straightforward and safe. Deleting the link only removes the "shortcut" and does not affect the original file or folder it points to
  - `rm symlink_name`: This is the most common method. Treat the symlink as if it were a regular file.
  - `unlink symlink_name`: This is a dedicated tool for removing links. It can only remove one link at a time and cannot delete actual directories.

### Why use Symbolic Links:

- Suppose we install version 2.6 of “foo,” which has the filename “foo-2.6,” and then create a symbolic link
  simply called “foo” that points to “foo-2.6.” This means that when a program opens the file “foo,” it is actually opening the file “foo-2.6.” Now everybody is happy. The programs that rely on “foo” can find it, and we can still see what actual version is installed. When it is time to upgrade to “foo-2.7,” we just add the file to our system, delete the symbolic link “foo,” and create a new one that points to the new version. Not only does this solve the problem of the version upgrade, it also allows us to keep both versions on our machine. Imagine that “foo-2.7” has a bug (damn those developers!), and we need to revert to the old version. Again, we just delete the symbolic link pointing to the new version and create a new symbolic link pointing to the old version

```bash
ln -s /mnt/d/udemy/Mastering\ Linux\ The\ Comprehensive\ Guide/ ~/udemy_linux
```

![Symbolic link](static/images/image_0006.png)

## Hard Links

### What is hardlink?

![hardlink](static/images/image_0007.png)

- A hard link is essentially an additional name for an existing file. Unlike a symbolic link (shortcut) which points to a path, a hard link points directly to the inode—the data structure on the disk that stores everything about a file except its name and the actual data content.

### How it Works

- **When you create a file**, you are creating its first hard link. The file system uses an inode to store the file's metadata (permissions, type, size) and the pointers to where the actual data lives on the disk

- **Shared Identity**: Multiple hard links point to the same inode. This means they share the same permissions, owner, and data. If you change the content of one, the other reflects that change immediately because they are the same data.

- **Reference Counting**: The inode keeps track of how many hard links point to it. The second column in the `ls -l` output, after the permission information.

- **Deletion Logic**: If you delete a hard link, the data remains on the disk as long as at least one other hard link still exists. The data is only deleted when the hard link count reaches zero.

### Working with hard link via CLI

#### Creating a Hard Link

- Use the `ln` command without any flags

```bash
ln target_file link_name
```

![Create hard link](static/images/image_0009.png)

- No Directories: You cannot create hard links for directories to prevent infinite loops in the file system structure

![No Directories](static/images/image_0008.png)

- Same File System Only: Hard links cannot cross physical partitions or disk boundaries because inode numbers are only unique within a specific file system

![Same File System Only](static/images/image_0010.png)

```
PHYSICAL DISK (SSD 512GB)         |       LOGICAL TREE (Linux)
======================================== | ========================================
                                         |
 [ /dev/nvme0n1 ]                        |            [ Root Directory ]
 +------------------------------------+  |                   /
 | Partition 1 (200GB)                |--|--[Mount]-->     /
 | (File System A)                    |  |                 /etc, /bin, /var
 | Inodes: 1 to 500,000               |  |
 +------------------------------------+  |
 |          DISK BOUNDARY             |  | <--- CANNOT CROSS WITH HARD LINK
 +------------------------------------+  |
 | Partition 2 (312GB)                |--|--[Mount]-->     /home
 | (File System B)                    |  |                   └── /sonda
 | Inodes: 1 to 800,000               |  |
 +------------------------------------+  |
```

#### Identify a Symlink and View Destination

```bash
ls -l
```

- Appearance: To the user and most applications, a hard link looks like a regular, independent file

#### Copy files with a hard link

- You can "copy" a directory structure using hard links for the files to save space:

```bash
cp -al source_folder destination_folder
```

- `-a`: Archive mode (preserves attributes and recurses).

- `-l`: Create hard links instead of copying the actual data.

- Result: A new folder structure is created, but the files inside point to the original data blocks.

#### Deleting

- Basic Deletion
  - What happens? The system reduces the link count of the inode by 1.
  - Is the data deleted? Only if the link count reaches zero. If another name (the original file or another hard link) still points to that data, the data remains on the disk.

```bash
rm link_name
# OR
unlink link_name
```

##### How to Completely Delete Data (Find all Hard Links).

- If your goal is to wipe the data entirely, you must find and delete every file name associated with that specific Inode.

- Step 1: Identify the Inode number

```bash
ls -i filename
# Output example: 1234567 filename (1234567 is the Inode)
```

- Step 2: Find all filenames sharing that Inode

```bash
find /path/to/search -inum 1234567
```

-Step 3: Delete them all

```bash
find /path/to/search -inum 1234567 -delete
```

## Hard Links vs. Symbolic Links

| Feature              | Hard Link             | Symbolic Link (Symlink)     |
| -------------------- | --------------------- | --------------------------- |
| Points to            | Inode (Physical Data) | File Path (String)          |
| Cross File Systems   | No                    | Yes                         |
| Link to Directories  | No                    | Yes                         |
| If original is moved | Link still works      | Link breaks (Dangling link) |

## Inode

### What is an Inode?

- An **inode** (index node) is a data structure on a file system that stores information about a file or directory (such as ownership, permissions, and location on the disk), but not the actual content or the filename itself.
  - The Process: A directory entry points to an inode. The inode points to the data blocks on the disk.
  - The Limitation: Inodes are stored in a centralized table that is created when the file system is first formatted. This space is fixed; you cannot simply "expand" it like a regular folder without risk.

### Monitoring Inodes

- You can check your current inode usage using the df (disk free) command with specific flags:

```bash
df -ih
```

- `-i`: Displays inode information instead of block usage.

- `-h`: "Human-readable" format (showing numbers in thousands/millions).

- The output shows the total inodes available, how many are used, and the percentage of usage. Even if your disk is only 10% full of data, you could be at 100% inode usage if you have millions of tiny files.

![Monitoring Inode](static/images/image_0011.png)

### Identify physical disk partitions or boundaries of a file

```bash
df -ih <target_path>
```

![Identify physical disk partitions or boundaries](static/images/image_0012.png)

### The Problem: Reaching the Limit

- If you run out of inodes, the system cannot create new files, even if there are gigabytes of free space. This can cause:
  - Applications to crash or fail to start.
  - System-wide instability or OS crashes.
  - Specific issues with environments like JavaScript/Node.js, which often install hundreds of thousands of small dependency files (e.g., node_modules).

### Solutions to Inode Exhaustion

- If you hit the limit, you have several strategies to fix it:
  - Delete Unnecessary Files: Clear out old logs, temporary files, or cache.

  - Archive Files (The "Tar" Method): Move many small files into a single .tar archive. A .tar file contains many files but consumes only one inode on the host file system.

  - Mount Additional Drives: Add a new physical or virtual drive and "mount" it to a specific folder to provide a fresh pool of inodes.

  - Reformat the File System: Recreate the file system with a higher inode density (usually done on a new drive to avoid data loss).

## The difference between Buffered and Unbuffered I/O

### What is an I/O Device?

- An I/O device is any hardware or interface that generates input or receives output.
  - Storage: Hard drives or SSDs.
  - Peripherals: Keyboards, mice, and sensors.
  - Connectivity: Network connections (often treated as files in systems like Linux).

### Unbuffered I/O

- In unbuffered I/O, data is handled directly between the device and the program. Every single piece of data (even a single byte) is processed immediately as it arrives or is sent.

- Advantages:
  - Real-time: Provides immediate access to data with no delays.

  - Precision: Gives the application total control over timing.

  - Use Cases:
    - Mouse Movements: You need the cursor to move instantly; waiting for a buffer to fill would cause lag. Try this command `sudo cat /dev/input/mice` to see how unbuffered I/O work
    - Keyboard Input: Capturing keystrokes in real-time.
    - Sensors: Reading critical, immediate environmental data.

### Buffered I/O

- Buffered I/O uses a temporary storage area (a buffer) to hold data before it is sent to its final destination. Instead of many small, individual transfers, data is collected and moved in larger "chunks."

- Advantages:
  - Efficiency: Reduces the number of system calls or physical operations (like disk spins), which are "expensive" in terms of processing power.
  - Performance: Significantly faster for large-scale data transfers.
  - Integrity: Easier to perform error checks on a 1KB block of data than on individual bytes.

- Use Cases:
  - Reading/Writing Files: It is much faster to read a block of a file into memory than to access the disk for every single character.
  - Network Transfers: Sending large packets of data at once rather than bit by bit.

| Feature       | Unbuffered I/O                         | Buffered I/O                           |
| ------------- | -------------------------------------- | -------------------------------------- |
| Data Handling | Direct / Immediate                     | Accumulated in temporary storage       |
| Speed         | Slower for large tasks (more overhead) | Faster for large tasks (less overhead) |
| Latency       | Extremely low (Real-time)              | Higher (Waiting for buffer to fill)    |
| Best For      | Mice, keyboards, real-time sensors     | Hard drives, file transfers, streaming |

## How devices are handled within a Unix-based system

- The core philosophy is that **"everything is a file," or more accurately, "everything is a stream of bytes."**

### What is a Device?

- A device refers to a physical or virtual entity that can be accessed through a file-like interface
- Devices in Unix serve as the interface between the operating system and various hardware or virtual components
- They allow applications and users to interact with these components by reading from and writing to their
  corresponding device files

### Main Types of Devices

- The lecture distinguishes between two primary categories based on how data is accessed:

| Type             | Indicator (`ls -l`) | Data Handling                                                                | Example                           |
| ---------------- | ------------------- | ---------------------------------------------------------------------------- | --------------------------------- |
| Character Device | c                   | Unbuffered: Accesses data byte-by-byte (or character-by-character) directly. | Keyboards, Virtual Terminals      |
| Block Device     | b                   | Buffered: Groups bytes into blocks (e.g., 512 bytes) to improve performance. | Hard drives (HDD/SSD), USB drives |

- Pseudo-Devices: Not all devices represent physical hardware. Pseudo-devices (or virtual devices) provide specific system features.
  - Example: A partition like `/dev/sda1` is a pseudo-device because it represents a logical section of a physical disk (`/dev/sda`)

### Practical Interaction

- The `/dev` Directory: This is where the operating system stores all device files

```bash
cd /dev
ls -l
```

- Modern terminal windows are pseudo-devices. If you find the device path for one terminal (using the `tty` command). You can send text to it from a completely different terminal window by redirecting output
- The `tty` command in Linux displays the name of the terminal device linked to your standard input. In simple terms, it shows which terminal session you're currently using

```bash
# open terminal 1
tty
# /dev/pts/0
```

```bash
# open terminal 2
tty
# /dev/pts/2

# send text to terminal 1
echo 'SONDA vo doi' >/dev/pts/0
```

## Example pseudo devices

### The "Black Hole": `/dev/null`

- This is arguably the most used pseudo device. It is a data sink.

- Writing to it: Any data sent here is immediately discarded (deleted).

- Reading from it: It always returns an "End of File" (EOF) marker, essentially acting as an empty file.

- Use Case: Use it to silence a chatty program by redirecting its output: `command > /dev/null`.

```bash
ping google.com >/dev/null 2>/mnt/d/error.txt
```

### Random Data Generators

- Linux provides two main ways to get random numbers directly from the kernel. These rely on Entropy, which is randomness collected from "noise" like keyboard timings, mouse movements, or hardware sensors.

#### `/dev/random` (The High-Security Version)

- Behavior: It only provides data as long as there is enough "noise" (entropy) available. If the system runs out of entropy, the file blocks (stops outputting) until more noise is generated.

- Best for: Cryptographic keys or high-security operations where "true" randomness is required.

```bash
cat /dev/random >~/random.tx
```

#### `/dev/urandom` (The Faster Version)

- Behavior: It stands for "unlimited random." It reuses entropy. If it runs out of environmental noise, it uses a formula to keep generating "pseudo-random" data. It never blocks.

- Best for: Most general-purpose scripts or generating random files for testing

### Standard Streams: `stdin`, `stdout`, and `stderr`

- Every time you run a command, it automatically opens these three "files" located in `/dev/`

| Device Path | Purpose                                                         |
| ----------- | --------------------------------------------------------------- |
| /dev/stdin  | Where the program reads its input (usually the keyboard).       |
| /dev/stdout | Where the program sends its normal data (usually the terminal). |
| /dev/stderr | Where the program sends error messages.                         |

- Why this matters: When you type `echo 'Hello'`, the text isn't just "appearing"; the program is literally writing that string to the file `/dev/stdout`. When you use a redirect (`>`), you are simply telling the shell to swap `/dev/stdout` for a different file (like `echo 'Hello' > hello.txt` ).

## `/proc` directory

- The files in `/proc` are "virtual," meaning they are generated on the fly by the kernel to provide real-time data

### `/proc/cpuinfo`

![Information about the system's processors](static/images/image_0013.png)

![Information about the system's processors](static/images/image_0014.png)

- Logical vs. Physical Cores: It lists how the operating system sees the cores. Due to Hyperthreading, one physical core may appear as two logical cores
- CPU Flags: These indicate specific instruction sets (like matrix multiplication) that can significantly boost performance for tasks like video transcoding or data processing.

### `/proc/meminfo`

![system memory](static/images/image_0015.png)

- Provides a breakdown of system memory (RAM). It shows total, free, and available memory, allowing users to verify if they are receiving the RAM promised by a provider

### `/proc/version`

![Linux kernel version](static/images/image_0016.png)

- Displays the Linux kernel version, the specific distribution, and the version of the compiler (GCC) used to build the kernel

### `/proc/uptime`

![How long the system has been running](static/images/image_0017.png)

- Shows two numbers in seconds: how long the system has been running and how much total time the cores have spent idling

### `/proc/loadavg`

![Monitors system load over the last 1, 5, and 15 minutes](static/images/image_0018.png)

- Monitors system load over the last 1, 5, and 15 minutes (number of currently running processes /number of threads) and shows the number of currently running processes and the last Process ID (PID) created.


## Exploring the Linux filesystem from the command line

- Feel free to explore the filesystem yourself by using the tree command. In Fedora Linux, it is already
  installed, but if you use Ubuntu, you will have to install it by using the following command

```bash
sudo apt install tree
```

- You can use the ls command to list the contents of directories, but tree offers different graphics. The following image shows you the differences between the outputs

![tree command](static/images/image_0001.png)

- In our example, the command will go down one level, starting from the root directory, represented by the forward slash as an argument

```bash
tree -L 1
```

# Managing Users and Groups

## Understanding sudo - Elevating privileges: `sudo`

- The root user is the default superuser account in Linux, and it has the ability to do anything on a system. Ideally, acting as root on a system should generally be avoided due to safety and security reasons.
- With `sudo`, Linux provides a mechanism for promoting a regular user account to superuser privilege.
  - **Temporary Elevation**: It doesn't turn you into the root user permanently; it only elevates the specific command you are running.

  - **Authentication**: When using sudo, the system asks for your user password, not the root password.

  - **Configuration**: Not all users can use sudo. During installation (Ubuntu/CentOS), a user must be designated as an "administrator" or added to the "sudoers" list to have this ability.

- Syntax `sudo command [-option(s)] [argument(s)]`

```bash
ls /root
# ls: cannot open directory '/root': Permission denied

sudo ls /root
# snap
```

- Built-in command can't run with sudo command

```bash
sudo cd vandtt
# sudo: "cd" is a shell built-in command, it cannot be run directly.
```

- The "Nuclear" Warning: Risk of High Privileges
  - The most critical takeaway is that sudo removes the system's "safety rails." To demonstrate, the instructor runs a destructive command: `sudo rm -rf /etc`

  - The Result: This command deletes the /etc folder, which contains essential system configuration files.

  - The Aftermath: Upon rebooting, the system fails to load, showing multiple "Failed" messages.

  - Lesson: Always **double-check** commands before using sudo. In a real-world environment (not a Virtual Machine), this would result in catastrophic data loss and system failure.

## Temporary change privileges: `sudo`

### What does the sudo command do?

- `sudo` stands for "superuser do"
- It gives us temporarily privileges of another user - by default from the root user
- It thus executes commands with elevated / changed permissions
- Requires user authentication (with the user's password)
- The user must be allowed to use `sudo`

### Configuring sudo access

- How do we allow a user to use sudo?
- `sudo` group or the `wheel` group on some distributions

#### Those are configured in the file `/etc/sudoers`
- We should only use the `visudo` command to safely edit this file. `visudo` creates a temporary file and performs a syntax check before saving. If you make a mistake that would create a syntax error, the system will alert you and refuse to save the changes, preventing you from accidentally locking yourself out of administrative access
- We can allow access for specific users or groups
- A standard line in the `/etc/sudoers` file follows this structure: 
  - `[User] [Host]=([RunAsUser]:[RunAsGroup]) [Option1: Option2: ...] [Command1,Command2...]`
- We can also specify `NOPASSWD:`, to allow sudo without a password (potential security risk). This might also be a security issue:
  - I could also remove any program I want
  - I could install any program I want
  - Some of those programs might start a service that runs in the background... and executes files
  - Those then might be executed with additional privileges

| Component   | Description                                                                 |
|------------|-----------------------------------------------------------------------------|
| User       | The Unix username (or group with a `%` prefix).                            |
| Host       | The hostname the rule applies to. Usually set to `ALL` to work everywhere.  |
| RunAs      | (Optional) Defines which user/group the command runs as. Defaults to root.  If we don't specify this, we can only sudo into the root user|
| Options    | Directives like `NOPASSWD:` to override password requirements.             |
| Command    | One or more specific command paths, The specific binary path or `ALL` for every command. Multiple commands can be specified in a single rule, separated by commas `,` |

- Common sudoers Options (Tags)

| Option          | Description                                                                                                 |
| --------------- | ----------------------------------------------------------------------------------------------------------- |
| `NOPASSWD:`     | Does not require a password when executing the specified command.                                           |
| `PASSWD:`       | Requires a password when executing the specified command.                                                   |
| `NOEXEC:`       | Attempts to prevent the command from executing other programs. Requires platform support.                   |
| `EXEC:`         | Enables command execution, overriding a preceding `NOEXEC:` tag.                                            |
| `SETENV:`       | Allows the user to set environment variables for the command and disables certain environment restrictions. |
| `NOSETENV:`     | Prevents the user from using the `SETENV` privilege for the command.                                        |
| `LOG_INPUT:`    | Enables logging of the command's input.                                                                     |
| `NOLOG_INPUT:`  | Disables logging of the command's input.                                                                    |
| `LOG_OUTPUT:`   | Enables logging of the command's output.                                                                    |
| `NOLOG_OUTPUT:` | Disables logging of the command's output.                                                                   |

```bash
jannis ALL= NOPASSWD: /usr/bin/apt-get 
# Only allow to execute this command as the root user.
# This would give jannis access to only the program apt-get
```

```bash
# how to edit /etc/sudoers file
sudo visudo /etc/sudoers

# In the /etc/sudoers file, you can add the following command
# Allow vandtt user to execute any command
%vandtt   ALL=(ALL:ALL) ALL
```

- Modular Configuration: Instead of bloating the main /etc/sudoers file, use the directory-based approach (`/etc/sudoers.d/`). You can create a file (e.g., `/etc/sudoers.d/yannis_rules`) to house specific overrides. This keeps your configuration organized and easier to audit.

![Modular Configuration](static/images/image_0030.png)
![Modular Configuration](static/images/image_0031.png)

```bash
sudo visudo /etc/sudoers.d/sonda

# In the /etc/sudoers.d/sonda file, you can add the following command
# Allow sonda user to execute any command without password
sonda ALL= (ALL:ALL) NOPASSWD: ALL
```

- Other example

```bash
# in the /etc/sudoers.d/nginx_rules

john ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx, /usr/bin/systemctl reload nginx

john ALL=(root) NOPASSWD: NOEXEC: /usr/bin/systemctl restart nginx, PASSWD: /usr/bin/systemctl status nginx
```


#### Add user to the `sudo` group

```bash
usermod -aG sudo vandtt
```

### How can we use sudo in the Terminal ?

- We can just prefix the command with `sudo`. We then need to enter our user password
- `sudo` will be stored in a session (by default: 15 minutes)
- We can expire the session with the command `sudo -k` 
- To start an interactive shell with elevated (root) privileges, use `sudo -s` or `sudo bash`

```bash
sudo apt-get update

# elevated (root) privileges
sudo -s
# or sudo bash
```

### How to Use `sudo` to Switch Users
- To execute a command or start a shell as a different user, you use the `-u` (user) flag
- You generally do not need to use the `-g` (group) flag. When you switch users with `-u`, the system automatically assigns the user's primary group by default.
- Syntax: `sudo -u [username] [command]`

```bash
# This creates a file owned by "lauren" in her home directory using your password, not hers.
sudo -u lauren touch /home/lauren/file_sudo.txt
```

```bash
# Starting a shell as that user. This drops you into a bash shell acting as "lauren," allowing you to browse her files or perform tasks as if you were logged in as h
sudo -u lauren -s
```

## Managing users

- In this context, a user is anyone using a computer or a system resource. In its simplest form, a Linux
  user or user account is identified by a name and a unique identifier, known as a UID.

### Linux has different kind of users

- Linux categorizes users based on their role and level of access to the system:
  - **System Accounts/ Service users**:
    - These are used to run background tasks and services (like web servers or databases). Notably, they usually do not have a home directory.
    - Accounts like `sshd`, `www-data`, or `mysql`. They aren't meant for humans to log into; they exist so that if a web server is hacked, the attacker is "trapped" within that service user's limited permissions

  - **Regular Users**:
    - These are standard accounts created for people.
    - They have a dedicated home directory for personal files.
    - They are restricted from accessing other users' files or performing administrative tasks by default.
    - Limited privileges
    - We can allow regular users to temporarily get root access through `sudo` command

  - **Superuser/Root** :
    - This is the most powerful account on the system. Highest privileges
    - It has unrestricted access to every file and setting.
    - It can add/remove users, install software, and modify system configurations.
    - It has the user ID: 0
    - There can only be one root user on the system

### Groups

- All users have a primary group
- And can be assigned to zero to unlimited additional groups

### On Linux, user information is stored in various files

#### Basic account info - `/etc/passwd`

- Contains basic user account information
- Username, user ID (UID) , group ID (GID), user description (fullname), home directory and default shell
- Readable by all users
- The Shell (`/bin/bash` vs `/usr/sbin/nologin`): In `/etc/passwd`, the last field defines what happens when a user logs in. For service users, it is set to `nologin` or `false` to prevent anyone from getting a command prompt through that account.
- Linux internals actually care about the number (UID). If you see a file owned by 1001 instead of a name, it means the user was deleted, but the UID remains on the file

```bash
cat /etc/passwd

# sonda:x:1000:1000:,,,:/home/sonda:/bin/bash
# sonda - user
# 1000 - User Id
# 1000 - Group ID
# /home/sonda - Home directory
# /bin/bash - Default shell should be launched when user login
```

![/etc/passwd](static/images/image_0020.png)


#### Find out information about your identity - `id`

- The `id` command in Linux is a utility used to display the real and effective user and group IDs. It is essential for troubleshooting permissions, verifying user identities, and managing group affiliations

```bash
# current user
id
# specific user
id sonda
# uid=1000(sonda) gid=1000(sonda) groups=1000(sonda),4(adm),20(dialout),24(cdrom),25(floppy),27(sudo),29(audio),30(dip),44(video),46(plugdev),100(users),107(netdev),1001(docker),109(lpadmin)
```

#### Encrypted passwords and aging info - `/etc/shadow`

- Stores encrypted user passwords and password aging information
- Also stores additional information, such as the date of the last password change, expiry dates,...
- Readable only by the root users (or users with root privileges)

```bash
sudo cat /etc/shadow
```

![/etc/shadow](static/images/image_0021.png)

#### List of groups and their members - `/etc/group`

- Contains information about the groups, and their members
- Readable by all users

```bash
cat /etc/group

# sonda:x:1000:
# This is the primary group of sonda user
# docker:x:1001:sonda
# docker - group name
# sonda: The user is a member of the Docker group
```

![/etc/shadow](static/images/image_0022.png)

### Managing user

#### Creating the User: `useradd`

- Syntax: `useradd [options] username`
- The most important options are:
  - `-m`: Create home directory.
    - This is important if the user should be a regular user and we want this user to be able to log in to linux system
    - Why do we have users without home directories? Let's say we have a service user for our web server then this user doesn't necessarily need to log into our system. It doesn't need to store any data
  - `-d`: Set custom home directory
  - `-s`: Specify default shell
  - Manage groups
    - `-g`: Specify primary group instead of using the default configuration. Often, default configuration is that a new group will be created with the same name as the username
    - `-G`: Add user to secondary groups
- System Defaults: On many distributions (like Ubuntu/Debian), a group with the same name as the username is created automatically when create a new user

```bash
sudo useradd -m -d /home/vandtt -s /bin/bash vandtt
```

![Creating the user](static/images/image_0023.png)
![Creating the user](static/images/image_0024.png)

#### Managing Passwords: `passwd`

- With the `passwd` command, we can set the password for users
- Syntax: `passwd [options] [username]`
- The most important options are:
  - `-S`: Display password status
  - `-d`: Delete password
  - `-n`: Set minimum password age (days)
  - `-x`: Set maximum password age (days)
- We can also use it to lock / unlock the account:
  - `-l`: Lock user account
  - `-u`: Unlock user account
- Changing Your Password: `passwd` without any option and username
- Changing Password for other user: `sudo passwd username` without any option

```bash
passwd -S

# sonda P 2026-03-05 0 99999 7 -1
# sonda: The username.
# P: The password status. P indicates that the password is usable (set). Other statuses include L (locked) or N (no password).
# 2026-03-05: The date the password was last changed (YYYY-MM-DD).
# 0:	The minimum number of days required between password changes. 0 means the user can change it immediately.
# 99999:	The maximum number of days the password is valid. 99999 effectively means the password never expires.
# 7:	The number of days of warning before the password expires.
# -1:	The period of inactivity (in days) after the password expires before the account is disabled. -1 means the account will never be disabled due to inactivity. If my password expires, I can still log in
```

#### Modify user: `usermod`

- The `usermod` command allows administrators to modify user account details. Because these changes affect system-level configurations, **root/sudo** privileges are required
- Syntax: `usermod [options] username`
- Quick Reference: `usermod` Options

| Option | Action   | Description                                                |
| ------ | -------- | ---------------------------------------------------------- |
| -c     | Comment  | Change the user's description (full name/GECOS field).     |
| -s     | Shell    | Change the login shell (e.g., /bin/bash).                  |
| -d     | Home Dir | Change the login directory.                                |
| -m     | Move     | Used with -d to move the existing home directory contents. |
| -l     | Login    | Change the Unix username.                                  |
| -g     | Group    | Change the user's primary group.                           |
| -G     | Groups   | Change the user's supplementary (secondary) groups.        |
| -aG    | Groups   | Add secondary group                                        |
| -U     | Unlock   | Unlock the user                                            |

```bash
sudo usermod -s /bin/bash -c 'Lauren M' lauren
```

- Administrative vs. User-Level Changes
  - Administrator `sudo usermod -s /bin/bash`: Has root power and can assign any binary as a shell, regardless of whether it is listed in `/etc/shells`
  - Standard User `chsh -s /bin/bash`: Users can change their own shell, but they are restricted to shells explicitly defined in `/etc/shells` for security purpose

#### Deleting users: `userdel`

- To delete a user in Linux, you use the `userdel` command.
- Because modifying user accounts is a system-level action, you must execute these commands with `sudo`
- Syntax: `userdel [option] username`
- There are quite a few options
  | Command | Description |
  |-----------------------------|-----------------------------------------------------------------------------|
  | `sudo userdel <username>` | Deletes the user account, but keeps the user's home directory and mail spool. |
  | `sudo userdel -r <username>`| Deletes the user account and removes the user's home directory and mail spool. |
  | `sudo userdel -f <username>`| A forceful removal; deletes the user even if they are currently logged in. Might also delete a group with the same name as this user (depending on system configuration)|

```bash
userdel max
# max: username
```

- Manual Cleanup: If you use `userdel` without the `-r` flag, the home directory remains on the system. You must manually delete it (e.g., `sudo rm -rf /home/<username>`) if you want to free up that space.

- Mail Spool: The `-r` flag attempts to delete the user's mailbox. If your system is not configured to handle mail, you may see a warning indicating the mail spool could not be deleted; this is normal and safe to ignore

#### `adduser` / `deluser` (Debian/Ubuntu Specific):

- These tools offer a more intuitive, user-friendly way to modify group memberships without needing to re-specify the entire list of groups
- Add: `sudo adduser username groupname`
- Remove: `sudo deluser username groupname`

![Debian/Ubuntu Specific - deluser](static/images/image_0028.png)

![Debian/Ubuntu Specific - adduser](static/images/image_0029.png)

## How do groups work?

- Purpose: Groups enable resource sharing, collaboration, and simplified permission management (e.g., granting a group access to printers or log files rather than configuring each user individually).

### Primary Group

- Every user must have exactly one primary group.
- It is defined in `/etc/passwd`.
- It serves as the default group ownership for any new files created by that user.

![Primary Group](static/images/image_0025.png)

### Secondary Groups

- A user can be a member of zero or many secondary groups.
- These are defined in `/etc/group`.
- They provide fine-grained control, allowing users to gain specific privileges (e.g., administrative access or hardware control)

### Lists the group memberships for a specific user

- `groups [username]`: Lists the group memberships for a specific user. If no username is provided, it lists the groups for the current user. (The first listed group is the primary group; the others are secondary)

```bash
groups sonda
# sonda : sonda adm dialout cdrom floppy sudo audio dip video plugdev users netdev docker
# sonda : sonda this is username and primary group
# adm dialout cdrom floppy sudo audio dip video plugdev users netdev docker: This is primary secondary group
```

- The `id` command in Linux is a utility used to display the real and effective user and group IDs. It is essential for troubleshooting permissions, verifying user identities, and managing group affiliations

```bash
# current user
id
# specific user
id sonda
# uid=1000(sonda) gid=1000(sonda) groups=1000(sonda),4(adm),20(dialout),24(cdrom),25(floppy),27(sudo),29(audio),30(dip),44(video),46(plugdev),100(users),107(netdev),1001(docker),109(lpadmin)
```

### Existing groups in Ubuntu

- `root`: The superuser group with administrative privileges, allowing complete control over the system
- `sudo` (or `wheel`): Members can use `sudo`. May also be called `wheel`. Grants members the ability to use the sudo command to perform administrative tasks.
- `adm`: Allows members to read system log files (e.g., `tail /var/log/syslog`).
- `lpadmin` / `lp`: Members may manage printers and print queues (CUPS). May also be called "lp"
- `www-data`: A group for web server processes (such as Apache or Nginx), gives access to web content
- `plugdev`: Allow this user to manage pluggable devices (USB sticks, external HDDs,...)

## Managing groups

### Add a user to a group - `usermod`

- Syntax: `usermod [options] username`

#### `-G`: Change secondary groups

- `usermod -G` (Overwriting): Sets the secondary groups for a user. You must list all groups the user should belong to. If you omit an existing group from this list, the user will be removed from it.

```bash
groups vandtt
# vandtt : vandtt
sudo usermod -G adm,plugdev,lpadmin vandtt
groups vandtt
# vandtt : vandtt adm plugdev lpadmin
sudo usermod -G adm vandtt
groups vandtt
# vandtt : vandtt adm
```

![Change secondary groups](static/images/image_0026.png)

#### `-aG`: Add secondary group

- Adds a user to a specific group without removing them from their existing secondary groups. The `-a` (append) flag is essential here.

```bash
groups vandtt
# vandtt : vandtt adm lpadmin
sudo usermod -aG docker vandtt
groups vandtt
# vandtt : vandtt adm docker lpadmin
```

![Add secondary group](static/images/image_0027.png)

### Create own groups - `groupadd`

- Syntax: `sudo groupadd -g [GID] [group_name]`
- The `-g` option allows you to manually set a Group ID (GID).
- Best practice: Use GIDs above 1000 for custom groups (or a specific range, e.g., 5000–10000, for organizational consistency).
- If no GID is provided, the system assigns one automatically.
- GIDs must be unique; the command will fail if the ID is already in use
- The group info is then stored in the `/etc/group` file

```bash
# create own group
sudo groupadd -g 2500 myapp
# Check the group after creation
cat /etc/group
```

### Modifying a Group: `groupmod`

- Syntax: `sudo groupmod -n [new_name] -g [new_GID] [old_group_name]`
- `-n`: Change the name of the group
- `-g`: Change the group Id (GID)
- **Crucial Warning**: Files are linked to the group via the GID, not the name. If you change the GID after creating files, those files will lose their association with that group. Proceed with caution.

```bash
# Modifying myapp group
sudo groupmod -n my-app -g 5000 myapp
# Check the group after the change
cat /etc/group
```

### Deleting a Group: `groupdel`

- Syntax: `sudo groupdel [group_name]`
- Removes the group from the system and updates the relevant configuration files.
- **Important**:
  - This command does not delete files owned by the group.
  - This command will update `/etc/group` and `/etc/passwd`.
- **Restriction**: You cannot delete a group if it is currently defined as the primary group for any user.

```bash
sudo groupdel my-app
```

## Switch user: `su`
- We can switch the user with the `su` command. `su` stands for "switch user"
- Basic Syntax: `su username`
- Behavior: When you switch to another user, you remain in the current working directory. You will need to manually change directories (e.g., `cd`) to access the new user's home folder.
- Exiting: To leave the switched session and return to your original user account, simply type `exit`.

```bash
su vandtt

# return to your original user account
exit
```

### Managing Root Access with `su`
- By default, the root user often has its password locked for security reasons.
- Setting a Password: To use `su` to become `root`, the `root`user must have a password. You can set this using `sudo passwd root`.
- Locking the Account: If you have enabled root access and wish to disable it again
- Verification: You can check the status of the root account by looking at the `/etc/shadow` file. An exclamation mark `!` or asterisk `*` in the password field indicates that the account is locked.

```bash
# login root user

su
# Password:
# su: Authentication failure

sudo passwd root
# Setting a Password

su root 
# login root user

sudo passwd -dl root
# Locking the root account

sudo cat /etc/shadow
# root:!:20565:0:99999:7:::
# !: password is disable
```

# File Permissions

## Why do we need file permissions?
- Control access to files and directories
- Determine who can read, write and execute those files

## The Fundamentals of Permissions

- Linux assigns permissions based on three ownership levels and three permission types.

### Ownership Levels

- **Owner (u)**: The user who created or currently owns the file.
- **Group (g)**: A defined set of users who share access to the file.
- **Others (o)**: All other users on the system.
- **All users(a)**: Owner + Group + Others


![Ownership Levels](static/images/image_0036.png)

### Permission Types

- **Read (r/4)**: A read permission of a file allows users to view the content of the file. On a directory, the read permission allows users to list the content of the directory
- **Write (w/2)**: A write permission of a file allows users to modify the content of the file. For a directory, the write permission allows users to modify the content of the directory by adding, deleting, or renaming files
- **Execute (x/1)**: An execute or executable permission of a file allows users to run the related script, application, or service appointed by the file. For a directory, the execute permission allows users to enter the directory and make it the current working directory (using the cd command)

### Managing Permissions and Ownership

- To view the current permissions of a file, use the command: `ls -l [file-path]`
- we can query the octal value with the stat command, as follows `stat --format '%a' [file-path]`

```bash
ls -l /etc/passwd

# -rw-r--r-- 1 root root 2010 Mar  9 08:57 /etc/passwd
```

- `-rw-r--r--`: The file access permissions
  - The first character (attribute) is reserved for the file type
  - The next 9 characters represent a 9-bit field, defining the effective permissions as 3 sequences of 3 attributes (bits) each: **user owner permissions**, **group owner permissions**, and **all other users’ permissions**
  - As previously noted, the access permissions are represented by a 9-bit field, a group of 3 sequences,
each with 3 bits, defined as follows:
    - Bits 1-3: User owner permissions
    - Bits 4-6: Group owner permissions
    - Bits 7-9: All other users’ (or world) permissions
  - Here are the permission attributes with their respective octal values:
    - `r`: Read permission; 2 ^ 2 = 4 (bit 2 set)
    - `w`: Write permission: 2 ^ 1 = 2 (bit 1 set)
    - `x`: Execute permission: 2 ^ 0 = 1 (bit 0 set)
    - `-`: No permission: 0 (no bits set)
- `1`: The number of hard links
- `root`: The user who is the owner of the file
- `root`: The group that is the owner of the file
- `2010`: The size of the file
- `Mar`: The month the file was created
- `9`: The day of the month the file was created
- `08:57`: The time of day the file was created
- `/etc/passwd`: The filename

#### Changing Permissions - `chmod`

-  A  combination of the letters ugoa controls which users' access to the file will be changed: the user who owns
it (u), other users in the file's group (g), other users not in the file's group (o), or all  users  (a). If none  of  these  are given, the effect is as if (a) were given, but bits that are set in the umask are not affected.
- The `chmod` command modifies the access rights for the owner, group, or others using symbols (`+` to add, `-` to remove)
- `chmod u+x file.txt`: Gives the owner execution rights.
- `chmod g-w file.txt`: Removes write rights from the group.
- `chmod o+r file.txt`: Grants read access to others.
- `chmod a+r file.txt`: Grants read access to all user.
- Note: Changes to system files often require `sudo` for elevated privileges.

```bash
chmod u-r,ug-w,o-rwx myfile

# Remove the read (r) permission for the owner (u)
# Remove the write (w) permission for the owner (u) and group (g)
# Remove the read (r), write (w), and execute (x) permissions for everyone else (o)
```

#### `chmod` with numeric value

- Permission levels: Owner (u), group (g), others (o)
- Type of permissions: Read (r / 4), write (w / 2), execute (x / 1)

```bash
sudo chmod 777 permissions.txt

# Use sudo if the current user is not authorized to change file permissions.
# 7: Owner permissions = 4 + 2 + 1 = rwx  
# 7: Group permissions = 4 + 2 + 1 = rwx  
# 7: Others permissions = 4 + 2 + 1 = rwx

sudo chmod 754 permissions.txt
# First Digit (7 = 4+2+1): Owner has read, write, and execute access.
# Second Digit (5 = 4+0+1): Group has read and execute access (no write).
# Third Digit (4 = 4+0+0): Others have read-only access.
```

#### Changing Ownership `chown`

- To change who owns a file or which group it belongs to, use the `chown` command.
- Syntax `chown user:group filename`: Changes both the owner and the group.
- This is useful for fine-grained access control, allowing you to restrict write access to a specific group rather than giving "others" access to the file.

```bash
ls -la
# --w-r--r--  1 sonda sonda   13 Apr 25 10:52 permission.txt
chown sonda:vandtt permission.txt
# chown: changing ownership of 'permission.txt': Operation not permitted
sudo chown sonda:vandtt permission.txt
ls -la
# --w-r--r--  1 sonda vandtt   13 Apr 25 10:52 permission.txt
```

```bash
sudo chown :developers data.txt
# Change group owner only

sudo chown john data.txt
# Change user owner only

sudo chown john:developers data.txt
# Change user and group owner 
```

#### How do file permissions work for directories?

- File permissions for directories
  - **Read (r)**: Access directory contents
  - **Write (w)**: Add or remove files (we also need execute permissions for this though)
  - **Execute (x)**: Enter and traverse directory
- Permission Combinations for Directories
  - Need `x` to enter: Without execute permissions, you cannot `cd` into a directory.
  - Need `r` to list: Without read permissions, you cannot see the files inside with `ls`.
  - Need `w + x` to write: To create or delete files, you must have both write (to modify) and execute (to enter/traverse) permissions.
  - Edge Case: If you have `w + x` but no `r`, you can modify or delete known files if you have the path, but you **cannot list the directory contents or use tab-completion to see file names**

#### Change permissions / ownership for a whole directory structure

- To apply permission or ownership changes to a directory and all of its subdirectories and files, use the recursive flag `-R`:
- `chmod -R [mode] [directory]`: Recursively sets permissions for the entire structure.
- `chown -R [user]:[group] [directory]`: Recursively changes ownership for the entire structure.
- **Privileges**: Changing ownership (via chown) usually requires root privileges (`sudo`), whereas changing permissions (via `chmod`) depends on file ownership.

```bash
ls -al ./file_permission/

# total 16
# dr-x------  2 sonda sonda  4096 Apr 28 08:53 .
# drwxr-x--- 12 sonda sonda  4096 Apr 27 18:16 ..
# -rw-r--r--  1 sonda sonda    31 Apr 28 09:09 index.html
# -rw-r--r--  1 sonda vandtt   13 Apr 25 10:52 permission.txt

chmod 777 -R ./file_permission/
ls -al ./file_permission/

# total 16
# drwxrwxrwx  2 sonda sonda  4096 Apr 28 08:53 .
# drwxr-x--- 12 sonda sonda  4096 Apr 27 18:16 ..
# -rwxrwxrwx  1 sonda sonda    31 Apr 28 09:09 index.html
# -rwxrwxrwx  1 sonda vandtt   13 Apr 25 10:52 permission.txt

chown :sonda -R ./file_permission/
ls -al ./file_permission/

# total 16
# drwxrwxrwx  2 sonda sonda 4096 Apr 28 08:53 .
# drwxr-x--- 12 sonda sonda 4096 Apr 27 18:16 ..
# -rwxrwxrwx  1 sonda sonda   31 Apr 28 09:09 index.html
# -rwxrwxrwx  1 sonda sonda   13 Apr 25 10:52 permission.txt
```

#### Use case

- Which command ensures new files created within the directory sales are owned by the group sales? (Choose two.)
  - `chmod g+s sales` or `chmod 2775 sales`

```bash
ls -l
# drwxrwxr-x 2 root sales 4096 Jan 1 15:21 sales
```


## Advanced file permissions: `umask`

### Why do we need a umask?

- The umask allows us to specify who should be able to access new files
- Thus, this is an important security feature
- If you're the sysadmin, you might want to evaluate this, and see which value is most appropriate for the umask in your organization
- The idea: It thus determines the default permissions for new files / directories

###  How does it work?

- We have some base permissions. And from those, we subtract the umask value (technically: we apply a bitmask according to the binary representation of our umask value)
- Base permissions (default permissions for new files and directorie) are usually:  
  - **777 - rwxrwxrwx: Full access: read, write, execute for directories** 
  - **666 - rw-rw-rw-: Read and write, but no execution for files**
- If we set the umask to 022 
  - Directories will have 755 **(777 - 022 = 755 : rwxr-xr-x)**
    - Owner: read + write + execute
    - Group and others: read + execute (but not write)
  - And files will be 644: **(666 - 022 = 644 : rw-r--r--)**
    - Owner: Read + Write
    - Group and others: read (but not execute + write)

### Managing `umask`

- View current mask: Type `umask` in your terminal.

```bash
umask
#0022
```

- Temporary change: Use `umask [value]` (e.g., `umask 027`). This only affects the current session.

```bash
umask 026
touch umask_025.txt
ls -al .

# -rw-r-----  1 sonda sonda    0 Apr 28 15:50 umask_025.txt
# Default permissions for new files is 666. 666 - 026 = 640: rw-r-----
```

- Permanent change (Shell): Add the `umask` command to your shell startup file (e.g., `.bashrc`)
- Permanently change it for all programs (System-wide change):
  - Usually, we can edit this in the following file: `/etc/login.defs`
  - This should then also affect new GUI sessions!
  - Be aware:
    - Changes `umask` command in a shell overwrite this for the current shell session
    - Those changes should usually be applied automatically during startup - if a new shell doesn't pick them up, be sure to make sure the umask is not overwritten during startup of the shell

![System-wide change /etc/login.defs](static/images/image_0032.png)

- In many Linux distributions, if a user's username matches their primary group name, the system may automatically adjust the umask to be more permissive for the group (e.g., changing a mask of 027 to 007)

![User Private Group Feature](static/images/image_0033.png)

## Sticky bit

- The sticky bit is an extra bit that we can set for all files or directories
- The sticky bit is especially used for the `/tmp` folder

### For files

- Obsolete, no longer used
- It used to indicate that an executable file can remain in memory, to be loaded more quickly on next launch

### For directories

- Without the sticky bit, any user with write and execute permissions on a directory can delete or rename any file within that directory, regardless of who owns the file. This creates a risk where users can maliciously or accidentally remove important files belonging to others
- If the sticky bit is set, only the owner (and root) of a file or the directory owner can rename or delete a file

### How can we set the sticky bit?

- Set sticky bit: `chmod +t [folder]` or in octal notation `chmod 1777 [folder]`
- Unset sticky bit: `chmod 0777 [folder]`

### How it Works

- When the sticky bit is set on a directory:
  - Restricted Deletion: A file inside that directory can only be deleted or renamed by:
    - The owner of the file.
    - The owner of the directory.
    - The root user (who always has full access).
- Collaboration: Users can still create new files and modify their own files as normal, but they cannot interfere with the files of other users.

### Identifying the Sticky Bit

- When you run `ls -ld <directory>`, look at the final character of the permission string
  - `t` (lowercase): The sticky bit is set, and the directory has "others" execute permissions.
  - `T` (uppercase): The sticky bit is set, but "others" do not have execute permissions.
- When you run `stat --format '%a' <directory>,` look at the first character of the output. If it is 1, the sticky bit is active; if it is 0, it is not.

```bash
sudo mkdir /permission
ls -al /permission
# drwxrwxrwx  2 sonda  sonda  4096 Apr 29 12:10 .
chmod 1777 /permission
ls -al /permission
# drwxrwxrwt  2 sonda  sonda  4096 Apr 29 12:10 .
chmod 1776 /permission
ls -al /permission
# drwxrwxrwT  2 sonda  sonda  4096 Apr 29 12:10 .
```

## Set user Id (SUID) and Set group Id (SGID)

- The Set User ID (SUID) and Set Group ID (SGID) bits are advanced file permissions that allow a program to run with the privileges of its owner or its group, respectively, rather than the privileges of the user who is actually executing the file.

### Understanding SUID and SGID

- Normally, when you run a program, it inherits your user permissions. However, some system tasks (like changing your password or mounting a drive) require higher privileges than a standard user has.
- SUID (Set User ID): When a file with the SUID bit set is executed, the process runs with the permissions of the file's owner.
  - Example: The passwd command is owned by root and has the SUID bit. This allows a normal user to change their password (writing to /etc/shadow) even though they do not normally have permission to edit that file.
- SGID (Set Group ID): When a file with the SGID bit set is executed, the process runs with the permissions of the file's group.

![SUID](static/images/image_0034.png)

### How to Inspect and Identify

- You can see these bits using the `ls -l` command. They appear in the "owner" or "group" execution positions:
- `s` (lowercase): The bit is set, and the execute (x) permission is also set.
- `S` (uppercase): The bit is set, but the execute (x) permission is not set.

| Permission Bit | Location in `ls -l`     | Meaning              |
|----------------|------------------------|----------------------|
| SUID           | Owner's execute (x)    | Run as file owner    |
| SGID           | Group's execute (x)    | Run as file group    |

![SGID](static/images/image_0035.png)


### Managing the Bits

- You can modify these bits using the `chmod` command
  - `chmod u+s <file>` (Sets SUID)
  - `chmod u-s <file>` (Unsets SUID)
  - `chmod g+s <file>` (Sets SGID)
  - `chmod g-s <file>` (Unsets SGID)
-  Or in octal notation
  - `chmod 4xxx <file>` (Sets SUID)
  - `chmod 0xxx <file>` (Unsets SUID)
  - `chmod 2xxx <file>` (Sets SGID)
  - `chmod 0xxx <file>` (Unsets SGID)

### Be careful

- This can be a major security issue if used improperly
- On most systems, the SUID bit is limited to executable binary files
- It is usually not supported for executable scripts (.sh, .py,...)
- If we set it on our own programs, we can easily create major security vulnerabilities. Be extremely careful!

```bash
# bash environment
ls ~
which python3
# /usr/bin/python3
sudo cp /usr/bin/python3 .
ls -l ~
-rwxr-xr-x 1 root root 8020928 Apr 29 16:03 python3
./python3
# python environment
import os
print(os.listdir('/home/vandtt'))
# PermissionError: [Errno 13] Permission denied: '/home/vandtt'
```

```bash
# bash environment
ls ~
which python3
# /usr/bin/python3
sudo cp /usr/bin/python3 .
sudo chmod u+s python3
ls -l ~
# -rwsr-xr-x 1 root root 8020928 Apr 29 16:03 python3
./python3
# python environment
import os
print(os.listdir('/home/vandtt'))
['.profile', '.python_history', '.bash_history', '.bashrc', '.lesshst', '.bash_logout', '.local']
```

## Special permissions

- In Linux, all file access permissions are managed by binary sequences. The special bits (SUID, SGID, and Sticky Bit) are placed in a distinct position preceding the standard rwx permissions.

| Feature     | Bit Position (Binary) | Calculation (2^n) | Octal Value |
|------------|----------------------|-------------------|-------------|
| SUID       | 100                  | 2^2               | 4           |
| SGID       | 010                  | 2^1               | 2           |
| Sticky Bit | 001                  | 2^0               | 1           |

- Example 
  - The setuid permission: **-rwsrwxr-x  (4775)**
  - The setgid permission: **-rwxrwsr-x (2775)**
  - The sticky permission: **drwxrwxr-t (1775)**
  - The setuid and sticky permission: **-rwsrwxr-t  (5775)**
  - The setgid and sticky permission: **-rwxrwsr-t (3775)**
  - The setgid and sticky and setuid permission: **-rwsrwsr-t (7775)**

# Linux Processes

## What are processes?

- At its core, a process is an instance of a running program.

- It can be a visible application (like Firefox) or a background task helping other programs.

- It acts as an **independent execution unit** with its own dedicated resources and not shared, including:

  - CPU Time: Assigned by the operating system.

  - Memory: Private space for computations (not shared with others).

  - System Resources: Open files, network connections, and identifiers.

### Key Process Attributes

- Every process is defined by specific metadata:

  - Process ID (PID): A unique numerical identifier.

  - User: The account owner of the process, which determines its permissions.

  - State: The current status of the process (e.g., Running, Waiting, Stopped, or Zombie).

  - Parent ID (PPID): The identifier of the process that started it.

### Process Hierarchy & Dependencies

- Processes are organized in a **tree structure** (hierarchy).
- Applications often start "child" processes to handle specific tasks (e.g., Firefox starting a "Web Content" process).
- In a GUI (like the System Monitor), this is often viewed through a "Show Dependencies" or "Tree View" setting.
  - Example Chain: `Gnome Shell -> Terminal Server -> Bash -> Ping Command`

## The Role of the Kernel

- The Kernel is the lowest level of the operating system, sitting between application code and hardware. It manages processes by:

  - Allocating and managing resources (CPU/RAM).

  - Deciding whether to grant or deny requests for more memory.

  - Managing "resource hygiene" (e.g., killing background apps to free up space, a common practice in mobile OSs).

## Viewing Processes - `ps` command

### The Basics of `ps`

- By default, running the `ps` (Process Status) command without any arguments provides a snapshot of processes running in your current terminal (TTY)
- If you start a new shell inside your current one (running bash within bash), ps will show both instances and the ps command itself.
- Limitation: It won't show processes running in other tabs, windows, or background system tasks.
- Explain each field in the top (header) row:
  - **PID**: Each process in Linux has a PID value automatically assigned by the kernel when the
process is created. The PID value is a positive integer and is always guaranteed to be unique.
  - **TTY** is short for teletype, more popularly known as a controlling Terminal or device
for interacting with a system. In the context of a Linux process, the TTY attribute denotes the
type of Terminal the process interacts with. In our example, the bash process representing
the Terminal session has pts/0 as its TTY type. PTS or pts stands for pseudo terminal
slave and indicates the input type – a Terminal console – controlling the process. /0 indicates
the ordinal sequence of the related Terminal session. For example, an additional SSH session
would have pts/1, and so on
  -  **TIME**: The TIME field represents the cumulative CPU utilization (or time) spent by the
process (in [DD-]hh:mm:ss format)
  - **CMD**: The CMD field stands for command and indicates the name or full path of the command
(including the arguments) that created the process. For well-known system commands (for
example, bash), CMD displays the command’s name, including its arguments.

```bash
ps

#   PID TTY          TIME CMD
#   5333 pts/0    00:00:00 bash
#   5369 pts/0    00:00:00 ps

/bin/bash
ps

#    PID TTY          TIME CMD
#   5333 pts/0    00:00:00 bash
#   5373 pts/0    00:00:00 bash
#   5379 pts/0    00:00:00 ps

/bin/bash
ps

#    PID TTY          TIME CMD
#   5333 pts/0    00:00:00 bash
#   5373 pts/0    00:00:00 bash
#   5382 pts/0    00:00:00 bash
#   5388 pts/0    00:00:00 ps

exit
ps

#    PID TTY          TIME CMD
#   5333 pts/0    00:00:00 bash
#   5373 pts/0    00:00:00 bash
#   5393 pts/0    00:00:00 ps
```

### Viewing All Processes

- `-e` or `-A`: Displays every process running on the system, regardless of the user or session.

```bash
ps -e

#    PID TTY          TIME CMD
#      1 ?        00:00:02 systemd
#      2 ?        00:00:00 kthreadd
#      3 ?        00:00:00 pool_workqueue_release
```

### Formatting and Detail

- Standard output is often too brief. These flags add the context needed for troubleshooting:

| Flag | Name | Description |
|------|------|-------------|
| `-f` | Full Format | Adds columns for UID (User ID), PID (Process ID), and PPID (Parent Process ID). |
| `-l` | Long Format | Provides even more technical details, such as the Process State. |
| `-ef` | Combined | The most common way to see all processes with full command paths and ownership. |

- Explain each field in the top (header) row:
  - F: Process flags (for example, 0 – none, 1 – forked, and 4 – superuser privileges)
  - S: Process status code (for example, R – running, S – interruptible sleep, and so on)
  - UID: The username or owner of the process (the user ID)
  - PID: The process ID
  - PPID: The process ID of the parent process
  - PRI: The priority of the process (a higher number means lower priority)
  - SZ: The virtual memory usage

```bash
ps -efl

# F S UID          PID    PPID  C PRI  NI ADDR SZ WCHAN  STIME TTY          TIME CMD
# 4 S root           1       0  0  80   0 -  5854 -      14:16 ?        00:00:02 /sbin/init splash
# 1 S root           2       0  0  80   0 -     0 -      14:16 ?        00:00:00 [kthreadd]
# 1 S root           3       2  0  80   0 -     0 -      14:16 ?        00:00:0 [pool_workqueue_release]
```

### Hierarchy and Trees

- Understanding which process spawned another is crucial for system administration

```bash
ps -elf --forest

# F S UID          PID    PPID  C PRI  NI ADDR SZ WCHAN  STIME TTY          TIME CMD
# 0 S sonda       2418    2205  0  80   0 - 185542 poll_s 14:17 ?       00:00:00  \_ /usr/libexec/gnome-session-binary --systemd-service --sess
# 0 S sonda       2459    2418  0  80   0 - 95737 poll_s 14:17 ?        00:00:00  |   \_ /usr/libexec/at-spi-bus-launcher --launch-immediately
# 0 S sonda       2473    2459  0  80   0 -  2373 ep_pol 14:17 ?        00:00:00  |   |   \_ /usr/bin/dbus-daemon --config-file=/usr/share/defa
# 0 S sonda       2610    2418  0  80   0 - 76408 poll_s 14:17 ?        00:00:00  |   \_ /usr/libexec/gsd-disk-utility-notify
# 0 S sonda       2683    2418  0  80   0 - 208752 poll_s 14:17 ?       00:00:00  |   \_ /usr/libexec/evolution-data-server/evolution-alarm-not
```

### Select by PID

```bash
ps -lf -p 194
# F S UID          PID    PPID  C PRI  NI ADDR SZ WCHAN  STIME TTY          TIME CMD
# 4 S syslog       194       1  0  80   0 - 55627 -      17:30 ?        00:00:00 /usr/sbin/rsyslogd -n -iNONE
```

### Filtering and Navigation

- Because the output of ps -ef can be massive, the lecture suggests two main ways to handle the data:

- Filtering with grep: Pipe the output to search for specific terms: `ps -ef | grep firefox`

- Scrolling with less: If you want to browse the entire list manually without it disappearing off the top of your terminal: `ps -ef | less`


### Common and Practical `ps` Commands

| Use Case                                        | Command Syntax                 | Example Command                 | Explanation                                                                                                                                     |
| ----------------------------------------------- | ------------------------------ | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| See every running process (Detailed BSD style)  | `ps aux`                       | `ps aux`                        | The classic BSD-style format. Shows processes for all users (`a`, `x`), including detailed resource usage and user information (`u`).           |
| See every running process (Standard Unix style) | `ps -ef`                       | `ps -ef`                        | Lists every process on the system (`-e`) in full-format output (`-f`). Great for viewing the complete command path and arguments.               |
| Filter processes by a specific user             | `ps -u [username]`             | `ps -u root`                    | Displays only the processes owned by the specified user (e.g., `root`, `www-data`, or your own username).                                       |
| Find a process by its exact name                | `ps -C [command_name]`         | `ps -C nginx`                   | Searches for processes with the specified command name. A cleaner alternative to `ps aux \| grep nginx`.                                        |
| Find the top CPU consumers                      | `ps aux --sort=-%cpu`          | `ps aux --sort=-%cpu`           | Sorts processes by CPU usage in descending order, making it easy to identify CPU-intensive applications.                                        |
| Find the top memory consumers                   | `ps aux --sort=-%mem`          | `ps aux --sort=-%mem`           | Sorts processes by memory usage in descending order to quickly locate applications consuming the most RAM.                                      |
| Create a custom output format                   | `ps -eo [columns]`             | `ps -eo pid,user,%cpu,%mem,cmd` | The `-o` option lets you specify exactly which columns to display. This example shows only the PID, user, CPU usage, memory usage, and command. |
| View the process hierarchy (Tree view)          | `ps axjf` or `ps -ef --forest` | `ps axjf`                       | Displays processes in a hierarchical tree, showing parent-child relationships. Useful for tracing spawned or orphaned processes.                |
| Inspect a specific process ID (PID)             | `ps -p [PID] -F`               | `ps -p 1422 -F`                 | Shows detailed information about a specific process. The `-F` option includes additional fields such as the parent PID (PPID).                  |
| View threads inside a process                   | `ps -T -p [PID]`               | `ps -T -p 3045`                 | Lists all threads (lightweight processes) running within the specified process. Useful for debugging multithreaded applications.                |


## Monitoring system activity - `top` command

### Overview

- The top program displays a continuously updating (by default, every three seconds) display of the system processes listed in order of process activity
- The name top comes from the fact that the top program is used to see the “top” processes on the system
- The top display consists of two parts: a system summary at the top of the display, followed by a table of processes sorted by CPU activit
- Alternative Tool:	`htop` (More user-friendly, features interactive sorting/signals, but requires manual installation).
  - Installation on Debian-based distributions:: `sudo apt install htop`

### Using the `top` command

- Syntax: `top [OPTIONS]`

| Flag | Purpose | Example / Behavior |
|------|---------|---------------------|
| `-u [username]` | Filters the process list to only display tasks owned by a specific user. | `top -u nginx` |
| `-d [seconds]` | Adjusts the refresh delay interval (default is `3.0` seconds). Supports sub-second intervals. | `top -d 0.1` (Refreshes 10x per second) |
| `-i` | Hides idle processes; displays only tasks actively utilizing CPU resources. | `top -i` |
| `-c` | Toggles the command column to display the full command line/path instead of just the process name. | `top -c` |
| `-o` | The alternative to interactive mode sorting is invoking the `-o` option parameter of the top command, which specifies the sorting field | `top -o %CPU` |
| `-b` | Starts  top in Batch mode, which could be useful for sending output from top to other programs or to a file | `top -b -o +%MEM \| head -n 17` |

### Interface & Display Management

- **f** (Field Management): Opens the column management screen. 
  - Use **Arrow Keys** to navigate.
  - Press **Space** or **d** to toggle a column's visibility (e.g., enabling Parent Process ID—PPID).
  - Press **s** on a highlighted field to set it as the primary sorting criteria (e.g., sorting by Memory usage instead of %CPU).
  - Press **q** or **Esc** to return to the main monitor.
- **z** (Color Mode): Toggles color mapping on/off.
- **Z** (Color Configuration): Opens the color customization scheme. 
  - Select a target zone (e.g., T for task info, H for column headers), pick a color code using the arrow keys, and press Enter to commit.

![Interface & Display Management](static/images/image_0043.png)

![Interface & Display Management](static/images/image_0044.png)

### Process Management

- k (Kill Process): Sends an operating system signal to a targeted process.
  - Prompt asks for the PID (Process ID).
  - Prompt asks for the signal type (defaults to 15 / SIGTERM for a clean exit; use 9 / SIGKILL to force-terminate unresponsive processes, type `kill -l` command to see signal index).

- r (Renice Process): Alters the scheduling priority (niceness) of an active process.
  - Prompt asks for the PID.
  - Prompt asks for the nice value (positive values lower priority, negative values raise priority—requires root/sudo).

### Configuration Persistence

- By default, any modifications made during an interactive session (colors, custom columns, sort order) are lost upon exiting.

- Saving Layouts (Shift + W): Pressing W writes the current configuration to a dotfile in the user's home directory (~/.toprc).

- Privilege Boundary: Configurations are user-dependent. Saving a layout while running sudo top writes to the root user's profile (/root/.toprc). Running top as a standard user afterwards will still load the factory defaults until saved separately.

### `top` information Fields

- Explain each field in the system summary:
  - `top - 14:59:20 up 6:30, 2 users, load average: 0.07, 0.02, 0.00`
    - top: This is the name of the program
    - 14:59:20 This is the current time of day
    - 2 users There are two users logged in
    - Load average refers to the number of processes that are waiting to run; that is, the number of processes that are in a runnable state and are sharing the CPU. Three values are shown, each for a different period of time. The first is the average for the last 60 seconds, the next the previous 5 minutes, and finally the previous 15 minutes. Values less than 1.0 indicate that the machine is not busy
  - `Tasks: 109 total, 1 running, 106 sleeping, 0 stopped, 2 zombie`
    - This summarizes the number of processes and their various process states
  - `Cpu(s): 0.7%us, 1.0%sy, 0.0%ni, 98.3%id, 0.0%wa, 0.0%hi, 0.0%si`
    - 0.7%us 0.7 percent of the CPU is being used for user processes. This means processes outside the kernel.
    - 1.0%sy 1.0 percent of the CPU is being used for system (kernel) processes.
    - 0.0%ni 0.0 percent of the CPU is being used by “nice” (low-priority) processes.
    - 98.3%id 98.3 percent of the CPU is idle
    - 0.0%wa 0.0 percent of the CPU is waiting for I/O
  - `Mem: 319496k total, 314860k used, 4636k free, 19392k buff`
    - This shows how physical RAM is being used.
  - `Swap: 875500k total, 149128k used, 726372k free, 114676k cach`
    - This shows how swap space (virtual memory) is being used.
- Explain each field in the top (header) row:
  - USER: The username or owner of the process
  - PR: The priority of the process (a lower number means higher priority)
  - NI: The nice value of the process (a sort of dynamic/adaptive priority)
  - VIRT: The virtual memory size (in KB) – the total memory used by the process
  - RES: The resident memory size (in KB) – the physical (non-swapped) memory used by the process
  - SHR: The shared memory size (in KB) – a subset of the process memory shared with other processes
  - S: The process’ status (for example, R – running, S – interruptible sleep, I – idle, and so on)
  - %CPU: CPU usage (percentage)
  - %MEM: RES memory usage (percentage)
  - COMMAND: Command name or command line

![top command](static/images/image_0039.png)


## Monitoring system activity - `htop` command

### Installation across Distributions

- Unlike top, which is universally pre-installed, htop generally requires explicit installation via your distribution's package manager:

- Ubuntu / Debian:

```bash
sudo apt install htop   # or apt-get install htop
```

- CentOS / RHEL / Fedora:

```bash
sudo dnf install htop
```

### Function Key Shortcuts (The Lower Menu Bar)

- The bottom of the htop screen displays an interactive menu driven by the keyboard's Function keys (F1 through F10):

| Key | Action | Functionality |
|---|---|---|
| `F2` | Setup | Opens a comprehensive customization dashboard. You can add metric widgets (like a system clock or CPU temperature), alter color themes, and toggle display variables. |
| `F5` | Tree View | Toggles between a flat process list and an indented parent-child hierarchy tree to track which process launched another. |
| `F7` | Nice - | Decreases the niceness value (raises process scheduling priority). Requires root/sudo privileges. |
| `F8` | Nice + | Increases the niceness value (lowers process scheduling priority, letting it yield to other tasks). |
| `F9` | Kill | Opens a sidebar listing all available Linux kernel signals (e.g., `SIGTERM`, `SIGKILL`). Allows safe signal dispatching without typing PIDs. |
| `F10` | Quit | Gracefully exits the application and saves any UI modifications made during the session to the user's home configuration file. |

## How does multitasking work?

- This lecture provides a foundational look at how operating systems manage multiple tasks on a single CPU through scheduling and context switching.

| Concept / Command    | Description                                                                     | Key Details                                                                                |
| -------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Multitasking         | The illusion of running multiple programs simultaneously on a single CPU core.  | Achieved by switching between processes so rapidly that it appears concurrent to the user. |
| Time Slice         | The CPU allocates a small amount of time (called a time slice or time quantum) to each process. When the time slice expires, the scheduler may switch to another runnable process.| Each process runs for a short period before the scheduler switches to another one |
| Scheduling           | The OS mechanism that decides which program runs and for how long.              | Handled by the **CPU Scheduler**; essential for system stability and responsiveness.           |
| Context Switch       | The process of the CPU stopping one task and starting another.                  |During a context switch, the operating system: Saves the current process's CPU state (registers, program counter, stack pointer, etc.) -> Selects the next process to run -> Restores the saved state of that process -> Continues execution.               |
| `/proc/[PID]/status` | A virtual file providing real-time status information about a specific process. | Accessible via the `cat` or `grep` commands; not stored on the physical disk. `cat /proc/[process ID]/status \| grep ctxt` or `cat /proc/12345/status \| grep ctxt`           |
| `/proc/[PID]/cgroup` | A virtual file showing the control group (cgroup) hierarchy and paths that a specific process belongs to. | Useful for identifying the cgroup or systemd unit (`.service`, `.scope`, `.slice`) associated with a process. Not stored on the physical disk. `cat /proc/[process ID]/cgroup` |
| `watch`              | A utility used to execute a program periodically, showing output in real-time.  | Example: `watch -n 0.5 grep ctxt /proc/12345/status` refreshes every half-second.                             |

- Viewing context switches in Linux

  - Voluntary Context Switches: These occur when the program "gives up" its turn. Usually, this happens because the program is waiting for an external event, such as reading a file from disk, a network response, or user input.

  - Nonvoluntary Context Switches: These occur when the OS forcibly interrupts a program. This happens because the program's "time slice" has expired, and the scheduler needs to give another process a turn.

```bash
grep ctxt /proc/<PID>/status

# voluntary_ctxt_switches:      45
# nonvoluntary_ctxt_switches:   120
```

## The Priority of a Process

### What is Niceness?

- In Linux, Niceness is a value that tells the kernel how "nice" a process should be to other processes.

- It ranges from -20 to +19.

- **High Niceness (e.g., +19)**: The process is "very nice." it stands back and lets everyone else go first. Result: Low Priority.

- **Low/Negative Niceness (e.g., -20)**: The process is "not nice." It pushes to the front of the line. Result: High Priority.

- **The Default**: New processes typically start with a niceness of 0.

### Setting Priority with `nice` and `renice`

- We need administrative privileges to lower the niceness / increase the priority of a process
- We don't need any privileges to increase the niceness / lower the priority of a process
- Set the niceness for a program - Starting a New Process
  - You use nice when you want to launch a program with a specific priority right out of the gate
  - Syntax: `nice -n [niceness] [program]`
  - Example: 
```bash
nice -n 19 grdit
sudo nice -n -10 gedit
```

- Change the priority of an existing process
  - If a process is already running and hogging your CPU, you don't have to kill it. You can "re-nice" it using its PID (Process ID).
  - Syntax: `renice -n [niceness] [process ID]`

## Getting the process Id for a program - `pgrep`

- The `pgrep` command simplifies this by searching through running processes and returning only the PIDs.
- Syntax: 
  - Standard Usage `pgrep [program]`: This searches by the process name. 
  - Full Name Search `pgrep -f [program]`: The `-f` flag checks the full command line. This is useful for catching all sub-processes associated with an application that might have different internal names
- Example  
  - `pgrep firefox`: this typically only returns the main Firefox process.
- Practical Integration: The true power of `pgrep` comes from its ability to integrate with other commands via Bash Expansion (Command Substitution). This allows you to pass the output of `pgrep` directly into `renice` to change process priorities on the fly

```bash
renice -n 19 $(pgrep firefox)

# How it works: Bash executes the command inside the parentheses first, gets the PIDs, and then "plugs" them into the renice command
# Result: All Firefox processes are immediately set to the lowest priority (niceness 19), effectively moving them to the background.
# A Note on Quotes: When using expansions like $(pgrep ...), do not wrap the expression in double quotes. Using quotes would cause Bash to treat the entire list of PIDs as a single string
```

## Signal

### What are Signals?

- Signals can be sent to processes, and they will interrupt the process flow at a **convenient time**
- It's a mechanism to asynchronously notify a process of an event
- The **Convenient Time** Nuance: While signals feel immediate (usually under 0.1 seconds), they technically interrupt the process during specific kernel events, such as a context switch or a system call (like reading a file).

### The Operating System Role

- Is responsible for delivering the signal to the process
- Maintains a signal queue, so we can send a signal to every process (even to one that is not active right now)

### What kind of messages do signals deliver?

| Signal Name | Common Source | Purpose |
|---|---|---|
| SIGINT | Terminal (`Ctrl+C`) | Interrupts the process (request to stop). |
| SIGHUP | Shell | "Hangup" - sent when a terminal window is closed. |
| SIGTERM | Other processes | A request to terminate gracefully. |
| SIGWINCH | User Interface | Notifies the process that the window size has changed. |
| SIGILL | CPU | Sent when a process tries to execute an illegal instruction. |

![signal](static/images/image_0040.png)

### The signal: SIGINT (Ctrl+C)

- The most common way users interact with signals is by pressing Ctrl+C in a terminal.

- Trigger: When you press Ctrl+C, the terminal driver sends a SIGINT (Signal Interrupt) to the foreground process.

- Default Action: Most programs will stop immediately and return control to the shell.

- Custom Handling: Programs can be written to "catch" or "listen" for this signal.

- Example: When wget receives SIGINT, it doesn't just crash. It catches the signal, closes the network connection, saves the data it has already downloaded, and then exits gracefully.

## The `kill` command

- Despite its intimidating name, the `kill` command doesn’t actually kill programs directly. Instead, its primary job is to send signals to running processes, leaving the final action up to the program or the operating system kernel.

- Key Concepts
  - Signals Beyond the Keyboard: While Ctrl+C sends a SIGINT (Signal Interrupt) to a program from within its own terminal, the kill command allows you to send that exact same signal from a completely different terminal window or tab.

  - The Workflow: To target a process from another terminal, you must first locate its unique Process ID (PID).

  - Dynamic PIDs: Every time a program restarts, it is assigned a brand-new PID.

- Command Syntax
  - Standard Syntax (Recommended): `kill -s <SIGNAL_NAME> <PID>`. 
    - Example: `kill -s SIGINT 1234`
  - Alternative Syntax: `kill -<SIGNAL_NAME> <PID>`

- Pro Tip: Command Expansion: Instead of manually looking up the PID every time it changes, you can combine both steps into a single line using command expansion:

```bash
kill -s SIGINT $(pgrep [program])
```

## More signals we can send to a program

### View all available signals on your system

```bash
kill -l
```

![View all available signals on your system](static/images/image_0041.png)

### The signal: SIGTERM

- SIGTERM is the default signal sent by the kill command. It tells a process to terminate, but acts as a polite request rather than a forced eviction
- Syntax

```bash
kill [PID] # Recommended default

kill -s SIGTERM [PID] # Explicit name
kill  SIGTERM [PID] 

kill -s -15 [PID] # Using the signal ID, because SIGTERM has the ID 15 in the kill -l command.
kill -15 [PID]
```

### The signal: SIGKILL

- When a process becomes unresponsive or ignores a SIGTERM, SIGKILL is used to terminate it immediately.
- Behavior: This signal completely bypasses the program and is handled directly by the operating system kernel. The program is not given any warning or time to clean up.
- Risks: Because it shuts down the process instantly, it can cause data loss or leave files and databases in an inconsistent/corrupted state.
- Uncatchable: A process cannot ignore, catch, or block a SIGKILL signal.
- Syntax

```bash
kill -s SIGKILL [PID]
kill -9 [PID]
```

### The signal: SIGHUP (Signal Hangup)

- The SIGHUP signal behaves differently depending on the type of process receiving it:
  
  - Interactive/Terminal Programs: Used to communicate that the controlling terminal has been closed. When a terminal closes, it automatically sends a SIGHUP to its running child processes (e.g., a text editor like gEdit), causing them to terminate.

  - Daemons (Background Processes): Since daemons do not have a controlling terminal, they often repurpose SIGHUP as a command to reload their configuration files without needing a full restart.

  - Handling: This signal can be captured or ignored by programs, though standard tools usually account for it natively.

- Syntax: `kill -s SIGHUP [process ID]`

```bash
# terminal 1
gedit
```

```bash
# terminal 2
kill -s SIGHUB $(pgrep gedit)

# After that, on the terminal 1
# gedit
# Hangup
```

### The signal: SIGSTOP (Signal Stop)

- The SIGSTOP signal pauses a process rather than terminating it.

  - Behavior: It places a process into a paused ("stopped") state, freezing its execution instantly.

  - Crucial Characteristic: It is non-catchable and cannot be ignored. The operating system intercepts and handles it directly, ensuring the process cannot override the command.

  - Demonstration (CMatrix): Sending SIGSTOP to a visual terminal tool like cmatrix freezes the flowing text animations on screen and returns control of the shell back to the user.

- Syntax: `kill -s SIGSTOP [process Id]`

```bash
# Demonstration (CMatrix)
sudo apt update
sudo apt upgrade
sudo instal cmatrix
cmatrix

# open new window
kill -s SIGSTOP $(pgrep cmatrix)
```

### The signal: SIGCONT (Signal Continue)

- The SIGCONT signal resumes a process that was previously paused by SIGSTOP.

  - Behavior: It unfreezes the process, allowing it to pick up exactly where it left off.

  - Handling: Unlike SIGSTOP, SIGCONT can be captured by the program, allowing the software to alter its behavior upon waking up.

- Syntax: `kill -s SIGCONT [process Id]`

```bash
# Following the CMatrix example demonstrated above

kill -s SIGCONT $(pgrep cmatrix)
```

#### Practical Case Study: Network Behavior with wget

- The lecture highlights how SIGSTOP and SIGCONT interact with network connections using the wget file download tool:

- Scenario A: Short Interruption
  - wget is actively downloading a file.

  - A SIGSTOP is sent, freezing the download.

  - A SIGCONT is sent shortly after.

  - Result: Because SIGCONT can be captured, wget notices it was paused and redirects its output to a log file instead of cluttering the terminal. By checking the log with tail -f, the user sees that wget successfully reused the still-open network connection to finish the download.

- Scenario B: Long Interruption

  - wget is actively downloading a file.

  - A SIGSTOP is sent, freezing the download.

  - The process remains paused for an extended period.

  - Result: The remote server times out because it hasn't heard from wget. It forcefully closes the network connection. When SIGCONT is finally sent, wget realizes the connection is dead. Depending on the remote server's capabilities, wget will either attempt to resume the partial download or be forced to restart the entire download from scratch.

### SIGTERM vs. SIGINT

- SIGINT (Ctrl+C): Sent from the terminal to ask a process to stop because the user wants to regain control of the shell.

- SIGTERM: Sent to tell a process to terminate generally, independent of direct user terminal control.

## kill vs. /usr/bin/kill vs. /bin/kill (kill command vs kill program)

### Shell Built-ins vs. System Executables

- In Linux/Unix shells (like Bash), many commands exist in two distinct versions:

  - Shell Built-in: The functionality is compiled directly into the shell itself. No external program is launched.

  - System Executable: An actual binary file located on the hard drive that the operating system runs as a separate process.

- Checking Command Types
  - You can determine how a command is being executed by using the type command:
  - `type kill` => Returns: kill is a shell built-in
  - `type echo` => Returns: echo is a shell built-in
  - `type cut` => Returns: cut is /usr/bin/cut (indicating it is an external program)

### Locating the System Executable

- Even if a command is a shell built-in, an executable file usually still exists in the system directory to remain compliant with the POSIX standard.

- Because type defaults to showing the built-in version, you can locate the physical path of the standalone executable using:

```bash
which kill # in Bash

where kill # in Zsh
```

### Comparing `kill -l` (Built-in) vs. `usr/bin/kill -l` (Executable)

| Feature | Bash Built-in (`kill -l`) | System Executable (`/bin/kill -l`) |
|---|---|---|
| Formatting | Clean layout, lists both signal numbers and full names (e.g., `1) SIGHUP`) | Different layout, often omits the `SIG` prefix (e.g., `HUP` instead of `SIGHUP`) |
| Signal Availability | Includes a comprehensive list of standard and real-time signals | May exclude certain advanced or system-specific signals |

![kill -l vs usr/bin/kill -l](static/images/image_0042.png)

### Cross-Shell Variations

- Because built-ins are written by shell developers, the output of the exact same command can vary drastically if you switch shells:

- Running `kill -l` in **Bash** produces a different visual format than running `kill -l` in **Zsh**.

- Key Takeaway: If you notice a change in command output or behavior when switching systems or terminals, it is likely not a system error; it is simply a reflection of different shell implementations.

## The killall command

### Overview of the killall Command

- The primary advantage of the `killall` command over the standard `kill` command is its ability to target processes by name rather than by Process ID (PID).
- Default Behavior: If no specific signal is specified, `killall` defaults to sending a SIGTERM (terminate) signal.

### Sending Specific Signals

- Just like kill, killall can be used to send custom signals (such as SIGINT, SIGHUP, or SIGSTOP) to a group of processes matching a name. However, the syntax varies depending on your platform.

- Syntax: `killall -s SIGINT [program name]`

## What Happens When a Process Exits?

- When a process finishes executing, the operating system goes through a specific cleanup lifecycle to free up resources and inform the parent process.

- The Standard Exit Process:
  
  - Resource Release: Most of the process's allocated resources (such as RAM chunks and CPU allocations) are instantly freed back to the kernel for other applications to use.

  - Parent Notification (SIGCHLD): The process cannot be immediately deleted from the system because it must preserve its exit status (or exit code) for its parent. The Linux kernel sends a SIGCHLD signal to the parent process to inform it that its child has terminated.

  - Process Reaping: The parent process triggers a system call (wait or waitpid) to read the child's exit status. Once collected, the process is considered "reaped," and the operating system completely erases its entry from the system's process table.

### Understanding Exit Codes - `$?`

- You can access the exit status of the most recently executed foreground process in Bash using the special variable `$?`.

  - 0: Indicates success. The program completed normally without errors (e.g., closing Firefox normally).

  - 1 to 255: Indicates an error. A specific non-zero number usually matches a distinct failure mode (e.g., using cat on a non-existent file returns 1).

```bash
# open terminal
firefox

# close firefox
echo $? # output 0

cat axcdf.txt # axcdf.txt doesn't exits
echo $? # output 1

```

## Orphan Processes

- An orphan process is a child process that continues running after its parent process has already terminated.

- Adoption: To ensure every process has a parent to listen for its exit code, orphans are automatically "adopted" by an initialization process.

- The Adoptive Parent: Historically, this is the main init process (PID 1). However, modern Linux systems using systemd often spin up user-specific systemd processes to manage user interface sessions.

- Demonstration: If you launch Firefox from a terminal using `nohup firefox` (which prevents the terminal from passing its closure signal down to the browser) and close the terminal, Firefox's parent ID changes from the Bash shell's PID to the user-specific systemd process PID.

```bash
nohup firefox

# open the new window and search the parent process id of firefox
ps -elf | grep $(pgrep firefox)

# Result is: 
# The firefox process: 4 S sonda       3534    3515  8  80   0 - 825606 poll_s 11:17 pts/0   00:00:11 /snap/firefox/8306/usr/lib/firefox/firefox
# The parent firefox process id: 0 S sonda       3515    3508  0  80   0 -  4985 do_wai 11:17 pts/0    00:00:00 bash

# closing the terminal
ps -elf | grep $(pgrep firefox)

# Result is: 
# The firefox process: 4 S sonda       3534    2251  8  80   0 - 825606 poll_s 11:17 pts/0   00:00:11 /snap/firefox/8306/usr/lib/firefox/firefox
# The parent firefox process id: 4 S sonda       2251       1  0  80   0 -  5448 -      11:08 ?        00:00:01 /usr/lib/systemd/systemd --user

```

## Zombie Processes

- A **zombie process** is a process that has completed execution but still occupies an active entry in the operating system's process table.

### Why Do Zombies Happen?

- A zombie is created when a child terminates, but its parent process fails to execute the wait system call to read the child's exit status. For a brief millisecond, every finished process is a zombie; it only becomes a problem if it remains stuck in that state permanently.

### The Danger of Zombie Processes

- Resource Usage: Zombies do not consume memory or CPU power.
- Process Table Overflow: Their critical threat is that they permanently consume an entry in the system's process table. Operating systems have a rigid upper limit on total concurrent process IDs (viewable via specific kernel limits, which can be up to ~4 million). An excessive breakout of zombie processes can exhaust available PIDs, preventing the system from launching any new applications.

```bash
# get the maximun number of processes
cat /proc/sys/kernel/pid_max

# 4194304
```

### Identifying and Resolving Zombies

- Identification: In the process utility ps (such as `ps -efl`), zombie processes are explicitly marked under the status column with a `Z`.

```bash
ps -elf | grep "[Z] "
```

- Resolving Zombies
  - Resolution Method 1 (Manual Reaping): You can manually send a SIGCHLD signal to the parent process to remind it to check its children. However, if the parent is frozen or poorly programmed, it will likely continue ignoring the signal.
  - Resolution Method 2 (Killing the Parent): The most effective way to eliminate a zombie process is to kill its parent process. Once the parent dies, the zombie becomes an orphan and is adopted by the init or systemd process. init immediately recognizes the zombie state, reads its exit status, and cleans it out of the process table cleanly.

## Process states

| State | Meaning                                                                               |
|-------|---------------------------------------------------------------------------------------|
| `R`   | Running. This means the process is running or ready to run. |
| `S`   | Sleeping. The process is not running; rather, it is waiting for an event, such as a keystroke or network packet. |
| `D`   | Uninterruptible sleep. The process is waiting for I/O such as a disk drive. |
| `T`   | Stopped. The process has been instructed to stop. |
| `Z`   | A defunct or “zombie” process. This is a child process that has terminated but has not been cleaned up by its parent. |
| `<`   | A high-priority process. It’s possible to grant more importance to a process, giving it more time on the CPU. This property of a process is called niceness. A process with high priority is said to be less nice because it’s taking more of the CPU’s time, which leaves less for everybody else. |
| `N`   | A low-priority process. A process with low priority (a nice process) will get processor time only after other processes with higher priority have been serviced. |
|`s`	| Session leader. This process is the leader of a process session (e.g., a shell like bash or a main system service that started other child processes).|
|`l`	| Multi-threaded. The process has multiple threads running inside it (using CLONE_THREAD, like many modern applications).|
|`+`	| Foreground process group. The process is running in the foreground of its terminal session (it currently has control of your terminal screen/input).|

### Running State - R

- The process is actively executing code on a CPU core.

- Common Misconception: A program being "open" visually on your desktop does not mean it is in the R state from a kernel perspective.

- Behavior: Most modern applications (like Firefox or an idle terminal) spend the vast majority of their time idling. They only spike into the R state for fractions of a millisecond when executing an action—such as calculating a blinking text cursor or rendering a new webpage layout—before instantly returning to a restful state.

### Sleeping / Interruptible Sleep State - S

- This is the default resting state for almost all active programs on your machine.

- Behavior: The process is entirely idle and consuming zero CPU resources, waiting for an outside event or trigger to wake it up (e.g., a keyboard keystroke, a timer expiration, or an incoming network packet).

- Handling: It is fully responsive to system signals. If you send a signal to a sleeping process, it instantly wakes up to process the command.

### Uninterruptible Sleep State - D

- A specialized and protected state typically triggered when a process makes a System Call to communicate directly with hardware via the kernel (most commonly during heavy Input/Output storage or network actions).

- Behavior: The process is frozen while waiting for hardware/driver data to return. During this brief window, it cannot be interrupted by any standard signals (including SIGINT or SIGTERM).

- The Kernel Safety Valve: Normally, this state lasts for mere milliseconds. However, if a buggy hardware driver hangs indefinitely, the process can become permanently stuck in the D state. In this scenario, even a forceful kill -9 (SIGKILL) may fail to remove it instantly, as the kernel itself must first finish processing or breaking the blocked system call.


### Traced / Stopped State (T)

- The process has been completely suspended or paused by user intervention or a developer utility.

- Triggers: You can manually push a process into this state by sending a SIGSTOP signal (or by pausing it through a code debugger like ptrace).

- Demonstration (Ping Utility): Running an active command like ping google.com initially leaves the process toggling primarily between S and R. Sending a SIGSTOP forcefully halts its execution, printing a suspended status to the shell and altering its process table state letter to T.

- Resuming: Sending a SIGCONT (Continue) signal instantly wakes the process up, transitioning it back out of T to pick up execution exactly where it left off.

```bash
ping google.com

# open the new terminal
ps -elf | grep $(pgrep ping)

# 4 S sonda       8532    4498  0  80   0 -  4743 -      17:21 pts/1    00:00:00 ping google.com
# 0 R sonda       8576    8549  0  80   0 -   884 -      17:22 pts/0    00:00:00 grep --color=auto 8532

kill -s SIGSTOP 8532
ps -elf | grep $(pgrep ping)

# 4 T sonda       8532    4498  0  80   0 -  4743 -      17:21 pts/1    00:00:00 ping google.com
```

### Zombie State - Z

- The final phase of a process's lifespan before it is completely erased from existence.

- Behavior: The process has successfully finished executing and all of its RAM and CPU shares have been returned to the system. However, its structural metadata shell remains stuck inside the system's process table until its parent reads its final exit status code.

- Catching a Zombie: Because healthy parent applications read exit codes within fractions of a millisecond, catching a normal process in the Z state manually is almost impossible without automation.

- The Sleeping Parent Exception: If a parent process is temporarily blocked in an Uninterruptible Sleep (D) state, it cannot respond to the kernel's SIGCHLD notification. During this specific window, the deceased child process will safely remain a visible zombie (Z) until the parent wakes up and cleans the process table entry.

# Job control (Navigate Background and foreground operations)

## What is a Job?

- Definition: In Bash, a job is simply a command that is currently being executed.
- A job can consist out of mutiple programs: `cat file.txt | wc`
  - In this case, we have 2 programs that are being executed at the same time: cat and wc
  - Both of those programs are bundled into one job that is being executed

### Job vs. Process

- A single job can consist of multiple programs/processes. 
- For example, when you pipe two commands together (`command1 | command2`), both programs run simultaneously as two separate processes, but they are managed as a single job because they were initiated by one command.

## Foreground Jobs

- These jobs occupy your terminal shell.

- Bash will wait for a foreground job to finish completely before it accepts or executes any new commands.

- You can only run one foreground job at a time per terminal session.

- If a foreground job gets stuck or runs indefinitely (like a standard ping command), you can interrupt and terminate it by pressing **Ctrl + C**.

```bash
ping google.com
```

## Background Jobs

- To run a command without locking up your terminal, you can send it to the background by adding a space and an ampersand (&) to the end of your command.
- Syntax: `[command] &`
- Example:

```bash
ping -c 10 google.com &
```

### Keyboard Inputs

- A critical rule of thumb for shell interaction: **Only foreground jobs can receive keyboard input**.

- No Keyboard Access: As long as a job remains in the background, any text you type to send are completely disconnected from it.

Sending Signals (e.g., Ctrl + C): Pressing Ctrl + C sends a SIGINT (Interrupt) signal. This will only cancel a job if you use `fg` to bring it to the foreground first.

### Key Behaviors of Background Jobs:

- Terminal Control: The shell immediately gives you back control so you can type and execute other commands while the background job runs.

- Job & Process IDs: When you start a background job, Bash prints a line containing the Job ID (in brackets, e.g., [1]) and the Process ID (PID).

- Pipes in Bash: If your background job contains a pipe, Bash will only display the PID of the last process in the pipeline (unlike other shells like zsh, which display all PIDs).

- Terminal Output: By default, a background job will still print its standard output directly to your terminal screen, which can become messy and confusing.

- Status Updates: 
  - Bash does not always alert you the exact millisecond a background job finishes. Instead, it checks the status and prints a Done notification right after you execute your next command in the terminal.

- Best Practices: Redirecting Output: To keep your terminal clean, it is highly recommended to redirect the output of a background job to a file:

```bash
ping -c 10 google.com > ping.txt &
```

![Background Jobs](static/images/image_0045.png)

## Job management in Bash

### Listing Background Jobs

- The `jobs` Command: When running multiple tasks simultaneously in the background, typing jobs in the terminal provides a complete status overview.

- The `jobs` command only displays background tasks that were started within that specific Terminal window (or shell session). If you open a new Terminal, even as the same user, running jobs will show nothing

- **Tracking Status**: It displays the sequential Job ID (e.g., [1], [2]) along with the current state (Running or Done) and the exact command being executed.

- **The Plus** (`+`) **Symbol**: In the jobs output, the most recently modified or interacted-with job is marked with a `+` symbol, designating it as the current default job.

![Listing Background Jobs](static/images/image_0046.png)

```bash
ping google.com >/dev/null &
# [1] 901
ping google.com >/dev/null &
# [2] 902
jobs
# [1]-  Running                 ping google.com > /dev/null &
# [2]+  Running                 ping google.com > /dev/null &
```

### Bringing Jobs to the Foreground

- If you need to check on a background task or take control of it, you can pull it back to the foreground using the fg (foreground) command.
- Once a job is brought back to the foreground, it behaves as if you typed it without the `&` ampersand—occupying the shell and pausing terminal input until it finishes or is canceled.
- The `fg` command only pulls background tasks that were started within that specific Terminal window (or shell session). If you open a new Terminal, even as the same user, running fg will do nothing

- Usage Syntax:  `fg [%job-ID]`
  - `fg`: Brings the current default job (marked with the `+` sign) to the foreground.
  - `fg %1` or `fg 1`: Directly targets and brings a specific job to the foreground by referencing its Job ID.

```bash
ping google.com >/dev/null &
# [1] 901
ping google.com >/dev/null &
# [2] 902
jobs
# [1]-  Running                 ping google.com > /dev/null &
# [2]+  Running                 ping google.com > /dev/null &

fg 1 # or fg %1
```

### Send a job to the background or Suspending a Foreground Job

- If a job is currently running in the foreground and occupying your terminal, you can temporarily pause it and regain control of your shell.

  - The Suspend Shortcut: Pressing **Ctrl + Z** will suspend the active **foreground job**.

  - Under the Hood (**SIGTSTP**): This keyboard shortcut sends a **SIGTSTP (Signal Terminal Stop)** to the program. Think of it as a polite request asking the program to pause execution and hand control back to the terminal. (Unlike **SIGSTOP**, a program can technically choose to ignore **SIGTSTP**, though most obey it).

  - The "Stopped" State: When you run the `jobs` command after suspending a process, its status will be listed as Stopped. This means it is paused in memory—not terminated or dead.

```bash
ping google.com >/dev/null
# [1] 1773
jobs
# [1]+  Running                 ping google.com > /dev/null &

# Press Ctrl + Z
# or in another terminal, run the command below
# kill -s SIGTSTP 1773
jobs
# [1]+  Stopped                 ping google.com > /dev/null
```

### Resuming a Suspended Job

- Once a job is stopped, you have two choices for how to wake it up and resume its execution
- Signal Notification (**SIGCONT**): Whenever you resume a job (using either `fg` or `bg`), Bash sends a **SIGCONT** (Signal Continue) to the process. This lets the program know it has been awoken, allowing it to perform necessary tasks like reconnecting to a server or refreshing its state.
- The `fg` and `bg` command only pulls background tasks that were started within that specific Terminal window (or shell session). If you open a new Terminal, even as the same user, running `fg` or `bg` will do nothing

### Resume in the Background - `bg`

- To make the paused job start running again without locking up your terminal, use the `bg` command:

- Syntax: `bg %<job_id>` (e.g., `bg %1`)

- Behavior: The job's status changes from Stopped to Running, but it stays in the background so you can keep typing other commands.

### Resume in the Foreground - `fg`

- To bring the paused job right back to the front of your terminal, use the fg command:

- Syntax: `fg %<job_id>` (e.g., `fg %1`)

- Behavior: The job wakes up, takes over your terminal screen again, and will continue running until it finishes or you press **Ctrl + Z/Ctrl + C** again.

### How can we kill a job (Terminating Jobs)?- `kill`

- Just like you can terminate a system process using its Process ID (PID), you can use the built-in kill command to terminate a Bash job using its Job ID.

- Default Behavior (**SIGTERM**): Running `kill %<job_id>` sends a **SIGTERM** (Signal 15 / Terminate) to the job. This politely asks the program to clean up and shut itself down.

- Forced Termination (**SIGKILL**): If a job is frozen and refuses to close, you can force-kill it by specifying the absolute kill signal: 

```bash
kill -9 %2`
```

- The `kill %<job_id>` command only pulls background tasks that were started within that specific Terminal window (or shell session). If you open a new Terminal, even as the same user, running `kill %<job_id>` will do nothing

```bash
kill -s SIGINT %1
# -bash: kill: %1: no such job
```

#### The Critical Role of the Percentage Sign (%)

- The most important takeaway for syntax is the % prefix. Bash needs to know whether you are referring to a system-wide Process ID or a shell-specific Job ID.

| Command Syntax | What Bash Looks For | Result if Incorrect |
|----------|-----------------------------|-----------------------------------------------------------|
| `kill 2` | A system process with PID 2 | No such process (usually fails because PID 2 is a protected system process or doesn't exist). |
| `kill %2` | Bash Job ID `[2]` | Successfully terminates the background/stopped job running in your current shell. |

#### Bash Built-in kill vs. System kill

- Jobs are strictly a shell feature managed internally by Bash, not by the global operating system. Because of this, you must rely on Bash's internal tools to manage them.

- The Bash Built-in: When you type just kill, Bash uses its own built-in command, which perfectly understands the % job syntax.

- The OS Binary (/bin/kill or /usr/bin/kill): If you accidentally call the external operating system executable by providing a path, it will fail. The global OS binary completely lacks the code to read Bash's internal job table and will throw a syntax error.

- Rule of Thumb: Always use the plain kill command without any absolute paths when trying to terminate job IDs.

### Stop jobs with output

#### The Problem: The Background Output Dilemma

- Up to this point, you had two extreme choices when handling background jobs:

  - Let it print: Leave output unredirected, which results in text cluttering your screen while you try to type other commands.

  - Discard it entirely: Redirect the output to **`/dev/null` or a file**, meaning you completely lose the ability to see what the program is doing in real-time.

#### The Solution: The `stty` tostop Feature

- The `stty` (Set Teletype) utility allows you to modify terminal line settings. By using its tostop option, you can achieve a middle ground: allowing a background job to run seamlessly until it attempts to write to the terminal, at which point it pauses automatically
- Enabling the Feature: `stty tostop`
- Disabling the Feature: `stty -tostop`

```bash
stty tostop
ping google.com &
# [1] 2089

jobs
# [1]+  Stopped                 ping google.com

bg %1; jobs
# [1]+ ping google.com &
# [1]+  Running                 ping google.com &

jobs
# [1]+  Stopped                 ping google.com

stty -tostop
bg %1
# [1]+ ping google.com &
#  PING google.com (142.250.198.142) 56(84) bytes of data.
# 64 bytes from nchkgb-aj-in-f14.1e100.net (142.250.198.142): icmp_seq=1 ttl=116 time=60.0 ms
# 64 bytes from nchkgb-aj-in-f14.1e100.net (142.250.198.142): icmp_seq=2 ttl=116 time=59.8 ms
# 64 bytes from nchkgb-aj-in-f14.1e100.net (142.250.198.142): icmp_seq=3 ttl=116 time=61.5 ms
# 64 bytes from nchkgb-aj-in-f14.1e100.net (142.250.198.142): icmp_seq=4 ttl=116 time=56.0 ms
```

## Waiting for background jobs - `wait`

### The Purpose of the `wait` Command

- When you run multiple time-consuming processes in the background (such as concurrent file downloads or long-running scripts), you often need a way to pause your terminal workflow until those tasks finish. 
- The `wait` command serves as a synchronization checkpoint. It runs in the foreground and forces Bash to hold off on executing subsequent commands until the specified background tasks complete.

### `wait` Command Syntax and Variations

- The `wait` command is highly versatile and can be used in several ways depending on what you want to track:

| Command      | Behavior |
|---------------|-----------|
| `wait`        | Suspends the shell and waits for all currently active background jobs to finish. |
| `wait %1`     | Waits for a specific Job ID (e.g., job `[1]`) to complete. |
| `wait 28453`  | Waits for a specific system Process ID (PID) to complete. |
| `wait -n`     | Waits for any single background job to finish. As soon as the first one completes, the wait ends. |

### How to use `wait` command: Chaining Commands with Semicolons

- To effectively utilize `wait`, you can chain multiple commands together on a single line using a semicolon (;). Bash executes these sequential commands from left to right:

```bash
ping -c 5 google.com > /dev/null &   # Background Job 1
ping -c 5 bing.com > /dev/null &     # Background Job 2
wait ; echo "All pings finished!"    # Wait for both, then print message
```

- Alerting yourself when long background tasks finish by using the system Bell (bel) escape sequence: `tput bel`
- Executing `tput bel` will either play a subtle alert sound, flash your terminal window, or do nothing at all if the feature is disabled or unsupported

```bash
# Start multiple parallel background tasks
ping -c 5 google.com > /dev/null & 
ping -c 5 google.com > /dev/null &

# Wait for them to finish, trigger an audio/visual cue, and print a status update
wait ; tput bel ; echo "Downloads complete!"
```

## Keep a program running - `nohup`

### The Problem: The **SIGHUP** Signal

- When you close a terminal window or log out of a remote server session, the operating system automatically sends a **SIGHUP** (Signal Hang Up) to all processes managed by that terminal shell. 
- By default, receiving a **SIGHUP** forces those processes to terminate immediately—meaning long downloads or automation scripts will fail if your session disconnects

### The Solution: The `nohup` Command

- The `nohup` (No Hang Up) utility interceptively runs a command and blocks it from receiving the SIGHUP signal.

### Core Behaviors of `nohup`

- **Persistent Execution**: It allows a program to keep executing safely even if you close your terminal or log out completely.

- **Automatic Output Redirection**: Because a closed terminal can no longer display output, nohup automatically redirects standard output (stdout) and standard error (stderr).
  - It attempts to write this to a file named nohup.out in your current directory.
  - If the current directory is not writable, it falls back to creating nohup.out inside your home directory (~).

### The Anatomy of the Ultimate Background Command

#### No Ampersand: `nohup ping google.com`

- What happens:
  - nohup disconnects the ping program from the SIGHUP signal. Ping is still a foreground process
  - ping will remain running, even after the terminal has been closed
- The Catch: 
  - Your terminal is completely locked up. 
  - You cannot type any other commands. 
  - While it will survive if you close the window, you are forced to wait or close the terminal to do other work. You can still kill it using **Ctrl + C** because keyboard interrupts (SIGINT) are not blocked.

![No Ampersand](static/images/image_0047.png)

![nohup.out](static/images/image_0048.png)

#### Ampersand Only: `ping google.com &`

- What happens: The command runs in the background.

- The Catch: 
  - Your terminal is instantly freed up for other work, and keyboard interrupts (Ctrl + C) won't impact it. 
  - However, because it is still tethered to the active terminal, it will die immediately the moment you close the window or log out due to the SIGHUP signal.

#### The Combined Approach: `nohup ping google.com &`

- What happens:
  -  nohup disconnects the program from the **SIGHUP** signal, thus it will keep running if we close our terminal
  - It's a background process, so it will run in the background of our current terminal 

### Under the Hood: Process Parenting and Orphan Adoption

- A fascinating mechanical change occurs within the operating system when a nohup background process outlives its terminal:

  - While the terminal is open: The parent of your background task is the active Bash shell (bash).

  - When the terminal closes: The bash process dies. This leaves your running command as an "orphan."

  - The Adoption: To maintain stability, the operating system automatically re-parents the orphan process by shifting its Parent Process ID (PPID) to PID 1 (managed by systemd/init on Linux, or launchd on macOS).

- More detail in: [Orphan Processes](#orphan-processes)

# Linux Software Management

- In Linux, applications come bundled into **repositories**. A **repository** is a centrally managed location that consists of software packages maintained by developers
- Each Linux distribution comes with several official repositories, but on top of those, you can add some new ones
  - Ubuntu uses deb packages, as it is based on Debian
  - Fedora (or Rocky Linux and AlmaLinux) uses rpm packages, as it is based on RHEL

## What is Package Management?

- Package management is the standardized process of installing, updating, configuring, and removing software on an operating system.

- Instead of searching the internet for installers, downloading them, and manually placing files in system directories, a package manager automates the entire lifecycle of software distribution through a centralized, streamlined interface.

## Why Package Management is Crucial

- Linux operating systems rely heavily on shared, system-wide software libraries. A robust package manager provides several critical benefits:

  - Dependency Resolution: If a program requires a specific library to run, the package manager automatically detects, downloads, and installs all necessary prerequisite software.

  - System Stability & Compatibility: It ensures that all installed software versions are thoroughly tested and compatible with one another, preventing system breakages.

  - Security Tracking: It makes keeping an entire operating system secure straightforward by allowing you to update every single piece of installed software with just a couple of commands.

## The DEB package’s anatomy

### The Ubuntu & Debian Relationship

- Shared DNA: Because Ubuntu is a derivative of Debian, they both share the exact same underlying package format (.deb).

- The "Usually" Rule: While you can technically force a package explicitly built for Debian onto an Ubuntu system (and vice versa), doing so is risky. It can cause future update friction or break system upgrade pathways. Stick to packages explicitly designated for your specific distribution.

- Universal Tools: Mastering package management on Ubuntu means you simultaneously master it for Debian. Both utilize identical terminal utilities, such as apt, apt-get, and dpkg.

- For Ubuntu, we can find the repository here: https://packages.ubuntu.com/

### dpkg: Debian Package Manager

#### What is dpkg?

- **Definition**: 
  - dpkg stands for Debian Package Manager. 
  - It is the low-level tool used to install software packages in Debian-based Linux distributions, including Ubuntu.
  - And we can install them through dpkg: `dpkg -i package.deb`. A .deb file is a compressed archive (ar file format) with all the files needed for the program, and its installation on the system

- **Scope**: It handles the installation and removal of individual .deb files directly, but it does not automatically resolve or manage dependencies.

#### Manual Installation

- Before downloading a package manually, you must verify your system's architecture and Ubuntu version to ensure compatibility.
  - Alternatively, check the Settings => About window in the GUI

```bash
# Check Ubuntu Version & Codename:
lsb_release -a

# No LSB modules are available.
# Distributor ID:	Ubuntu
# Description:	Ubuntu 24.04.4 LTS
# Release:	24.04
# Codename:	noble
```

- Navigate to the official repository at packages.ubuntu.com
- Search for the package (e.g., neofetch) matching **your distribution's codename**

![Search for the package](static/images/image_0049.png)

- Select an appropriate download mirror and save the .deb archive.
  - Understand Processor Architecture:
    - all: Independent of architecture (e.g., Python or Bash scripts like neofetch).
    - amd64: Standard 64-bit architecture for Intel and AMD processors.
    - arm64: Used for modern Apple Silicon Macs (in VMs) or Raspberry Pi devices

![Download the package](static/images/image_0050.png)
![Download the package](static/images/image_0051.png)

- Navigate to the Downloads folder

```bash
cd ~/Downloads
ls
# neofetch_7.1.0-4_all.deb
```

- Install via dpkg: run dpkg with administrative privileges (sudo)

```bash
sudo dpkg -i neofetch_7.1.0-4_all.deb
```

![Install via dpkg](static/images/image_0052.png)

- Remove/Uninstall via dpkg: To remove the package, you only need the package name, not the original .deb file

```bash
sudo dpkg -r neofetch
```

### Managing sofware packages: `apt` / `apt-get`

#### dpkg vs. apt / apt-get

- While dpkg is a low-level tool that only installs individual software packages without resolving dependencies, higher-level tools like apt and apt-get build on top of it to manage dependencies automatically.

- apt-get: Has a stable, rigid API. It is the preferred choice for writing automation and shell scripts.

- apt: A newer, streamlined rewrite designed for human interaction in the terminal. Its parameters can adapt over time, making it less ideal for strict scripts.

- Note: Both systems are fully compatible, share the same underlying configuration directories, and track manually requested packages versus automatic dependencies

#### A package source / repository in apt

- `apt-get` / `apt` needs to know which packages are available, and where it can download them from
- We thus need to connect to central repositories, which provide our packages
- Those central repositories are stored in the following files:
  - Repositories from the system: `/etc/apt/sources.list`
  - Additional (third party) repositories: `/etc/apt/sources.list.d/*` (`*`: Added as individual files inside the folder `/etc/apt/sources.list.d`)

#### Updating the Package List

- Once we have our repositories, we need to update the "package definitions"
- This means, that we fetch the latest list of available packages from the repositories

- Command: `sudo apt update` or `sudo apt-get update`

- Purpose: This does not install new software. It only refreshes the list of available packages and their versions.

- Note: This requires sudo (root privileges) because it accesses protected system files.

#### Managing Packages (Search/List/Install/Remove/Reconfiguring)

- The lecture demonstrates how to search or add or take away specific tools:

- To search for a specific package: `sudo apt search <package_name>`

- List all installed packages on the system: `dpkg --list`
  - List packages matching given pattern: `dpkg --list/-l [package-name-pattern]`

- List files installed to your system from package-name: `dpkg --listfiles/-L package-name`

- Install: `sudo apt install <package_name>` or  `sudo apt-get install <package_name>` 
  - e.g., cowsay `sudo apt install cowsay`

- Install from a `.deb` file: `sudo apt install ./[.deb file]` or `sudo apt-get install ./[.deb file]`
  - Remember to always put `./` in front of the `.deb` file name.

- Suggested/Recommended Packages
  - By default, Ubuntu configures APT to pull in recommended packages alongside the core application. These are not strictly required for the software to run, but they unlock enhanced features.
  - Example: neofetch recommends imagemagick. While neofetch runs fine in pure text mode without it, imagemagick is required if you want to display an actual image file instead of the default ASCII distribution logo.
- Skipping Recommendations
  - If you want to keep your system minimal and install only the core application and its hard dependencies, use the --no-install-recommends flag: `sudo apt install --no-install-recommends neofetch`

- Reconfiguring: For more detail [Reconfiguring packages](#reconfiguring-packages)

- Removes the installed packages and all their dependencies installed by the apt install command: 

```bash
sudo apt remove <package_name>
```

- The latter will uninstall the packages, just like apt remove, but also deletes any configuration files
created by the applications


```bash
sudo apt purge <package_name>

sudo apt remove --purge [packagename]
```

![sudo apt install](static/images/image_0053.png)

![sudo apt install --no-install-recommends](static/images/image_0054.png)

![sudo apt remove](static/images/image_0055.png)


#### Managing upgrades (Upgrading Software)

- Once the list is updated, you can move to the actual upgrade process.
- We want to keep our system up to date. We thus want to install available updates on our system
- Command
  - Standard Upgrade: `sudo apt upgrade` or `sudo apt-get upgrade --with-new-pkgs`
    - This will install all available and possible updates - and even install additional dependencies (if they become necessary)
    - It will never remove any packages from our system, even if they're no longer needed
    - Safety Rule: This command never removes any packages from the system, making it inherently less risky.

  - Full Upgrade: `sudo apt full-upgrade` or `sudo apt-get dist-upgrade`
    - Performs a "large" upgrade. 
    - It can install new packages or remove existing ones if they conflict with the upgrade. 
    - It is more thorough but carries a slightly higher risk of changing system behavior.
    - Example: If Package A updates and now requires Package C, but Package C conflicts with an old Package B, a full upgrade will actively uninstall Package B to let the update pass. It can even downgrade packages if the repository deems a version unstable
    - Risk Level: Much higher. Because it has the authority to delete packages to resolve conflicts, it has a higher probability of breaking things

- Kernel Updates: If the system upgrades the kernel (the core of the OS), a reboot is usually required.

##### `apt` vs. `apt-get`

- The instructor notes that while apt and apt-get are often used interchangeably, there is a subtle difference:

- `apt upgrade` will install new dependencies if needed.

- `apt-get upgrade` generally will not install new dependencies; it only updates what is already there.

#### Auto-removing packages

- Why Unused Packages Are Left Behind?
  - full-upgrade / dist-upgrade only uninstalls dependencies, if they're exclusive and need to be  uninstalled
  - All other dependencies will remain installed, even if they're no longer needed
- To uninstall those, we need to execute the following command
  - `sudo apt autoremove` or `sudo apt-get autoremove`
  - How it Works: APT scans the system for packages that were originally installed automatically (as a dependency for something else) but are no longer required by any currently installed program.
- Best Practices Summary
  - Frequency: You should run sudo apt autoremove every now and then, particularly right after running larger system updates or upgrades.
  - Cleanup: Deletes packages that were installed as dependencies but are no longer needed by any current software. This is a common troubleshooting step for resolving upgrade conflicts.
  - Safeguard: This command will only target dependencies. It will not automatically delete software packages that you intentionally and manually installed yourself.

### How does the sources.list work?

#### What is sources.list?

- When you run `sudo apt update`, the system reads specific configuration files to know where to check for software updates.

  - The Main File: Located at `/etc/apt/sources.list`

  - The Directory: Located at `/etc/apt/sources.list.d/` (used for adding modular, third-party repository files individually).

  - Under the hood, these files simply point to an online directory structure (accessible via HTTP, HTTPS, or FTP) hosting package indexes that APT fetches

#### Anatomy of a Repository Line

- Component 1: Type
  - deb: This repository contains binary packages. These are pre-compiled software packages that APT can download, unpack, and install immediately
  - deb-src: This repository contains source packages. This is used if you intend to compile the software yourself. In production systems, these lines are typically commented out (#) to save bandwidth and index size

- Component 2: URL / URIs
  - The address of the repository. The web address pointing to the mirror server
  - Security Note: Because package indexes are cryptographically signed by the upstream maintainers, mirrors cannot maliciously alter packages without breaking the signature, making mirrors safe to use.
  
- Component 3: Distribution / Suite
  - The ubuntu version, we want to download the packages for
  - On Ubuntu, this uses code names (e.g., jammy for Ubuntu 22.04 LTS, noble for Ubuntu 24.04 LTS).
  - On Debian, you might see stages like stable, testing, or unstable.
  - Variations: You will also see suffixes added to the codename, such as:
    - jammy-updates: For major bug fixes released after the initial distribution release.
    - jammy-backports: Provides newer versions of specific software brought back to older operating system releases.
    - noble-security: This designates this as the repository for critical security patches for this version.

- Component 4: Component Domains
  - These tags define the licensing and support structures of the software you want to allow on your system. Canonical splits these into four domains:

| Domain      | Type of Software                                              | Supported By                 |
|-------------|---------------------------------------------------------------|------------------------------|
| `main`      | Officially supported, Open Source                             | Canonical                    |
| `restricted`| Officially supported, Closed Source / Proprietary (e.g., drivers) | Canonical                |
| `universe`  | Community-maintained, Open Source                             | Community / Third-Party      |
| `multiverse`| Non-free / Proprietary, potentially legally restricted        | Community / Third-Party      |

![Anatomy of a Repository Line](static/images/image_0056.png)

- Component 5: Signed-By 
  - Shows the path to the keyring that is used to verify the repository’s authenticity.

### Custom repositories

#### How Custom Repositories

- We can add additional repositories to our apt sources
  - Centralized Configuration: Both `apt` and `apt-get` share the same configuration files.
- If we were to do this manual
  - We create a new file in `/etc/apt/sources.list.d`
  - Usually: We need to add the GPG key to our system for this repository
    - The Role of GPG Keys: A GPG key acts as a digital signature
    - Developers sign their packages with a **private key**
    - Users download the corresponding public key to verify that the software genuinely comes from that trusted developer and has not been tampered with

#### The Practical Example: Installing Wine

- Wine is a compatibility layer used to run Windows software on Linux
- Install wine: `sudo apt install wine`
- I want to to launch the sample Windows game Blobby Volley on Ubuntu machine. So I downloaded the zip file, not the installer file, and I unzip that here on my machine

```bash
wine /home/sonda/Downloads/blobby2-win32-1.1.1/blobby-1.1.1/blobby.exe 
# wine: could not load kernel32.dll, status c0000135
```

- The Problem with Default Packages: The native Ubuntu repository version of Wine was older (version 6.0.3), which failed to launch the sample Windows game Blobby Volley, throwing a runtime error.

```bash
wine --version
# wine-9.0 (Ubuntu 9.0~repack-4build3)
```

- The Solution: Upgrading to the latest stable version (version 8.0.1) available directly via the official WineHQ third-party repository.

```bash
# Download and add the repository key
sudo mkdir -pm755 /etc/apt/keyrings
wget -O - https://dl.winehq.org/wine-builds/winehq.key | sudo gpg --dearmor -o /etc/apt/keyrings/winehq-archive.key -

# Check distribution name to add the repository
# Look for the line with either UBUNTU_CODENAME or VERSION_CODENAME
cat /etc/os-release

# PRETTY_NAME="Ubuntu 24.04.4 LTS"
# NAME="Ubuntu"
# VERSION_ID="24.04"
# VERSION="24.04.4 LTS (Noble Numbat)"
# VERSION_CODENAME=noble
# ID=ubuntu
# ID_LIKE=debian
# HOME_URL="https://www.ubuntu.com/"
# SUPPORT_URL="https://help.ubuntu.com/"
# BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
# PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
# UBUNTU_CODENAME=noble
# LOGO=ubuntu-logo

# add the repository that corresponds to noble distribution

# Enable the 32-bit repository:
sudo dpkg --add-architecture i386

# Add the sources file:
sudo wget -NP /etc/apt/sources.list.d/ https://dl.winehq.org/wine-builds/ubuntu/dists/noble/winehq-noble.sources

# Uninstall wine if installed wine before
sudo apt remove wine

# Update the package information
sudo apt update

# Install Wine Stable branch
sudo apt install --install-recommends winehq-stable

WINEPREFIX=~/.wine32 WINEARCH=win32 winecfg
cd /home/sonda/Downloads/blobby2-win32-1.1.1/blobby-1.1.1
WINEPREFIX=~/.wine32 wine blobby.exe
```

![Download Blobby Volley](static/images/image_0057.png)

![Wine stable version](static/images/image_0058.png)

### Third party packages: Personal Package Archive

- Definition: PPA stands for Personal Package Archive. It is a concept created by Canonical (the company behind Ubuntu)
- This will usually work only on Ubuntu, not on Debian systems
-  It's a website where users can easily provide repositories for others: `https://launchpad.net/ubuntu/+ppas`
-  For example, for the latest php version, we could just add a ppa

```bash
# Check Default Version: Running on a Ubuntu 22.04 system shows PHP
apt show php 

# Choose the php version you want from the https://launchpad.net/ubuntu/+ppas
# Finding PPA to your system

sudo add-apt-repository ppa:ondrej/php
sudo apt update
```

- To remove a ppa

```bash
sudo add-apt-repository --remove ppa:ondrej/php
sudo apt remove php
sudo apt autoremove
```

- The Trust Trade-off: Companies and administrators must weigh the benefits of getting the latest software/security patches against the risk of losing complete control over what is installed on their machines.

- Evaluating Maintainers: Because PPAs are hosted by individuals rather than official teams, you must verify the maintainer's track record.
  - Example: The popular ppa:ondrej/php repo is maintained by Ondřej Surý. While it is not an official Ubuntu repository, checking his Launchpad profile reveals he has been a trusted community member since 2005.

- Malicious Code Risks: A PPA has the power to overwrite system packages (like upgrading bash or coreutils to a malicious version) during a system upgrade. While Canonical/Launchpad monitors and takes down malicious PPAs, there is always a window of vulnerability before a threat is detected.

### Verifying installation: `debsums`

#### What is the Tool?

- It is an official tool available in Debian and Ubuntu repositories used to verify the integrity of installed packages. It works by comparing the MD5 checksums of the files currently on your computer against the original checksums provided by the Debian package when it was first created.
- Important:
  - md5 is considered insecure
  - A malicious actor might be able to generate an executable, that does something different, but still yields the same checksum
  - Still, it's enough for a 99%+ exact overview

#### Installation and Core Commands

- `debsums` is not always installed by default, but it can be installed easily using the Advanced Package Tool (APT)

```bash
sudo apt install debsums
```

-  We can verify all packages that contain an md5 sum with the command debsums:

```bash
debsums [package / .deb file]
```

```bash
sudo debsums -a -s apache2 apache2-data apache2-bin
```

- Key Parameters:

  - `debsums -a`: Checks all files, including configuration files (e.g., those located in the /etc directory). By default, configuration files are skipped because users frequently modify them intentionally.

  - `debsums -s` (Silent Mode): Suppresses successful matches and only outputs errors or changed files.

  - `debsums -l`: Lists packages that do not currently have an MD5 checksum list attached.

  - Note: `debsums` installs a background trigger. Once installed, any new software you download will automatically generate checksums. However, for older packages that lack them, you might need to reinstall them to generate a baseline

- `debsums` only checks files that were explicitly installed by a Debian package. It does not monitor the whole filesystem for new, unauthorized files.

![debsums command](static/images/image_0059.png)

![debsums command](static/images/image_0060.png)

### Dependency management

#### How APT Manages Dependencies

- Dependency management ensures that when you install a piece of software, all the other software libraries it needs to function are also installed and compatible.
- APT is designed to resolve most version constraints automatically. For example:
  - Package A (Bash) requires libc6 version 2.35.
  - Package B requires libc6 version >= 2.36.
  - APT's Solution: It will automatically upgrade libc6 to version 2.36. Because Bash is compatible with version 2.36, both packages will work smoothly without breaking the system

#### Show dependencies

-  We can show the dependencies of packages with the following commands:

```bash
sudo apt show bash
sudo apt-cache show bash
```

- Understanding the Metadata Fields

| Field         | Severity Level | What It Means                                                                                                                    | Example from Text         |
|---------------|----------------|----------------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Pre-Depends   | Critical       | Must be completely installed, configured, and have its installation scripts fully executed before the target package is even unpacked. | Core system utilities such as libc6    |
| Depends       | High           | Critical requirements. These must be on the system for the application to function, though their installation scripts can run concurrently with the target package. | base-files                     |
| Recommends    | Medium         | Strongly recommended. Technically, the package can run without it, but it is included in 99.9% of standard installations because it provides essential everyday features. | bash-completion           |
| Suggests      | Low            | Optional. Enhances functionality but is completely reasonable to omit to save space.                                             | Documentation / Man pages such as bash-doc|
| Conflicts     | Blocker        | Packages that cannot co-exist on the system at the same time. Installing one will remove the other.                             | Outdated software         |

![Show dependencies](static/images/image_0061.png)

![Show dependencies](static/images/image_0062.png)

#### Conflict resolution

##### What is a Dependency Conflict?

- The Problem: If Package A strictly requires an older version of a library (e.g., libc6 <= 2.35) and Package B requires a newer version (e.g., libc6 >= 2.36), APT cannot satisfy both constraints simultaneously.

- The Impact: When a dependency conflict occurs, APT locks down and refuses to install or upgrade any software (even completely unrelated packages like a Python data science library) until the baseline conflict is resolved.

##### Resolution

- Fix Broken Dependencies (The 75%+ Solution): `sudo apt install -f` 
  - `-f` stands for **"--fix-broken"**
  - How it works: `apt` will analyze the current package state, identify inconsistencies, and solve them by installing, upgrading or removing packages
  - It will not randomly delete the primary packages you are trying to use. Instead, it will safely upgrade conflicting files to their proper repository versions or remove orphaned, unneeded dependencies to restore structural integrity
  - In 75%+ of the cases, this should resolve the problem (for packages from the default repositories)

- We run an update / upgrade of our system: 
  - This works especially well before we try to install additional software

```bash
sudo apt update
sudo apt full-upgrade # or sudo apt-get dist-upgrade
```

- If update / upgrade of our system this doesn't work: 
  - Let's automatically uninstall all packages that are no longer needed
  - This also sometimes solves the problem

```bash
sudo apt autoremove #or sudo apt-get autoremove
```

##### Best Practices to Avoid Dependency Conflict

- Avoid third-party repositories (if possible)
  - Stick to Default Repositories: Rely almost exclusively on the official OS sources found in /etc/apt/sources.list. Avoid adding unchecked third-party repositories, which often lag behind on critical ecosystem updates.
- Avoid installing software with .deb files (if possible)
  - Avoid Manual .deb Installs: Do not download random .deb files from the internet. Doing so bypasses APT's intelligent safety checks and risks forcing manual flags like dpkg --force-all, which destabilizes system paths
- Regularly install all normal software updates (always)
- Before upgrading to a new Ubuntu version:
  - Plan some extra time for dependency issues
  - Wait a month or two after release of new Ubuntu version (especially when using third-party repositories)
  - Create a complete backup for your system
- Use LTS (=Long Term Support) versions of Ubuntu for servers - less upgrades, less problems
- Consider using tools like docker to containerize your application

### Reconfiguring packages

- When you install certain Linux packages using APT, they often execute background configuration scripts or ask you interactive setup questions. 
- This is necessary for tasks like setting up a main bootloader, creating specific system users/groups for web servers, or choosing a default graphical login manager
- If you ever need to rerun these setup scripts to modify your system configurations later, you can use the following command

```bash
sudo dpkg-reconfigure <package_name>
```

#### Practical Example: Managing Locales

- What is a locale?
  - It defines how numbers and dates should be displayed
  - A lot of programing languages rely on the operating system to provide this functionality
  - For example, if we want to have a website (for example programmed in PHP), and we want to use the build-in functions to format dates
  - The corresponding locale must be generated
- The Problem: 
  - By default, a system might only have its primary language locale active (e.g., English). If you change the system environment variable (LC_ALL) to a different language, like German (de_DE.UTF-8), the system will ignore it or throw an error if that locale hasn't been generated yet.

```bash
locale -a

# C
# C.utf8
# POSIX

LC_ALL=vi_VN.UTF-8 date +%A
# Tuesday
```

- The Solution: Running sudo dpkg-reconfigure locales opens an interactive terminal menu where you can scroll through, select new locales using the Spacebar, and confirm using the Enter keys.

```bash
sudo dpkg-reconfigure locales

# select new locales using the Spacebar, and confirm using the Enter keys

locale -a

# C
# C.utf8
# POSIX
# vi_VN
# vi_VN.utf8

LC_ALL=vi_VN.UTF-8 date +%A
# Thứ ba
```

![reconfiguring packages](static/images/image_0063.png)

- The Result: Once dpkg finishes generating the new locale scripts, any application (like a PHP website or the Bash date command) will immediately be able to format outputs correctly for that specific region once restarted.

## The RPM packages anatomy

### Manual Package Management via rpm

#### What is an RPM Package?

- Definition: An RPM file is an archive containing all the binaries, configuration files, and metadata required to install a specific piece of software.

- Dependencies: Software often relies on other programs to run. While a single RPM contains its own files, it does not embed its dependencies; those must be provided by separate RPM files.

#### Official CentOS Stream Repositories

- When manually browsing official mirrors (such as **https://mirror.stream.centos.org** for CentOS Stream 9), the system architecture is split into specific streams:

  - BaseOS: Contains the core, essential functionality of the operating system.

  - AppStream: Contains the application-level software and tools that run on top of the core OS.

  - Repo Data (repodata/): A directory containing metadata files. Package managers download these files to understand what software is available and to keep the system up to date.

#### The Core Limitation: Dependency Hell

- Manually managing software directly via rpm has a major drawback: it cannot automatically resolve dependencies.

- If you attempt to install an RPM package that requires a library you do not have, the `rpm -i` command will simply fail and output an error. You would then be forced to hunt down, download, and install those dependency RPMs manually.

- Looking Ahead: To solve this limitation, Linux administrators use DNF, an abstraction layer built on top of RPM. DNF automatically communicates with online repositories, calculates required dependencies, and installs them seamlessly. DNF will be covered in the next lecture.

#### Manual Installation

- Before downloading a package manually, you must verify your system's architecture and Ubuntu version to ensure compatibility

```bash
cat /etc/centos-release
```

- Navigate to the official mirrors **https://mirror.stream.centos.org** and download zsh-5.9-15.el10.x86_64.rpm package

- To inspect an uninstalled .rpm file archive, use the rpm command with specific query flags `rpm -qpl zsh-version.rpm`

```bash
cd ~/Downloads
rpm -qpl zsh-5.9-15.el10.x86_64.rpm

# -q : Query the package.
# -p : Target a package file (used for local, uninstalled RPMs).
# -l : List all files contained within the package that will be installed onto the system.
```

- Installing an RPM File: `sudo rpm -i zsh-5.9-15.el10.x86_64.rpm`
- Uninstalling an RPM Package: `sudo rpm -e zsh`

![rpm package management](static/images/image_0069.png)

![rpm package management](static/images/image_0064.png)

![rpm package management](static/images/image_0065.png)

![rpm package management](static/images/image_0066.png)

![rpm package management](static/images/image_0067.png)

![rpm package management](static/images/image_0068.png)

### Managing sofware packages: dnf

#### Understanding Package Management & Formats

- RPM Packages: CentOS uses the RPM package format. However, just because a package is an .rpm file does not mean it is compatible with your system. Avoid installing RPMs explicitly built for other distributions (like Fedora or openSUSE) to prevent system issues.

- DNF vs. YUM: DNF (Dandified YUM) is the modern, faster, and more streamlined package manager that replaced the older YUM.

- Command Compatibility: In the terminal, running yum and dnf yields identical results because both commands are symlinks pointing to the same underlying dnf-3 executable.

![Command Compatibility](static/images/image_0070.png)

#### Setting Up Repositories

- If a package cannot be found in command `sudo dnf search <package_name>`, it is usually because the required software repositories are not enabled.
-  To expand the available software catalog, you need to enable the CRB (Code Ready Builder) repository and install the EPEL (Extra Packages for Enterprise Linux) release package using the following steps:

```bash
sudo dnf config-manager --set-enabled crb

sudo dnf install epel-release

sudo dnf update # to refresh the package database
```

- CRB stands for Code Ready Builder. It is an official package repository provided by Red Hat, but it is disabled by default upon a fresh installation of the operating system
- EPEL (Extra Packages for Enterprise Linux) is a community-maintained repository created by the Fedora Project that provides additional high-quality software packages for Enterprise Linux distributions

#### Searching for Package

- Syntax: `sudo dnf search <package_name>`

```bash
sudo dnf search links
```

#### Updating the System

- In CentOS, keeping the system current is straightforward because the package manager automatically handles list refreshes.

- Commands: `sudo dnf upgrade` or `sudo dnf update`.

- Key Difference from Ubuntu: Unlike `apt`, you do not need a separate "update" command to refresh package lists; DNF does this automatically before upgrading.

- Rebooting: If the kernel is updated, a system restart is strongly recommended to apply the changes.

#### Managing Software (Install/Remove)

- Install: `sudo dnf install <package_name>`

- Remove: `sudo dnf remove <package_name>`

- Legacy Support: The older command `yum` still works as an alias for `dnf` for those familiar with older versions of CentOS.

## Package management with snap

### The Problem with APT (Traditional Package Management)

- Dependency Conflicts: Traditional package managers like APT can be delicate. If one dependency fails or has a version mismatch, APT can fail to install or update the software.

- Global Installation: All dependencies are installed globally. This means multiple applications are forced to share the same version of a library, which can lead to system-wide instability if an update breaks compatibility.

### What is SNAP?

- Snap is an alternative package format designed to solve dependency issues and improve application compatibility across different Linux distributions.

- Key Advantages:

  - Bundled Dependencies: Snaps package the application together with almost all its required libraries and dependencies.

  - Isolation: Because dependencies are bundled inside the application package, they are not installed globally. Different applications can run completely different versions of the same library without conflict.

  - Automatic Background Updates: A background system service ensures that Snap packages update automatically. Otherwise we can trigger it: `snap refresh`

  - Distro Independent: Since they do not rely on specific system-level host libraries, Snaps can run seamlessly across various Linux distributions.

### The Trade-off

- Disk Space: Because apps don't share libraries, you might have the same dependency installed multiple times on your disk, resulting in larger download sizes and more storage usage. However, modern systems prioritize the enhanced stability and reliability over saving a small amount of disk space.

### How to Find and Install Snaps

- Snap is a centralized repository for complete applications:
  - People can publish their applications to that repository
  - If we install a snap application, we should make sure that we trust the authors!
  - We can have a look at the available packages here: https://snapcraft.io/
  - We can install an application: `snap install <package_name>`

# The System Boot Process and systemd

## What is Boot?

- Boot (or booting) is the process by which a computer starts from a powered-off state until the operating system is fully loaded into memory and ready for use.
- The boot process typically consists of the following steps:
  - Power on the computer.
  - The BIOS or UEFI performs a hardware check (POST – Power-On Self-Test).
  - The BIOS/UEFI locates a bootable device (such as a hard drive, SSD, or USB drive).
  - The bootloader is loaded.
  - The bootloader loads the operating system kernel.
  - The kernel initializes the operating system and required services.
  - The login screen or desktop is displayed.
- In short, booting is the entire startup sequence that takes a computer from power-on to a fully operational operating system.

## The Bootloader

### What is a Bootloader?

- A bootloader is a small program responsible for loading the operating system into memory and transferring control to the kernel.

- It acts as a bridge between the system firmware (BIOS/UEFI) and the operating system.

- Common bootloaders on Linux include:

  - GRUB (GNU GRand Unified Bootloader)
  - systemd-boot

- On Windows, the standard bootloader is: Windows Boot Manager

- In short, the bootloader is responsible for locating and loading the operating system kernel, allowing the operating system to start running.

### Configuring GRUB2

- Depending on your distribution and system configuration (e.g., whether you are dual-booting), the GRUB menu might be hidden by default to speed up boot times. To change this behavior, you must modify the configuration
- Step-by-Step Configuration to open GRUB menu
  - Edit the source file: Open `/etc/default/grub` using a text editor with root privileges (e.g., `sudo nano /etc/default/grub`)
  - Modify variables: To make the menu visible, comment out or remove hidden timeout styles **GRUB_TIMEOUT_STYLE=hidden** and set **GRUB_TIMEOUT=5** (giving you 5 seconds to press a key at boot)
  - Regenerate the main file: This step differs strictly by distribution. Command to Apply Changes
    - Ubuntu / Debian: `sudo update-grub` (A wrapper script specific to Debian-based systems)
    - CentOS / RHEL:	`sudo grub2-mkconfig -o /boot/grub2/grub.cfg` (Invokes the core tool directly)
- The Golden Rule of GRUB Configuration
  - Never edit the main configuration file (`/boot/grub/grub.cfg` or `/boot/grub2/grub.cfg`) directly. It is automatically overwritten every time the system updates a kernel. Instead, always edit the source file and regenerate the configuration

![/etc/default/grub](static/images/image_0071.png)

#### Additional variables

-  The `GRUB_CMDLINE_LINUX_DEFAULT` option in the `/etc/default/grub` file is used to add extra command-line parameters to the kernel for the default boot entry. 
   -  This allows users to pass additional arguments to the kernel during the boot process, such as specifying kernel parameters or enabling certain features


### GRUB Features and System Recovery

- When the GRUB menu is enabled, it grants access to critical recovery utilities:

  - Older Kernels: If a recent system or driver update breaks your current environment, you can use the GRUB menu to boot into a previously working kernel version.

  - Recovery Mode: Booting into recovery mode can grant direct root shell access without requiring a password. This is incredibly helpful for fixing broken configurations or resetting lost passwords.

#### Security Trade-offs: Accessibility vs. Hardening

- Because the recovery mode provides unauthenticated root access, an accessible bootloader poses a physical security risk.

- The Risk: Anyone with physical access to the machine (or virtual access to the hypervisor) can reboot the computer, enter GRUB, and completely hijack the system via the root shell.

- The Fix (System Hardening): To lock down a production environment, you should:

  - Hide the GRUB menu and disable boot keystrokes.

  - Password-protect the GRUB bootloader itself.

  - Lock down the motherboard BIOS/UEFI firmware with a password and disable booting from external media (like USB drives).

- The Catch: Hardening your system makes emergency troubleshooting significantly more difficult if a kernel update ever fails, creating a direct trade-off between security and convenience.

![Recovery Mode](static/images/image_0084.png)

![Recovery Mode](static/images/image_0072.png)

## The Kernel

### What is the Linux Kernel?

- The kernel is the core part of the operating system. It acts as a Hardware Abstraction Layer (HAL), meaning it hides the complex, varying details of physical hardware so that software developers can write applications that run smoothly on any machine.

- Key Functions of the Kernel
  - Process Management: Schedules which programs get CPU power or memory, and handles Inter-Process Communication (IPC) so programs can talk to each other.

  - Memory Management: Allocates and deallocates physical RAM sticks and virtual memory (swap space on an SSD/HDD) to programs when they open and close.

  - File System Management: Built-in drivers allow the kernel to handle file systems like Ext4 or XFS, translating software "open/read/write" commands into physical drive operations.

  - Networking Stack: Implements fundamental network protocols (like TCP/IP and Ethernet) and manages firewall rules.

  - Hardware abstraction layer (HAL): Enables applications to communicate with various devices

### Kernel Modules

- The core Linux kernel file (often found in the `/boot` directory as vmlinuz) is surprisingly lightweight—frequently only around 15MB in size. To avoid being massive, it relies on Kernel Modules.

![The core Linux kernel file](static/images/image_0073.png)

#### What are kernel modules?

- On-Demand Loading: Modules are pieces of code that can be dynamically loaded into or unloaded from the kernel at runtime without needing to reboot the computer.

- Proprietary Drivers: Because the Linux kernel is open-source, companies can pack proprietary, closed-source drivers (like Nvidia graphics drivers, specific Wi-Fi chip drivers, or advanced file systems like ZFS) into kernel modules to optimize performance legally.

- Inspection: You can see which kernel modules are currently active on your machine by running the command: 

```bash
sudo lsmod
```

#### Guarding Updates: Locking the Kernel Version

- While major package managers (like APT or DNF) handle standard system upgrades seamlessly, custom or third-party kernel modules can break if the core kernel updates to a version they don't support yet.

- If you are a system administrator running specialized hardware or hypervisor tools (like VirtualBox Guest Additions or GPU passthrough), you may want to "lock" or "hold" your working kernel version to prevent automated updates from breaking your system.

##### How to Lock the Kernel on Ubuntu (APT)

- Lock: `sudo apt-mark hold <package_name>`
- Unlock: `sudo apt-mark unhold <package_name>`

##### How to Lock the Kernel on CentOS / RHEL (DNF)

- CentOS uses a dedicated plugin to lock package versions. You must install the plugin before running the lock command

```bash
# 1. Install the version-lock plugin
sudo dnf install dnf-command(versionlock)

# 2. Lock the kernel package
sudo dnf versionlock <package_name>
```

- To unlock

```bash
sudo dnf versionlock delete <package_name>
```

#### How do we communicate with the hardware?

- User Space (User Mode): Where user applications (like Firefox, Systemd, or the graphical interface) run. Software here has restricted permissions and cannot directly tamper with the hardware.

- Kernel Space (Kernel Mode): Where the core kernel resides with absolute control over the CPU, memory, and hardware.

- System Calls (Syscalls)
  - When an application in User Space wants to do something hardware-related (e.g., saving a file), it executes a System Call (such as open, read, write, or close). The CPU momentarily switches into Kernel Mode, the kernel securely performs the action on the physical hardware, and control is handed back to the application in user mode

![How do we communicate with the hardware?](static/images/image_0074.png)

## The systemd

### What is systemd?

- Once the bootloader hands control to the kernel and the kernel initializes the computer's hardware, it needs to start the actual software environment. The kernel does this by launching the very first process on the system, which always receives Process ID 1 (PID 1). On almost all modern Linux distributions, this process is systemd.

  - Operating System Manager: systemd sits right above the kernel in user space. It does not talk to the hardware directly; instead, it uses the kernel to manage the rest of the operating system.

  - The Master Parent Process: Every single background service, login screen, graphical interface, or application that runs on your computer is ultimately started and managed by systemd.

### The Historical "init" Link

```bash
ps 1

# PID TTY      STAT   TIME COMMAND
  # 1 ?        Ss     0:01 /sbin/init splash

ls -l /sbin/init

# lrwxrwxrwx 1 root root 22 Jun  5 22:36 /sbin/init -> ../lib/systemd/systemd
```

- This is kept strictly for historical compatibility. Before **systemd** existed, Linux systems used an older initialization software system called SysV init. To prevent breaking legacy scripts and software that expect an init file to exist at boot, modern Linux distributions create a symbolic link (symlink) from `/sbin/init` pointing directly to the actual systemd executable.

![The Historical "init" Link](static/images/image_0075.png)

### `systemd` is an extensive set of tools

- `systemd` is not just a single program
- It is an entire ecosystem of built-in system utilities designed to handle different background tasks cleanly
- While the core systemd process (PID 1) orchestrates the boot process and manages services, you will find many specialized systemd processes running in the background, such as:

  - `systemd-timesyncd`: Automatically synchronizes your local system clock with network time servers.
  - `systemd-logind`: Manages user logins, sessions, and seat access.
  - `systemd-resolved`: Handles network name resolution (DNS tracking) for applications.

#### Practical Automation Problems systemd Solves

- To truly understand systemd, it helps to look at the common, real-world administration problems it solves. Instead of just running individual applications manually, systemd allows you to configure automated background actions:

  - Persistent Web Servers: Ensuring a web server launches automatically every single time the machine boots up, and automatically restarts if it crashes.

  - Custom Boot Commands: Triggering custom startup scripts, like writing a specific timestamp into a system log file immediately upon boot.

  - Recurring Background Tasks: Running maintenance tasks (like transcoding user-uploaded videos or cleaning up temporary databases) every few minutes or hours perfectly in the background—even if no users are actively logged into the server. (Note: This functionally replaces older utility tools 
  like cron).

## General structure - `systemd`

### System mode

- systemd manages the boot process and starts all services required for this (in parallel)
- It reads in configuration files (unit files), builds the dependency graph, and then executes all commands necessary to get to the result

### User Mode

- The same as system mode, but for user services (after the user logins)
- We will focus on system mode in this course

### System Mode vs. User Mode

- System Mode (Core Focus): systemd manages the entire boot process, handles executable dependencies (building a dependency graph), and starts required system services in the correct order to reach the final state (e.g., a graphical user interface).

- User Mode: Runs in parallel for individual users upon login to manage specific user-level background tasks and services.

### Basic Building Blocks: Units & Services

- Unit: The most basic building block in systemd. Units declare dependencies on each other. Common types include `service`, `target`, and `timer` (others include `mount` and `socket`).

- Service: A special type of unit (identified by the `.service` file extension) that represents an executable process or script. Services can be started, stopped, restarted, reloaded, enabled, or disabled.

| Unit Type (Extension) | Function | Real-world Example |
|------------------------|----------|--------------------|
| `.service` | Manages background daemons, services, or programs. | `nginx.service`, `sshd.service` |
| `.socket` | Encapsulates network, IPC, or POSIX sockets for socket-based activation. | `docker.socket`, `cups.socket` |
| `.device` | Represents a hardware device exposed by the kernel (via `udev`). | `dev-sda1.device` |
| `.mount` | Manages file system mount points (similar to `/etc/fstab`). | `mnt-data.mount` |
| `.automount` | Configures automatic, on-demand file system mounting upon access. | `proc-sys-fs-binfmt_misc.automount` |
| `.swap` | Manages memory swap space partitions or files. | `dev-sdb2.swap` |
| `.target` | Groups other units or defines boot synchronization points (like runlevels). | `multi-user.target`, `graphical.target` |
| `.path` | Monitors a file/directory and triggers a service when changes occur. | `systemd-networkd.path` |
| `.timer` | Manages time-based activation for scheduling tasks (alternative to `cron`). | `certbot.timer`, `logrotate.timer` |
| `.slice` | Manages resource allocation (CPU, RAM, I/O) via the `cgroups` hierarchy. | `browser.slice`, `system.slice` |
| `.scope` | Manages resource limits for externally created processes. | `session-1.scope` |

### The format of a unit file

#### The Unit Section

- Purposes
  - Applies to all unit types (services, targets, timers, etc.) to define context and behaviors during the boot sequence
  - A general configuration for the unit

- `Description`: Brief explanation, helps users understand the purpose of the service
- `Documentation`: Links to relevant documentation
- `Requires`: Ensures other units are activated before the current unit. If the required unit fails to start, the current unit will not start
- `Wants`: Similar to Requires, but the current unit will start even if the wanted unit fails. Useful for optional dependencies
- `After`: Ensures the current unit starts after specified units. Helps to define the order of unit activation
- `Before`: Ensures the current unit starts before specified units. Also helps to define the order of unit activation
- `AllowIsolate`: When you run `systemctl isolate <your-target>`, systemd looks at the target unit file. If `AllowIsolate=yes` is set, systemd will:
  - Start your target unit and all of its required dependencies.
  - Immediately stop any currently running services or targets that are not dependencies of your new target.
- `Conflicts`: Directive is how you establish a relationship of mutual exclusion between two or more unit. If Unit A has `Conflicts=Unit B`, it tells systemd: "These two units cannot run at the same time. If one starts, the other must stop.
  - If Unit B is already running and you manually start Unit A, systemd will automatically stop Unit B first before it spins up Unit A.
  - If Unit A is already running and you manually start Unit B, systemd will stop Unit A to let Unit B run.
  - If you try to start both at the exact same time (for example, during system boot), systemd will look at its dependency graph. If there is a tie, the transaction will usually fail, or systemd will pick the one that is explicitly required by another starting target.

#### The Service Section

- Purposes
  - If this unit is a service (`.service` file), we should write all the configuration for the service into this section ( how should this service be started, how should it be stopped, how should it be executed, etc)

- `Type`: Defines the process type and startup behavior.
  - `Type=simple`: 
    - **The default type for service in systemd** 
    - This is the simplest and most common type
    - The moment systemd successfully executes the command specified in `ExecStart=`, it immediately considers the service Active and healthy. It does not wait for the application to actually finish loading its internal components
    - **How it behaves**: Systemd forks the process -> Immediately sets status to active -> Proceeds to start the next services
    - **Best for**: Modern applications that run continuously in the foreground and don't automatically background themselves.
  - `Type=forking`
    - This is the traditional behavior used by older, legacy Unix/Linux daemons. When systemd runs the command, the original process spins up a child process (forks), moves the child to the background, and then the original parent process exits with code 0
    - **How it behaves**: Systemd runs the command -> Waits for the parent process to exit -> Tracks the child process using a PID file and marks the service active.
    - **Best for**: Classic software that automatically "daemonizes" (shuts down its initial command and runs in the background).
      - **Daemonize** is the act of turning a regular program or script into a daemon (a background service in the operating system that has no user interface and is not attached to any terminal screen)
  - `Type=oneshot`
    - This is meant for tasks that do a specific job and then exit completely, rather than running continuously in the background
    - **How it behaves**: Systemd runs the command -> Blocks all subsequent services -> Waits for the process to finish entirely. If it exits with status 0, systemd treats it as a success and moves on.
    - **Best for**: Administrative scripts, applying firewall rules at boot, running clean-ups, or triggering backups.
    - **Pro-Tip**: Often paired with `RemainAfterExit=yes`. This ensures that even after the script finishes and exits, systemd still shows its state as active (exited) instead of inactive, letting other services know that this prerequisite task was successfully completed.
  - `Type=exec`
    - This is a stricter variant of simple. Systemd forks the process but waits until the main service binary has actually started executing (after completing the initial fork and memory allocation) before marking it active.
    - **How it behaves**: Systemd forks the process -> Waits for the binary execution to begin -> Sets status to active. If your command fails instantly due to a typo, missing file, or wrong permissions, systemd will catch it and mark it as failed immediately (unlike simple, which might blindly mark it active first).
    - **Best for**: Standard long-running services where you want quick, basic validation that the command actually executed properly.
  - `Type=notify`
    - This is the most precise and modern mechanism. It behaves similarly to simple, but systemd keeps the service in an activating state. Your application must actively send a specific notification signal back to systemd (`sd_notify("READY=1")`) once it is 100% loaded and ready to accept traffic.- **How it behaves**: Systemd runs the command -> Keeps status as activating -> Waits for the application's code to say "I'm ready" -> Flips status to active.
    - **Best for**: Heavy, complex services that take a long time to boot up (like loading huge data chunks into memory), where dependent services must wait until this service is completely ready.

- `ExecStart`: Command to start the service. Can include arguments and options. But it's not a full bash command!
- `ExecStop`: Command to stop the service (optional)
- `Restart`: Defines when the service should be automatically restarted
  - Important Companion Directives:
    - `RestartSec=5s` tells systemd to wait 5 seconds before attempting to boot the service back up.
    - `StartLimitBurst=5` and `StartLimitIntervalSec=10s` Meaning: "If this service crashes more than 5 times within a 10-second window, stop trying and leave it dead."

| Option | When does it trigger a restart? | Best Used For |
|--------|----------------------------------|---------------|
| `no` (Default) | Never. If it stops, it stays stopped. | One-time scripts (`Type=oneshot`) or manual tasks. |
| `on-success` | Only if the service exits cleanly with an exit code of `0`, or via a clean kill signal. | Tasks that should run to completion, but restart if they finish successfully. |
| `on-failure` | If the service exits with a non-zero code, is terminated by an uncaught signal, or times out. | Most common for production apps. Restarts on crashes but stays dead if you manually stop it. |
| `on-abnormal` | If the service is killed by a signal (like a crash/segmentation fault) or times out. | Apps that might have intentional non-zero exit codes that shouldn't trigger restarts. |
| `on-abort` | Only if the service is killed by an uncaught cleanup signal or an internal abort signal. | Debugging specific crashing behavior. |
| `always` | For any reason the process stops (clean exit, crash, killed by user, etc.). | Absolute critical daemons that must never be offline, no matter what. |

- `User`: User under which the service should be run
- `Environment`: Defines environment variables for the service

- `StandardOutput` and `StandardError` directives control where your application's console logs go.
  - By default, any standard messages `stdout` or error messages `stderr` printed by your application are automatically captured by systemd and routed to the central system logger `journald`. However, you can use these directives to customize exactly where logs are redirected.
  - Both `StandardOutput=` and `StandardError=` accept the exact same destination parameters. Here are the most common values used in production

| Value | Description | Typical Use Case |
|-------|-------------|------------------|
| `journal` (Default) | Routes logs directly to the systemd journal. You can read them using `journalctl`. | Standard production applications. |
| `null` | Completely drops the output (equivalent to redirecting it to `/dev/null`). | Disabling noisy debug logs. |
| `file:/path/to/file` | Writes the output directly to the specified log file on disk. | Legacy applications or simple file-based logging. |
| `append:/path/to/file` | Appends the output to the specified log file without overwriting existing content. | Standard text log files. |
| `syslog` | Sends logs to a traditional syslog daemon, such as `rsyslog` or `syslog-ng`. | Multi-server log aggregation. |
| `inherit` | **(Only for `StandardError`.)** Uses the same destination configured for `StandardOutput`. | Merging `stdout` and `stderr` into the same output destination. |

- `Slice=`: When you add `Slice=something.slice` to a `[Service]` section, you are telling systemd:
"Place this service inside the `something.slice` container for resource accounting and control."
  - If you don't specify a Slice= value in a service unit, systemd automatically places it in a default slice:
    - `system.slice`: The default home for all system services (like SSH, Docker, or Nginx).
    - `user.slice`: The default home for user sessions and user-run processes.

#### The Install Section

- `WantedBy`: Here, we specify, how the unit should be installed
  - Specifies the target(s) that should include this unit as a dependency
  - Common targets: `multi-user.target`, `graphical.target`, e.g `WantedBy=multi-user.target`
  - Enables the unit to be started automatically at boot when `systemctl enable` is used

#### The Timer Section

- The most important rule when working with systemd timers is this: A timer unit never executes a script or binary directly.

- Instead, systemd timers use a "twin-unit" system. To schedule a job, you must always declare two separate files with identical names but different extensions inside `/etc/systemd/system/`:

  - The `.service` file: Defines what to run (the script, the user, the execution context).

  - The `.timer` file: Defines when to run it (the schedule, the frequency)

```text
┌──────────────────────┐
│ backup-script.timer  │
└──────────────────────┘
            │
            │ Triggers when the scheduled time arrives
            ▼
┌──────────────────────┐
│ backup-script.service│
└──────────────────────┘
            │
            ▼
ExecStart=/usr/bin/backup.sh
```
##### Monotonic Timers (Relative Time)

- These timers are bound to a specific, volatile system event (like booting up or the service itself stopping). If the system goes to sleep, these timers pause by default.

- `Unit=`: directive in a systemd `.timer` file specifies exactly which unit (usually a `.service`) should be triggered when the timer goes of
  - **Default behavior**: If you don't write `Unit=`, systemd automatically looks for a `.service` file with the exact same name as the `.timer` file
  - Example: `Unit=cleanup-logs.service`

- `OnBootSec=`:Triggers the service a specific amount of time after the machine finishes booting up.
  - Example: `OnBootSec=15min` (Runs the service exactly 15 minutes after the system boots.)

- `OnStartupSec=`: Triggers the service after the systemd manager itself starts up. This is usually very close to `OnBootSec`, but it marks when the initialization manager finishes loading.
  - Example: `OnStartupSec=5min`

- `OnActiveSec=`: Triggers the service relative to when the `.timer` file itself was activated/started.
  - Example: `OnActiveSec=30s` Wait 30 seconds after the timer starts, then run once

- `OnUnitActiveSec=`: Triggers the service relative to when the service was last activated (started). This is perfect for creating a recurring loop (e.g., run every X hours).
  - Example: `OnUnitActiveSec=1h` Triggers the service every 1 hour after the last time the service was activated

- `OnUnitInactiveSec=`: Triggers the service relative to when the service last deactivated (finished running). This ensures a fixed cool-down period between executions, regardless of how long the job took to run.
  - Example: `OnUnitInactiveSec=20min`

| Suffix | Time Unit | Example |
|--------|-----------|---------|
| `us` or `µs` | Microseconds | `OnBootSec=500us` |
| `ms` | Milliseconds | `OnActiveSec=250ms` |
| `s`, `sec`, `second`, `seconds` | Seconds | `OnBootSec=30` or `OnBootSec=30s` |
| `m`, `min`, `minute`, `minutes` | Minutes | `OnBootSec=5m` |
| `h`, `hr`, `hour`, `hours` | Hours | `OnUnitActiveSec=2h` |
| `d`, `day`, `days` | Days | `OnUnitActiveSec=1d` |
| `w`, `week`, `weeks` | Weeks | `OnUnitActiveSec=1w` |

##### Realtime Timers (Calendar Time)

- These timers use absolute wall-clock time, defined by the `OnCalendar=` option. They are highly flexible and follow the format: `DayOfWeek Year-Month-Day Hour:Minute:Second`.

- `OnCalendar=`: Triggers a service at a specific calendar date and time. You can use asterisks (*) as wildcards for recurring intervals.
  - Examples:
    - `OnCalendar=*-*-* 04:00:00` Runs every single day at 4:00 AM
    - `OnCalendar=Mon,Tue 12:00:00` Runs only on Mondays and Tuesdays at 12:00 PM
    - `OnCalendar=hourly` A built-in shorthand that runs at the top of every hour, e.g., 1:00, 2:00... (*-*-* *:00:00)
    - `OnCalendar=weekly` A shorthand that runs every Sunday at midnight (Mon *-*-* 00:00:00)
    - `OnCalendar=daily` Triggers once a day at midnight (*-*-* 00:00:00)
    - `OnCalendar=minutely` Every minute, on the 00th second (*-*-* *:*:00)
    - `OnCalendar=monthly` First day of every month at midnight (*-*-01 00:00:00)
    - `OnCalendar=*-*-* *:00,15,30,45:30` runs every year, month, day, and hour, exactly at the 0, 15, 30, and 45-minute marks, at the 30th second

##### Important Helper Options

- `Persistent=`: Only applies to `OnCalendar= timers`. If set to true, systemd checks if the timer missed a run while the machine was powered off. If it did, it triggers the service immediately upon boot.
  - Example: Persistent=true

- `AccuracySec=` Specifies the time window within which the timer is allowed to elapse. Systemd bunches timers together to save CPU wakeups and power. The default is 1min.
  - Example: `AccuracySec=1s` Forces the timer to be highly precise, down to the second

##### Helpful systemd Utilities

- `systemd-analyze timestamp now`: Displays the current system date and time in the exact format systemd expects.

- `systemd-analyze calendar 'string'`: Validates and normalizes your calendar string, showing you exactly when the timer will trigger next. Use single quotes to prevent Bash shell expansion.


```bash
systemd-analyze timestamp now

#   Original form: now
# Normalized form: Mon 2026-07-13 00:48:03 +07
#        (in UTC): Sun 2026-07-12 17:48:03 UTC
#    UNIX seconds: @1783878483.605091
#        From now: 38us ago

systemd-analyze calendar 'monthly'

#   Original form: monthly
# Normalized form: *-*-01 00:00:00
#     Next elapse: Sat 2026-08-01 00:00:00 +07
#        (in UTC): Fri 2026-07-31 17:00:00 UTC
#        From now: 2 weeks 4 days left

systemd-analyze calendar '*-*-* *:5,10,15,20:*'

#   Original form: *-*-* *:5,10,15,20:*
# Normalized form: *-*-* *:05,10,15,20:*
#     Next elapse: Mon 2026-07-13 01:05:00 +07
#        (in UTC): Sun 2026-07-12 18:05:00 UTC
#        From now: 15min left

```

```ini
[Unit]
Description=Run Database Cleanup Script Periodically
Documentation=https://wiki.internal.net/ops/db

[Timer]
# Run every day at 3:15 AM
OnCalendar=*-*-* 03:15:00

# Catch-up mechanism if the server was powered down when it should have run
Persistent=true

# Prevent all cron jobs from running at the exact same split-second (random delay)
RandomizedDelaySec=5m

[Install]
WantedBy=timers.target
```

#### The Service Slice

- Slices manage how much of the system's total resources that binary (or group of binaries) can consume. 
- Slices leverage the Linux Kernel's **cgroups** (**Control Groups**) capability to create hierarchical resource containers.

##### Key Attributes in systemd Slices

- When configuring a `.slice` file, the resource limits are defined under the `[Slice]` section. Here are the most important and frequently used attributes you need to know

| Attribute | Description | Example |
|-----------|-------------|---------|
| `CPUQuota=` | Assigns a maximum percentage of CPU time across all CPU cores. The value can exceed `100%` on multi-core systems (e.g., `200%` = two full CPU cores). | `CPUQuota=50%` |
| `MemoryHigh=` | Sets a soft memory limit. When exceeded, processes are heavily throttled and forced to reclaim memory, but they are **not** terminated. | `MemoryHigh=1.5G` |
| `MemoryMax=` | Sets a hard memory limit. If exceeded, the Linux Out-Of-Memory (OOM) killer immediately terminates the offending processes. | `MemoryMax=2G` |
| `TasksMax=` | Limits the maximum number of concurrent tasks (processes/threads) that can exist within the slice. Helps prevent fork bombs. | `TasksMax=500` |
| `IOWeight=` | Configures the relative I/O scheduling weight (`1–10000`). Slices with higher weights receive higher disk I/O priority when the storage device is under heavy load. | `IOWeight=100` |

### Systemd manages "Units"

- systemd searches for unit files across multiple paths, ordered by priority:

| Path | Purpose | Behavior |
|------|---------|----------|
| `/lib/systemd/system` (or `/usr/lib/systemd/system`) |  System configuration | This is the "default" place for configuration from the maintainer (=authors of our Linux distribution / packages). Do not modify directly. The idea is that we can just upgrade that folder without that anything breaks|
| `/run/systemd/system` | Runtime config | Non-persistent; dynamically generated and lost on reboot. |
| `/etc/systemd/system` | System Administrator config | Used for custom units or overrides. Files here take precedence over other locations. |

## What is a systemd Target?

- A target is a logical grouping of various systemd units (services, sockets, devices, etc.) that represent a specific system state or goal. 
- Instead of starting individual services one by one, systemd uses targets to bring the system to a defined operational milestone.
- Key Examples of Targets:
  - `graphical.target`: Boots the system into a full graphical user interface (GUI) environment.
  - `multi-user.target`: Boots the system into a non-graphical, multi-user command-line interface (CLI) with networking active.
  - `shutdown.target`: Handles the orderly stopping of services to turn off the computer.

### View current default target

- To get the (current) default target

```bash
systemctl get-default

# graphical.target
```

- Prints the source files of get-default

```bash
systemctl cat graphical.target
```

```ini
# /usr/lib/systemd/system/graphical.target
#  SPDX-License-Identifier: LGPL-2.1-or-later
#
#  This file is part of systemd.
#
#  systemd is free software; you can redistribute it and/or modify it
#  under the terms of the GNU Lesser General Public License as published by
#  the Free Software Foundation; either version 2.1 of the License, or
#  (at your option) any later version.

[Unit]
Description=Graphical Interface
Documentation=man:systemd.special(7)
Requires=multi-user.target
Wants=display-manager.service
Conflicts=rescue.service rescue.target
After=multi-user.target rescue.service rescue.target display-manager.service
AllowIsolate=yes
```

### Change default target

- To switch target, without rebooting

```bash
sudo systemctl isolate <target-name>
```

- To change the current default target

```bash
sudo systemctl set-default <target-name>
```

### Listing Available Targets

- To see all the targets configuration files present on your system (active or inactive)

```bash
systemctl list-units --type=target --all
```

![Listing Available Targets](static/images/image_0085.png)

## How do we manage a unit? - `systemd`

### A list of all directories from which unit files - `systemd-analyze unit-paths`

- `systemd-analyze --system unit-paths`: Displays all the paths systemd searches for unit files.
  - `--user`: retrieve the list for the user manager instance. Lists paths specific to your individual user account (e.g., `~/.config/systemd/user/`)
  - `--global`: The global configuration of user manager instances. Lists paths (like `/etc/systemd/user/`) that apply to every user on the system when they log in, but are managed by the administrator
  - `--system` (Default): The system-wide manager instance. Lists paths where system-wide services (like nginx, docker, or hardware management daemons) are loaded. These require `root/sudo` privileges to modify.

### Prints the source files of one or more units

- `systemctl cat <unit_file_name>`: The preferred way to view a unit file. Unlike standard cat, this combines all applied configuration fragments and overrides from different folders to show the actual running configuration.

### List units

```bash 
systemctl list-units
```

| Command                      | Description                                               |
| ---------------------------- | --------------------------------------------------------- |
| `systemctl list-units`       | List currently active units                               |
| `systemctl list-units --all` | List all loaded units, including inactive units           |
| `systemctl list-unit-files`  | List all installed unit files and their enablement status |


```bash
systemctl list-units --all | grep -I 'dms'

# dms-sync-inventory.service  loaded    inactive dead      DMS Inventory Synchronization
# dms-sync-inventory.timer   loaded    active   waiting   Daily DMS Inventory Sync Timer

systemctl list-unit-files | grep -I 'dms'

# dms-sync-inventory.service   static          -
# dms-sync-inventory.timer     enabled         enabled
```

- `systemctl list-units` – Available Options

| Option                | Description                                                                     |
| --------------------- | ------------------------------------------------------------------------------- |
| `--all` (`-a`)        | List all loaded units, including inactive units                                 |
| `--type=TYPE` (`-t`)  | Filter units by type, e.g. `service`, `timer`, `socket`, `target`               |
| `--state=STATE`       | Filter units by state, e.g. `active`, `inactive`, `failed`, `running`, `exited` |
| `--failed`            | List units that have failed                                                     |
| `--full` (`-l`)       | Do not truncate unit names or output                                            |
| `--no-pager`          | Display output directly without using a pager                                   |
| `--plain`             | Output without column headers and footers                                       |
| `--legend=BOOL`       | Show or hide the legend                                                         |
| `--no-legend`         | Hide column headers and footers                                                 |
| `--no-ask-password`   | Do not prompt for passwords                                                     |
| `--reverse` (`-r`)    | Show reverse dependencies                                                       |
| `--with-dependencies` | Show units required by or wanted by the specified units                         |

### How can we edit a unit

#### Edit a unit manually

```text
+----------------------------------------------+
| /lib/systemd/system/apache2.service          |
| (Package Default)                            |
+----------------------------------------------+
                    |
                    | Copy to override
                    v
+----------------------------------------------+
| /etc/systemd/system/apache2.service          |
| (Your Custom File)                           |
+----------------------------------------------+
                    |
                    | Run: systemctl daemon-reload
                    v
+----------------------------------------------+
| systemd Runtime Memory                       |
+----------------------------------------------+
                    |
                    | Run: systemctl disable
                    |      systemctl enable
                    v
+----------------------------------------------+
| /etc/systemd/system/graphical.target.wants/  |
| (Actual Boot Symlink)                        |
+----------------------------------------------+
```

- Step 1: We can copy the unit file from `/lib/systemd/system` to `/etc/systemd/system`. This will then take precedence over the original file in `/lib/systemd/system`

```bash
sudo cp /lib/systemd/system/apache2.service /etc/systemd/system/apache2.service

# modify a unit file
sudo nano /etc/systemd/system/apache2.service
```

- Step 2: After this, we need to inform systemd about those changes

```bash
sudo systemctl daemon-reload
```

- Step 3: [Optional] Disable/Enable unit

  - When you change options under `[Unit]` or `[Service]` (like ExecStart or Restart), systemd reads those directly into memory on a daemon-reload.

  - However, systemd never automatically scans your files to re-create boot symlinks. The `[Install]` section is essentially a blueprint that is only looked at when you explicitly run:

  - `systemctl disable`: Deletes the old symlink (e.g., inside `multi-user.target.wants/`).

  - `systemctl enable`: Reads the new blueprint line (`WantedBy=graphical.target`) and creates a brand-new symlink inside `graphical.target.wants/`.

```bash
sudo systemctl disable apache2.service
sudo systemctl enable apache2.service
```

- Step 4: Remove a custom configuration unit file

```bash
sudo rm /etc/systemd/system/apache2.service
sudo systemctl daemon-reload
```

- A Quick Warning on the Manual Method:
  - If a package update brings a security patch or a new critical parameter to the original file in `/lib/systemd/system/`, your copied file in `/etc/systemd/system/` will completely mask it. You miss out on those updates entirely until you manually diff and merge them.

#### Edit a unit using built-in commands

- Step 1: This allows us to easily edit the configuration. We can only override this with the changes that we did. We don't need to copy'n'paste the whole configuration
  - Internally, a new folder will be created: `/etc/systemd/system/apache2.service.d/override.conf`. From this folder, override files will be loaded, that can change certain parts of the initial configuration

```bash
sudo systemctl edit apache2.service
```

- Step 2: [Optional] Disable/Enable unit
  - Similar to Step 3 in Edit a Unit Manually: [Edit a unit manually](#edit-a-unit-manually)

- Why this rules for Package Updates
  - Next month, if an apt upgrade updates Apache and changes the security parameters or core `ExecStart` options in `/lib/systemd/system/apache2.service`, your system receives those updates automatically. Your small `override.conf` just gently layer sits on top, changing only the boot target. No merge conflicts, no broken states.

- The Secret of the Empty Assignment
  - Because `/etc/systemd/system/apache2.service.d/override.conf` files are extensions, systemd treats many directives (like `WantedBy`, `ExecStart`, or `Environment`) as lists. If you just append a new value, systemd simply adds it to the list.
  - By passing an empty value right before your new value, you effectively tell systemd: "Clear the existing list, reset it to zero, and start fresh with what I write next."

- Here is exactly how systemd evaluated your changes internally. Without the Empty Reset (`WantedBy=graphical.target`)

```ini
[Install]
# 1. Reads original file:
WantedBy=multi-user.target
# 2. Reads your override (appends to list):
WantedBy=graphical.target
# RESULT: Service hooks into BOTH targets!
```

- With the Empty Reset (`WantedBy=` followed by `WantedBy=graphical.target`)

```ini
[Install]
# 1. Reads original file:
WantedBy=multi-user.target
# 2. Reads your override line 1 (clears the list):
WantedBy=
# 3. Reads your override line 2 (starts a new list):
WantedBy=graphical.target
# RESULT: Clean override. Only hooks into graphical.target!
```

- If you ever do want to completely replace a unit file using the native tool (instead of creating a drop-in), you can pass the `--full` flag:
  - This copies the entire original file into `/etc/systemd/system/apache2.service` for you to edit completely, saving you the manual `cp` and automatically handling the `systemctl daemon-reload` when you save and exit

```bash
sudo systemctl edit --full apache2.service
```

- Force-creates a brand new unit file from scratch. Used when the service file does not exist yet

```bash
sudo systemctl edit --force --full new-service.service
```

![Edit a unit using built-in commands](static/images/image_0088.png)

### Get the status of a unit 

```bash
systemctl status [unit]
```

- Alternatively, we can check the status of the unit with the following command

```bash
sudo systemctl is-active [unit]
```

### Change the status of a unit 

```bash
sudo systemctl {start, stop, restart, reload} [unit]
```

- start: starts a unit
- stop: stops a unit
  - Stopping a service using `sudo systemctl stop apache2` only affects the current runtime session.
    - If the host machine is rebooted, Apache2 will automatically spin back up. This persistent behavior occurs because the package manager configures the service to trigger during specific system boot sequences by default.
    -  Managing this boot behavior requires configuring systemd Targets (boot modes), which dictates how to permanently enable or disable services across system power cycles.
- restart: restarts a unit
- reload: asks the unit to reload its configuration (important: this is not the systemd configuration of this unit)

### How to enable / disable a unit

- Enabling a unit configures its boot-time behavior, while starting/stopping affects its active running state in memory.

#### The Hook: How Units Bind to systemd targets

- When a package like Apache (apache2) is installed, it is often configured to start automatically on boot. 
- This link between an individual service and a target state is defined within the unit file's configuration sections.
- `WantedBy=multi-user.target`: Dictates which system target triggers this unit. In this case, entering the standard command-line multi-user state (`multi-user.target`) will pull the Apache web server up with it.

```bash
# view apache unit file
systemctl cat apache2.service
```

```ini
# /usr/lib/systemd/system/apache2.service
[Unit]
Description=The Apache HTTP Server
After=network.target remote-fs.target nss-lookup.target
Documentation=https://httpd.apache.org/docs/2.4/

[Service]
Type=forking
Environment=APACHE_STARTED_BY_SYSTEMD=true
ExecStart=/usr/sbin/apachectl start
ExecStop=/usr/sbin/apachectl graceful-stop
ExecReload=/usr/sbin/apachectl graceful
KillMode=mixed
PrivateTmp=true
Restart=on-abort
OOMPolicy=continue

[Install]
WantedBy=multi-user.target
```

#### Enabling a unit

- Enable one or more units or unit instances
- To ensure a service starts on future boots and turns on immediately right now, use the `--now` flag:
- Depending on whether `--system` (default), `--user`, `--runtime`, or `--global` is specified, this enables the unit for the system, for the calling user only, for only this boot of the system, or for all future logins of all users. Note that in the last case, no systemd daemon configuration is reloaded.

```bash
sudo systemctl enable --now [unit]
```

##### Behind the Scenes: The Symlink Machinery

- Systemd coordinates targets through a system of symbolic links (symlinks) inside the `/etc/systemd/system/` configuration tree.

- When a command like `systemctl enable apache2` is run, systemd does not rewrite script files. Instead, it creates a pointer link:

    - The Location: `/etc/systemd/system/[systemd target].wants/` Eg: `/etc/systemd/system/multi-user.target.wants/`
    - The Link: A symlink inside that folder points directly back to the master unit configuration file (found in `/lib/systemd/system/apache2.service`).

- On system boot, systemd simply looks into the `.wants` folder of the target it is trying to reach and starts every service it finds linked there. Running `systemctl disable [unit]` cleanly unlinks and removes that file pointer.

![Behind the Scenes: The Symlink Machinery](static/images/image_0086.png)

![Behind the Scenes: The Symlink Machinery](static/images/image_0087.png)

#### Disabling a unit

- Disabling a service only prevents it from starting on the next boot—it does not stop a currently active process. To completely turn off a service, perform both actions:
- Step 1: Stop the running service - Immediate effect. This kills the active process and terminates the current running state in system memory

```bash
sudo systemctl stop [unit]
sudo systemctl stop apache2.service
```

- Step 2: Disable the service - Persistent effect. This breaks the boot-time connection to the target, ensuring the service remains inactive when the system restarts.

```bash
sudo systemctl disable [unit]
sudo systemctl disable apache2.service
```

### Show all active timers

```bash
systemctl list-timers
```

- If a timer is stopped or disabled, it won't show up in the default list. To see absolutely everything (Show All Timers including Inactive Ones)

```bash
systemctl list-timers --all
```

### Editing and Restarting Timers

- Edit the timer: Open the configuration file using `systemctl edit --full my_network_log.timer` and replace the trigger logic with your `OnCalendar=`.

- Apply changes: Simply editing the file does not automatically reload or recalculate an already active timer. You must explicitly restart it: `systemctl restart my_network_log.timer`

- Verify: Use `systemctl list-timers` to check the remaining time until the next scheduled execution

### Example

```bash
sudo systemctl stop  apache2.service

sudo systemctl start  apache2.service

systemctl status apache2.service

sudo systemctl enable --now apache2.service

sudo systemctl disable apache2.service
```

### Inspecting `systemctl status` Metadata

- When executing `systemctl status apache2`, `systemd` provides comprehensive telemetry:

  - Active State: Displays a green indicator if the service is running (active (running)), or white/grey if it is stopped (inactive (dead)).

  - Cgroup (Control Group): Shows the hierarchical tree of all subprocesses spawned by the main daemon. If the service is stopped, systemd uses this cgroup to guarantee that all rogue subprocesses are safely tracked and terminated together.

  - Logs: Displays the most recent stdout/stderr log outputs generated during the service's startup initialization phase.

- Alternatively, we can check the status of service with the following command:

```bash
sudo systemctl is-active apache2
```

![Inspecting systemctl status Metadata](static/images/image_0076.png)

### Key Takeaway

- For standard service units, you can completely drop the suffix extension
  - If you are interacting with other systemd unit types (such as `.timer`, `.mount`, or `.socket`), you must explicitly append the extension.
  
```bash
# These two commands are functionally identical:
systemctl status apache2.service
systemctl status apache2
```

### Command Reference Table

| Command | Description | Notes / Best Practices |
|----------|-------------|------------------------|
| `systemctl list-units` | Lists all currently active or loaded units. | Generates a long output; use arrow keys to navigate. |
| `systemctl list-units \| grep apache2` | Filters the unit list specifically for Apache. | Used to quickly identify the exact unit name (`apache2.service`). |
| `sudo systemctl edit --full apache2` |	Opens the original service unit file for direct modification.	| Requires `sudo`. Unlike default edit (which creates a "drop-in" override file), `--full` copies the whole unit file to `/etc/systemd/system/` for editing. Systemd will automatically issue a daemon-reload after you save and exit |
| `sudo systemctl edit --force --full new-service.service` |	Force-creates a brand new unit file from scratch.	| Requires `sudo`. Used when the service file does not exist yet. It opens a blank file at `/etc/systemd/system/new-service.service` for you to define a completely new systemd service.|
| `sudo systemctl daemon-reload` |	Reloads the systemd manager configuration | Requires `sudo`. It forces systemd to rerun its generators and reload all unit files (like custom `.service` files under `/etc/systemd/system/`). Run this whenever you create or modify a service file before trying to start or enable it|
| `systemctl status apache2` | Displays the current runtime state, uptime, PID, Control Group (cgroup), and recent log entries. | The `.service` extension can be omitted for standard service units. Press `q` to exit the status view. |
| `sudo systemctl start apache2` | Starts a stopped service unit. | Requires `sudo` privileges. |
| `sudo systemctl stop apache2` | Stops a running service unit. | Requires `sudo` privileges. Halts the main process and all related subprocesses. |
| `sudo systemctl restart apache2` | Stops and then immediately starts the service. | Drops active connections during the reset. |
| `sudo systemctl reload apache2` | Instructs the service to hot-reload its internal configuration files. | Does not reload the systemd unit configuration file itself; it asks the application (e.g., Apache) to update gracefully without dropping active connections. |
|`sudo systemctl enable apache2` |	Configures the service to start automatically at system boot.|	Requires sudo. It creates symbolic links (symlinks) from systemd's autostart directories to the service file. Note: This does not start the service immediately; combine with `--now` if you want both, e.g: `sudo systemctl enable --now apache2` |
|`sudo systemctl disable apache2` |	Prevents the service from starting automatically at system boot.|	Requires `sudo`. It removes the symlinks created by the enable command. Note: This does not stop a currently running service; it only affects the next boot.|
|`systemctl list-timers` |	show all active timers managed by systemd |	If a timer is stopped or disabled, it won't show up in the default list. To see absolutely everything `systemctl list-timers --all`|
| `systemctl is-active <unit>` | Check whether a service, timer, or other systemd unit is currently active. | Returns states such as `active`, `inactive`, `failed`, or `activating`. |


## Project: Let's launch our own program on boot!

### The goal in this lecture
- You will get an overview about how a service on systemd works
- You will be able to use the code from this lecture as a base for your own services

### Create own unit file

#### Step 1: Create my-network-log.service

```bash
sudo systemctl edit --force --full my-network-log.service

# or 
# sudo nano /etc/systemd/system/my-network-log.service
```

- my-network-log.service file
```ini
[Unit]
Description=My Network Diagnostic Boot Logger
Requires=network-online.target
After=network-online.target

[Service]
Type=oneshot
# StandardOutput=append:/network-log/ping.txt is not work in REHL but it work on Ubuntu
StandardOutput=append:/var/log/ping.txt
ExecStart=/usr/bin/date "+%%T"
ExecStart=/usr/bin/ping -c 4 google.com

[Install]
WantedBy=multi-user.target
```

##### The SElinux Gotcha (CentOS vs. Ubuntu)

- When your service originally threw a "Permission Denied" error on CentOS, it wasn't a Unix file permission (chmod) issue—it was SELinux (Security-Enhanced Linux).

- Every file and directory in an SELinux system has a mandatory security label context. By creating a custom `/network-log` folder, systemd was blocked because that directory lacked the correct policy label. Moving your logs to `/var/log/` worked instantly because that directory is explicitly labeled by the kernel to allow system daemons to write text files there.

##### `Requires=` vs. `After=`

- Attempt 1: `Requires=network.target`
  - The Error: Network is unreachable
  - What happened: `network.target` simply means the network stack manager (like NetworkManager) has started loading its software. The actual network adapters hadn't finished negotiating DHCP or bringing up the hardware link before your ping executed.

- Attempt 2: `Requires=network-online.target`
  - The Error: Temporary failure in name resolution
  - What happened: This told systemd, "Don't run this unless the network is supposed to be up." However, systemd starts jobs in parallel by default. Because you didn't define an ordering constraint, systemd fired up network-online.target and my-network-log.service at exactly the same microsecond. The ping ran while DNS resolution was still setting itself up.

- Attempt 3: Adding `After=network-online.target`
  - Result: ✓ Success (Ping response recorded)
  - What happened: This forced systemd to serialize the tasks. It halted your script, waited for network-online.target to successfully complete its checks (meaning an IP address was assigned and routing tables were stable), and only then executed your pings.

##### Command line

- **Purpose**: This section describes command line parsing and variable and specifier substitutions for `ExecStart=`, `ExecStartPre=`, `ExecStartPost=`, `ExecReload=`, `ExecStop=`, `ExecStopPost=`, and `ExecCondition=` options

- Core Execution Rules
  - No Native Shell Features: systemd is not a shell. It does not natively support pipes (`|`), redirects (`>`, `>>`), wildcards (`*`), running things in the background (`&`), or joining commands with `&&`. If you type `ExecStart=echo hello > /dev/null &`, systemd will literally pass `>/dev/null` and `&` as raw text arguments to the `echo` command.

  - Multiple `ExecStart=` Lines: You can specify `ExecStart=` multiple times in a single file to run multiple commands in order. However, if you do this, you must set `Type=oneshot` in your `[Service]` section.

  - Executable Paths: Historically, systemd required absolute paths (like `/usr/bin/echo`). The documentation confirms that modern systemd allows you to just use the binary name (like `echo`) if it resides in standard system directories (`/usr/bin/`, `/usr/local/bin/`, etc.). systemd will resolve the full path automatically.

- Systemd Placeholder Rule Reminder
  - Notice the `%%T` in the date command line. Because systemd treats `%` as a special prefix for its own system variables (like `%u` for user), escaping it as a double-percent `%%` ensures that the raw string `+%T` passes cleanly into the actual binary

#### Step 2: Enable a unit and reboot system

```bash
touch /var/log/ping.txt

systemctl enable my-network-log.service

sudo reboot

cat /var/log/ping.txt
```

## Project: Schedule tasks for our own program

- Use the same a my-network-log.service file on [Project: Let's launch our own program on boot!](#project-lets-launch-our-own-program-on-boot)

### Step 1: Disable my-network-log.service

```bash
sudo systemctl disable my-network-log.service
```

### Step 2: Create and enable a timer unit file

```bash
sudo systemctl edit --full --force my-network-log.timer
```

- my-network-log.timer file

```ini
[Unit]
Description=Run the network logging service on boot

[Timer]
OnActiveSec=1min
Unit=my-network-log.service

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl enable my-network-log.service

sudo reboot
```

## systemd and logging: journald

### Introduction

- Part of the systemd suite, manages system logs, replaces traditional syslog
- It's meant for system events rather than heavy application access logs, and the power of its filtering capabilities (by boot, unit, date ranges, etc)

### Key features

- Binary format for efficient storage
- Centralized logging solution
- Automatic log rotation and retention
- Indexing and querying capabilities
- Also logs messages that happened during boot

### How Systemd Logging Flows

- Before `systemd-journald` even starts during the boot process, the Linux kernel stores early boot messages in a temporary ring buffer. 
- Once the journal daemon initializes, it pulls those messages in so nothing is lost

```text
┌──────────────────────────────┐
│ Early Boot: Kernel Messages  │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ Temporary Buffer             │
└──────────────┬───────────────┘
               │
               ▼
      ┌──────────────────────────────┐
      │      systemd-journald        │
      └───────┬───────────────┬──────┘
              ▲               │
              │               ▼
┌──────────────────────────┐  ┌──────────────────────────────┐
│ System Services / Units  │  │ Compressed Binary Storage    │
└──────────────────────────┘  └──────────────┬───────────────┘
                                             │
┌──────────────────────────┐                 ▼
│ Custom Apps              │      ┌──────────────────────────┐
│ (systemd-cat)            ├─────►│ journalctl               │
└──────────────────────────┘      │ (Structured Human        │
                                  │  Reading)                │
                                  └──────────────────────────┘
```

### Generating Custom Logs with `systemd-cat`

- As you demonstrated, if you are writing a custom shell script or have an application that doesn't natively speak to systemd, you can easily pipe stdout into the central journal using `systemd-cat`
- By default, piping directly makes the log appear under the **unknown** identifier. Using the `-t` (or `--identifier`) flag gives it a clean, searchable name

```bash
echo "Application backup completed successfully." | systemd-cat -t backup_script
```

- If you ever need to view just those specific logs later, you simply run:

```bash
journalctl -t backup_script
```

### The `journalctl` Command Reference

- Because journal files are stored in a binary format for efficiency, you rely on `journalctl` to parse and filter them. Here are the core flags you highlighted

| Command / Flag        | Purpose                                                                                          | Example                                                |
| --------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| `journalctl`          | Opens the complete system journal. By default, the output is displayed through the `less` pager. | `journalctl`                                           |
| `-b`                  | Displays logs from the current boot only.                                                        | `journalctl -b`                                        |
| `--list-boots`        | Lists all recorded system boot sessions with their indexes and boot IDs.                         | `journalctl --list-boots`                              |
| `-b [ID/Index]`       | Displays logs from a specific previous boot session by index or boot ID.                         | `journalctl -b -3`                                     |
| `-u [Unit]`           | Filters logs for a specific `systemd` service or unit.                                           | `journalctl -u apache2`                                |
| `--since` / `--until` | Limits the output to a specified date and/or time range.                                         | `journalctl --since "2026-04-18" --until "2026-04-21"` |
| `-r`                  | Displays logs in reverse chronological order (newest first).                                     | `journalctl -r`                                        |
| `-f`                  | Follows the journal in real time, displaying new log entries as they are written.                | `journalctl -f -u my_service`                          |
| `-t [Identifier]`     | Filters logs by a specific syslog identifier (tag).                                              | `journalctl -t my_custom_app`                          |
| `journalctl -p [level]` | Filter logs by priority/severity level (e.g.,  `"emerg" (0), "alert" (1),"crit" (2), "err" (3), "warning" (4), "notice" (5), "info" (6), "debug" (7)`) |	`journalctl -p err -b` (Shows only error logs from the current boot) |
| `journalctl -n [lines]`	| Show a specific number of the most recent log entries. | `journalctl -n 50` (Shows the last 50 log lines) |
| `journalctl _PID=[pid]`	| View logs tied to a specific Process ID. | `journalctl _PID=1234` |
| `journalctl --disk-usage` |	Check the current disk space consumption of all journal files.| `journalctl --disk-usage` |
| `journalctl --vacuum-size= / --vacuum-time=`	| Clean up old logs by forcing the journal to shrink to a size or time limit.	| `journalctl --vacuum-time=7d` (Deletes logs older than 7 days) |

## What is a cgroup?

### Core Concepts & Overview

- Control groups (cgroups) are a feature of the Linux kernel
- It organizes processes hierarchically
- And allows us to more evenly distribute system resources
- Systemd heavily relies on cgroups to manage processes

### Key Advantages

- **Hierarchical Inheritance:** 
  - A cgroup can contain multiple processes and nested sub-cgroups. 
  - If we start a sub-process, it will automatically be in the same cgroup as the parent
- **Collective Management:**
  - For complex applications that scale out with subprocesses (e.g., an Apache web server spinning up multiple PHP workers, or a Firefox browser launching isolated rendering processes), cgroups ensure that resource controls apply to the entire group rather than a single process ID (PID).

### Core Features of Cgroups

- **Resource Limiting**
  - We can configure a cgroup to not exceed a specific memory limit
  - We can define how much % of CPU resources this cgroup may occupy
  - Example: Capping a group at a maximum of 100 MB of RAM or a fixed percentage of total CPU cycles
- **Resource Prioritization/Scheduling**
  - Distributing CPU scheduling shares evenly or preferentially between distinct groups of processes when the host system is under high load.
- **Resource Accounting & Measurement**
  - Monitoring the real-time resource consumption (CPU utilization, memory footprints, and I/O throughput) of entire application stacks or individual user sessions.
- **Process Control**
  - Freezing or checkpointing all bundled processes simultaneously within a single group configuration step

### Structural Concepts inside cgroup 

- Command: `systemctl status`

- `/`: The root cgroup representing the entire operating system.

- `system.slice`: The default container space holding system infrastructure daemons and background services managed by systemd.

- `user.slice`: The container space holding interactive user sessions.
  - Nested inside, you will find user IDs (e.g., `user-1000.slice`), which track all processes initiated by that specific user account (such as terminal terminals, desktop environments, and user-level shells).

![Structural Concepts inside ](static/images/image_0077.png)

![Structural Concepts inside ](static/images/image_0089.png)

### Command Reference Table

| Command / Flags | Description | Notes |
|----------------|-------------|-------|
| `systemctl status` | Running the base command without specifying a unit prints the entire host system's real-time process tree structured by its active nested cgroups. | Use the arrow keys to scroll through long lists; press `q` to exit. |
| `systemd-cgtop` | Displays a real-time, top-like view of active cgroups sorted by resource consumption (Tasks, CPU%, Memory, Input/Output). | Press `q` to exit the live monitoring screen. |
| `systemd-cgtop --depth=5` | Adjusts the tracking depth parameter to print deeply nested subsystems. | By default, `systemd-cgtop` only lists the first 3 levels of cgroups. Adjusting `--depth` reveals isolated sub-components (e.g., individual terminal TTY sessions). |

## Cgroup example: Limit Firefox to 100MB RAM

### Configuration Paths

- System-wide Slices (Root): `/etc/systemd/system/`

- User-level Slices (Non-root): `~/.config/systemd/user/`
  - By defining a slice at the user level, you can manage application sandboxing entirely within your home environment.

### Step-by-Step Configuration Guide

#### Step 1: Create the Nested User Directories

- If the systemd user directory structure does not yet exist in your home directory, create it using the `-p` (parents) flag:

```bash
mkdir -p ~/.config/systemd/user
```

#### Step 2: Define the Slice Unit File

- Create a new slice file named browser.slice using a text editor:

```bash
nano ~/.config/systemd/user/browser.slice
```

```ini
[Slice]
MemoryHigh=100M
```

![Step-by-Step Configuration Guide](static/images/image_0078.png)

#### Step 3: Reload the User Daemon

- Whenever you create or modify a user unit file, you must force systemd to parse the new configurations:

```bash
systemctl --user daemon-reload
```

#### Step 4: Launching Applications within a Slice

- To execute a process inside a designated slice, use the `systemd-run` command paired with the `--user` flag:

```bash
# find the the Firefox executable path
which firefox

# /usr/bin/firefox

# launch Firefox
systemd-run --user --slice=browser.slice /usr/bin/firefox
```

#### Step 5: Troubleshooting Package Wrappers: Native vs. Snap

- Running a command like `systemd-run --user --slice=browser.slice /usr/bin/firefox` will fail to restrict resource footprints on Ubuntu

- Why it Fails with Snap
  - In this case Firefox is installed through snap
  - `usr/bin/firefox` under Snap is not a binary program (is not a Firefox executable). It is an intermediate shell script launcher that redirects to a symlink at `/snap/bin/firefox`
  - `/snap/bin/firefox` is a symbolic link to `/usr/bin/snap`. When we call `/snap/bin/firefox` in the background, it will call `/usr/bin/snap`. `/usr/bin/snap` is the actual file that is being executed 
  
![Step-by-Step Configuration Guide](static/images/image_0080.png)

![Step-by-Step Configuration Guide](static/images/image_0079.png)

![Step-by-Step Configuration Guide](static/images/image_0081.png)

#### How to Find and Target the Real Binary

- Find the actual runtime binary location while Firefox is open

```bash
ps -ef | grep firefox

# /snap/firefox/current/usr/lib/firefox/firefox
```

- Execute the direct path within the slice

```bash
systemd-run --user --slice=browser.slice /snap/firefox/current/usr/lib/firefox/firefox
```

![Step-by-Step Configuration Guide](static/images/image_0082.png)

![Step-by-Step Configuration Guide](static/images/image_0083.png)

# Cronjobs - Automate and Shedule Tasks

## What is a Cron Job?

- A cron job allows us to execute a command or program automatically according to a schedule.
- Daily backup: Every day at 3:00 AM -> Run backup script
- Frequent update: Every minute -> Run update script

## Why is Cron Still Important?

### Portability

- Cron is more portable than systemd.
- Cron can run across Unix systems, not only Linux.
- Whereas **systemd** depends on Linux-specific kernel functionality and isn't generally available on systems such as macOS.

```
Linux ──> cron ✓
Unix  ──> cron ✓
macOS ──> cron ✓
```

### Cron is Widely Supported

- Another reason cron remains relevant is that it is already integrated into many existing systems and products.
- This means that even if you primarily use systemd on your Linux servers, you may still encounter cron when working with:
  - Web hosting
  - Unix systems
  - Existing applications
  - Older infrastructure
  - Shared hosting environments

### Cron vs. systemd

| Feature                  | Cron                | systemd timer               |
| ------------------------ | ------------------- | --------------------------- |
| Scheduled execution      | ✓                   | ✓                           |
| Repeated tasks           | ✓                   | ✓                           |
| Linux                    | ✓                   | ✓                           |
| Unix/macOS portability   | Better              | Limited                     |
| Email output             | Built-in capability | Not the same built-in model |
| Common in web hosting    | ✓                   | Less common                 |
| Modern Linux integration | Older               | Better                      |
| Linux-specific           | No                  | Yes                         |

## Cron Implementations

### Why are there different cron implementations?

- Historically, different implementations have developed, and they generally share a similar configuration style and syntax.
- However, they can differ in:
  - Supported features
  - Configuration behavior
  - Default settings
  - Sometimes the supported syntax

### Some of the most popular implementations

- vixie-cron
  - Used in Ubuntu as the cron implementation (package: cron)
- anacron
  - Used in Ubuntu to support jobs that should run at regular intervals
  - If the system is shut down, they will be run during the next boot
  - Different configuration files than normal cron
- cronie
  - The cron implementation on CentOS
  - Fork of vixie-cron, but slightly different features
  - anacron is integrated into it

## How Cron Jobs Work

### The Cron Daemon

- The cron daemon is a background service responsible for managing scheduled tasks.
- Executes commands at pre-specified intervals
- It will wake up every minute and check if something needs to be executed

```
Cron daemon
     ↓
Check scheduled tasks
     ↓
Execute commands when their scheduled time arrives
```

### The Cron Daemon reads in crontab files

#### User-specific crontab files

- Each user can have their own crontab containing their scheduled jobs
- User-specific: `/var/spool/cron/crontabs` or `/var/cron/tabs` in MacOS
- You should **not manually edit** these file
- Instead, use the `crontab` command below to edit the crontab belonging to the currently logged-in user

```bash
crontab -e
```

#### System-wide crontab

- In addition to user-specific crontabs, Linux also has a system-wide crontab `/etc/crontab`
  - This file can be edited directly
  - The file must be owned by root, and must not be group or other-writable
- On Debian/Ubuntu system
  -  **crond** will also check the contents of `/etc/cron.d`
  -  But we should not use this folder: "In general, the system administrator should not use `/etc/cron.d/`

## Crontab Format and Scheduling Syntax

### Environment Variables

- You can optionally define environment variables at the beginning of the crontab, such as:
  - Only possible in most implementations of cron (So for example on ubuntu and db and it should work, but this might fail on linux or red hat linux.)
  - We might want to set the SHELL variable to bash (commands will otherwise be executed by `/bin/sh`)
  - And we should consider specifying a PATH, otherwise `/usr/bin:/bin` will be used
  - If your cron implementation would not support this, you could always just create a shell script.

```bash
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

### Basic Crontab Format

- A cron job follows this structure: `[Minute] [Hour] [Day] [Month] [Day-of-Week] [Command]`
- Example:

```bash
SHELL=/bin/bash #  defines the shell that executes command by default
PATH=/usr/local/bin:/usr/local/sbin:/sbin:/usr/sbin:/bin:/usr/bin
5 3 * * * ping -c 10 google.com >> ~/ping_cron.txt
# This means the command runs at 3:05 AM every day.
# The * wildcard means every possible value for that field.
```

### Advanced Scheduling Options

#### Minute, Hours, Day, Month

- Cron supports several ways to define schedules:

| Syntax       | Meaning                      |
| ------------ | ---------------------------- |
| `*`          | Every value                  |
| `5`          | A specific value             |
| `0,15,30,45` | Multiple specific values     |
| `8-20`       | A range of values            |
| `*/5`        | Every 5 units                |
| `1-23/2`     | Every 2 units within a range |

- Examples
  - Runs every 15 minutes: `0,15,30,45 * * * * [command]`
  - Runs at the beginning of every hour from 08:00 to 20:00, inclusive: `0 8-20 * * * command`
  - Runs every 5 minutes `*/5 * * * * command`
  - Runs every 2 hours at minute 0 `0 */2 * * * command`

#### Day of the Week

- The day-of-week field can be used to filter execution by weekday.
- For example:
  - `0 0 * * 1 command`: Runs every Monday at midnight
- In cron:
  - 0 = Sunday
  - 1 = Monday
  - 7 can also represent Sunday.

## How to Manage Crontab

### Creating or Editing the crontab

- This will open the crontab file for the currently logged in user or We can now define user specific cronjobs

```bash
crontab -e
```

- During first launch, we might be asked which editor we'd like to use,  otherwise we might also set the `EDITOR` variable

```bash
EDITOR=vim crontab -e
```

### List the crontab

- If you want to list the current crontab for the logged-in user

```bash
crontab -l
```

- If you want to list the current crontab for a specific user

```bash
sudo crontab -u username -l
```

- If you want to list the current crontab for the root user

```bash
sudo crontab -l
```
 
- If you want to list the current crontab for all user
  - Do not directly edit the files in `/var/spool/cron/crontabs`

```bash
cd /var/spool/cron
ls -l

# drwx-wx--T 2 root crontab 4096 Aug 26 17:48 crontabs

cd crontabs
# -bash: cd: crontabs: Permission denied

sudo -s
cd crontabs
ls -l
# total 4
# -rw------- 1 sonda crontab 1128 Aug 26 17:48 sonda
```

## Cron Job Output and Email Notifications on Ubuntu

- Step 1: Create new cronjobs `crontab -e`

```
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/local/sbin:/sbin:/usr/sbin:/bin:/usr/bin

* * * * * ping -c 10 google.com
```

- Step 2: Checking Cron Logs
  - If something goes wrong, you can check the cron service logs using: `journalctl -u cron.service -f`
  - The `-f` option can be used to follow the latest log entries
  - **(CRON) info (No MTA installed, discarding output)** => This means the cron job was executed, but cron could not send its output by email because no Mail Transfer Agent (MTA) was available

![Checking Cron Logs](static/images/image_0102.png)

- Step 3: Installing a Mail Transfer Agent 
  - `sudo apt install mailutils`
  - During the Postfix configuration, you can choose:
    - Local only – emails are delivered only to users on the same system.
    - Internet site – the system can attempt to send emails to external email servers.

- Step 4A: Local Email Storage
  - When Postfix is configured for local delivery, emails are stored locally under `/var/mail/`
  - Each user has a corresponding mailbox file containing their received messages
  - This creates a local mail system inside the Linux machine, without requiring an Internet connection

![Local Email Storage](static/images/image_0104.png)

- Step 4B: Sending Cron Output to an External Email Address
  - Edit crontab `crontab -e`
  - Add `MAILTO=your-email@example.com`
  - Reconfigue postfix package `sudo dpkg-reconfigure postfix`

![Sending Cron Output to an External Email Address](static/images/image_0103.png)

## Cron Job Output and Email Notifications on REHL (CentOS, Rocky Linux)

- Step 1: Create new cronjobs `sudo nano /etc/crontab`

```bash
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/local/sbin:/sbin:/usr/sbin:/bin:/usr/bin
# MAILTO=your email address
MAILTO=root # send mail to /var/mail/root

* * * * * root ping -c 10 google.com
```

- Step 2: Checking Cron Logs
  - If something goes wrong, you can check the cron service logs using: `journalctl -u crond.service -f`
  - The `-f` option can be used to follow the latest log entries

- Step 3: Installing a Mail Transfer Agent 
  - If it is CentOS:
    -  `sudo apt install sendmail`
    -  `sudo systemctl enable --now sendmail`
  - If it is Rocky: 
    - `sudo apt install postfix`
    - `sudo systemctl enable --now postfix`

## Using `flock` to Prevent Overlapping Cron Jobs

- `flock` is a command that can create a lock on a file. 
- It is not part of cron itself, but it is useful when running commands from cron because it can prevent multiple instances of the same job from running at the same time.
- Example: `flock file.lock ping google.com`
  - While the `ping` command is running, the lock file is locked. 
  - If another process tries to acquire a lock on the same file, it will normally wait until the first process finishe
- To avoid waiting, the `-n` option can be used
  - `-n`, `--nb`, `--nonblock`: Fail rather than wait if the lock cannot be immediately acquired
- `-E 0`, `--conflict-exit-code 0` option is used to make `flock` exit with code 0 when the lock already exists

```bash
 flock -n -E 0 file.txt ping google.com
```

```
# flock -n — Lock is held → Exit immediately

09:00
Process A
    │
    ├── flock -n backup.lock
    │
    ├── LOCK acquired

09:01
Process B
    │
    ├── flock -n backup.lock
    │
    ├── LOCK acquisition failed
    │
    └── EXIT immediately
```

```
# flock without -n — Lock is held → Wait

09:00
Process A
    │
    ├── flock backup.lock
    ├── LOCK acquired


09:01
Process B
    │
    ├── flock backup.lock
    └── WAITING ─────────────────┐
                                 │
09:02                            │
Process C                        │
    │                            │
    └── WAITING ─────────────────┤
                                 │
09:03                            │
Process D                        │
    │                            │
    └── WAITING ─────────────────┤
                                 │
                                 ▼
09:04
Process A
    │
    └── backup.sh FINISH
            │
            └── RELEASE LOCK
                    │
                    ▼
              Process B
                    │
                    ├── GET LOCK
                
```

## System-Wide Cron Jobs

### User-Based Cron Jobs

- You edit the crontab belonging to the current user `crontab -e`
- Edits the crontab belonging to the root user `sudo crontab -e`
- These are still **user-specific cron jobs**.

### System-Wide Crontab

- Linux also provides a system-wide crontab `/etc/crontab`
- Unlike user crontabs, this is a regular file that can be edited directly `sudo nano /etc/crontab`
- You do not use `crontab -e` to edit it.
- The major advantage is that `/etc/crontab` allows you to specify which user should execute the command.

### Security of `/etc/crontab`

- The `/etc/crontab` file must be owned by root, and only root should be allowed to modify it

```bash
ls -l /etc

# -rw-r--r--  1 root                 root                  1136 Mar 31  2024 crontab
```

### Format of `/etc/crontab`

- Syntax: `[Minute] [Hour] [Day] [Month] [Day-of-Week] [User] [Command]`
- Except for the `[User]` option, all other options have the same meaning as user-specific cron jobs.
  - For more detail, see [Advanced Scheduling Options](#advanced-scheduling-options)
  - `[User]` specifies the user who should execute the command

![Format of /etc/crontab](static/images/image_0105.png)

### Why Use `/etc/crontab`?

- You can schedule jobs for different users without logging in as those users
- This is useful because the administrator can centrally manage the job while still ensuring that the application runs with the appropriate user's permissions

## Anacron

### Why Use Anacron?

- Cronjobs had a few limitations:
  - They're only being executed, when the system is running
  - If the computer is powered off when a cron job should execute, that execution is missed
- Anacron solves this
  - By default, anacron jobs are only run when the system is plugged in (due do its default configuration)
  - If the system is turned off when a job is scheduled to run, Anacron will run the job when the system is turned on again
- Anacron is designed for jobs where exact execution time is not important. For example:
  - Cleaning old log files
  - Cleaning temporary files
  - Periodic maintenance tasks

### Anacron vs Cron

| Cron                             | Anacron                                      |
| -------------------------------- | -------------------------------------------- |
| Runs at a specific time          | Runs periodically                            |
| Missed jobs are normally skipped | Missed jobs can run later                    |
| Requires system to be running    | Designed for systems that may be powered off |
| Suitable for precise schedules   | Suitable when exact timing is not important  |
| Commonly used on servers         | Particularly useful on laptops/desktops      |

- Conclusion
  - If I am a server administrator and need to run an important task regularly, I can use cron to execute it at a specific interval, such as twice a day or every minute, depending on how much processing power it requires. 
  - Since servers are usually always online and do not rely on batteries, cron is often a suitable choice for these tasks.

### Anacron on Ubuntu

#### How does anacron work?

##### The easiest way

- On Ubuntu/Debian systems, one of the easiest ways to use Anacron is to place executable scripts in:
  - `/etc/cron.daily/`
  - `/etc/cron.weekly/`
  - `/etc/cron.monthly/`
  - The filenames must contain only `A-Z`, `a-z`, `0-9`, `_`, `-`. Regex would be: `^[a-zA-Z0-9_-]+$`

![The easiest way](static/images/image_0107.png)

![The easiest way](static/images/image_0108.png)

##### Anacron configuration file

- The main Anacron configuration file is: `/etc/anacrontab`
- Format `[period in days] [minutes after system boot] [identifier for the last execution time] [command]`
  - `[period in days]`: how frequently the job should run
  - `[minutes after system boot]`: how many minutes to wait after system boot
  - `[identifier for the last execution time]`: unique name used by Anacron to track the job
  - `[command]`: command to execute

![Anacron configuration file](static/images/image_0109.png)

##### Why are `cron.daily`,`cron.weekly`, and `cron.monthly` in `etc/crontab` 

```bash
25 6    * * *   root    test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.daily; }
47 6    * * 7   root    test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.weekly; }
52 6    1 * *   root    test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.monthly; }
```

- These three entries are used to run the daily, weekly, and monthly cron jobs when anacron is not installed or available.
  - `test -x`: This checks whether `/usr/sbin/anacron` exists and is executable.
  - `||`: Run command2 only if command1 fails.
    - If `test -x /usr/sbin/anacron` succeeds so the command after `||` is not executed
      - Therefore, `anacron` is responsible for the **daily/weekly/monthly** jobs.
    - If anacron is not installed `run-parts` runs the executable scripts inside the director

##### How Anacron Executes Jobs

- Anacron is executed by a systemd service

```bash
systemctl list-units | grep -F 'anacron'

# anacron.service   loaded active running   Run anacron jobs
# anacron.timer     loaded active running   Trigger anacron every hour
```

##### How does it detect low battery power?

- This is controlled through its systemd service configuration `systemctl cat anacron.service`
- The configuration contains `ConditionACPower=true`
  - This means Anacron normally runs only when the machine is connected to external power
  - The setting can be overridden with `systemctl edit anacron.service`

![How does it detect low battery power?](static/images/image_0110.png)

### Anacron on CentOS

#### Install

```bash
sduo dnf install cronie-anacron
```

#### How does anacron work?

##### The easiest way

- On RHEL systems, one of the easiest ways to use Anacron is to place executable scripts in:
  - `/etc/cron.daily/`
  - `/etc/cron.weekly/`
  - `/etc/cron.monthly/`
  - The filenames must contain only `A-Z`, `a-z`, `0-9`, `_`, `-`. Regex would be: `^[a-zA-Z0-9_-]+$`


##### Anacron configuration file

- The main Anacron configuration file is: `/etc/anacrontab`
- Format `[period in days] [minutes after system boot] [identifier for the last execution time] [command]`
  - `[period in days]`: how frequently the job should run
  - `[minutes after system boot]`: how many minutes to wait after system boot
  - `[identifier for the last execution time]`: unique name used by Anacron to track the job
  - `[command]`: command to execute

![Anacron configuration file](static/images/image_0111.png)

##### How Anacron Executes Jobs

- On CentOS, the process is a little more complicated
- A cron job in the **/etc/cron.d/0hourly** mechanism runs the **cron.hourly**
- A cron job in the **cron.hourly** mechanism runs the **/etc/cron.hourly/0anacron** script
- The  **/etc/cron.hourly/0anacron** script checks conditions such as:
  - Whether Anacron has already been run today.
  - Whether the system is running on battery power.
- If the conditions allow it, the script starts Anacron.

```
cron service
  ↓
/etc/cron.d/0hourly
  ↓
/etc/cron.hourly/0anacron
  ↓
Anacron
  ↓
/etc/anacrontab
  ↓
Check which jobs are due
  ↓
cron.daily / cron.weekly / cron.monthly
```

![How Anacron Executes Jobs](static/images/image_0113.png)

![How Anacron Executes Jobs](static/images/image_0112.png)

## Cron Job Best Practices

### Planning and Scheduling

- Distribute scheduled tasks evenly to avoid putting too much load on the system at the same time.
- Avoid peak traffic hours, especially for CPU-intensive tasks
- Consider time zones when scheduling jobs for websites with users from different regions.
- Avoid executing the same task multiple times - `flock`

### Logging and Error handling

- Cron jobs should log errors and be monitored regularly.
- A cron job may start failing because:
  - The application code was updated.
  - Something in the environment changed.
  - The script itself contains an error.
- Errors should be handled inside the script and logged or reported so that failures do not go unnoticed.

### Security

- Cron jobs should run with the **least privileges necessary**
- For example
  - If a web application runs as **www-data**.
  - There is usually no reason to run its cron jobs as **root**
  - Running as root can increase the potential damage if the script contains a bug or security vulnerability.
- File ownership is also important
  - If a cron job running as **root** creates files that are later used by **www-data**
  - The web application may not be able to modify or delete those files because of their ownership and permissions
- Keep scripts and commands secure with proper permissions
  - Even if `/etc/crontab` itself is secure, an attacker could potentially modify the executable that the cron job calls if that executable is writable by other users
  - Therefore, the cron job and all files it executes or loads should have appropriate permissions, and sensitive scripts may need to be read-only for unauthorized users
- Avoid storing sensitive information such as: Passwords, Credentials, Other secrets directly inside crontab files

### Test Cron Jobs Before Deployment

- Cron jobs should be tested manually before adding them to the crontab
- One important issue is that cron may have a different environment, especially a different `PATH`
  - Two common solutions are
    - Changes environment variables within the program: `export PATH=/usr/local/bin:/usr/bin:/bin...`
    - Using absolute paths: `/usr/bin/python3 /home/user/script.py`
- After creating a cron job, monitor its first few executions to make sure it works correctly
  - You should also monitor cron jobs after:
    - Major system updates
    - Application/code updates
    - Changes to the execution environment

### Different Cron Implementations

- Cron implementations can differ between Linux distributions.
  - A cron configuration that works on Ubuntu may behave differently on: Red Hat Linux, Arch Linux, Other distributions

# Mounts and Volumes

## Storage device

### What is a Storage Device?

- Storage Device is a hardware component that is used to store, retrieve, and manage digital data.
- It allows a computer or other electronic device to save information permanently or temporarily so that it can be accessed when needed

### What is it used for?

- Store the operating system (e.g., Windows, Linux)
- Save applications and software
- Keep user files, such as documents, images, videos, and music
- Store databases and business data
- Back up important information to prevent data loss
- Transfer files between computers and other devices

### Common Types of Storage Devices

| Storage Device                     | Description                                             | Typical Use                                 |
| ---------------------------------- | ------------------------------------------------------- | ------------------------------------------- |
| **Hard Disk Drive (HDD)**          | Magnetic storage with large capacity and lower cost     | General data storage                        |
| **Solid-State Drive (SSD)**        | Flash-based storage with high speed and no moving parts | Operating systems, applications, gaming     |
| **USB Flash Drive**                | Portable flash storage                                  | File transfer and backups                   |
| **Memory Card (SD/microSD)**       | Small removable storage                                 | Cameras, smartphones, Raspberry Pi          |
| **Optical Disc (CD/DVD/Blu-ray)**  | Laser-readable storage media                            | Software distribution, media, archives      |
| **External Hard Drive / SSD**      | Portable external storage device                        | Backup and additional storage               |
| **Network Attached Storage (NAS)** | Storage connected to a network                          | Shared files, backups, media servers        |
| **Cloud Storage**                  | Data stored on remote servers over the Internet         | File synchronization, backup, collaboration |

## Storage Size Units (KB vs KiB, MB vs MiB, GB vs GiB)

### Bit and Byte

- The smallest unit of storage is a bit: **1 bit = 0 or 1**
- Eight bits form one byte: **1 Byte (B) = 8 bits**

### Decimal Units (Base 10)

- These units are based on powers of 1000.
- They are easier for humans to understand.
- These are commonly used by:
  - Hard drive manufacturers
  - SSD manufacturers
  - USB manufacturers

| Unit | Name     |                        Bytes |
| ---- | -------- | ---------------------------: |
| KB   | Kilobyte |                      1,000 B |
| MB   | Megabyte |         1,000² = 1,000,000 B |
| GB   | Gigabyte |     1,000³ = 1,000,000,000 B |
| TB   | Terabyte | 1,000⁴ = 1,000,000,000,000 B |

### Binary Units (Base 2)

- Computers naturally work in powers of 2, so binary units use 1024.
- These units are commonly used by:
  - Linux
  - Memory (RAM)
  - Operating systems
  - Some disk utilities

| Unit | Name     |                        Bytes |
| ---- | -------- | ---------------------------: |
| KiB  | Kibibyte |                      1,024 B |
| MiB  | Mebibyte |         1,024² = 1,048,576 B |
| GiB  | Gibibyte |     1,024³ = 1,073,741,824 B |
| TiB  | Tebibyte | 1,024⁴ = 1,099,511,627,776 B |

### Difference Between Decimal and Binary Units

| Decimal | Binary | Difference |
| ------- | ------ | ---------: |
| KB      | KiB    |      ~2.4% |
| MB      | MiB    |      ~4.9% |
| GB      | GiB    |      ~7.4% |
| TB      | TiB    |       ~10% |

#### Example

- Suppose a manufacturer sells: **500 GB**
  - They mean: **500 × 1,000³ bytes**
- Your operating system may display: **≈465 GiB**
- Nothing is missing. The operating system is simply using GiB, while the manufacturer advertises GB.

### Historical Confusion

- Historically, many operating systems did not distinguish between **GB** and **GiB**.
- They often displayed **1 GB** when they actually meant **1 GiB**. This made storage sizes confusing
- Examples:
  - Older versions of macOS (before Snow Leopard)
  - Windows (for drives and some storage displays)
  - RAM specifications
  - CPU cache
  - Some applications

- Depending on the context, "GB" may actually mean GiB.

| Command  | Default Unit                | `--si` Option                                               | Notes                                                 |
| -------- | --------------------------- | ----------------------------------------------------------- | ----------------------------------------------------- |
| `du` or `du -h`     | **KiB (1,024 B)**           | `du --si` → **kB (1,000 B)**                                | Calculates disk usage using 1 KiB blocks by default.  |
| `df` or `df -h`    | **KiB (1,024 B)**           | `df --si` → **kB (1,000 B)**                                | Displays filesystem space in 1 KiB blocks by default. |
| `ls -l`  | Bytes                       | N/A                                                         | Displays the exact file size in bytes.                |
| `ls -lh` | Human-readable (1024-based) | `ls -l --si` or `ls -lh --si` → **kB, MB, GB (1000-based)** | Human-readable output uses binary units by default.   |
| `free` or `free -h`   | **KiB**                     | `free --si` → **kB, MB, GB (1,000-based)**                  | Displays memory usage in KiB by default.              |
| `stat`   | Bytes                       | N/A                                                         | Displays the exact file size in bytes.                |


## How data is stored

- A storage device contains a large sequence of bits stored in consecutive order.
- Before an operating system can use the disk efficiently, it must define how the disk is organized.
- This is done using a **partition table**

## Partition Table

- A partition table divides a physical storage device into multiple logical sections called partitions.
- Each partition acts like an independent storage area.
- Example: A computer running both Windows and Linux (dual boot)
  - Partition 1 → Windows
  - Partition 2 → Linux
- Each operating system stores its own files inside its own partition. Even if a disk contains only one partition, it still requires a partition table.

### Viewing Partitions with GParted

- Installation GParted

```bash
# Ubuntu
sudo apt install gparted

# CentOS
sudo yum install gparted
```

#### Ubuntu Partition Layout

```
/dev/sda
├── /dev/sda1 - The boot partition contains files needed during system startup, including parts of 
| the bootloader 
│   
└── /dev/sda2 - The second partition stores the Linux operating system.
```

![Viewing Partitions with GParted](static/images/image_0090.png)


## Partitioning Schemes

### What are Partitioning Schemes?

- A partitioning scheme is a method or standard used to organize and divide a storage device into one or more logical partitions. 
- It defines how partition information is stored and how the operating system locates and manages partitions on a disk

### What is partitioning scheme used for?

- Divide a storage device into multiple logical partitions
- Organize data and operating systems efficiently
- Enable the operating system to locate and access partitions
- Support booting an operating system
- Improve compatibility with different hardware and firmware (BIOS or UEFI)
- Manage disk space more effectively

### Common Partitioning Schemes

- **MBR (Master Boot Record)** 
  - Supports disks up to 2 TB and a maximum of four primary partitions. Commonly used with BIOS systems.
- **GPT (GUID Partition Table)**
  - Supports very large disks and up to 128 partitions. Designed for modern UEFI-based systems.

## Sector

### What is a Sector in a Storage Device?

- A sector is the smallest unit of data that a storage device (HDD, SSD, USB drive, etc.) can read or write at one time.

- Think of a storage device as a huge notebook:
  - The notebook = the disk
  - Each page = a partition
  - Each small box on a page = a sector

- Even if you want to store just 1 byte, the storage device must read or write an entire sector.

```
+------------------------------------------------------+
| Storage device                                       |
|                                                      |
| S0 | S1 | S2 | S3 | S4 | S5 | S6 | S7 | ...          |
+------------------------------------------------------+
```

### Physical Sector vs Logical Sector

| Type                | Description                                     | Example Size            |
| ------------------- | ----------------------------------------------- | ----------------------- |
| **Physical Sector** | The actual hardware block on the storage device | 4096 bytes (4 KB)       |
| **Logical Sector**  | The sector size that the operating system sees  | 512 bytes or 4096 bytes |

### Why do we need Logical Sectors?

- Suppose an SSD has: `Physical Sector = 4096 Bytes`
- But Windows or Linux expects: `512-byte sectors`
- The SSD firmware simply maps them. Example: One Physical Sector (4096 Bytes)

```
+----+----+----+----+----+----+----+----+
|512 |512 |512 |512 |512 |512 |512 |512 |
+----+----+----+----+----+----+----+----+

Logical Sectors

0    1    2    3    4    5    6    7

```

```
To Linux:

Physical 0   : Logical 0    - 7
Physical 1   : Logical 8    - 15
...
Physical 255 : Logical 2040 - 2047
Physical 256 : Logical 2048 - 2055
```

```
To the SSD:
Actually one single 4 KiB (4096 / 1024) physical sector.
```

### Why Does Linux Start Partitions at Sector 2048?

- Assume: `Logical Sector = 512 Bytes`
- Then: `2048 × 512 = 1,048,576 Bytes = 1 MiB`

```
Logical Sectors
1 sector = 512 Bytes
From Sector 0 to Sector 2047 is 1 MiB

Sector:
0        1      2      3                    ...                  2047    2048
|--------|------|------|------ ... ---------|---------------------|--------|
↑                                                                  ↑
MBR/GPT metadata                                              Bắt đầu Partition 1
```

- This alignment works well for: HDDs, SSDs, RAID arrays, Advanced Format disks (4 KB sectors)

### How to Check Sector Sizes in Linux

```bash

lsblk -o NAME,PHY-SEC,LOG-SEC

# NAME   PHY-SEC LOG-SEC
# sda      4096      512
# sdb      4096     4096
```
## Filesystems

### What is a Filesystem?

- A filesystem is the structure used to organize and manage data on a partition. Almost every partition has a filesystem, while unallocated space does not.

- The filesystem is responsible for:
  - Data organization: Storing files in folders and files
  - Space allocation: Managing free and used space, releasing space when files are deleted
  - Metadata management: Storing permissions, ownership, timestamps (file created at, last updated at,...)
  - Maintaining data integrity and recovering from unexpected power failures (depending on the filesystem).

### Common Linux Filesystems

#### Ext3: Third extended FS developed

- Older version of the Extended Filesystem.
- Still used in some situations, such as boot partitions.
- Gradually being replaced by Ext4

#### Ext4: Fourth version of the extended filesystem

- The default filesystem on most modern Linux distributions.
- Supports larger disks.
- Offers better performance.
- Includes improved journaling and faster recovery after crashes or power loss.
- Recommended for most Linux systems

#### xfs

- Especially proficient at managing large files and filesystems
- Optimized for parallel I/O
- Snapshot support, files can share the same data blocks

### Filesystems on Other Operating Systems

#### Windows

- FAT32: Older filesystem. Maximum file size is typically 4 GB.
- NTFS: Microsoft's primary filesystem. Linux can usually read and often write to it.
- ReFS: Intended as the successor to NTFS
- exFAT: Commonly used on USB flash drives and SD cards. Well suited for removable storage devices (external drives).

#### Apple

- APFS:
  - Used on macOS and iOS.
  - Supports full-disk encryption.
  - Includes advanced storage management features.

## Managing partitions

### Creating a New Partition with GParted

- Select the second drive (to avoid modifying the system drive).
- Create a GPT (GUID Partition Table). For more detail [Common Partitioning Schemes](#common-partitioning-schemes)
- Create a new partition (example: 50 GiB).
- Assign a label (e.g., backups).
- Apply the changes.
- The remaining space stays as unallocated and can be partitioned later.

![Creating a New Partition with GParted](static/images/image_0091.png)

![Creating a New Partition with GParted](static/images/image_0092.png)

![Creating a New Partition with GParted](static/images/image_0093.png)

![Creating a New Partition with GParted](static/images/image_0094.png)

![Creating a New Partition with GParted](static/images/image_0095.png)

### Managing Partitions with `parted`

#### Why Use `parted`?

- Although GParted provides a graphical interface, parted is useful because:
  - We can also manage partitions through the CLI (without a GUI). We can do this with the command `sudo parted` (opens a dedicated interactive shell where commands can be executed directly)
  - It is essential for managing disks on remote servers.
  - It is helpful when recovering from disk or filesystem problems.
- Be careful
  - We can easily cause data loss
  - I personally have not used it that often:
    - Remote servers come fully partitioned already
    - And for external drives, I prefer gparted

#### Starting `parted`

- Launch the interactive shell (It is not bash shell):

```bash
sudo parted
```

- Useful commands inside the shell:

```bash
help                # Show available commands
print partitions    # Display partitions on the current disk
print devices       # List all storage devices
quit                # Exit parted
```

#### Selecting a Different Disk

- Before modifying a disk, select the correct device.

```bash
select /dev/sdb
print partitions
```

#### Recreating the Partition Table

- To completely erase the disk and create a new partition table. This deletes all existing partitions and data, so confirmation is required. Afterward, the disk contains no partitions

```bash
mklabel gpt
```

#### Creating a New Partition

- Create a primary Ext4 partition

```bash
mkpart primary ext4 2048s 50000MB
```

- Explanation:
  - **primary** → GPT uses only primary partitions.
  - **ext4** → Intended filesystem type.
  - **2048s** → Start at sector 2048 for proper alignment.
  - **50000MB** → End position of the partition.

- You can also define partition sizes using percentages:

```bash
mkpart primary ext4 0% 70%
```

- You can also define partition sizes using MiB/GiB or MB/GB
```bash
mkpart primary ext4 1MiB 20GiB
mkpart primary ext4 1MB 20000MB
```

#### Naming a Partition

- Assign a label to the partition

```bash
name 1 backups
```

#### Creating the Actual Filesystem

- Creating a partition does not create a filesystem.
- The ext4 specified in `mkpart` is only a hint stored in the partition table. 
- The filesystem must be created separately

```bash
# This initializes the partition with an Ext4 filesystem so it can store files and directories

sudo mkfs.ext4 /dev/sdb1
```

- `mkfs` - build a Linux filesystem
  - `mkfs` (short for make filesystem) is a Linux command used to create a new filesystem on a storage device or partition
  - When you run `mkfs`, any existing data on the target partition is destroyed, so it should only be used on a new or intentionally reformatted partition
  - Syntax: `mkfs -t <filesystem_type> <device>` or `mkfs.<filesystem_type> <device>`

#### Running parted Without the Interactive Shell

- Instead of entering the parted shell, commands can be executed directly from Bash

```bash
sudo parted /dev/sdb print
```

- For more infomation type `sudo parted help`

## Mounting Volumes in Linux

### What is a volume?

- A volume is a logical storage unit that the operating system can use.
- Usually, a volume is: **Partition + File System (ext4, NTFS, FAT32, etc.)**
- A volume becomes accessible after it is mounted: **Physical Disk → Partition → File System → Volume → Mounted → Accessible**

#### Volume vs Partition

- Volumes are more abstract than physical partitions. 
- A single volume can span multiple physical drives (using a **Logical Volume Manager**) or reside remotely on a network (cloud computing), whereas partitions are strictly bound to local physical drives.

- Example 1: Normal partition

```
SSD
┌────────────────────────────┐
│ Partition 1 (ext4)         │
└────────────────────────────┘
        ↓
      Volume
```

- Example 2: Logical Volume Manager (LVM). Several partitions can become one volume.

```
Disk 1          Disk 2
┌─────────┐     ┌─────────┐
│Part A   │     │Part B   │
└─────────┘     └─────────┘
      \           /
       \         /
      Logical Volume
            │
        ext4 filesystem
```

- Example 3: Network Storage. You don't own the partition. But Linux still lets you mount it as a volume

```
Your PC
    │
    │ Network
    │
Remote Storage Server
```

### What is a mount

- Mounting connects a volume’s file system to the operating system's main directory tree, making its data accessible to programs and user

- Things You Can Mount
  - Internal, permanent volumes (usually into a subfolder of `/mnt`)
  - External, removable media (usually into a subfolder of `/media`. Example: USB drives, External disks, SD cards)
  - External storage servers (for example: FTP)
  - Folders into other folders (bind mount)


```
# Before mounting:

Disk
└── Volume

Linux
/
├── home
├── etc
└── usr
```

```
# After mounting

/
├── home
├── etc
├── usr
└── media
     └── USB
```

## Desktop Automatic Mounting

- When using Ubuntu's file manager:
  - Plug in a USB drive or Click the drive.
  - Ubuntu mounts it automatically `/media/username/UUID/`

![Desktop Automatic Mounting](static/images/image_0096.png)

![Desktop Automatic Mounting](static/images/image_0097.png)

## Manually Mounting a Drive in Linux

### Why Manually Mount a Drive?

- Manual mounting gives much more flexibility.
- For example:
  - Store database files on a very fast SSD.
  - Mount a backup disk anywhere in the filesystem.
  - Servers usually do not automatically mount removable drives.
  - Most Linux servers don't even have a GUI.

### List Available Drives

- `lsblk -f` shows: device names, filesystem type, UUID, mount point
  - `lsblk` lists information about all available or the specified block devices
  - Syntax: `lsblk [options] [device]`
  - `lsblk` is recommends  because it is safer than using partitioning tools like `parted`
  - Common options

| Option                | Function                                                                                     |
| --------------------- | -------------------------------------------------------------------------------------------- |
| **`-f` (`--fs`)**     | Displays filesystem information such as **FSTYPE**, **LABEL**, **UUID**, and **MOUNTPOINT**. |
| **`-a` (`--all`)**    | Displays all block devices, including empty or otherwise hidden devices.                     |
| **`-o` (`--output`)** | Specifies which columns to display in the output (for example: `NAME,FSTYPE,UUID,PARTUUID`). |
| **`--list-columns`** or **`--help`**  | Lists all available output columns that can be used with the **`-o`** (`--output`) option.   |

```bash
lsblk -f

# NAME FSTYPE FSVER LABEL          UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
# sda                                                                                  
# ├─sda1
# │                                                                                    
# └─sda2
#      ext4   1.0                  c9647472-d76f-41db-bf17-2f8d673e18df   72.5G    21% /
# sdb                                                                                  
# ├─sdb1
# │    ext4   1.0                  aff17813-874f-4337-9e8a-3ae29a924134                
# └─sdb2
#      ext4   1.0                  d4d8905d-28a1-4b8d-8e7b-123eacb59db9   
```

```bash
lsblk --help

# Usage:
#  lsblk [options] [<device> ...]
# 
# List information about block devices.
# 
# Options:
#  -A, --noempty        don't print empty devices
#  -D, --discard        print discard capabilities
#  -E, --dedup <column> de-duplicate output by <column>
# ....................................................
# 
# 
# Available output columns:
#     ALIGNMENT  alignment offset
#       ID-LINK  the shortest udev /dev/disk/by-id link name
#            ID  udev ID (based on ID-LINK)
#      DISC-ALN  discard alignment offset
#           DAX  dax-capable device
#     DISC-GRAN  discard granularity
#.....................................................
```

```bash
lsblk -o NAME,FSTYPE,UUID,PARTUUID

# NAME   FSTYPE   UUID                                 PARTUUID
# sda                                                  
# ├─sda1                                               28d8a5dd-51d9-4db7-aa18-ba23bca96ab9
# └─sda2 ext4     c9647472-d76f-41db-bf17-2f8d673e18df 015095f9-8826-46ad-b64a-7f9829cdcf1f
# sdb                                                  
# ├─sdb1 ext4     aff17813-874f-4337-9e8a-3ae29a924134 882cfd43-94d8-47e5-b222-c8660c4f0e17
# └─sdb2 exfat    FA7B-DB37                            ba32cdcf-d3ba-49a9-9a04-adb0db049578
```

### Create a Mount Point

#### Create a directory where the drive will appear

```bash
sudo mkdir /mnt/backups
```

#### Mount the Drive

- Syntax: `sudo mount [options] device mountpoint`

- Specify filesystem manually. Usually, Linux detects the filesystem automatically: 
  - `sudo mount -t ext4 /dev/sdb1 /mnt/backups`

##### Common options

- `-o` means "options". Common options
- Syntax: `sudo mount -o option1,option2,... <device> <mount_point>`
 
- **ro** (Read Only)
  - Example: `sudo mount -o ro /dev/sdb1 /mnt/backups`
  - Effects:
    - Files can be read.
    - No files can be created, modified, or deleted.
    - Applies to all users, including the root user.

```bash
sudo mount -o ro /dev/sdb1 /mnt/backups
cd /mnt/backups
touch test.txt

# touch: Read-only file system
```

- **rw** (Read Write)
  - Example: `sudo mount -o rw /dev/sdb1 /mnt/backups`
  - Effects:
    - Read files
    - Create files
    - Modify files
    - Delete files

- **noexec**: 
  - Example: `sudo mount -o noexec /dev/sdb1 /mnt/backups`
  - Effects: 
    - Prevents programs stored on the mounted filesystem from being executed directly.
    - Although a script has executable permission, it may still fail to run

- **noexec** only blocks direct execution of a file `./script.sh`. `./script.sh` asks the kernel to execute the file directly, which noexec prohibits.


```bash
sudo mount -o noexec /dev/sdb1 /mnt/backups
cd /mnt/backups

nano script.sh

# In the script.sh, paste the script below
# #!/usr/bin/env bash
# echo 'sonda vo doi'

chmod +x script.sh
./script.sh

# Permission denied
```

- But **noexec** does not prevent an interpreter such as Bash, Python, or PHP from reading and executing a script as data
  - `bash script.sh` executes the Bash interpreter (located on another filesystem) and passes the script to it as input. Bash simply reads the script and interprets it

```bash
cd /mnt/backups
bash script.sh

# sonda vo doi
```

- **nosuid**: Disables the **SUID (Set User ID)** and **SGID (Set Group ID)** bits on the mounted filesystem.
  - Example: `sudo mount -o nosuid /dev/sdb1 /mnt/backups`
  - Effect: 
    - This improves security, especially for external or removable drives, because programs on those filesystems cannot gain elevated privileges through SUID/SGID. 

- How Does **relatime** option work?: 
  - **relatime** updates the access time (**atime**) only when necessary.
  - **atime** (Access Time) – The last time the file was read.
  - **mtime** (Modification Time) – The last time the file's contents were modified.
  - **ctime** (Change Time) – The last time the file's metadata (permissions, owner, etc.) changed.
  - Specifically, atime is updated if:
    - atime is older than mtime, or
    - atime is older than ctime, or
    - The last atime update was more than 24 hours ago.

##### Mount Options for Filesystems Without Native Permissions (e.g., FAT32, exFAT)

- Why Are Extra Mount Options Needed? Some filesystems (such as ExFAT) do not store:
  - Linux users (UID)
  - Linux groups (GID)
  - Linux file permissions (rwx)

- As a result, when such a filesystem is mounted, Linux must simulate ownership and permissions using mount options.

- **uid=** Mount Option
  - Example: `sudo mount -o uid=1001 /dev/sdb1 /mnt/backups`
  - Effect
    - Assigns ownership of all files to a specific Linux user.
    - This does not modify the filesystem itself.
    - Linux simply treats every file as if it belongs to that user while the filesystem is mounted.

- **gid=** Mount Option
  - Example: `sudo mount -o gid=1001 /dev/sdb1 /mnt/backups`
  - Effect
    - Assigns all files to a Linux group

- **umask=** Mount Option
  - Example: `sudo mount -o umask=0027 /dev/sdb1 /mnt/backups`
  - Effect
    - Since ExFAT has no native permission bits, Linux creates virtual permissions.

```
0777
-0027
------
0750
```

| Owner   | Group   | Others  |
| ------- | ------- | ------- |
| rwx (7) | r-x (5) | --- (0) |

##### Example Mount Options for ExFAT

- Installing ExFAT Support
  - Ubuntu: `sudo apt install exfat-fuse exfatprogs`
  - CentOS: `sudo dnf install exfatprogs`

| Package        | Description                                                                                                                                                                                                                 |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **exfat-fuse** | **A FUSE-based exFAT driver**, primarily used on older Linux systems that do not have native exFAT driver support in the kernel.                                                                                            |
| **exfatprogs** | **A suite of exFAT filesystem utilities**, including tools such as `mkfs.exfat` (create an exFAT filesystem), `fsck.exfat` (check and repair an exFAT filesystem), `dump.exfat` (display filesystem information), and more. |

- Creating a new Partition: 
  - For more detail [Managing Partitions with `parted`](#managing-partitions-with-parted)

- Creating the Actual Filesystem on a new Partition: `sudo mkfs.exfat /dev/sdb1`
  - For more detail: [Creating the Actual Filesystem](#creating-the-actual-filesystem)

- Mounting the ExFAT Partition
  - Find Your UID and GID: For more detail [Find out information about your identity - `id`](#find-out-information-about-your-identity---id)
  - ExFAT Does Not Support Permissions. Command `chmod 700 test.txt` has no effect. You can use `umask` instead
  - Command: `sudo mount -o gid=1000,uid=1000,umask=0077 /dev/sdb2 /mnt/sonda/backups`
  - If you mount the filesystem without the `-o` option, you can not create a new file in `/mnt/sonda/backups` because Linux treats the mounted filesystem as being owned by the root user.

```bash
sudo mount /dev/sdb2 /mnt/sonda/backups
cd /mnt/sonda/backups
touch test.txt

# Permission denied
```

##### Reference table

| **Option**   | **Purpose**                                                                                                                                                              | **Example**                                                 |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------- |
| **defaults** | Uses the default mount options (`rw`, `suid`, `dev`, `exec`, `auto`, `nouser`, `async`).                                                                                 | `mount -o defaults /dev/sdb1 /mnt/data`                     |
| **rw**       | Mounts the filesystem with **read and write** access.                                                                                                                    | `mount -o rw /dev/sdb1 /mnt/data`                           |
| **ro**       | Mounts the filesystem as **read-only** to prevent modifications.                                                                                                         | `mount -o ro /dev/sdb1 /mnt/data`                           |
| **relatime** | Updates the file access time (`atime`) only when necessary, reducing disk writes while preserving compatibility. Default on most Linux distributions (including Ubuntu). | `mount -o relatime /dev/sdb1 /mnt/data`                     |
| **noatime**  | Never updates the file access time (`atime`), improving performance and reducing SSD wear.                                                                               | `mount -o noatime /dev/sdb1 /mnt/data`                      |
| **exec**     | Allows programs stored on the filesystem to be executed.                                                                                                                 | `mount -o exec /dev/sdb1 /mnt/data`                         |
| **noexec**   | Prevents execution of binaries from the mounted filesystem. Commonly used for USB drives or `/tmp`.                                                                      | `mount -o noexec /dev/sdb1 /media/usb`                      |
| **suid**     | Honors the **Set User ID (SUID)** and **Set Group ID (SGID)** permission bits.                                                                                           | `mount -o suid /dev/sdb1 /mnt/data`                         |
| **nosuid**   | Ignores SUID/SGID bits, preventing privilege escalation from the mounted filesystem.                                                                                     | `mount -o nosuid /dev/sdb1 /media/usb`                      |
| **dev**      | Allows device files (e.g., `/dev/null`) on the filesystem to function as device nodes.                                                                                   | `mount -o dev /dev/sdb1 /mnt/data`                          |
| **nodev**    | Treats device files as ordinary files, preventing their use as devices. Often used for removable media.                                                                  | `mount -o nodev /dev/sdb1 /media/usb`                       |
| **auto**     | Allows the filesystem to be mounted automatically during boot (`mount -a` or `/etc/fstab`).                                                                              | `/dev/sdb1 /mnt/data ext4 defaults,auto 0 2`                |
| **noauto**   | Prevents automatic mounting during boot. The filesystem must be mounted manually.                                                                                        | `/dev/sdb1 /mnt/data ext4 defaults,noauto 0 2`              |
| **nofail**   | Allows the system to continue booting even if the mount fails (useful for external drives).                                                                              | `/dev/sdb1 /backup ext4 defaults,nofail 0 2`                |
| **bind**     | Mounts an existing directory at another location without copying the data.                                                                                               | `mount --bind /var/www /srv/web`                            |
| **remount**  | Changes the mount options of an already mounted filesystem without unmounting it.                                                                                        | `mount -o remount,ro /mnt/data`                             |
| **uid=**     | Sets the owner **user ID** for files on filesystems that do not support Linux ownership (e.g., FAT32, exFAT).                                                            | `mount -o uid=1000 /dev/sdb1 /media/usb`                    |
| **gid=**     | Sets the owner **group ID** for files on filesystems that do not support Linux ownership.                                                                                | `mount -o gid=1000 /dev/sdb1 /media/usb`                    |
| **umask=**   | Sets the default file permissions on filesystems such as FAT32 or exFAT by masking permission bits.                                                                      | `mount -o uid=1000,gid=1000,umask=022 /dev/sdb1 /media/usb` |



```bash
sudo mount /dev/sdb1 /mnt/backups
```

```
Device
   │
   ▼
/dev/sdb1
   |
   ▼
Mounted into /mnt/backups
```

#### If Already Mounted

- If the drive was mounted automatically by the desktop environment (for example under `/media`), you should first unmount it there before mounting it elsewhere. Once mounted under `/mnt`, it will no longer appear in the GUI's file browse

#### Verify the Mount

- Method 1

```bash
mount

# sysfs on /sys type sysfs (rw,nosuid,nodev,noexec,relatime)
# proc on /proc type proc (rw,nosuid,nodev,noexec,relatime)
# udev on /dev type devtmpfs (rw,nosuid,relatime,size=1888560k,nr_inodes=472140,mode=755,inode64)
# devpts on /dev/pts type devpts (rw,nosuid,noexec,relatime,gid=5,mode=620,ptmxmode=000)
# tmpfs on /run type tmpfs (rw,nosuid,nodev,noexec,relatime,size=490800k,mode=755,inode64)
```

- Method 2

```bash
df -h

# Filesystem      Size  Used Avail Use% Mounted on
# tmpfs           480M  1.9M  478M   1% /run
# /dev/sda2        98G   21G   73G  22% /
# tmpfs           2.4G     0  2.4G   0% /dev/shm
# tmpfs           5.0M  8.0K  5.0M   1% /run/lock
# sonda           251G   83G  169G  33% /media/sf_sonda
# tmpfs           480M  128K  480M   1% /run/user/1000
# /dev/sr0         51M   51M     0 100% /media/sonda/VBox_GAs_7.2.61
```

#### Unmount a Drive

- By device

```bash
sudo umount /dev/sdb1
```

- Or by mount point

```bash
sudo umount /mnt/backups
```

- When unmounting a filesystem, you may receive errors if that partition is still in use.
  - Being in use means that certain programs from that filesystem are still running in memory, using files from that partition
  - Therefore, you first have to close all running applications, and if other processes are using
that filesystem, you will have to kill them, too
  - Sometimes, the reason a filesystem is busy is not clear at first, and to know which files are open and running, you can use the `lsof` command

```bash
# The lsof command stands for "list open files" and is used to list all open files and the processes that have them open

# sudo lsof | grep mountpoint
sudo lsof | grep /mnt/sonda/data
```

#### Common error

- **Target is Busy**: You (or another process) are still using the mounted filesystem

## Mounting on boot: `/etc/fstab`

### Why use `/etc/fstab`?

- When you mount a drive manually: `sudo mount /dev/sdb1 /mnt/backups`. The mount exists only until the next reboot.
- After restarting:
  - The drive is no longer mounted.
  - You must mount it again manually.
- The solution is to define the mount in `/etc/fstab`. Linux reads this file during boot and automatically mounts the listed filesystems

### What is `/etc/fstab` format?

- Each line represents a filesystem to be mounted
- Fields (columns) are separated by spaces or tabs
- General format: `<device> <mount_point> <filesystem> <options> <dump> <fsck_order>`
- Device Identifier: 
  - Recommends using **UUID** because it remains the same even if the drive order changes (for example, after moving disks to different ports), making it more reliable than device names like `/dev/sdb1`
- Example:
  - UUID (Recommends): 
    - `/dev/disk/by-uuid/c9647472-d76f-41db-bf17-2f8d673e18df  /  ext4  defaults  0  1`
    - `/dev/disk/by-uuid/FA7B-DB37 /mnt/sonda/usb exfat gid=1000,uid=1000,umask=0077 0 1`
  - Device path: `/dev/sda1  /  ext4  defaults  0  1`

| Field         | Description                                |
| ------------- | ------------------------------------------ |
| Device        | Device path (`/dev/sdb1`) or UUID (`/dev/disk/by-uuid/57c9...`)|
| Mount Point   | Directory where the filesystem is mounted  |
| Filesystem    | ext4, xfs, exfat, vfat, etc.               |
| Mount Options | `defaults`, `ro`, `noexec`, `nosuid`, etc. |
| Dump          | Backup option (usually `0=no backup`)                |
| Fsck Order    | Filesystem check order during boot (fsck priority, 1 = root, 2 = non-root, 0 = Do not check)        |


- Recommended filesystem check order

| Value | Meaning                                                                                                                                                                                                              |
| ----: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **0** | **Do not check** the filesystem during boot. Commonly used for removable media (USB drives, CD/DVD) or filesystems that do not support `fsck` (e.g., exFAT, NTFS).                                                   |
| **1** | **Check first** during boot. Reserved for the **root filesystem (`/`)**. Only one filesystem should normally use this value.                                                                                         |
| **2** | **Check after the root filesystem**. Used for all other local filesystems (e.g., `/home`, `/var`, `/data`). Multiple filesystems with value `2` may be checked in parallel if they are on different storage devices. |


### Example Configuration

- Step 1: Get UUID 

```bash
lsblk -f
```

- Step 2: Edit `/etc/fstab`.Add a new line, save the file, and exit.
  - UUID: `UUID=<uuid>  /mnt/backups  ext4  defaults,nosuid,noexec  0  2`

```bash
sudo nano /etc/fstab
```

![Example Configuration](static/images/image_0098.png)

- Step 3: Apply the Changes. Instead of rebooting, reload the configuration with command below
  - This mounts all filesystems defined in /etc/fstab that are not already mounted.
  - If no errors occur, the configuration is valid

```bash
sudo mount -a
```
## Mounting an FTP server

### Prerequisites

- The example only works on Ubuntu, because **curlftpfs** is available in the Ubuntu repositories but not in the CentOS repositories.
- You need valid FTP credentials (username, password, and server).

### What is FTP?

- FTP (File Transfer Protocol) is a protocol for transferring files between computers.
- It allows you to: upload files, download files, browse directories on a remote server.

### FTP Security

- Standard FTP
  - Login credentials are transmitted unencrypted.
  - File contents are also transmitted unencrypted.
  - Anyone intercepting the network traffic could potentially read the credentials and data.
- More Secure Alternatives
  - FTPS → FTP over SSL/TLS (encrypted)
  - SFTP → Uses the SSH protocol (a completely different protocol)
- The tool used in this lecture supports FTP and FTPS, but not SFTP

### Install Required Software

- `fuse`: Filesystem in Userspace framework
- `urlftpfs`: Allows an FTP server to be mounted as a filesystem

```bash
sudo apt install fuse urlftpfs
```

### Mount an FTP Server

- Create a Mount Point

```bash
sudo mkdir /mnt/ftp
```

- Mount an FTP Server

```bash
sudo curlftpfs '[ftp or ftps]://[user]:[password]@[server-path-onserver]' /mnt/ftp
```

- Debugging Connection Problems
  - `d` :debug mode
  - `v` :verbose output

```bash
sudo curlftpfs -d -v '[ftp or ftps]://[user]:[password]@[server-path-onserver]' /mnt/ftp
```

- Unmounting a FUSE Filesystem

```bash
fusermount -u /mnt/ftp
```

### Allow all users to access

- Problem: When mounting an FTP filesystem with sudo, the mount is owned by root, so only root can access it.

- Solution: Use the `allow_other` mount option
  - After mounting:
    - Root can access the filesystem.
    - Normal users can also: browse files, create files, copy files

```bash
sudo curlftpfs -o ssl,allow_other '[ftp or ftps]://[user]:[password]@[server-path-onserver]' /mnt/ftp
```

### Storing the credentials in `.netrc` (user and password)

#### Problems:

- Password is visible in shell history.
- Password can be seen by other users using ps.
- Not suitable for automatic mounting with `/etc/fstab`.

#### Solution

- Step 1: `sudo nano /root/.netrc`
  - Example content:

```bash
machine ftp.example.com # [server-path-onserver]
login myuser
password mypassword
```

- Step 2: Now the mount command no longer needs credentials (user and password)

```bash
sudo curlftpfs -o ssl,allow_other '[ftp or ftps]://[server-path-onserver]' /mnt/ftp
```

- Step 3: Protect the credential file. Restrict access so only **root** can read it

```bash
chmod 600 /root/.netrc
```

### Automatically mount ftp drive through `/etc/fstab`

#### Step 1: edit `/etc/fstab`

- We automatically mount the drive through `/etc/fstab`

```bash
curlftpfs#username:password@server/ /mnt/ftp fuse noauto,allow_other,xsystemd.automount 0 0
```

- Do NOT store credentials (user and password) in `/etc/fstab` a line above. 
  - Because `/etc/fstab` is readable by all users.
  - Instead: Use only the server name and store credentials securely in `/root/.netrc`

```bash
curlftpfs#server/ /mnt/ftp fuse noauto,allow_other,x-systemd.automount 0 0
```

| Field           | Description                        | Example                               |
| --------------- | ---------------------------------- |---------------------------------------|
| Device          | What to mount                      | curlftpfs#username:password@server/   |
| Mount point     | Where to mount it                  | /mnt/ftp                              |
| Filesystem type | Type of filesystem                 | fuse                                  |
| Mount options   | Mount behavior                     | noauto,allow_other,ssl,xsystemd.automount |
| Dump            | Usually `0`                        | 0                                     |
| Fsck            | Usually `0` for remote filesystems | 0                                     |

- Important mount options

| Option                | Description                                                              | Why / Behavior                                                                                                                                                                                                                                                                                                   |
| --------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `noauto`              | Prevents the filesystem from being mounted during boot.                  | Useful when the network may not be ready yet or when mounting could fail during startup.                                                                                                                                                                                                                         |
| `allow_other`         | Allows users other than the one who mounted the filesystem to access it. | Without it, only the mounting user (typically `root`) can access the mounted files.                                                                                                                                                                                                                              |
| `ssl`                 | Uses FTP over SSL/TLS if required by the FTP server.                     | Provides an encrypted connection between the client and the FTP server.                                                                                                                                                                                                                                          |
| `x-systemd.automount` | Delays mounting until the mount point is first accessed.                 | Instead of mounting during boot, `systemd` automatically mounts the filesystem the first time someone accesses the directory (e.g., `cd /mnt/ftp` or `ls /mnt/ftp`). This provides faster boot times, avoids failures when the network is not yet ready, and mounts the filesystem only when needed (on-demand). |


#### Step 2: Reload the configuration or Reboot

```bash
mount -a
```

## Monitoring Disk Health with SMART `smartctl`

### What is SMART?

- **SMART** is a technology built into most: Hard Disk Drives (HDDs), Solid State Drives (SSDs)
- It continuously monitors the physical health of the drive.
- Instead of waiting for a disk to fail suddenly, **SMART** can warn you that the drive is beginning to deteriorate.

### How to use SMART?

- Install SMART tools

```bash
sudo apt install smartmontools
```

- Check drive health

```bash
sudo smartctl --all /dev/sda
```

### What SMART does and does NOT check

- SMART checks only physical hardware health, such as:
  - bad sectors
  - read errors
  - write errors
  - temperature
  - SSD wear level
  - power-on hours
  - start/stop count

- SMART cannot detect problems with:
  - partition tables
  - filesystems (ext4, XFS, etc.)
  - corrupted files
  - accidentally deleted files
  - logical volume configuration
  - LVM metadata
  - These require other tools such as: `fsck`, `parted`, `gdisk`, `testdisk`

## Checking File System Errors with `fsck`

### Why do file systems get errors?

- Common causes include:
  - Unexpected power loss or improper shutdown
  - Bugs in filesystem drivers
  - Aging or failing HDD/SSD
  - Underlying hardware problems
  - Filesystem corruption

- Modern filesystems such as **ext4** are much more resilient than older filesystems, but corruption can still occur.

### `fsck` checks the filesystem, not the physical disk

- Think of the storage stack like this:

```
Physical HDD / SSD
        ↓
Partition
        ↓
Filesystem (ext4, XFS, ...)
        ↓
Files
```

- Different tools operate at different layers:

| Tool               | Checks                  |
| ------------------ | ----------------------- |
| `smartctl`         | Physical HDD/SSD health |
| `fsck`             | Filesystem consistency  |
| `parted` / `gdisk` | Partition table         |




### Checking a filesystem

- Step 1: The drive needs to be unmounted and should not be encrypted

```bash
sudo umount /dev/sdb2
```

- Step 2: Then, we can trigger a check

```bash
fsck /dev/sdb2

# Note: on some systems, we need to also specify the filesystem
fsck.ext4 /dev/sdb2

# or
sudo fsck -t ext4 /dev/sdb1
```

### Checking a root filesystem - `/`

- The root filesystem `/` cannot normally be unmounted while the running Linux system depends on it.
- One solution is to force a filesystem check during boot.
  - With GRUB, add `fsck.mode=force` to the Linux kernel boot parameters. Then boot the system
  - The filesystem check happens during the boot process, before the filesystem is fully available to the running system.
- Otherwise, if we don't have access to GRUB
  - We can always boot a live Linux (from a USB drive / backend of our server). And then check the filesystem from there

![Checking file system errors with fsck](static/images/image_0099.png)

### Check the filesystem-check logs

- After booting, you can inspect the current boot's logs:

```bash
journalctl -b | grep -i 'file system'

# or
journalctl -b | grep -i fsck
```

## Checking File System Errors Automatically

```
                 Filesystem Health
                        │
        ┌───────────────┴───────────────┐
        │                               │
   Unexpected shutdown             Periodic check
        │                               │
   Dirty filesystem              ┌──────┴──────┐
        │                        │             │
     Next boot           Mount-count based Time based
(Check after an                  │             │
unclean shutdown)             -c 30          -i 6m
```

### Check after an unclean shutdown

#### Genaral

- If the filesystem was not cleanly unmounted, Linux can detect that and perform a check during the next boot
- Typical causes: Power outage, System crash, Forced shutdown, Filesystem wasn't properly unmounte

#### How to enable and disable

- The 6th column of `/etc/fstab` controls the filesystem check order during boot

| Value | Meaning                                |
| ----- | -------------------------------------- |
| `0`   | Don't automatically check              |
| `1`   | Check first — normally root filesystem |
| `2`   | Check after root filesystem            |

- Setting the last field to **0** disables boot-time `fsck` checking associated with `/etc/fstab`
- For more detail: [What is `/etc/fstab` format?](#what-is-etcfstab-format)

### Periodic filesystem checks

#### General

- You can also configure Linux to check a filesystem periodically even when everything appears to be working correctly.
- There are two ways:
  - Mount-count based
  - Time based

#### Check the filesystem configuration with `tune2fs`

- `tune2fs` can display filesystem parameters for **ext2/ext3/ext4** filesystem

```bash
sudo tune2fs -l /dev/sdb2

# tune2fs 1.47.0 (5-Feb-2023)
# tune2fs: Bad magic number in super-block while trying to open /dev/sdb2
# /dev/sdb2 contains a exfat file system

lsblk -f

# NAME   FSTYPE   FSVER            LABEL          UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
# ....
# sdb                                                                                                 
# ├─sdb1 ext4     1.0                             aff17813-874f-4337-9e8a-3ae29a924134   46.4G     0% /mnt/sonda/backups
# └─sdb2 exfat    1.0                             FA7B-DB37                                  
```

- List filesystem configuration

```bash
sudo tune2fs -l /dev/sda2
```

- List only Time Based configuration
  - If you see: `Check interval: none` there is no time-based periodic check configured.

```bash
sudo tune2fs -l /dev/sda2 | grep -i -F check

# Last checked:             Tue Aug 11 11:32:21 2026
# Check interval:           0 (<none>)
# Checksum type:            crc32c
# Checksum:                 0x48dcb921
```

- List only Mount based configuration
  - If you see: `Maximum mount count:-1` there is no mount-based periodic check configured.

```bash
sudo 
tune2fs -l /dev/sdb2 | grep -i -F 'mount'

# Last mounted on:          /
# Default mount options:    user_xattr acl
# Last mount time:          Wed Aug 12 10:18:12 2026
# Mount count:              4
# Maximum mount count:      -1
```

#### Time based

- Enable time-based checking
  - No suffix or `d` will interpret the  number as days, `m` as months, and `w` as weeks
  - This would check the volume every 6 months

```bash
sudo tune2fs -i 6m /dev/sdb2 
```

- Disable time-based checking

```bash
sudo tune2fs -i 0m /dev/sdb2 
```

#### Mount-count based

- Enable mount-count checking
  - This would check the volume every 30 mounts

```bash
sudo tune2fs -c 30 /dev/sda2
```

- Disable mount-count checking

```bash
sudo tune2fs -c -1 /dev/sdb2 
```

## Repairing a Broken Filesystem with `fsck`

- `fsck` detects filesystem inconsistencies and attempts to repair them.
- It may find problems involving:
  - superblocks
  - inodes
  - directory structures
  - block allocation
  - orphaned files
- `fsck` primarily tries to make the filesystem consistent again.

- It does not guarantee that:
  - all files will return
  - filenames will remain intact
  - directories will be restored
  - overwritten data can be recovered

```bash
sudo fsck /dev/sdb1
```

## Resizing Filesystems and Partitions

### Not every filesystem can be resized

- Before resizing anything, you need to know whether the filesystem supports resizing
  - `ext4`: can be resized
  - `exfat`: cannot easily be resized on Linux using the demonstrated tools
- For a filesystem that cannot be resized, the alternative is generally:
  - Backup data => Delete/recreate filesystem => Restore data

### Filesystem and partition are different things

- This is the most important concept in this lecture

```
Disk
└── Partition
    └── Filesystem
        └── Files
```

- Example

```
/dev/sdb2
   ↓
Partition
   ↓
ext4 filesystem
   ↓
Files
```

### Reducing Filesystems and Partitions

#### Changing filesystem if not support resizing

- Backup data => Delete/recreate filesystem 

```bash
# /dev/sdb2 is mounted on /mnt/sonda/usb 

cp -R /mnt/sonda/usb ~/Desktop

sudo mkfs.ext4 /dev/sdb2
```

#### Unmount the filesystem

- For shrinking, the filesystem normally needs to be unmounted
  - The exact requirement depends on the filesystem, but shrinking generally requires the filesystem to be offline

```bash
umount /dev/sdb2
```

#### Run `fsck` before resizing

- Best practice is to check the filesystem first

```bash
fsck /dev/sdb2

fsck -t ext4 /dev/sdb2
```

#### Shrink the filesystem

- Syntax: `resize2fs [option] device [ size ]`
  - The size parameter specifies the requested new size of the file system
  - If no units are specified, the units of the size  parameter shall be the file system blocksize of the file system
  - The size parameter may be suffixed by one of the following units  designators (either upper-case or lower-case)
    -  'K' - kilobytes
    -  'M' - megabytes
    -  'G' - gigabytes
    -  'T' - terabytes

```bash
sudo resize2fs /dev/sdb2 10G
```

- Why does GParted still show the partition at its original size after resizing?
  - Because only the filesystem has been resized
  - The partition remains its original size GB even though the filesystem occupies only the first 10 GB

![Shrink the filesystem](static/images/image_0100.png)

#### Resize the partition using `parted`

- To resize partition 2

```bash
sudo parted

# select [device]
select /dev/sdb

unit GiB                                                         

print                                                            
# Model: ATA VBOX HARDDISK (scsi)
# Disk /dev/sdb: 64.0GiB
# Sector size (logical/physical): 512B/512B
# Partition Table: gpt
# Disk Flags: 
# 
# Number  Start    End      Size     File system  Name     Flags
#  1      0.00GiB  50.0GiB  50.0GiB  ext4         primary
#  2      50.0GiB  64.0GiB  14.0GiB  ext4         primary


# resizepart 2 <new-end>
resizepart 2 60GiB
```

- Very important: **GB** vs **GiB** (For more detail: [Storage Size Units (KB vs KiB, MB vs MiB, GB vs GiB)](#storage-size-units-kb-vs-kib-mb-vs-mib-gb-vs-gib))
  - `resize2fs` doesn't use Binary Units (Base 2)
  - `parted` use both Binary Units and Decimal Units

- The partition should be equal or lager than the filesystem
  - Filesystem = 10 GiB
  - Partition  = 10.2 GiB or 10GiB

![Resize the partition](static/images/image_0101.png)

#### Mounting

```bash
sudo mount /dev/sdb2 /mnt/sonda/usb
```

### Expanding Filesystems and Partitions

#### Conditions for Expanding a Partition

- The disk must have unallocated space
- The unallocated space must be immediately after the partition.
- The partition must use a filesystem that supports growing (e.g `ext4`)

#### Increase the partition size first

- The important concept is: When growing, increase the partition first, then increase the file system.

```bash
sudo parted 

select /dev/sdb

resizepart 3 100%
```

#### Grow the ext4 file system

- `resize2fs` automatically detects the available size of the partition and expands the ext4 file system to use it.

```bash
sudo resize2fs /dev/sdb3
```

# Logical Volume Manager - LVM

## The problem with traditional partitioning

- The size of each partition is ultimately limited by the physical disk
- With a traditional setup, the storage hierarchy looks like:

```
Physical Disk
     ↓
Partitions
     ↓
File Systems
```

- For example

```
/dev/sda
 ├── /dev/sda1
 ├── /dev/sda2
 └── /dev/sda3
```

## The idea behind LVM

- Instead of treating each physical disk independently, LVM can combine storage from multiple physical devices into one storage pool
- LVM introduces an additional abstraction layer between physical storage and the file system

```
Physical Disks
      ↓
   LVM Layer
      ↓
Logical Volumes
      ↓
File Systems
```

## LVM Architecture and Terminology

### Traditional storage vs LVM

- Traditional Linux storage looks like

```
Example 1                         Example 2

Disk                              Disk
 ↓                                 ↓
/dev/sda                          /dev/sdb
 ↓                                 ↓
Partition                         Partition
 ↓                                 ↓
/dev/sda2                         /dev/sdb2
 ↓                                 ↓
File System                       File System
 ↓                                 ↓
ext4                              ext4
 ↓                                 ↓
Mount Point                       Mount Point
 ↓                                 ↓
/                               /data
```

- With LVM, there is an additional abstraction layer
  - The key benefit is that the logical volume does not have to correspond directly to one physical partition

```
Disk              /dev/sdb
 ↓                    ↓
Partition         /dev/sdb2
 ↓                    ↓
Physical Volume   /dev/sdb2
 ↓                    ↓
Volume Group      vg_data
 ↓                    ↓
Logical Volume    lv_data
 ↓                    ↓
File System         ext4
 ↓                    ↓
Mount Point        /data
```

### Physical Volume (PV)

- The important idea is: PV = physical storage that LVM is allowed to manage.
- A Physical Volume (PV) is storage that has been assigned to LVM
- A PV is usually a partition, but an entire disk can also be used as a PV

```
/dev/sdb2 → PV
/dev/sdc1 → PV
/dev/sdd1 → PV
```

- A disk can also contain traditional partitions alongside LVM partitions

```
/dev/sdb
├── sdb1 → ext4 (traditional)
└── sdb2 → LVM PV
```

### Volume Group (VG)

- A **Volume Group (VG)** combines one or more physical volumes into a single storage pool.

```
/dev/sdb2 ─┐
/dev/sdc1 ─┼──→ Volume Group: vgroup
/dev/sdd1 ─┘
```

```
50 GB + 50 GB + 50 GB
        ↓
      vgroup
        ↓
      150 GB
```

### Logical Volume (LV)

- A Logical Volume (LV) is created inside the Volume Group.
- The logical volumes can then contain file systems

```
vgroup
├── data     → ext4 → /data
└── backups  → ext4 → /backups
```

- The important point is that an LV can use storage from multiple physical volumes.
  - The user/application sees the logical volume, while LVM handles where its data is physically stored.

```
          Logical Volume: data
        ┌──────────────────────┐
        │       75 GB          │
        └──────────────────────┘
             ↓     ↓     ↓
           PV1   PV2   PV3
          50GB  50GB  50GB
```

## Initializing LVM Physical Volumes

- Create a partition table

```bash
sudo parted /dev/sdb

# GNU Parted 3.6
# Using /dev/sdb
# Welcome to GNU Parted! Type 'help' to view a list of commands

mklabel gpt
```

- Create a partition

```bash
# GNU Parted 3.6
# Using /dev/sdb
# Welcome to GNU Parted! Type 'help' to view a list of commands

mkpart primary ext4 2048s 30GiB
```

- Mark the partition as LVM

```bash
# GNU Parted 3.6
# Using /dev/sdb
# Welcome to GNU Parted! Type 'help' to view a list of commands
print 

# Number  Start   End     Size    File system  Name     Flags
#  1      1049kB  32.2GB  32.2GB               primary  
#  2      32.2GB  53.7GB  21.5GB               primary

set 1 lvm on
```

- Create the Physical Volume

```bash
# In the Command line 

sudo pvcreate /dev/sdb1

# Physical volume "/dev/sdb1" successfully created.
```

- Inspect Physical Volumes

```bash
# In the Command line 

# Short summary
pvs 

#  PV         VG Fmt  Attr PSize   PFree  
#  /dev/sdb1     lvm2 ---  <30.00g <30.00g
#  /dev/sdc1     lvm2 ---  <20.00g <20.00g

sudo pvdisplay

# "/dev/sdb1" is a new physical volume of "<30.00 GiB"
#  --- NEW Physical volume ---
#  PV Name               /dev/sdb1
#  VG Name               
#  PV Size               <30.00 GiB
#  Allocatable           NO
#  PE Size               0   
#  Total PE              0
#  Free PE               0
#  Allocated PE          0
#  PV UUID               KPIMDi-cuWs-bV2t-AUU7-093e-qfWA-8WABKh
#   
#  "/dev/sdc1" is a new physical volume of "<20.00 GiB"
#  --- NEW Physical volume ---
#  PV Name               /dev/sdc1
#  VG Name               
#  PV Size               <20.00 GiB
#  Allocatable           NO
#  PE Size               0   
#  Total PE              0
#  Free PE               0
#  Allocated PE          0
#  PV UUID               MPqvqw-Rbi7-F5SG-6oxC-wWUH-efsq-EjlZwI
   
```

- If a Physical Volume doesn't appear correctly, use:
  - `pvscan` scans the system for LVM Physical Volumes and discovers them

```bash
pvscan

# PV /dev/sdb1                      lvm2 [<30.00 GiB]
# PV /dev/sdc1                      lvm2 [<20.00 GiB]
# Total: 2 [<50.00 GiB] / in use: 0 [0   ] / in no VG: 2 [<50.00 GiB]
```

## Creating a Volume Group (VG)

- Create a Volume Group
  - `vgcreate`: creates a Volume Group
  - `vgroup`: name of the Volume Group. 
    - `vgroup` as the example name, but you can choose another name
  - `/dev/sdb1`, `/dev/sdc1`, `/dev/sdd1`: Physical Volumes that belong to the VG

```bash
sudo vgcreate vgroup /dev/sdb1 /dev/sdc1 /dev/sdd1
```

- List Volume Groups
  - Physical Extent (PE): You can think of a Physical Extent as an organizational unit/block used by LVM
    - For example, if the extent size were: 4 MiB
    - And you created a logical volume requiring: 1 KiB
    - LVM would still allocate storage according to its extent units rather than allocating exactly 1 KiB

```bash
sudo vgs

# VG     #PV #LV #SN Attr   VSize   VFree  
# vgroup   3   0   0 wz--n- <74.99g <74.99g

sudo vgdisplay

# --- Volume group ---
#  VG Name               vgroup
#  System ID             
#  Format                lvm2
#  Metadata Areas        3
#  Metadata Sequence No  1
#  VG Access             read/write
#  VG Status             resizable
#  MAX LV                0
#  Cur LV                0
#  Open LV               0
#  Max PV                0
#  Cur PV                3
#  Act PV                3
#  VG Size               <74.99 GiB
#  PE Size               4.00 MiB
#  Total PE              19197
#  Alloc PE / Size       0 / 0   
#  Free  PE / Size       19197 / <74.99 GiB
#  VG UUID               1QBtDe-kJQo-fpIU-g5iQ-0Wjg-hFeA-yuJQ2s

```

- If a Volume Group doesn't appear to be detected, you can scan for existing Volume Groups

```bash
sudo vgscan

# Found volume group "vgroup" using metadata type lvm2
```

## Creating Logical Volumes (LVs)

- Create a Logical Volume with a fixed size
  - `lvcreate`: creates a Logical Volume
  - `-L 15GiB`: specifies an absolute size of 15 GiB
  - `-n data`: names the LV data
  - `vgroup`: the Volume Group Name where the LV is created

```bash
sudo lvcreate -L 15GiB -n data vgroup

# The result is:
# vgroup
#  └── data
#       └── 15 GiB
```

- Create an LV using a percentage of free space
  - `-l 100%FREE` :Number/percentage of extents. 
    - Means use 100% of the currently available free space

```bash
sudo lvcreate -l 100%FREE -n backups vgroup


# The result is:
# vgroup: 74.99 GiB
#  └── data
#       └── 15 GiB
#  └── backups
#       └── 59.99 GiB
```

- List Logical Volumes
  - `LV Path: /dev/vgroup/data`: Logical Volume device paths

```bash
sudo lvs

#  LV      VG     Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
#  backups vgroup -wi-a----- <59.99g                                                    
#  data    vgroup -wi-ao----  15.00g 

sudo lvdisplay

#  --- Logical volume ---
#  LV Path                /dev/vgroup/data
#  LV Name                data
#  VG Name                vgroup
#  LV UUID                oEQWEP-wpYh-NVw3-jMaD-cNF5-ZvfK-fixVkY
#  LV Write Access        read/write
#  LV Creation host, time sonda-VirtualBox, 2026-08-18 10:13:21 +0700
#  LV Status              available
#  # open                 1
#  LV Size                15.00 GiB
#  Current LE             3840
#  Segments               1
#  Allocation             inherit
#  Read ahead sectors     auto
#  - currently set to     16384
#  Block device           252:0
#   
#  --- Logical volume ---
#  LV Path                /dev/vgroup/backups
#  LV Name                backups
#  VG Name                vgroup
#  LV UUID                c07tZw-IlDD-XcfC-3Tvy-QuMC-oEe7-dIqEcn
#  LV Write Access        read/write
#  LV Creation host, time sonda-VirtualBox, 2026-08-18 10:14:38 +0700
#  LV Status              available
#  # open                 0
#  LV Size                <59.99 GiB
#  Current LE             15357
#  Segments               3
#  Allocation             inherit
#  Read ahead sectors     auto
#  - currently set to     16384
#  Block device           252:1

```

- Create a filesystem on the Logical Volume
  - The important concept is the layered structure

```
Hardware
   ↓
Partition
   ↓
Physical Volume
   ↓
Volume Group
   ↓
Logical Volume
   ↓
Filesystem
```

```bash
sudo mkfs.ext4 /dev/vgroup/data
```

- Mount the Logical Volume
  - The LV can now be used like a normal filesystem

```bash
sudo mkdir /vgroup-data
sudo mount /dev/vgroup/data /vgroup-data
```

- If Logical Volumes aren't being detected, use:

```bash
sudo lvscan
```

- GParted and LVM
  - When viewing the disks in GParted after creating the LVs, the LVM space may appear to be 100% used.
  - This does not mean that the filesystems contain 100% data.
  - Instead, it means that the disk space has been allocated to LVM Logical Volumes

## Modifying Physical Volumes (PVs)

### Add a new Physical Volume to a Volume Group

- Suppose the current setup is

```bash
sudo pvs
#  PV         VG     Fmt  Attr PSize   PFree  
#  /dev/sdb1  vgroup lvm2 a--  <30.00g      0 
#  /dev/sdc1  vgroup lvm2 a--  <20.00g      0 
#  /dev/sdd1  vgroup lvm2 a--  <25.00g      0 
```

- And we have another disk: **/dev/sde** that we want to add to the Volume Group. 

- Step 1 — Create a partition table

```bash
sudo parted /dev/sde
mklabel gpt
```

- Step 2 — Create the partition

```bash
mkpart primary ext4 2048s 35GiB
```

- Step 3 — Set the LVM flag

```bash
set 1 lvm on
```

- Step 4 — Create the Physical Volume

```bash
sudo pvcreate /dev/sde1

sudo pvs

#  PV         VG     Fmt  Attr PSize   PFree  
#  /dev/sdb1  vgroup lvm2 a--  <30.00g      0 
#  /dev/sdc1  vgroup lvm2 a--  <20.00g      0 
#  /dev/sdd1  vgroup lvm2 a--  <25.00g      0 
#  /dev/sde1         lvm2 ---  <35.00g <35.00g

sudo vgs

#  VG     #PV #LV #SN Attr   VSize   VFree
#  vgroup   3   2   0 wz--n- <74.99g    0 
```

- Step 5: Add the PV to the Volume Group
  - Important
    - `vgextend` does not automatically increase the size of existing Logical Volumes.
    - It only increases the storage pool available inside the VG.

```bash
sudo vgextend vgroup /dev/sde1

sudo pvs

#  PV         VG     Fmt  Attr PSize   PFree  
#  /dev/sdb1  vgroup lvm2 a--  <30.00g      0 
#  /dev/sdc1  vgroup lvm2 a--  <20.00g      0 
#  /dev/sdd1  vgroup lvm2 a--  <25.00g      0 
#  /dev/sde1  vgroup lvm2 a--  <35.00g <35.00g

sudo vgs

#  VG     #PV #LV #SN Attr   VSize   VFree  
#  vgroup   4   2   0 wz--n- 109.98g <35.00g

sudo lvs
#  LV      VG     Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
#  backups vgroup -wi-a----- <59.99g                                                    
#  data    vgroup -wi-a-----  15.00g
```

### Remove a Physical Volume from a Volume Group

- Suppose `/dev/sdc1` needs to be removed because:
  - The disk is becoming unreliable.
  - The disk needs to be replaced.
  - You need the disk for another purpose.

```bash
sudo pvs

#  PV         VG     Fmt  Attr PSize   PFree  
#  /dev/sdb1  vgroup lvm2 a--  <30.00g      0 
#  /dev/sdc1  vgroup lvm2 a--  <20.00g      0 
#  /dev/sdd1  vgroup lvm2 a--  <25.00g      0 
#  /dev/sde1  vgroup lvm2 a--  <35.00g <35.00g

sudo vgs

#  VG     #PV #LV #SN Attr   VSize   VFree  
#  vgroup   4   2   0 wz--n- 109.98g <35.00g
```

#### Use `pvmove` to move the data

- **Critical requirement**: There must be enough free space elsewhere in the VG
  - There is enough free space on `/dev/sde1`, so LVM can move the data from `/dev/sdc1`.

```bash
sudo pvs

#  PV         VG     Fmt  Attr PSize   PFree  
#  /dev/sdb1  vgroup lvm2 a--  <30.00g      0 
#  /dev/sdc1  vgroup lvm2 a--  <20.00g      0 
#  /dev/sdd1  vgroup lvm2 a--  <25.00g      0 
#  /dev/sde1  vgroup lvm2 a--  <35.00g <35.00g
```

- First, the data stored on that PV must be moved somewhere else. The command is: 
  - The `-v` option provides more detailed output.
  - LVM moves the allocated Physical Volume from `/dev/sdc1` to other available PVs in the same Volume Group.
  - `pvmove` can happen while the filesystem is mounted

```bash
sudo pvmove -v /dev/sdc1

sudo pvs
#  PV         VG     Fmt  Attr PSize   PFree  
#  /dev/sdb1  vgroup lvm2 a--  <30.00g      0 
#  /dev/sdc1  vgroup lvm2 a--  <20.00g <20.00g
#  /dev/sdd1  vgroup lvm2 a--  <25.00g      0 
#  /dev/sde1  vgroup lvm2 a--  <35.00g  15.00g

sudo vgs
#  VG     #PV #LV #SN Attr   VSize   VFree  
#  vgroup   4   2   0 wz--n- 109.98g <35.00g

```

#### Remove the PV from the Volume Group

- `vgreduce` removes a Physical Volume from the Volume Group
  - After this, `/dev/sdc1` still is a PV, but it is no longer part of the vgroup

```bash
sudo vgreduce vgroup /dev/sdc1

sudo pvs
#  PV         VG     Fmt  Attr PSize   PFree  
#  /dev/sdb1  vgroup lvm2 a--  <30.00g      0 
#  /dev/sdc1         lvm2 ---  <20.00g <20.00g
#  /dev/sdd1  vgroup lvm2 a--  <25.00g      0 
#  /dev/sde1  vgroup lvm2 a--  <35.00g  15.00g

sudo vgs
#  VG     #PV #LV #SN Attr   VSize   VFree 
#  vgroup   3   2   0 wz--n- <89.99g 15.00g
```

#### Remove the Physical Volume itself

- At this point `/dev/sdc1` is still technically an LVM Physical Volume.
- To completely remove the PV metadata, use the command below

```bash
sudo pvremove /dev/sdc1

sudo pvs
#  PV         VG     Fmt  Attr PSize   PFree 
#  /dev/sdb1  vgroup lvm2 a--  <30.00g     0 
#  /dev/sdd1  vgroup lvm2 a--  <25.00g     0 
#  /dev/sde1  vgroup lvm2 a--  <35.00g 15.00g
```

#### What happens to the LVM flag?

- An important distinction:
  - `sudo pvremove /dev/sdc1`: removes the LVM PV metadata.
  - It does not remove the partition itself or necessarily remove its LVM partition flag.
  - The partition table still exists:

```
/dev/sdc
└── /dev/sdc1
     └── LVM flag
```

- If you want to completely repurpose the disk, you can create a new partition table or otherwise reconfigure the disk.

```bash
print
# Number  Start   End     Size    File system  Name     Flags
#  1      1049kB  21.5GB  21.5GB               primary  lvm

# reconfigure the disk
set 1 lvm off

print                                                            
# Number  Start   End     Size    File system  Name     Flags
#  1      1049kB  21.5GB  21.5GB               primary


# or create a new partition table
mklabel gpt
```

## Extending and Reducing Logical Volumes

### Extending a Logical Volume

#### Adding space to the Volume Group is not enough

- For more detail: [Add a new Physical Volume to a Volume Group](#add-a-new-physical-volume-to-a-volume-group)
- After adding a new Physical Volume, the Volume Group may have additional free space

```bash
sudo vgs
#  VG     #PV #LV #SN Attr   VSize   VFree 
#  vgroup   3   2   0 wz--n- <89.99g 15.00g
```

- However, existing Logical Volumes do not automatically grow

```bash
sudo lvs 
#  LV      VG     Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
#  backups vgroup -wi-a----- <59.99g                                                    
#  data    vgroup -wi-a-----  15.00g 
```

#### Extending a Logical Volume

##### Requirement

- We need to have enough space available within our volume group (unless we want to use **"thin volumes"** => not part of this course)
- Extend Logical Volume (LV), then extend Filesystem
  - The structure is: Logical Volume -> Filesystem
  - If you increase only the LV:
    - LV: 10 GB -> 21 GB
    - Filesystem still 10 GB. The additional space isn't usable by the filesystem yet.
  - Normally, you therefore need two operations: Extend Logical Volume -> Extend Filesystem
- Growing the filesystem while it is mounted depends on the filesystem
  - `ext4` supports growing the filesystem while mounted

##### Extend to a specific amount

- Suppose we want to increase: data: 10 GB -> 25 GB
  - `-L 25G`: set the LV's new total size to 25 GB
  - `--resizefs`: option allows `lvextend` to perform the filesystem resize as well.
  - `/dev/vgroup/data`: the Logical Volume Path

```bash
sudo lvdisplay

#--- Logical volume ---
#  LV Path                /dev/vgroup/data
#.........................................
#--- Logical volume ---
#  LV Path                /dev/vgroup/backups


sudo lvextend -L 25G --resizefs /dev/vgroup/data
```

##### Increase by a specific amount

- Instead of specifying the final size, you can specify how much to add.
  - Means: Current 25 GB + 1 GB = New 26 GB

```bash
lvextend -L +1G --resizefs /dev/vgroup/data
```

##### What if `--resizefs` was forgotten?

- You can manually resize the filesystem using
  - For more detail: [Reducing Filesystems and Partitions](#reducing-filesystems-and-partitions)

```bash
sudo resize2fs /dev/vgroup/data
```

- You can verify the filesystem size with `df` command, but the device must be mounted first

```bash
sudo mount /dev/vgroup/data /mnt/sonda/data

df -h

# Filesystem               Size  Used Avail Use% Mounted on
# .........................................................
# /dev/mapper/vgroup-data   26G   24K   25G   1% /mnt/sonda/data
```

### Reducing a Logical Volume

- You must reduce the filesystem first, then reduce the Logical Volume.

```
# Correct order

Filesystem
    ↓
reduce filesystem
    ↓
Logical Volume
    ↓
reduce LV
```

- Step 1: Unmount the filesystem
  - For the **ext4** filesystem in the lecture, it needs to be unmounted before shrinking

```bash
sudo umount /dev/vgroup/data
```

- Step 2: Check the filesystem before shrinking filesystem
  - For **ext4**, the relevant filesystem check is typically

```bash
sudo e2fsck -f /dev/vgroup/data
```

- Step 3: Reduce the filesystem
  - Suppose the current filesystem is 26 GB and we want 25 GB
  
```bash
sudo resize2fs /dev/vgroup/data 25G
```

- Step 4: Check the filesystem after shrinking filesystem

```bash
sudo e2fsck -f /dev/vgroup/data
```

- Step 5: Reduce the Logical Volume
  - LVM will warn you because reducing an LV can be destructive.
  - After confirming the sizes are consistent again. The filesystem can then be mounted again.

```bash
sudo lvreduce -L 25G /dev/vgroup/data
```

- Step 6: Check the filesystem after reducing the Logical Volume

```bash
sudo e2fsck -f /dev/vgroup/data
```

## Deleting the LVM Setup (Delete every thing)

- When deleting LVM, we work from the top layer downward

```
Logical Volume (LV)
        ↓
Volume Group (VG)
        ↓
Physical Volume (PV)

```

### Unmount the Logical Volumes first 

- Before deleting an LV, make sure its filesystem is unmounted
  - Also check `/etc/fstab`. If you previously added an entry so that the LV is automatically mounted at boot, remove that entry firs

```bash
# Check mounted filesystems
df -h

# If an LVM filesystem is mounted, unmount it
sudo umount /dev/vgroup/data
```

### Remove the Logical Volumes

- Once the filesystems are unmounted, remove the LVs.

```bash
sudo lvs

#  LV      VG     Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
#  backups vgroup -wi-a----- <59.99g                                                    
#  data    vgroup -wi-a-----  25.00g  

sudo lvremove /dev/vgroup/data
# Do you really want to remove and DISCARD active logical volume vgroup/data? [y/n]: y
# Logical volume "data" successfully removed.


sudo lvremove /dev/vgroup/backups
# Do you really want to remove and DISCARD active logical volume vgroup/backups? [y/n]: y
# Logical volume "backups" successfully removed.

# lvs or lvsdisplay should show that there are no Logical Volumes remaining.
sudo lvs
sudo lvdisplay
```

### Remove the Volume Group

- Once all Logical Volumes have been removed, the Volume Group can be deleted

```bash
sudo vgs
#  VG     #PV #LV #SN Attr   VSize   VFree  
#  vgroup   3   0   0 wz--n- <89.99g <89.99g

sudo vgremove vgroup
# Volume group "vgroup" successfully removed

# vgs should show that there are no Volume Groups remaining
sudo vgs
```

### Remove the Physical Volumes

- Finally, remove the LVM metadata from each Physical Volume
- For more detail: [Remove a Physical Volume from a Volume Group](#remove-a-physical-volume-from-a-volume-group)

```bash
sudo pvs 
#  PV         VG Fmt  Attr PSize   PFree  
#  /dev/sdb1     lvm2 ---  <30.00g <30.00g
#  /dev/sdd1     lvm2 ---  <25.00g <25.00g
#  /dev/sde1     lvm2 ---  <35.00g <35.00g

sudo pvremove /dev/sdb1
# Labels on physical volume "/dev/sdb1" successfully wiped.

sudo pvremove /dev/sdd1
# Labels on physical volume "/dev/sdd1" successfully wiped.

sudo pvremove /dev/sde1
# Labels on physical volume "/dev/sde1" successfully wiped.

# There should be no Physical Volumes remaining
sudo pvs 
```

## LVM - Addition feature

### Redundant Array of Independent Disks - RAID

#### Introduction

- **RAID** stands for Redundant Array of Independent Disks.

- **RAID** is a storage technology that combines multiple physical HDDs or SSDs into a logical storage system

- The main goals of **RAID** are:
  - Improve performance
  - Provide redundancy
  - Improve availability
  - Combine storage capacity

- However, an important point is **RAID is not a backup**
  - **RAID** can protect against certain types of disk failures, but it does not protect against accidental deletion, ransomware, filesystem corruption, or other logical problems.

#### What is the **Striping**?

- Striping is a technique of splitting data into smaller blocks and distributing those blocks across multiple disks.

- For example:

```
# Data:

A B C D E F

# With two disks:

Disk 1: A C E
Disk 2: B D F
```

#### What is the **Mirroring**?

- Mirroring means keeping an identical copy of the data on another disk.
- For example

```
Disk 1: A B C D
Disk 2: A B C D
```

- If Disk 1 fails:
  - The data is still available.
  - This is the fundamental principle behind RAID 1.

#### What is the **Parity**?

- Parity is additional calculated information used to detect and reconstruct missing data when a disk fails.
- Example: In RAID 5, parity is calculated using the XOR (exclusive OR) operation 
  - `Data A XOR Data B = Parity`
  - If Data A is lost. Suppose Disk 1 fails and Data A is no longer available
  - RAID can reconstruct Data A: `Data A = Data B XOR Parity`

```
Data A: 1010
Data B: 1100

(XOR exclusive OR)
------------
Parity: 0110
```

```
Data A = Data B XOR Parity

        1100
     XOR 0110
     --------
        1010
```

#### RAID 0 — Striping

- RAID 0 uses striping. It requires at least **2 disks**

```
             RAID 0
                │
        ┌───────┴───────┐
        ↓               ↓
      Disk 1          Disk 2

       A                 B
       C                 D
       E                 F
```

##### Advantages

- High performance: Multiple disks can read and write simultaneously.
- Full capacity: 
  - With two 2 TB disks (2 TB + 2 TB = 4 TB): The usable capacity is approximately 4 TB, ignoring filesystem and RAID metadata overhead

##### Disadvantages

- There is no redundancy
  - If one disk fails: The RAID 0 array is lost because parts of the data existed on the failed disk.

#### RAID 1 — Mirroring

- RAID 1 uses mirroring. The same data is written to multiple disks
- If Disk 1 fails: The system can continue operating using Disk 2
- With two 2 TB disks (2 TB + 2 TB -> 2TB): Approximately 50% of the raw capacity is usable.

```
             RAID 1
                │
        ┌───────┴───────┐
        ↓               ↓
      Disk 1          Disk 2

       A                 A
       B                 B
       C                 C
       D                 D
```

##### Advantages

- Simple
- Good fault tolerance
- Good read performance in many implementations
- Easy to rebuild

##### Disadvantages

- 50% capacity efficiency
- Write performance is not doubled
- Does not replace backups

#### RAID 5 — Striping with Distributed Parity

- RAID 5 combines: `Striping + Distributed Parity`
- An important characteristic of RAID 5 is that parity is distributed across the disks
  - It is not simply stored on one dedicated disk
- It requires at least 3 disks
- RAID 5 can tolerate one disk failure
- RAID 5 capacity: `(N - 1) × disk capacity`

```
# P represents parity

Disk 1    Disk 2    Disk 3    Disk 4
---------------------------------------
   A         B         C         P
   D         E         P         F
   G         P         H         I
```

##### Advantages

- Good capacity efficiency
- Can survive one disk failure
- Good read performance
- Parity is distributed

##### Disadvantages

- Cannot tolerate two disk failures
- Write operations have parity overhead
- Rebuilds can take a long time on large disks
- Performance and reliability characteristics depend heavily on the workload and implementation

#### RAID 6 — Double Parity

- RAID 6 is similar to RAID 5, but it uses two independent parity calculations.
- It requires at least 4 disks
- RAID 6 capacity: `(N - 2) × disk capacity`
- RAID 6 can tolerate two disk failures.

```
Disk 1    Disk 2    Disk 3    Disk 4
---------------------------------------
   A         B         C         P1
   D         E         P2        F
   G         P3        H         I
```

##### Advantages

- Can tolerate two disk failures
- Good capacity efficiency compared with mirroring
- Suitable for larger storage arrays

##### Disadvantages

- More parity overhead
- More computational/write overhead than RAID 5
- Rebuild operations can still be lengthy

#### RAID 10 — Mirroring + Striping

- RAID 10 is also called RAID 1+0.
- It combines: 
  - RAID 1 -> Mirroring
  - RAID 0 -> Striping
- It requires at least 4 disks.
- RAID 10 typically provides approximately 50% of the raw capacity.
- RAID 10 can tolerate multiple disk failures depending on which disks fail.
  - Disk 1, 3 fail -> This can still work
  - Disk 1, 2 fail -> The entire first mirror pair has been lost

```
Mirror 1:

Disk 1: A B C
Disk 2: A B C


Mirror 2:

Disk 3: D E F
Disk 4: D E F
```

##### Advantages

- Excellent read/write performance
- Good fault tolerance
- Faster and simpler rebuilds than parity-based RAID in many scenarios
- No parity calculation overhead

##### Disadvantages

- Approximately 50% capacity efficiency
- Requires at least four disks
- More expensive per usable TB than RAID 5/6

### LVM on top of RAID

- LVM can work on top of RAID (Redundant Array of Independent Disks)
- It supports RAID 0, 1, 5, 6 and 10

### Thin Volumes

- LVM also supports thin provisioning / thin volumes.
- The idea is that the Logical Volume can appear larger than the physical storage currently available

### LVM Snapshots

- A snapshot represents the state of a Logical Volume at a particular point in time.
- The important concept is that creating a snapshot does not immediately copy the entire volume.
- Instead, LVM tracks changes that happen after the snapshot is created.

```
Time 1
   │
   ├── Create snapshot
   │
   ▼
Original LV ──────────────── continues changing
Snapshot   ──────────────── preserves Time 1 state
```

# Networking 

## What Is the Internet?

- The Internet is a network of interconnected networks. 
- It consists of many interconnected nodes, such as computers and routers, that can communicate and exchange data with each other

## How Data Travels

- The data is divided into small units called **packets**. 
- Each **packet** contains an address indicating its destination
- Routers forward these packets toward the destination. 
  - A packet can pass through multiple routers before reaching its destination
- Importantly, packets do not necessarily have to follow the same path. 
  - Different packets can potentially take different routes depending on the network condition

## IP Address

- Computers communicate using **IP addresses**, which are numerical addresses
- However, users do not want to remember numerical addresses, so we use domain names such as `google.com`
  - A system called DNS (Domain Name System) resolves the domain name into the appropriate IP address

## The `ip` command: Inspecting network configurations

### What is the `ip` Command?

- `ip` is a powerful Linux command-line tool for managing and diagnosing network configurations.
- It is used to inspect and modify:
  - IP addresses
  - Network interfaces
  - Routing information
- It replaces older tools such as: `ifconfig`, `route`, `netstat`

### Viewing Network Configuration

```bash
ip address show

# 1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
#     link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
#     inet 127.0.0.1/8 scope host lo
#        valid_lft forever preferred_lft forever
#     inet 10.255.255.254/32 brd 10.255.255.254 scope global lo
#        valid_lft forever preferred_lft forever
#     inet6 ::1/128 scope host
#        valid_lft forever preferred_lft forever
# 2: eth0: <BROADCAST,MULTICAST> mtu 1500 qdisc mq state DOWN group default qlen 1000
#     link/ether c8:53:09:e0:71:e2 brd ff:ff:ff:ff:ff:ff
# 3: eth1: <BROADCAST,MULTICAST> mtu 1500 qdisc mq state DOWN group default qlen 1000
#     link/ether 0a:00:27:00:00:0c brd ff:ff:ff:ff:ff:ff
# 4: loopback0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
#     link/ether 00:15:5d:45:41:61 brd ff:ff:ff:ff:ff:ff
# 5: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
#     link/ether 54:e4:ed:4f:31:b1 brd ff:ff:ff:ff:ff:ff
#     inet 192.168.2.48/24 brd 192.168.2.255 scope global noprefixroute eth2
#        valid_lft forever preferred_lft forever
#     inet6 fe80::5b41:22f3:c3b9:8190/64 scope link nodad noprefixroute
#        valid_lft forever preferred_lft forever
```

| Attribute          | Example                             | Meaning                                                                 |
| ------------------ | ----------------------------------- | ----------------------------------------------------------------------- |
| **Interface Name** | `eth2`                              | Name of the network interface                                           |
| **Flags**          | `<BROADCAST,MULTICAST,UP,LOWER_UP>` | Shows the capabilities and current status of the interface              |
| **UP**             | `state UP`                                | The interface is administratively enabled                               |
| **DOWN**           | `state DOWN`                        | The interface is currently down/disabled                                |
| **LOWER_UP**       | `LOWER_UP`                          | The underlying network link is operational                              |
| **MAC Address**    | `54:e4:ed:4f:31:b1`                 | Layer 2 hardware address of the network interface                       |
| **IPv4 Address**   | `inet 192.168.2.48/24`                   | Layer 3 IPv4 address assigned to the interface                          |
| **CIDR Prefix**    | `/24`                               | Specifies how many bits belong to the network portion of the IP address |
| **Subnet Mask**    | `255.255.255.0`                     | Defines the network and host portions of an IPv4 address                |
| **IPv6 Address**   | `inet6 fe80::5b41:22f3:c3b9:8190/64`      | Layer 3 IPv6 address assigned to the interface                          |
| **Broadcast address** | `brd 192.168.2.255`| It is used to send a packet to all hosts within the same network. |

## Wireshark

### What is Wireshark?

- Wireshark is a GUI-based network analysis tool that can:
  - Capture network traffic
  - Monitor network communication
  - Inspect and analyze packets
  - Visualize what is happening on a network

### Installing Wireshark on Linux

```bash
sudo apt install wireshark
```

### Filtering Traffic

#### Filtering by Protocol

| **Wireshark Filter** | **Description**             |
| -------------------- | --------------------------- |
| `http`               | This displays HTTP traffic. |
| `dns`                | This displays DNS packets.  |
| `tcp`                | This displays TCP packets.  |
| `udp`                | This displays UDP packets.  |
| `icmp`               | This displays ICMP traffic. |
| `tls`                | This displays TLS traffic.  |

![Filtering by Protocol](static/images/image_0114.png)

#### Filtering by IP Address

- This displays packets where **192.168.2.49** is either the source or destination
  - `ip.addr == 192.168.2.49`
- Filter only the source
  - `ip.src == 192.168.2.4`
- Or only the destination
  - `ip.dst == 192.168.2.49`

![Filtering by IP Address](static/images/image_0116.png)

![Filtering by IP Address](static/images/image_0115.png)

#### Filtering by Port

- This displays TCP traffic involving port 80
  - `tcp.port == 80`
  - Syntax `[Protocol].[Port] == [Port]`

#### Combining Filters

| **Combination / Wireshark Filter** | **Description**                                                  | **Example / Meaning**                                                                                    |
| ---------------------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `and`                              | Combines multiple conditions. Both conditions must be true.      | `ip.addr == 192.168.2.49 and tcp` → Show TCP traffic involving `192.168.2.49`.                           |
| `&&`                               | Same as `and`. Combines multiple conditions.                     | `ip.addr == 192.168.2.49 && tcp` → Show TCP traffic involving `192.168.2.49`.                            |
| `or`                               | Matches either condition.                                        | `dns or http` → Show either DNS or HTTP traffic.                                                         |
| `\|\|`                             | Same as `or`.                                                    | `tcp.port == 80 \|\| tcp.port == 443` → Show traffic involving port `80` or `443`.                       |
| `not`                              | Excludes traffic matching the specified condition.               | `not arp` → Show everything except ARP traffic.                                                          |
| `!`                                | Same as `not`.                                                   | `!(arp)` → Show everything except ARP traffic.                                                           |
| `and not`                          | Combines a condition while excluding another condition.          | `tcp and not tcp.port == 22` → Show TCP traffic except SSH traffic.                                      |
| `&& !`                             | Same as `and not`, using symbolic operators.                     | `tcp && !(tcp.port == 22)` → Show TCP traffic except SSH traffic.                                        |
| `( )`                              | Groups conditions together to control how filters are evaluated. | `ip.addr == 192.168.2.49 and (http or dns)` → Show HTTP or DNS traffic involving `192.168.2.49`.         |

## The OSI Model

### What is the OSI Model?

- OSI (Open Systems Interconnection) is a conceptual framework for understanding and designing computer networks.
- Its main purposes are to:
  - Standardize network communication functions and protocols.
  - Enable interoperability between devices from different vendors.
  - Provide a common language for discussing network problems.
  - Help with network troubleshooting.

### The 7 OSI Layers

| Layer | Name         | Main Responsibility                                        | Examples                               | **Data Unit** |
| ----: | ------------ | ---------------------------------------------------------- | -------------------------------------- | ------------- |
| **7** | Application  | Interface for applications to communicate over the network | HTTP, FTP, SMTP, SSH                   | **Data**      |
| **6** | Presentation | Translation, encryption, compression of data               | SSL/TLS                                | **Data**      |
| **5** | Session      | Establish, maintain, and terminate sessions                | —                                      | **Data**      |
| **4** | Transport    | Reliable data transfer between hosts                       | TCP                                    | **Segment**   |
| **3** | Network      | Routing and forwarding between networks                    | IP                                     | **Packet**    |
| **2** | Data Link    | Data transfer between adjacent network nodes               | Ethernet, MAC                          | **Frame**     |
| **1** | Physical     | Transmission of raw bits over physical media               | Cables, electrical/light/radio signals | **Bits**      |

#### Layer 1 — Physical

- Transmits raw bits over a physical medium.
- Examples: cables and physical network hardware.

#### Layer 2 — Data Link

- Provides data transfer between adjacent network nodes.
- Uses technologies such as Ethernet and MAC addresses.
- Communication is local; it does not perform routing across multiple networks.

#### Layer 3 — Network

- Handles routing and forwarding between networks.
- Uses multiple hops/routers to reach a destination.
- IP operates at this layer.
- Example: `Computer → Router → Router → Router → Server`

#### Layer 4 — Transport

- Ensures reliable data transfer between hosts (e.g., TCP, UDP)
- With TCP, lost data can be retransmitted.

#### Layer 5 — Session

- Establishes, maintains, and terminates communication sessions between applications.

#### Layer 6 — Presentation

-  Translates, encrypts, and compresses data for transmission between applications and the network (e.g., TLS/SSL)

#### Layer 7 — Application

- Provides the interface for applications to communicate over the network
- Examples: HTTP, FTP, SMTP, SSH

## Physical Layer - Layer 1

### What is the Physical Layer?

- The Physical Layer (Layer 1) is the foundation of network communication.
- It is responsible for the physical medium and transmission of raw bits.
- Common physical media include:
  - Copper/Ethernet cables
  - Fiber-optic cables
  - Wireless signals (Wi-Fi)

### Common Layer 1 Problems

- Typical problems include: 

| Problem         | Example                      |
| --------------- | ---------------------------- |
| Physical medium | Damaged Ethernet cable       |
| Interference    | Electromagnetic interference |
| Hardware        | Malfunctioning network card  |
| Power           | Network device has no power  |

- If Layer 1 is not working, higher-level network communication cannot work properly.

### Controlling the Physical Layer with `ip` command

#### Network Interface

- A network interface is an interface that allows a device to communicate and exchange data with a network.
- There are two main types:
  - Physical Network Interface
  - Virtual Network Interface

##### Physical Network Interface

- A network interface associated with physical network hardware, such as:
  - Ethernet NIC 
  - Wi-Fi NIC
  - Fiber NIC
  - **NIC is an abbreviation for Network Interface Card**

##### Virtual Network Interface

- A network interface created by the operating system or software, such as:
  - VPN adapter
  - Hyper-V virtual adapter
  - VMware adapter
  - VirtualBox adapter
  - Loopback interface

#### Identify the network interface

```bash
sudo ip link show

# 1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
#     link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
# 2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
#     link/ether 08:00:27:d1:f3:c3 brd ff:ff:ff:ff:ff:ff
# 3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
#     link/ether 08:00:27:57:a9:86 brd ff:ff:ff:ff:ff:ff
#     altname enx08002757a986

```
#### Enabling and Disabling a Network Interface 

- From software, we cannot physically unplug a cable, but we can enable or disable a network interface

- Step 1: Find the network interface name

```bash
ip addr show
```

- Step 2: Disable the interface

```bash
sudo ip link set dev <network-interface-name> down
```

- Step 3: Enable the interface again.

```bash
sudo ip link set dev <network-interface-name> up
```

- Example

```bash
sudo ip link set dev eth2 down

sudo ip link set dev eth2 up
```

- Why sudo is Required?
  - Changing the state of a network interface requires additional privileges.
  - Without `sudo`: `ip link set dev enp0s5 down` => Operation not permitted

## Data Link Layer - Layer 2

### What is the Data Link Layer?

- The Data Link Layer (Layer 2) is responsible for communication between devices on the same local network
- The Data Link Layer organizes those bits into frames and determines which network interface should receive them

### Responsibilities

- **Framing**: Organizes bits into frames for transmission.
- **Addressing**: Uses MAC addresses to identify source and destination network interfaces.
- **Error Detection**: Detects transmission errors using mechanisms such as checksums.
- **Flow Control**: Helps prevent a sender from overwhelming a receiver.
- **Reliable Local Communication**: Supports communication between devices on the same network.

### Data Link Layer Sublayers

- The Data Link Layer is divided into two sublayers.

| Sublayer | Full Name            | Main Responsibilities                                                                                                        |
| -------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| LLC      | Logical Link Control | Provides an interface to the Network Layer and handles flow control and error-related functions as described in the lecture. |
| MAC      | Media Access Control | Handles MAC addressing and access to the transmission medium.                                                                |

### Ethernet (IEEE 802.3)

- Primarily used in wired LANs, such as home and corporate networks.
- Transmits data using Ethernet frames.
- Uses source and destination MAC addresses.
- Commonly supports an MTU of 1500 bytes; jumbo frames can support larger payloads.
- Uses a Frame Check Sequence (FCS) for error detection.

### Wi-Fi (IEEE 802.11)

- Provides wireless communication using radio waves.
- Does not require a physical Ethernet cable between wireless devices and the access point.
- Uses MAC addresses and wireless frames.
- Includes additional information needed for wireless communication.
- A wireless access point bridges wireless and wired networks.

### What Is a MAC Address?

- A MAC address (Media Access Control address) identifies a network interface at Layer 2.
- A single computer may have several MAC addresses because its Ethernet adapter, Wi-Fi adapter, and virtual network interfaces each have their own addresses.
- How to check a MAC address on Linux `ip address show`
- Characteristics:
  - 48 bits (6 bytes) in a standard MAC address.
  - Represented by six groups of two hexadecimal digits.
  - The first three bytes traditionally identify the manufacturer through an assigned organizational identifier (OUI).
  - The remaining bytes are allocated according to the manufacturer's addressing scheme.
  - Usually assigned to a network interface, rather than identifying an entire computer.
  - Can sometimes be changed in software, a practice known as MAC spoofing.
- Example: `00:1A:2B:3C:4D:5E`

#### Practical Demonstration with Wireshark

- Open Wireshark and start a packet capture on the `enp0s3` interface devices

```bash
sudo wireshark
```

- Generate traffic by running `ping google.com`

- Apply the display filter by network protocol `imcp`
  - Because the **imcp - Internet Control Message Protocol** is used by the ping command

- Select a packet and expand the Ethernet II section
  - Examine the source and destination MAC addresses
  - **Destination MAC**: Identifies the intended receiving interface.
  - **Source MAC**: Identifies the sending interface.

![Practical Demonstration with Wireshark](static/images/image_0117.png)

![Practical Demonstration with Wireshark](static/images/image_0118.png)

### Network devices

| Device                     | Main Function                                                                        | Key Characteristics                               |
| -------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------- |
| Bridge                     | Connects network segments and forwards frames based on MAC addresses.                | Traditionally implemented more in software.       |
| Switch                     | Forwards Ethernet frames to the appropriate destination port based on MAC addresses. | Typically dedicated hardware with multiple ports. |
| Wireless Access Point (AP) | Connects wireless devices to a wired network.                                        | Bridges Wi-Fi and Ethernet at Layer 2.            |

## Network Layer - Layer 3

### Data Link Layer vs. Network Layer

- The Data Link Layer (Layer 2) enables communication between devices on the same local network using frames and MAC addresses. However, it cannot independently route data between different networks.
- The Network Layer (Layer 3) solves this limitation by using packets and IP addresses to enable communication between devices across different networks.

| Feature           | Data Link Layer (Layer 2)            | Network Layer (Layer 3)                  |
| ----------------- | ------------------------------------ | ---------------------------------------- |
| Data unit         | Frame                                | Packet                                   |
| Addressing        | MAC address                          | IP address                               |
| Main function     | Communication within a local network | Communication between different networks |
| Forwarding device | Switch / Bridge                      | Router                                   |
| Scope             | Local network segment                | Multiple interconnected networks         |
| Key capability    | Frame forwarding                     | Packet routing                           |

### What Is a Network?

- A network is a group of interconnected devices that can communicate and share resources.
- Common network devices include computers, servers, printers, switches, and routers.
- There are two main network types discussed in this lecture:
  - **LAN** (Local Area Network): Covers a small geographical area, such as a home or office.
  - **WAN** (Wide Area Network): Covers larger geographical areas, connecting networks across cities, countries, or continents. The Internet is a global network of interconnected networks.

### IP Addresses and Routing

- An IP address identifies a device's network interface at the Network Layer.
- A router uses its routing table to determine where to forward packets.
- For example, when a computer accesses the Internet:
  - If the destination is outside the local network, the computer typically sends the packet to its default gateway.
  - The router checks its routing table to select the appropriate next hop.
  - The packet is forwarded toward the destination through other routers as necessary.

#### Useful Linux commands

| Command                 | Syntax                     | Purpose                                                  |
| ----------------------- | -------------------------- | -------------------------------------------------------- |
| `ip addr show`          | `ip addr show [interface]` | Displays network interfaces and their IP addresses.      |
| `ip route show`         | `ip route show`            | Displays the routing table, including the default route. |
| `ping google.com`       | `ping [destination]`       | Tests connectivity by sending ICMP Echo Requests.        |
| `traceroute google.com` | `traceroute [destination]` | Helps identify the network hops toward a destination.    |

- In this command `ip route show`
  - `192.168.1.1` is the default gateway
    - If we want to access, for example, the Internet, we can send a packet to this IP and this device can then forward this for us into the Internet to the actual destination
  - `192.168.1.1` is a private IP.
    -  It is used within private networks and are not directly routable across the public Internet

```bash
ip route show

# default via 192.168.2.1 dev eth2 proto kernel metric 35
# 192.168.2.0/24 dev eth2 proto kernel scope link metric 291
# 192.168.2.1 dev eth2 proto kernel scope link metric 35
```

### Inspecting Network Packets with Wireshark

- For More Details: Inspecting the Network at the Data Link Layer (OSI Layer 2) [Practical Demonstration with Wireshark](#practical-demonstration-with-wireshark)

#### Layer 3 – Network

- Step 1: Sending ICMP Echo Requests 

```bash
ping google.com
```

![ping command](static/images/image_0119.png)

- Step 2: 
  - When the computer pings Google, it first resolves google.com to an IP address. 
  - The IP packet uses that address as its destination

![resolves google.com](static/images/image_0120.png)

#### Layer 2 – Data link

- The router receives the frame, extracts the IP packet, and forwards it toward the Internet in a new frame.
- The Ethernet frame is initially addressed to the MAC address of the local router

![The router receives the frame](static/images/image_0121.png)

### Subnets 

#### What Is a Subnet?

- A subnet (subnetwork) is a logical network within a larger network. 
- Subnets allow us to divide large networks into smaller networks to improve network efficiency and management.

#### Why Do We Need Subnets?

- Reduce broadcast traffic: Too many broadcast messages can slow down a network.
- Improve network efficiency: Dividing a large network into smaller subnets helps manage traffic more effectively.
- Support network scalability: Subnets allow organizations to accommodate more users and devices.
- Simplify network management: Network administrators can organize devices into separate network segments.

### Subnet Masks and CIDR Notation

#### What Is a Subnet Mask?

- A subnet mask is used to identify which portion of an IP address represents the network and which portion represents the host.
- It helps a computer determine whether a destination IP address belongs to:
  - The same network: Send the packet directly to the destination device.
  - A different network: Send the packet to the default gateway (router), which forwards it toward the destination network.

#### How Does a Subnet Mask Work?

- A computer uses **a bitwise logical AND** operation to determine the network address.
  - The computer performs a bitwise AND between an IP address and its subnet mask.

##### Logical AND Rules

| Bit A | Bit B | Result |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

##### Example: Destination on the Same Network

- Suppose we have the following configuration:

| Parameter | IP Address | Subnet Mask |
|---|---|---|
| Source | `192.168.1.3` | `255.255.255.0` |
| Destination | `192.168.1.10` | `255.255.255.0` |

- The subnet mask in binary is: `11111111.11111111.11111111.00000000`

- Applying the bitwise AND operation
  - Source IP:       `192.168.1.3`  - `11000000.10101000.00000001.00000011`
  - Network address: `192.168.1.0`  - `11000000.10101000.00000001.00000000`
  - Destination IP:  `192.168.1.10` - `11000000.10101000.00000001.00001010`
  - Network address: `192.168.1.0`  - `11000000.10101000.00000001.00000000`

- Both addresses produce the same network address.
- **Result**: The destination belongs to the same network. The source can send the packet directly to the destination through the local network, without sending it to the default gateway.

#### Subnet Mask in Binary

- An IPv4 address contains 32 bits, divided into four octets of 8 bits each.
- A subnet mask consists of consecutive `1` bits followed by consecutive `0` bits
  - Bits set to `1` identify the network portion.
  - Bits set to `0` identify the host portion.
  - This is **not a valid** standard subnet mask `11111111.11111111.00000000.11111111`
- Example:
  - Subnet mask: `11111111.11111111.11111111.00000000`
  - Decimal notation: `255.255.255.0`

#### CIDR Notation

- CIDR (Classless Inter-Domain Routing) notation provides a shorter way to represent a subnet mask.
- Instead of writing the entire subnet mask, we append a slash followed by the number of consecutive `1` bits.
- For example:
  - IP address: 192.168.1.3
  - Subnet mask: 255.255.255.0
  - CIDR notation: 192.168.1.3/24
  - The `/24` means that the first 24 bits of the subnet mask are 1, leaving 8 bits for host addresses.

#### How Does a Subnet Mask Determine Network Size?

- The number of host bits determines how many IPv4 addresses a subnet contains
- The formula is **Total addresses = 2^number of host bits**
- For conventional IPv4 subnets **Usable host addresses = 2^number of host bits - 2**
  - The two reserved addresses are:
    - Network address: Identifies the subnet.
    - Broadcast address: Used to send traffic to all hosts on the subnet.
- Example
  - IP address: 192.168.1.3/24
  - Subnet mask: 255.255.255.0
  - Total addresses = 2^8 = 256
  - Usable addresses = 256 - 2 = 254

| Property | Address |
|---|---|
| Network address | `192.168.1.0` |
| First usable address | `192.168.1.1` |
| Last usable address | `192.168.1.254` |
| Broadcast address | `192.168.1.255` |

#### Inspecting the Subnet Mask on Linux

- For more detail: [Viewing Network Configuration](#viewing-network-configuration)

### Network Communication

#### Communicating Within a Local Network

- When one computer communicates with another computer in the same local network, it can send an Ethernet frame directly to the destination computer's MAC address.
- Communication Process
  - The sender determines the destination IP address.
  - It identifies the destination MAC address, typically using ARP for IPv4.
  - It encapsulates the packet inside an Ethernet frame.
  - The frame is transmitted to the destination MAC address.
  - The destination computer receives the frame and processes the packet.
- In this scenario, the router's Layer 3 routing function is not required to forward the packet between devices in the same subnet.
- However, a switch or wireless access point (WAP) may still be involved in transmitting the frame to the correct device.

- Example: Ping a Local Device (a printer)
  - Destination IP: The printer's IP address.
  - Destination MAC: The printer's MAC address.

```bash
# a printer's IPv4 address

ping 192.168.2.234 
```

![Communicating Within a Local Network](static/images/image_0122.png)

#### Communicating With the Internet

- When a computer sends data to a destination outside its local network, it sends the frame to its default gateway, usually the local router.
- Communication Process
  - The sender determines that the destination IP address is outside its local network.
  - It identifies the MAC address of the default gateway.
  - It encapsulates the packet inside an Ethernet frame addressed to the gateway's MAC address.
  - The router receives the frame and extracts the packet.
  - The router forwards the packet toward its destination
- Important: The destination IP address remains the intended remote destination, while the destination MAC address identifies the next hop on the local network.
- Example : Ping an Internet Host
  - Destination IP: An IP address associated with Google.
  - Destination MAC: The MAC address of the router.

```bash
ping google.com
```

![Communicating With the Internet](static/images/image_0123.png)

### How Devices Determine the Destination MAC Address

#### IP Packets and Ethernet Frames

- When a computer sends data to another device, it uses both IP addresses and MAC addresses.
- IP address (Layer 3 – Network Layer): Identifies the source and destination devices at the IP layer.
- MAC address (Layer 2 – Data Link Layer): Identifies the destination interface on the local Ethernet network.
- Before transmitting an IP packet over Ethernet, the computer encapsulates it inside an Ethernet frame.
- The IP packet contains:
  - Source IP address
  - Destination IP address
  - Payload (data)
- The Ethernet frame contains:
  - Source MAC address
  - Destination MAC address
  - Encapsulated IP packet
- **Key point**: The destination **IP address identifies the ultimate destination**, while the destination **MAC address identifies the next device** that should receive the Ethernet frame.

#### How Does a Computer Find the Destination MAC Address?

- Computers use the **Address Resolution Protocol (ARP)** to resolve an IPv4 address into its corresponding MAC address on the local network.
- For example, suppose Computer A wants to send a packet to Computer B.
  - Computer A checks whether the destination IP address belongs to its local subnet.
  - If the destination is on the same subnet, Computer A needs Computer B's MAC address.
  - Computer A checks its **ARP cache** for an existing IP-to-MAC address mapping.
  - If no mapping exists, **Computer A broadcasts an ARP request** asking which device owns the destination IP address.
  - The device with that IP address responds with its MAC address.
  - Computer A stores the mapping in its ARP cache and sends the Ethernet frame to the destination MAC address.

#### ARP Cache

- Devices maintain an ARP cache containing recently learned IP-to-MAC address mappings.
- You can inspect the ARP cache using the following commands

```bash
ip neigh show

# 192.168.2.234 dev eth2 lladdr 00:26:73:b1:0a:68 REACHABLE
# 192.168.2.1 dev eth2 lladdr 14:49:bc:6e:82:90 REACHABLE
# 169.254.73.152 dev loopback0 lladdr 00:11:22:33:44:55 PERMANENT
```

- Clear ARP Cache

```bash
sudo ip neigh flush all
```

#### ARP Broadcast Messages

- ARP uses broadcast messages to discover which device owns a particular IPv4 address.
- For example: Computer 192.168.2.43 wants to find the MAC address associated with 192.168.2.234
  - It broadcasts a request asking: "Who has IP address 192.168.2.234? Please tell me your MAC address."
  - The device using that IP address responds with its MAC address.

![ARP Broadcast Messages](static/images/image_0124.png)

### Managing IP Addresses in Linux (Viewing/Adding/Removing IP Address)

#### Viewing IP Addresses

- Syntax: `ip addr show`
- For more detail: [Viewing Network Configuration](#viewing-network-configuration)

#### Adding an IP Address

- Syntax: `sudo ip addr add <IP_ADDRESS>/<PREFIX_LENGTH> dev <INTERFACE>`
  - `sudo`: Executes the command with elevated privileges.
  - `ip addr add`: Adds an IP address to an interface.
  - `<IP_ADDRESS>`: The IP address to assign.
  - `<PREFIX_LENGTH>`: The network prefix length, which defines the subnet mask.
  - `dev <INTERFACE>`: Specifies the network interface.

- Important points:
  - A network interface can have multiple IP addresses.
  - Adding an IP address does not necessarily replace the existing address.
  - The address added using this command is generally temporary and will not persist after a reboot (will be lost after a system reboot) unless configured through the system's network configuration (such as Netplan or NetworkManager).

- Example: 
  - This command adds the IP address `192.168.2.199` with a `/24` prefix to the `eth2` interface.
  - We can verify the result using `ip addr show`
  - The `ip addr add` command requires elevated privileges, so we typically use `sudo`.


```bash
sudo ip addr add 192.168.2.199/24 dev eth2

ip addr show
# eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1492 qdisc mq state UP group default qlen 1000
#     link/ether 54:e4:ed:4f:31:b1 brd ff:ff:ff:ff:ff:ff
#     inet 192.168.2.44/24 brd 192.168.2.255 scope global noprefixroute eth2
#        valid_lft forever preferred_lft forever
#     inet 192.168.2.199/24 scope global secondary eth2
#        valid_lft forever preferred_lft forever
#     inet6 fe80::5b41:22f3:c3b9:8190/64 scope link nodad noprefixroute
#        valid_lft forever preferred_lft forever
```

```bash
ip addr add 192.168.2.199/24 dev enp0s3

# RTNETLINK answers: Operation not permitted
```

#### Removing an IP Address

- Syntax: `sudo ip addr del <IP_ADDRESS>/<PREFIX_LENGTH> dev <INTERFACE>`


#### Dynamic IP Addresses and DHCP

- In most local area networks (LANs), a router or dedicated DHCP server automatically assigns IP addresses to client devices.
- This process uses Dynamic Host Configuration Protocol (DHCP).
- DHCP can automatically provide clients with:
  - IP addresses.
  - Subnet masks or prefix lengths.
  - Default gateway addresses.
  - DNS server addresses.
- Dynamic IP assignment reduces the need to configure each client manually


#### DHCP Reservation

- Instead of manually configuring a static IP address on a device, we can configure a DHCP reservation on the router.
- A DHCP reservation maps a device's MAC address to a preferred IP address.
- When a device requests an IP address through DHCP, the server can assign its reserved address.
- For example

| MAC Address       | Reserved IP Address |
|-------------------|---------------------|
| AA:BB:CC:11:22:33 | 192.168.1.100       |
| DD:EE:FF:44:55:66 | 192.168.1.101       |

- Advantages of DHCP reservations:
  - Centralized IP address management.
  - Easier administration than manually configuring individual devices.
  - Consistent IP addresses for selected devices.
  - Reduced risk of address conflicts when the DHCP server and network are configured correctly.

- It might be better to configure a MAC -> IP mapping in our router backend 
  - Might be called something like: LAN Setup / Reserved addresses / DHCP reservations / Address Reservation / Reserved Addresses / Bind IP to MAC

- Static IP Addresses vs. DHCP Reservations
  - Both methods can provide a predictable IP address, but they work differently.
  - For a home network, DHCP reservations are often convenient for devices such as printers, NAS devices, and computers that need consistent IP addresses.
  - In a corporate network, servers may use manually configured static IP addresses or DHCP reservations, depending on the organization's network design.
  - Regardless of the method, IP address assignments must be coordinated to prevent conflicts.

| Feature | Manually Configured Static IP | DHCP Reservation |
|---------|-------------------------------|------------------|
| Configuration location | On the device | On the DHCP server or router |
| IP assignment | Configured directly on the interface | Assigned through DHCP |
| Centralized management | No | Yes |
| Requires DHCP | No | Yes |
| Common use cases | Servers, network infrastructure | Clients or servers that need consistent addresses |
| Potential IP conflicts | Possible if addresses are not coordinated | Possible if reservations and address pools are misconfigured |

#### Configure a Persistent Static IP Address Using Netplan

- Step 1: Check whether Netplan is installed

```bash
ls /etc/netplan/

# 00-installer-config.yaml  01-network-manager-all.yaml
```

- Step 2: Edit the Netplan configuration file
  - Open the configuration file:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

- Step 3: Configure the static IP address

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```

| Configuration  | Description                                         |
| -------------- | --------------------------------------------------- |
| `version: 2`   | Specifies the Netplan configuration format version. |
| `ethernets`    | Defines Ethernet network interfaces.                |
| `enp0s3`       | Specifies the network interface.                    |
| `dhcp4: false` | Disables DHCP for IPv4.                             |
| `addresses`    | Specifies static IP addresses.                      |
| `routes`       | Defines network routes.                             |
| `to: default`  | Defines the default route (`0.0.0.0/0`).            |
| `via`          | Specifies the default gateway.                      |
| `nameservers`  | Configures DNS servers.                             |
| `renderer`     | Specifies the backend used to manage network interfaces (`networkd` or `NetworkManager`). |


- Step 4: Apply the configuration
  - Before applying the configuration, validate it `sudo netplan generate`
  - Apply the configuration `sudo netplan apply` or `sudo netplan try`
    - `netplan try` temporarily applies the configuration and asks for confirmation. If you do not confirm, it attempts to roll back the changes

### Inspecting and Modifying Network Routes in Linux

#### What Is a Routing Table?

- A routing table is a data structure maintained by the operating system that determines where to send IP packets to reach their destinations.

- It contains information such as:
  - Destination network: The destination IP address or network.
  - Gateway: The next-hop router used to reach the destination.
  - Network interface: The interface used to send packets.
  - Subnet mask / prefix length: Determines which destination IP addresses match a route

#### Inspecting the Routing Table

- Display all routes `ip route show table all`
  - This command displays the current IPv4 routing table `ip route show` or `ip -4 route show`
  - This command displays the current IPv4 routing table `ip -6 route show`

```bash
ip -4 route show table all

# 127.0.0.1 via 169.254.73.152 dev loopback0 table 127 proto kernel src 127.0.0.1 onlink
# default via 192.168.2.1 dev eth2 proto kernel metric 35
# 192.168.2.0/24 dev eth2 proto kernel scope link metric 291
# 192.168.2.1 dev eth2 proto kernel scope link metric 35
# local 10.255.255.254 dev lo table local proto kernel scope host src 10.255.255.254
# broadcast 10.255.255.254 dev lo table local proto kernel scope link src 10.255.255.254
# local 127.0.0.0/8 dev lo table local proto kernel scope host src 127.0.0.1
# local 127.0.0.1 dev lo table local proto kernel scope host src 127.0.0.1
# broadcast 127.255.255.255 dev lo table local proto kernel scope link src 127.0.0.1
# local 192.168.2.199 dev eth2 table local proto kernel scope host src 192.168.2.199
# broadcast 192.168.2.255 dev eth2 table local proto kernel scope link src 192.168.2.199
```

- Explanation

| Field             | Meaning                  |Example                    |
| ------------------|------------------------- | ------------------------- |
| `127.0.0.1 via 169.254.73.152 dev loopback0...`   | Defines a route to 127.0.0.1 through the loopback0 interface. | `127.0.0.1 via 169.254.73.152 dev loopback0 table 127 proto kernel src 127.0.0.1 onlink` |
| `default`         | The default route, used when no more specific matching route is available.        | `default via 192.168.2.1`   |
| `192.168.2.0/24`  | The destination network prefix.                                                   | `192.168.2.0/24`            |
| `via`             | Specifies the gateway or next-hop IP address.                                     | `via 192.168.2.1`           |
| `dev`             | Specifies the network interface used to forward packets.                          | `dev eth2`, `dev lo`, `dev loopback0`                  |
| `proto`           | Indicates the protocol or source associated with the route.                       | `proto kernel`              |
| `scope`           | Defines the scope of the route.                                                   | `scope link`, `scope host`  |
| `scope link`  | The route applies to destinations directly reachable on the local link, typically without requiring a gateway. | `192.168.2.0/24 dev eth2 ... scope link`      |
| `scope host`  | The route applies to destinations on the local machine.                                                      | `local 127.0.0.1 ... scope host`             |
| `src`             | Specifies the preferred source IP address when using the route.                   | `src 192.168.2.199`         |
| `metric`          | Represents the route's cost and can be used to compare otherwise suitable routes. | `metric 35`                 |
| `table`           | Identifies the routing table containing the route.                                | `table local`, `table 127`  |
| `table 127`   | A routing table identified by the numeric ID `127`. It contains the first route in the output. | |
| `main table`  | The primary routing table, which contains ordinary routes such as the default route and LAN routes. It is used for most traffic unless other routing policy rules affect route selection. | |
| `table local` | A kernel-managed table used to handle local addresses and special address types, such as broadcast addresses. | `local 10.255.255.254 dev lo table local...` |
| `local`           | Indicates a route for an address recognized as local by the system (IPv4 address on this machine)             | `local 192.168.2.199`       |
| `broadcast`       | Indicates a route associated with a broadcast address.                            | `broadcast 192.168.2.255`  |
| `onlink`          | Tells the kernel to treat the next hop as directly reachable on the link.         | `onlink`                    |


#### Inspecting the Route to a Specific Destination

- Syntax `ip route get <destination_IP>`
- This command shows how Linux would route a packet to a particular destination.

- Example: Accessing a remote IP address
  - Possible output: `8.8.8.8 via 192.168.2.1 dev eth2 src 192.168.2.199 uid 1000`
  - Explanation:
    - Destination: `8.8.8.8`
    - Gateway (Router ipv4 address): `192.168.2.1`
    - Interface (NIC): `eth2` 
    - Source IP (IPv4 address on this device): `192.168.1.199`

```bash
ip route get 8.8.8.8

# 8.8.8.8 via 192.168.2.1 dev eth2 src 192.168.2.199 uid 1000
#     cache
```

- Example: Accessing a computer on the local network (Printer)
  - Possible output: `192.168.2.234 dev eth2 src 192.168.2.199 uid 1000`
  - Explanation:
    - Because `192.168.2.234` belongs to the directly connected network `192.168.2.0/24`, Linux can send packets directly through eth0 without using a gateway.
    - The computer uses ARP to discover the destination's MAC address before sending the Ethernet frame, assuming the address is not already in its neighbor cache.

```bash
ip route get 192.168.2.234

# 192.168.2.234 dev eth2 src 192.168.2.199 uid 1000
#     cache
```

#### Adding a Route

- Syntax `sudo ip route add <destination_network>/<prefix> via <gateway_ip> dev <interface>`
- Linux allows administrators to add routes manually
- Example: Add a route to a single IP address
  - This route specifies that packets destined for `9.9.9.9` should be sent through gateway `192.168.2.35` using interface eth0
  - The `/32` prefix represents a single `9.9.9.9` IPv4 address because all `32` bits must match.
  - Consequently, this route applies specifically to `9.9.9.9`, rather than the entire `9.9.9.0/24` network.
    - Here are examples belongs to `9.9.9.0/24` network: `9.9.9.1`, `9.9.9.2`, `9.9.9.10`, `9.9.9.50` ...

| Prefix | Network bits | Host bits | Meaning                        |
| ------ | ------------ | --------- | ------------------------------ |
| `/32`  | 32           | 0         | Matches exactly one IP address |
| `/24`  | 24           | 8         | Matches the first 24 bits      |
| `/16`  | 16           | 16        | Matches the first 16 bits      |
| `/8`   | 8            | 24        | Matches the first 8 bits       |
| `/0`   | 0            | 32        | Matches all IPv4 addresses     |

```bash
ip route show

# default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100 
# default via 192.168.2.1 dev enp0s8 proto dhcp src 192.168.2.83 metric 101 
# 10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100 
# 192.168.2.0/24 dev enp0s8 proto kernel scope link src 192.168.2.83 metric 101 

ip route get 9.9.9.9

# 9.9.9.9 via 192.168.2.199 dev enp0s8 src 192.168.2.83 uid 1000 
#     cache 

sudo ip route add 9.9.9.9/32 via 192.168.2.199 dev enp0s8 

ip route get 9.9.9.9

# 9.9.9.9 via 192.168.2.199 dev enp0s8 src 192.168.2.83 uid 1000 
#     cache 

ping -c 4 9.9.9.9

# PING 9.9.9.9 (9.9.9.9) 56(84) bytes of data.
# 
# --- 9.9.9.9 ping statistics ---
# 4 packets transmitted, 0 received, 100% packet loss, time 3149ms

sudo ip route del 9.9.9.9 via 192.168.2.199 dev enp0s8

ip route get 9.9.9.9

# 9.9.9.9 via 10.0.2.2 dev enp0s3 src 10.0.2.15 uid 1000 
#     cache 

ping -c 4 9.9.9.9

# PING 9.9.9.9 (9.9.9.9) 56(84) bytes of data.
# 64 bytes from 9.9.9.9: icmp_seq=1 ttl=255 time=66.8 ms
# 64 bytes from 9.9.9.9: icmp_seq=2 ttl=255 time=67.1 ms
# 64 bytes from 9.9.9.9: icmp_seq=3 ttl=255 time=69.0 ms
# 64 bytes from 9.9.9.9: icmp_seq=4 ttl=255 time=67.8 ms
# 
# --- 9.9.9.9 ping statistics ---
# 4 packets transmitted, 4 received, 0% packet loss, time 3053ms
# rtt min/avg/max/mdev = 66.825/67.660/68.961/0.829 ms
```

#### Removing a Route

- Syntax: `sudo ip route del [destination] [via gateway] [dev interface]`
- Remove a route to a single IP address

```bash
sudo ip route del 9.9.9.9/32
```

- Remove a route to an entire subnet

```bash
sudo ip route del 192.168.2.0/24
```

- Delete a route via a specific gateway

```bash
sudo ip route del 192.168.10.0/24 via 192.168.2.1
```

- Delete a route through a specific network interface

```bash
sudo ip route del 192.168.2.0/24 dev eth0
```

- You can also specify the gateway and interface to identify the route

```bash
sudo ip route del 192.168.2.0/24 via 192.168.1.5 dev eth0
```

- Remove default router

```bash
sudo ip route del default
```

#### Why configure routes manually?

- Manual routes are useful when:
  - A network contains multiple routers.
  - Different subnets are connected through different gateways.
  - Traffic to a particular network must use a specific gateway.
  - A destination cannot be reached through the default gateway.

```
                         Internet
                            |
                            |
                    +----------------+
                    |    Router 1    |
                    |    Gateway     |
                    +----------------+
                            |
             +--------------+--------------+
             |              |              |
             |              |              |
        PC: 192.168.1.2  Another PC    Router 2 (WAN)
        Mask: /24                      IP: 192.168.1.5
                                       Mask: /24
                                            |
                                     +----------------+
                                     |    Router 2    |
                                     |  LAN: 192.168.2.1
                                     +----------------+
                                            |
                              +-------------+-------------+
                              |             |             |
                              |             |             |
                         PC: 192.168.2.2 PC: 192.168.2.3 PC: 192.168.2.4
                         Mask: /24       Mask: /24       Mask: /24
```

##### Scenario 1: A computer on the secondary LAN accesses the Internet

- Suppose the computer `192.168.2.2` wants to communicate with `8.8.8.8`
- The packet follows this path:
  - The computer identifies `8.8.8.8` as an address outside its local subnet.
  - It sends the packet to its default gateway, 192.168.2.1.
  - The secondary router forwards the packet to the main router, `192.168.1.1`
  - The main router forwards the packet toward the Internet.

##### Scenario 2: A computer on the secondary LAN accesses a computer on the main LAN

- Suppose the computer 192.168.2.2 wants to communicate with the computer 192.168.1.2.
- The packet follows this path:
  - The computer identifies `192.168.1.2` as an address outside its local subnet `192.168.2.0/24`.
  - It sends the packet to its default gateway, `192.168.2.1`
  - The secondary router checks its routing table and forwards the packet through its WAN interface toward the main LAN.
  - The main router `192.168.1.1` receives the packet and forwards it to the destination computer `192.168.1.2`

##### Scenario 3: A computer on the main LAN accesses the secondary LAN

- Suppose computer `192.168.1.27` wants to communicate with `192.168.2.2`
- Without a specific route, the computer might send the packet to its default gateway, `192.168.1.1`
- If the main router does not have a route to `192.168.2.0/24`, it cannot correctly forward the packet to the secondary LAN.
- To resolve this, configure a route on the main computer

```bash
sudo ip route add 192.168.2.0/24 via 192.168.1.5 dev eth0
```

- Now, traffic destined for `192.168.2.0/24` is sent to the secondary router at `192.168.1.5`
- The secondary router can then forward the packet to the destination computer

### Dynamic Host Configuration Protocol - DHCP

#### What is DHCP?

- DHCP (Dynamic Host Configuration Protocol) is a network protocol that automatically assigns IP addresses and other network configuration information to devices when they connect to a network.
- Instead of manually configuring each device, DHCP allows a DHCP server to manage IP address allocation automatically.
- A DHCP server is usually running on a router, but it can also run on a separate server.

#### Main Components of DHCP

- There are three main components involved in DHCP:
  - DHCP Server
  - DHCP Client
  - DHCP Relay Agent

##### DHCP Server

- The DHCP server is responsible for managing IP address allocation.
- Its main responsibilities include:
  - Maintaining an IP address pool (available IP addresses).
  - Assigning IP addresses to DHCP clients.
  - Managing IP address leases to prevent IP address conflicts.
  - Managing lease expiration and renewal.
  - Providing additional network configuration, such as:
    - IP address
    - Subnet mask
    - Default gateway
    - DNS servers
- IP Address Lease: A lease is a temporary assignment of an IP address to a client for a specific period.
  - When a lease expires, the IP address can be allocated to another device if it is no longer in use.

##### DHCP Client

- A DHCP client is a device that requests network configuration from a DHCP server.
- Its responsibilities include:
  - Requesting an IP address from a DHCP server.
  - Receiving network configuration.
  - Periodically renewing its IP address lease.
  - Releasing its IP address lease when appropriate.
- Examples:
  - Desktop computers
  - Laptops
  - Smartphones
  - Network printers

##### DHCP Relay Agent

- A DHCP Relay Agent forwards DHCP messages between different subnets.
- It is useful in networks with multiple subnets where the DHCP server is located in a different subnet from the client.
- Without a DHCP Relay Agent, DHCP broadcast messages generally cannot cross router

#### DHCP Process (DORA)

- DHCP uses a four-step process commonly known as DORA.

```
        DHCP CLIENT                         DHCP SERVER
             |                                    |
             |  1. DISCOVER                       |
             |----------------------------------->|
             |       Broadcast: Find server       |
             |                                    |
             |  2. OFFER                          |
             |<-----------------------------------|
             |       Offer an available IP        |
             |                                    |
             |  3. REQUEST                        |
             |----------------------------------->|
             |       Request offered IP           |
             |                                    |
             |  4. ACKNOWLEDGE (ACK)              |
             |<-----------------------------------|
             |       Confirm IP assignment        |
             |                                    |
             v                                    v
       IP Address assigned                  IP Pool managed
```

- Step 1: DHCP Discover
  - The DHCP client broadcasts a DHCP Discover message to search for available DHCP servers.
    - Source IP: 0.0.0.0
    - Destination IP: 255.255.255.255
    - Destination MAC: FF:FF:FF:FF:FF:FF
  - The client does not have an IP address yet, so it uses 0.0.0.0 as its source IP address.

- Step 2: DHCP Offer
  - The DHCP server responds with a DHCP Offer message.
  - The offer contains:
    - Available IP address.
    - Subnet mask.
    - Default gateway.
    - DNS server addresses.
    - Lease duration.

- Step 3: DHCP Request
  - The client sends a DHCP Request message to indicate which DHCP server's offer it accepts.
  - If multiple DHCP servers provide offers, the client selects one.

- Step 4: DHCP Acknowledge (ACK)
  - The DHCP server sends a DHCP ACK message to confirm the IP address assignment.
  - The client can now configure its network interface and communicate with other devices.

#### DHCP Packet Analysis Using Wireshark

- The demonstration follows these steps:
  - Start capturing network traffic in Wireshark 
    - `sudo wireshark`
  - Disable the network interface 
    - `sudo ip link set enp0s8 down`
  - Enable the network interface again.
    - `sudo ip link set enp0s8 up`
  - Apply the following Wireshark display filter: `dhcp`

##### Why are only two messages (DHCP Request, DHCP Acknowledge) captured instead of four?

- Because the computer was already connected to the network previously. 
- When reconnecting, it could request renewal of its existing IP address lease directly.
- Therefore, it did not necessarily need to perform the entire DORA process.
- Because the computer was already connected to the network previously.
- When reconnecting, it could request renewal of its existing IP address lease directly.
- Therefore, it did not necessarily need to perform the entire DORA process

![DHCP Request](static/images/image_0125.png)

![DHCP Acknowledge](static/images/image_0126.png)


#### Inspecting DHCP Logs on Ubuntu 

##### Using systemd-networkd.service

- First, check the status of the `systemd-networkd` service
  - `systemctl status systemd-networkd`

- Command: `journalctl -u systemd-networkd`
  - Display logs from the current boot: `journalctl -u systemd-networkd -b`
  - Display the latest 50 log entries: `journalctl -u systemd-networkd -n 50`
  - Follow logs in real time: `journalctl -u systemd-networkd -f`

- Understanding DHCP Log Messages

| Log event                  | Meaning                                       |
| -------------------------- | --------------------------------------------- |
| Link is available          | Network interface is connected and available. |
| DHCP address acquired      | DHCP successfully assigned an IP address.     |
| DHCP lease lost            | The DHCP lease was lost or released.          |
| Network device disabled    | Network interface was disabled.               |
| Network device reconnected | Network interface reconnected to the network. |

##### Using NetworkManager.service

- Linux distributions use different tools to manage network connections. Two common network management solutions are:
  - `systemd-networkd`: A systemd component responsible for managing network configurations.
  - `NetworkManager`: A network management service that provides broader network management functionality.

- Different Linux distributions may choose different tools as their default network manager.
  - CentOS / RHEL commonly use NetworkManager.
  - Ubuntu Server can use systemd-networkd or NetworkManager, depending on the installation and configuration.

- Why Do Linux Distributions Use NetworkManager?
  - NetworkManager provides more networking functionality in a single component.

| Feature                      | systemd-networkd                   | NetworkManager               |
| ---------------------------- | ---------------------------------- | ---------------------------- |
| Network interface management | Yes                                | Yes                          |
| DHCP client                  | Yes                                | Yes                          |
| Static IP configuration      | Yes                                | Yes                          |
| DNS integration              | Uses `systemd-resolved` separately | Integrated management        |
| Wi-Fi management             | Limited                            | Yes                          |
| VPN management               | Requires additional components     | Supports VPN integrations    |
| Network connection profiles  | Basic configuration                | Advanced connection profiles |

- Practical Commands Cheat Sheet

| Command                               | Description                    |
| ------------------------------------- | ------------------------------ |
| `systemctl status NetworkManager`     | Check NetworkManager status    |
| `systemctl restart NetworkManager`    | Restart NetworkManager         |
| `journalctl -u NetworkManager`        | View NetworkManager logs       |
| `journalctl -b -u NetworkManager`     | View logs since boot           |
| `journalctl -f -u NetworkManager`     | Follow logs in real time       |
| `journalctl -u NetworkManager -n 100` | Display the latest 100 entries |
| `nmcli device status`                 | Display network devices        |
| `nmcli connection show`               | Display network connections    |

- Understanding NetworkManager Logs
  - When inspecting NetworkManager logs, you may encounter several important events.

| Log event                | Meaning                                       |
| ------------------------ | --------------------------------------------- |
| NetworkManager starting  | NetworkManager service is starting            |
| Reading configuration    | Loading network configuration files           |
| Initializing hardware    | Detecting and initializing network interfaces |
| DHCP client started      | Starting the DHCP process                     |
| New Ethernet device      | Detecting a network interface                 |
| Preparing connection     | Preparing to establish a network connection   |
| IP configuration started | Beginning IP address configuration            |
| DHCP lease obtained      | Successfully obtaining an IP address          |
| DHCP lease renewed       | Renewing the existing DHCP lease              | 


### The Ping Application (ICMP)

#### What is Ping?

- Ping is a Layer 3 (Network Layer) application used to test connectivity between two computers or network devices.
- Ping uses ICMP (Internet Control Message Protocol).
  - ICMP is a network-layer protocol used for communication, diagnostics, and reporting network conditions.
  - Ping uses two important ICMP message types:
    - Echo Request (Type 8): The source computer sends an ICMP Echo Request to the destination.
    - Echo Reply (Type 0): The destination responds with an ICMP Echo Reply if it allows and supports the request.
- It helps us determine:
  - Whether a remote host is reachable.
  - Whether a server is responding.
  - How long it takes for data to travel to a destination and return.
  - Whether there may be network connectivity problems.

#### How to Use Ping

- You can ping an IP address or a hostname/domain name.

- When you ping a hostname or domain:
  - The system resolves the hostname using DNS.
  - DNS returns the corresponding IP address.
  - Ping sends ICMP messages to that IP address.

```bash
# Ping an IP address
ping 8.8.8.8

# Ping a domain name
ping google.com
```

#### Understanding Ping Failures

- An important concept: If ping fails, it does not necessarily mean the destination is unreachable.
- There are several possible reasons:

| Reason              | Explanation                                        |
| ------------------- | -------------------------------------------------- |
| Destination is down | The remote computer is offline.                    |
| Network failure     | There is a connectivity problem along the route.   |
| Firewall            | A firewall blocks ICMP messages.                   |
| ICMP disabled       | The destination does not respond to Echo Requests. |
| Packet loss         | ICMP packets are lost during transmission.         |

- Therefore, ping is useful for troubleshooting, but it should not be the only tool used to determine network connectivity.

#### Practical Commands Cheat Sheet

| Command                   | Description                                   |
| ------------------------- | --------------------------------------------- |
| `ping google.com`         | Continuously ping a host                      |
| `ping -c 4 google.com`    | Send 4 packets and stop                       |
| `ping -i 2 google.com`    | Set the interval between packets to 2 seconds |
| `ping -W 3 google.com`    | Set the response timeout to 3 seconds         |
| `ping -w 10 google.com`   | Stop ping after 10 seconds                    |
| `ping -q -c 4 google.com` | Display only summary statistics               |
| `ping -4 google.com`      | Force IPv4                                    |
| `ping -6 google.com`      | Force IPv6                                    |
| `ping -I eth0 google.com` | Use a specific network interface              |
| `ping -s 1000 google.com` | Set packet payload size to 1000 bytes         |

### Traceroute – Network Diagnostic Tool

#### What is Traceroute?

- Traceroute is a network diagnostic tool used to identify the path that IP packets take from a source to a destination.
- It helps network administrators:
  - Identify routers (hops) along the network path.
  - Measure network latency between the source and destination.
  - Detect potential routing problems and network bottlenecks.
  - Troubleshoot connectivity issues.

#### How to Use Traceroute

- Syntax: `traceroute [options] <destination>`
  - Destination is a IP address or domain.

- Common options
  - `traceroute -m 50 google.com`: Set maximum number of hops
  - `tracerouter -q 1 google.com`:	Number of probes per hop
  - `tracerouter -I google.com`:	Use ICMP ECHO probes
  - `tracerouter -T google.com`:	Use TCP SYN probes

```bash
traceroute google.com

# traceroute to google.com (142.250.198.206), 30 hops max, 60 byte packets
#  1  192.168.2.1 (192.168.2.1)  2.443 ms  2.446 ms  2.489 ms
#  2  100.123.0.70 (100.123.0.70)  31.010 ms  20.323 ms  9.664 ms
#  3  * * *
#  4  * * *
#  5  42.116.170.5 (42.116.170.5)  6.161 ms 42.116.170.7 (42.116.170.7)  5.201 ms 42.116.170.5 (42.116.170.5)  4.789 ms
#  6  * * *
#  7  118.69.189.86 (118.69.189.86)  6.362 ms 118.69.189.84 (118.69.189.84)  6.123 ms 118.69.189.86 (118.69.189.86)  5.593 ms
#  8  * * *
#  9  * * 118.69.253.73 (118.69.253.73)  22.462 ms
# 10  118.69.253.73 (118.69.253.73)  26.228 ms * nchkgb-al-in-f14.1e100.net (142.250.198.206)  34.075 ms

traceroute -q 2 google.com -m 50

# traceroute to google.com (173.194.174.100), 50 hops max, 60 byte packets
#  1  192.168.2.1 (192.168.2.1)  5.076 ms  4.926 ms
#  2  100.123.0.70 (100.123.0.70)  5.500 ms  5.298 ms
#  3  * *
#  4  * *
#  5  42.116.170.7 (42.116.170.7)  7.173 ms 42.116.170.5 (42.116.170.5)  4.463 ms
#  6  * *
#  7  118.69.189.86 (118.69.189.86)  7.988 ms 118.69.189.84 (118.69.189.84)  4.968 ms
#  8  * *
#  9  * *
# 10  118.69.253.73 (118.69.253.73)  26.109 ms *
# 11  * *
# 12  td-in-f100.1e100.net (173.194.174.100)  34.402 ms  34.074 ms
```

#### Understanding Traceroute Output

- Traceroute displays information about each hop along the network path.

| Field                 | Description                                                                       | Example                     |
| --------------------- | --------------------------------------------------------------------------------- | --------------------------- |
| Hop Number            | Position of the router along the path.                                            | `1`, `2`, `3`               |
| IP Address / Hostname | IP address or hostname of the router.                                             | `192.168.2.1 (192.168.2.1)`|
| Round Trip Time (RTT) | Time taken for a probe packet to reach the router and for its response to return. | `16.635 ms`                 |
| Asterisk (\*)         | The router did not respond within the timeout period.                             | `* * *`                     |

#### Different Network Paths

- Traceroute shows the path observed during a particular measurement.
- However:
  - Packets may take different routes to reach the same destination.
  - Large websites use multiple servers across different geographical locations.
  - DNS resolution may return different IP addresses.
  - Load balancing can cause traffic to reach different servers.
- Therefore, running traceroute multiple times may produce different results

#### Routing Problems Traceroute Can Help Identify

| Problem              | Description                                                |
| -------------------- | ---------------------------------------------------------- |
| High latency         | Significant increases in round-trip time between hops.     |
| Network bottleneck   | A network segment potentially introduces additional delay. |
| Routing loop         | Packets repeatedly pass through the same routers.          |
| Packet filtering     | Routers or firewalls block traceroute probes or responses. |
| Unresponsive routers | Some routers do not respond to traceroute requests.        |

- Note: 
  - An asterisk (***) does not necessarily indicate a network failure. Routers may simply be configured not to respond to traceroute probes.

#### How Does Traceroute Work?

- Traceroute does not trace a single packet traveling from source to destination.
- Instead, it sends multiple probe packets with progressively increasing TTL (Time To Live) values to discover each router along the network path.

##### Understanding TTL (Time To Live)

- TTL is a field in the IP header that limits how many routers a packet can pass through.
- Each router that forwards an IP packet decreases its TTL by 1.
- When TTL reaches zero, the router:
  - Discards the packet.
  - Sends an ICMP Time Exceeded message back to the source
- This mechanism prevents packets from circulating indefinitely due to routing loops.

![Understanding TTL](static/images/image_0128.png)

##### ICMP Time Exceeded

- When a router receives a packet whose TTL reaches zero, it generates an ICMP Time Exceeded response.
- The ICMP response contains:
  - An ICMP message indicating that the TTL expired.
  - Part of the original IP packet that caused the error
- Why include the original packet?
  - Because the source needs to identify which probe packet caused the error.

![ICMP Time Exceeded](static/images/image_0127.png) 

##### Step-by-Step: How Traceroute Discovers Routers

- Step 1: Send a packet with TTL = 1
  - Computer → Router 1
  - **TTL = 1 → 0**
  - Router 1 discards the packet and sends ICMP Time Exceeded.
  - Result: We discover Router 1's IP address.

- Step 2: Send a packet with TTL = 2
  - Computer → Router 1 → Router 2
  - **TTL = 2 → 1 → 0**
  - Router 2 discards the packet and sends ICMP Time Exceeded.
  - Result: We discover Router 2's IP address.

- Step 3: Send a packet with TTL = 3
  - Computer → Router 1 → Router 2 → Router 3
  - **TTL = 3 → 2 → 1 → 0**
  - Router 3 discards the packet and sends ICMP Time Exceeded.
  - Result: We discover Router 3's IP address.

- Step 4: Continue increasing TTL
  - TTL = 4 → Discover Router 4.
  - TTL = 5 → Discover Router 5.
  - Continue until the destination responds.

# Introducing the Linux shell

## What is a shell?

- Linux has its roots in the Unix operating system, and one of its main strengths is the **command-line interface**. In the old days, this was called the **shell**
- The shell is a program that has two streams: an input stream and an output stream. The input is a
  command given by the user, and the output is the result of that command, or an interpretation of it.
- In other words, the shell is the primary interface between the user and the machine
- The main shell in major Linux distributions is called **Bash**, which is an acronym for Bourne Again
  Shell, named after Steve Bourne, the original creator of the shell in UNIX
- Alongside Bash, there are other shells available in Linux, such as **ksh**, **tcsh**, and **zsh**

- One shell can be assigned to each user. Users on the same system can use different shells. One way
  to check the default shell is by accessing the command

```bash
cat /etc/passwd | grep <<user>>

# <<user>> is user account in linux system
```

- An easier way to see the current shell is by running the following command

```bash
echo $0
```

## Identifying Commands

### Shell command types - `type`

- **Internal commands** are built inside the shell
- **External commands** are installed separately
- For example, you can check what type of command `cd` (change directory) is

```bash
type cd
# cd is a shell builtin
```

### Display an Executable’s Location - `which`

- To determine the exact location of a given executable, the which command is used

```bash
which ls

# /bin/ls
```

## Explaining the command structure

- In a nutshell, Unix and Linux commands have the following form:
  - The command’s name
  - The command’s options
  - The command’s arguments

```bash
command [-option(s)] [argument(s)]
```

## Consulting the manual

- Almost all commands in Linux have a `--help` option. You can use this for quick reference.

```bash
 <<commnad_name>> --help

# commnad_name is name of command
```

- The `man` command is the standard way to read comprehensive, built-in manuals for almost any program. Syntax `man [command]`

## Wildcards (File name expansion - Globbing)

- Globbing is the process where Bash rewrites or expands a command before it is executed. It uses wildcard characters to search for files that match a specific pattern.
  - The Power of Bash: Instead of moving 100 files manually, a single command with a wildcard can handle them all instantly.

  - Pre-execution: The shell expands the pattern into a list of filenames before the actual command (like mv or cp) ever sees it

- Important Distinctions
  - Not Regular Expressions: While they look similar, Globbing and Regular Expressions (Regex) use different syntax and rules. They are not the same thing.
  - Command Agnostic: Globbing is a feature of the shell, not the specific command. You can use it with `ls`, `mv`, `cp`, `echo`, and more.

### The Asterisk (`*`) Wildcard

- The most common wildcard is the asterisk, which matches **zero or more characters**

- Example: `mv *.jpeg images/`
  - Bash finds every file ending in `.jpeg` and replaces the `*.jpeg` part with the actual list of filenames.

- Versatility: It can be used anywhere in a string. For example, `echo *` will expand to every non-hidden file and folder in the current directory.

- Key Rules and Behaviors
  - Hidden Files: By default, the `*` wildcard does not match hidden files (those starting with a dot).
  - Failed Matches: `*` In Bash: If no files match the pattern, Bash treats the pattern as a literal string (e.g., it looks for a file actually named `*.jpeg`)
  - Quoting: To disable globbing, wrap the pattern in quotes (e.g., `'*.jpeg'`). This is useful if you actually have a file with a `*` in its name and don't want the shell to expand it.

### The Single Character Wildcard (?)

- Unlike the asterisk (which matches any number of characters), the question mark matches exactly one character.

- Use Case: If you have files like `IMG_1.jpg` and `IMG_A.jpg`, using `IMG_?.jpg` will find both.

- Example from lecture: `IMG_?6677.*` matches files where only one character varies between the prefix and the numbers.

### Square Brackets ([]) and Ranges

- Square brackets allow you to define a set or a range of characters for a single position in the filename.

- Numeric Ranges: `[0-9]` matches any single digit.

- Alphabetic Ranges: `[a-z]` matches any single lowercase letter.

- Manual Sets: `[abc]` matches exactly one character, but only if it is an 'a', 'b', or 'c'.

- Important Note: In standard globbing, if you want to match three digits, you must repeat the brackets three times (e.g., `[0-9][0-9][0-9]`). There is no "repeat" multiplier in basic globbing.

### The Globstar (`**`)

- The double asterisk is a powerful feature for recursive searching. It matches zero or more directories (including the slashes `/`) to find files in nested subfolders.

- Syntax: `**/*.jpg` searches the current folder and all subfolders for JPEG files.

- Requirements: `*` Supported in Bash 4.0 or higher.

- Often needs to be enabled manually with the command: `shopt -s globstar`.

- Pro Tip: The instructor recommends using the `**` followed by a slash to ensure you are looking into folders rather than just matching a folder name itself.

### Wildcards

| Wildcard        | Meaning                                                   | Example                               |
| :-------------- | :-------------------------------------------------------- | :------------------------------------ |
| `*`             | Matches **any** number of characters (including zero)     | `ls *.py` (All Python files)          |
| `?`             | Matches any **single** character                          | `ls file?.txt` (file1.txt, fileA.txt) |
| `[characters]`  | Matches any character that is a **member of the set**     | `ls [abc].txt` (file a, b, or c)      |
| `[!characters]` | Matches any character that is **NOT** a member of the set | `ls [!0-9].txt` (Non-numeric start)   |
| `[[:class:]]`   | Matches any character in a **predefined class**           | `ls [[:upper:]]*` (Uppercase files)   |

### Commonly Used Character Classes

- You need to remember that `[:upper:]` must be enclosed in another pair of square brackets `[]` to become a conditional expression.

| Character Class | Meaning                     | Matches                             |
| :-------------- | :-------------------------- | :---------------------------------- |
| `[[:alnum:]]`   | **Alphanumeric** characters | Any letter or digit (a-z, A-Z, 0-9) |
| `[[:alpha:]]`   | **Alphabetic** characters   | Any letter (a-z, A-Z)               |
| `[[:digit:]]`   | **Numerals**                | Any digit (0-9)                     |
| `[[:lower:]]`   | **Lowercase** letters       | Any small letter (a-z)              |
| `[[:upper:]]`   | **Uppercase** letters       | Any capital letter (A-Z)            |

- Example

```bash
# Find all files that start with a capital letter:
# Tìm tất cả các file bắt đầu bằng chữ cái viết hoa:
ls [[:upper:]]*

# Find files whose names end with at least one digit:
# Tìm các file có tên kết thúc bằng ít nhất một chữ số:
ls *[[:digit:]]

# Delete files whose names consist only of letters and numbers.
# Xóa các file có tên chỉ gồm các ký tự chữ và số
rm [[:alnum:]]*
```

### Pattern Examples

| Pattern                  | Matches                                                | Meaning                                                                 |
| :----------------------- | :----------------------------------------------------- | :---------------------------------------------------------------------- |
| `*`                      | All files                                              | Khớp với tất cả các file trong thư mục hiện tại.                        |
| `g*`                     | Any file beginning with **g**                          | Các file bắt đầu bằng chữ `g` (vd: `gmail`, `get_data.py`).             |
| `b*.txt`                 | Any file beginning with **b** and ending with **.txt** | File bắt đầu bằng `b`, sau đó là gì cũng được, kết thúc là `.txt`.      |
| `Data???`                | **Data** followed by exactly **3 characters**          | Khớp với `Data123`, `DataOld`, nhưng không khớp với `DataNewer`.        |
| `[abc]*`                 | Beginning with **a, b, or c**                          | Các file bắt đầu bằng một trong ba chữ cái `a`, `b`, hoặc `c`.          |
| `BACKUP.[0-9][0-9][0-9]` | **BACKUP.** followed by **3 numerals**                 | Khớp với các file backup có số thứ tự (vd: `BACKUP.001`, `BACKUP.999`). |
| `[[:upper:]]*`           | Beginning with an **uppercase letter**                 | Tất cả các file bắt đầu bằng chữ cái viết hoa.                          |
| `[![:digit:]]*`          | **Not** beginning with a **numeral**                   | Tất cả các file không bắt đầu bằng con số.                              |
| `*[[:lower:]123]`        | Ending with **lowercase** or **1, 2, 3**               | File kết thúc bằng một chữ cái thường hoặc một trong các số 1, 2, 3.    |

## Pitfalls of Globbing

### The Problem: File Names as Commands

- When you use a wildcard like `*`, Bash expands it into a list of every file in the directory before the command is executed. If a file in that directory happens to be named `-rf`, Bash will treat that filename as a command flag rather than a target file.
  - The Scenario: You have a file literally named `-rf`.

  - The Command: You run `rm *`.

  - The Result: Bash expands `*` to include `-rf`. The command effectively becomes `rm -rf [other files]`.

  - The Danger: This triggers a recursive, forced deletion. It will delete directories and subdirectories without asking for permission, potentially leading to permanent data loss.

- The Solution: Using `./*`
  - To prevent Bash from misinterpreting filenames as parameters, the lecture suggests a simple "best practice" adjustment to your syntax:
  - Instead of using `rm *`, use `rm ./*`
  - Why this works:
    - Explicit Pathing: By adding `./`, you are explicitly telling the shell that the expansion refers to a path in the current directory.
    - Neutralizing Flags: A file expanded as `./-rf` is seen by the system as a file path. Because it starts with a dot rather than a dash, the rm command will not interpret it as the "recursive/force" flag. It will simply try (and likely fail) to delete a file by name, leaving your directories safe.

## Standard streams: stdin, stdout, stderr

- The Three Standard Streams

| Stream Name     | File Descriptor | Purpose                                                             |
| --------------- | --------------- | ------------------------------------------------------------------- |
| Standard Input  | stdin (0)       | Data flowing into the program (usually from your keyboard).         |
| Standard Output | stdout (1)      | Normal data flowing out of the program (success messages, results). |
| Standard Error  | stderr (2)      | Error messages flowing out of the program (failure alerts).         |

### Redirecting Standard Output

- In Bash, you can redirect the output of a command away from the terminal and into a file using specific operators:

- The Overwrite Operator (`>`):
  - Usage: `command > file.txt`
  - Behavior: It takes the output of the command and writes it to the specified file. If the file doesn't exist, it creates it. If it does exist, it wipes the previous content and replaces it with the new output.

- The Append Operator (`>>`):
  - Usage: `command >> file.txt`

  - Behavior: Instead of overwriting, this adds the new output to the end of the existing file. This is ideal for logs or building a history of command results.

- You noticed a curious behavior: when a command fails (like trying to get the size of a non-existent file), the error message still prints to the screen instead of going into your file. Why this happens:
  - Bash uses different "channels" (file descriptors) for different types of output:
    - **Standard Output** (stdout): This is for successful program data. It is represented by the number 1.
    - **Standard Error** (stderr): This is specifically for error messages. It is represented by the number 2.
  - When you use `>` or `>>`, you are—by default—only redirecting stdout (1). The error messages on stderr (2) remain linked to your terminal screen.

### Why Redirection Sometimes "Fails"

- When you use the `>` or `>>` operators without a number, Bash assumes you are talking about **Stream 1 (stdout)**.Example `du -h output.txt`
  - The Success Case: When `du -h` finds your file, it sends the size to **Stream 1**. Your redirection captures it and puts it in the file.

  - The Error Case: When `du` can't find a file, it sends the "No such file" message to **Stream 2** (stderr).

  - The Result: Because your redirection was only listening to **Stream 1**, **Stream 2** remains "unplugged" and defaults to its original destination: your screen.

## Redirect Standard Error

### Why Redirect Standard Error?

- There are two primary reasons to redirect stderr:
  - To Silence Noise: If a program produces irrelevant error messages, you can redirect them to a "null" location so they don't clutter your terminal or interfere with scripts.

  - To Log for Later: If you run a high-output program (like a daily automated task), you might want to discard the successful output but save the errors into a file to review them later.

### Redirection Syntax

- Redirecting stdout (Stream 1):
  - Short version: `command > file.txt`

  - Verbose version: `command 1> file.txt`

- Redirecting stderr (Stream 2):
  - Captures errors only: `command 2> error.txt`

  - Appends errors to the file instead of overwriting `command 2>> error.txt`

- Combined Redirection:
  - Sends successes to one file and errors to another: `command > output.txt 2> error.txt`

  - Verbose version: `command 1> output.txt 2> error.txt`

## Redirect stderr to stdout

### Why Redirect stderr to stdout?

- Unified Logging: It allows you to store both normal program output and error messages in a single file without having to list the filename multiple times in your command.

- Piping: Standard Linux pipes (`|`) only pass **stdout** to the next command. If you want to filter or process error messages using a tool like grep, you must first redirect **stderr** into the **stdout** stream.

### The Syntax

```bash
command > out.txt 2>&1
```

- `> out.txt`: Redirects stdout to the file.

- `2>&1`: Redirects stderr to the same destination as stdout.

### Redirection is Sequential

- When you run a command, the shell doesn't look at all the redirections as one single instruction. Instead, it processes them **step-by-step** from left to right before the command even starts

#### Case 1: The Successful Redirect (`> file 2>&1`)

- In this scenario, the shell follows these steps:

- `> out.txt`: The shell sees this first. it points stdout (1) to the file **out.txt**.

- `2>&1`: Next, the shell sees this. It says "make stderr (2) point to wherever stdout (1) is pointing right now." Since stdout is already pointing to the file, stderr follows it there.

- Result: Both streams end up in the file

#### Case 2: The Failed Redirect (`2>&1 > out.txt`)

- When you swap the order, the logic breaks because of the timing:

- `2>&1`: The shell sees this first. At this exact moment, stdout (1) is still pointing to the terminal. So, the shell points stderr (2) to the terminal.

- `> out.txt`: Now the shell sees this. It moves stdout (1) to the file.

- The Conflict: You moved stdout, but you didn't move stderr! Stderr is still "stuck" pointing to the terminal because that's where stdout was when the mapping was made.

- Result: Errors hit your screen, while normal output goes to the file.

#### Summary

| Command               | Result  | Why                                                                |
| --------------------- | ------- | ------------------------------------------------------------------ |
| `command > file 2>&1` | Success | `1` (stdout) is redirected to file first; `2` (stderr) follows it. |
| `command 2>&1 > file` | Partial | `2` goes to terminal (old stdout); then `1` is redirected to file. |

## Disposing of Unwanted Output

- Sometimes “silence is golden” and we don’t want output from a command; we just want to throw it away. This applies particularly to error and status messages. The system provides a way to do this by redirecting output to a special file called `/dev/null`. This file is a system device often referred to as a bit bucket, which accepts input and does nothing with it. To suppress error messages from a command, we do this

```bash
ls -l /bin/usr 2> /dev/null

# Don't print error messages (stderr 2) to the terminal
```

## What about stdin

- By default, **stdin** is connected to your keyboard. When you run a command like `wc -l` (word count) or `cat` without specifying a file, the program doesn't finish; it waits for you to type.
  - Interactive Input: You type your data directly into the terminal.

  - Ending Input: To tell the program you are finished typing, you use **Ctrl + D**. This sends an "End of File" (EOF) signal, prompting the program to process what you wrote and exit.

## The Stdin Redirector (`<`)

- Just as we use `>` to push output into a file, we use `<` to pull data from a file and "pour" it into a command's input stream.

- Syntax: `command < file.txt`

- How it works: The shell opens the file and feeds its content into the command as if you were typing it manually.

## Chaining Concepts

- The true power of **stdin** is revealed when you combine it with **stdout** redirection. You can create a "pipeline" of data flow:

- Example: `cat < input.txt > output.txt`
  - The shell reads **input.txt**.

  - It feeds that text into `cat` via **stdin**.

  - cat outputs that text to **stdout**.

  - The shell redirects that **stdout** into **output.txt.**

## Pipes - Data processing through command chaining

### What is a Pipe?

- A pipe takes the **stdout** (Standard Output) of the command on its left and feeds it into the **stdin** (Standard Input) of the command on its right.

- Syntax: `command1 | command2 | command3`

- Visual: Think of it as a literal pipe where data flows from one "tank" (program) to the next

### Practical Examples:

- Counting Files `ls | wc -l`
  - `ls` lists the files.

  - The pipe (`|`) sends that list to `wc -l`.

  - `wc -l` counts the lines, effectively telling you how many files are in the folder.

- Filtering Errors `du file1 file2 2>&1 >/dev/null | wc -l`
  - You can redirect stderr to stdout (`2>&1`), then redirect the "original" stdout to `/dev/null`.
  - By piping the result to `wc -l`, you can count exactly how many errors occurred without seeing the successful output.

## Environment variables

### The Nature of Environment Variables

- OS-Level Feature: Environment variables exist at the operating system level, allowing them to work seamlessly across different programs and programming languages (Python, PHP, etc.).
- Process Inheritance: When a program is launched, the OS creates a copy of the current environment variables for that new process. Changes made within the program (e.g., in a Python script) do not affect the parent shell

```bash
# In bash shell

export CITY='SONDA VO DOI'
```

```bash
# In python code
import os

print(os.environ['CITY'])
# SONDA VO DOI

os.environ['CITY'] = '123'
print(os.environ['CITY'])
# 123
```

```bash
# in bash shell

echo "${CITY}"
# SONDA VO DOI'
```

- Temporary Variables: You can set a variable for a single command execution by prefixing the command with the variable assignment: `LOG_LEVEL=debug python3 app.py`. This changes the variable only for that specific run, leaving the shell environment untouched.

### Definition and Conventions

- **Purpose**: Environment variables store configuration settings that influence the behavior of the shell and the programs running within it.

- **Source**: Unlike "Bash variables" (which are local to the shell), environment variables are provided by the operating system.

- **Naming**: By convention, they are written in UPPERCASE to distinguish them from standard Bash variables.

### Viewing Variables

- To list all currently active environment variables, use the `env` or `printenv` command.

```bash
env

# SHELL=/bin/bash
# WSL_DISTRO_NAME=Ubuntu
# WT_SESSION=b4eaa57e-17d7-48a1-a4a8-9d38e174a2db
# NAME=DESKTOP-SMAT1GE
# PWD=/mnt/d/udemy/Mastering Linux The Comprehensive Guide
# LOGNAME=sonda
# HOME=/home/sonda
# LANG=C.UTF-8
```

- The `set` command will show both the shell and environment variables. The `set` builtin in bash

```bash
set
```

### Accessing Variables

- The most reliable syntax is: `echo "${VARIABLE_NAME}"`

- The Dollar Sign `$`: Tells Bash you are accessing a variable rather than printing literal text.

- Curly Braces `{ }`: These explicitly define where the variable name starts and ends. This prevents Bash from getting confused if you add text immediately after the variable (e.g., `${PATH}text` works, whereas `$PATHtext` would make Bash look for a non-existent variable named `PATHtext`).

- Double Quotes `" "`: These prevent "Shell Expansion." Without quotes, if a variable contains special characters (like `*`), Bash might try to rewrite or execute those characters before displaying the value. Quotes ensure you see the actual, raw value.

### `SHELL` variable

- `SHELL` stores the path to your default login shell—the one your operating system starts by default when you open a new terminal session

```bash
echo "${SHELL}"
# /bin/bash
```

- How to Change the Default Shell
  - Check Valid Shells: View the `cat /etc/shells` file to see the list of approved paths for shells on your system
  - Execute Change: Use the command `chsh -s /path/to/shell`
  - Apply Changes: You may need to restart your terminal or log out and back in for the change to take effect.

```bash
# Check Valid Shells
cat /etc/shells

# /etc/shells: valid login shells
# /bin/sh
# /usr/bin/sh
# /bin/bash
# /usr/bin/bash
# /bin/rbash
# /usr/bin/rbash
# /usr/bin/dash
# /usr/bin/tmux

# Execute Change
chsh -s /bin/bash
```

### `HOME` The Home Directory

- Purpose: Stores the absolute path to the current user's home directory.
- You can use `cd "${HOME}"` to jump user's home directory

#### Why Relying on $HOME is Often Safer

- While `~` is great for quick typing in a terminal, using the explicit variable `$HOME` is generally preferred in scripts and automation for three main reasons:

- Quotes Break the Tilde
  - The shell is very strict about where a tilde sits. If you wrap it in double quotes, it loses its power.
  - `ls "~/Desktop"` → Fails. The shell looks for a literal folder named `~`.
  - `ls "$HOME/Desktop"` → Succeeds. The variable expands inside the quotes.
- Pro-tip: Always quote your paths to handle spaces in folder names. Since you should be quoting anyway, `$HOME` is the natural choice.

### `PWD` & `OLDPWD` (The Path Tracking)

- `PWD` (Print Working Directory): Stores the path of your current directory.

- Note: While the command `pwd` and the variable `PWD` yield the same information, the command is a program that prints the data, while the variable is the data itself.

- `OLDPWD`: Stores the path of the previous directory you were in before your last cd command.

```bash
echo "${PWD}" - "${OLDPWD}"
```

- You can use `cd "${OLDPWD}"` to jump back to your previous location

### `USER` The Unix Username

- Purpose: Stores the current user's technical Unix username.
- Important Distinction: This variable refers to the Unix username (usually lowercase, no spaces), not the User Label (the "friendly" display name seen in OS settings)

```bash
echo "${USER}"
```

### `PS1` variable

- The `PS1` (Prompt String 1) variable defines the primary prompt displayed in your terminal before every command you type. While you can set it to a simple string, its real power lies in its escape sequences.

![PS1 variable](static/images/image_0003.png)

- Common Placeholders

| Sequence    | Description                                                                          |
| ----------- | ------------------------------------------------------------------------------------ |
| `\u`        | The username of the current user                                                     |
| `\h` / `\H` | The hostname (`\h` for short lowercase name, `\H` for full domain name)              |
| `\w` / `\W` | The current working directory (`\w` for full path, `\W` for just the current folder) |
| `\t` / `\@` | The time (`\t` for 24-hour HH:MM:SS, `\@` for 12-hour AM/PM format)                  |
| `\$`        | Displays `$` for normal users and `#` for the root user                              |

- Setting a Standard Prompt: `PS1="\u@\h:\w\$ "`
  - This gives you the "Who, Where, and What" of your current session at a single glance, saving you from running commands like `whoami` or `pwd` constantly

### Creating and Deleting Environment Variables

- Persistence: Changes made directly in the terminal are temporary and disappear when the session ends. Permanent changes require editing shell configuration files (like `.bashrc` or `.zshrc`)

#### Creating Variables - `export`

- To create a new environment variable, use the export command followed by the name and value.

- Syntax: `export VARIABLE_NAME='value'`

- Best Practice: Always use UPPERCASE for environment variables (e.g., CITY instead of city) to follow standard Unix conventions and avoid confusion.

- Quoting : Use single quotes `'` around the value to prevent Bash from performing "shell expansions" or misinterpreting special characters before the value is saved.

```bash
export CITY='new york'
```

- Crucial Note on Whitespace: In Bash, you cannot have spaces around the equals sign.
  - `export CITY='Paris'` is correct.
  - `export CITY = 'Paris`' will fail because Bash treats the first word as a command and the rest as arguments.

#### Modifying Variables

- Once a variable has been exported, you can overwrite its value without using the `export` command again.
- Syntax: `VARIABLE_NAME='New Value'`
- Crucial Note on Whitespace: In Bash, you cannot have spaces around the equals sign.
  - `CITY='Paris'` is correct.
  - `CITY = 'Paris'` will fail because Bash treats the first word as a command and the rest as arguments.

#### Deleting Variables - `unset`

- If you need to remove a variable from your environment (for cleanup or troubleshooting), use the `unset` command.

- Syntax: `unset VARIABLE_NAME`

- This effectively deletes the variable so it no longer appears when you run the `env` command.

### `PATH` environment variable

#### What is the `PATH` Variable?

- The `PATH` variable is a colon-separated list of directories that the shell searches through whenever you type a command. It is the mechanism that allows you to run programs (like `cat`, `ls`, or `grep`) from any location in the terminal without typing their full file path.

#### How It Works

- Sequential Search: When you execute a command, the shell searches the directories listed in `PATH` from left to right.

- The First Match Wins: The shell stops searching as soon as it finds an executable file with the matching name.

- Manual vs. Automatic:
  - Automatic: Typing `cat test.txt` relies on the shell finding `cat` within the `PATH` (e.g., in `/usr/bin/`).
  - Manual: You can bypass the PATH entirely by providing the absolute path to the executable (e.g., `/bin/cat test.txt`).

#### Modiffy `PATH` variable

- Why Modify the PATH? The `PATH` variable tells the shell which directories to search for executable files. We modify it to:
  - Simplify execution: Run custom scripts or downloaded binaries from any location without typing the full file path.
  - Organize software: Keep self-installed tools (like those from Homebrew on macOS or Anaconda for Python) in centralized, non-system directories.
  - Manage versions: Ensure the correct version of a program (e.g., a specific Python environment) is prioritized over the system default.
  - Persistence: Changes made directly in the terminal are temporary and disappear when the session ends. Permanent changes require editing shell configuration files (like `.bashrc` or `.zshrc`)
- Syntax: `PATH="${PATH}:<new_path>"`
  - Order Matters: Generally, keep system directories at the beginning and user-specific directories at the end, unless you specifically intend to override a system tool.
  - Efficiency: Avoid unnecessary duplication and keep the list of directories lean to maintain search performance.
  - Caution: Be careful when modifying PATH, as incorrect settings can prevent the system from finding essential commands, leading to "command not found" errors.
- Verification: You can use the `which` command (e.g., `which cat`) to see exactly which directory a specific program is being run from.

### Creating custom executable file

- Modify `PATH` variable

```bash
PATH="${PATH}:$(pwd)
```

- Creating an executable, it is best practice to omit the extension (e.g `.py` extension)

```bash
# This allows you to run it as a natural command (just hello_world)
# rather than a script (hello_world.py)
touch hello_world
```

- Inside the hello_world

```bash
#!/usr/bin/env python3

print('Hello the python world')
```

- Execution

```
hello_world

# Hello the python world
```

#### The Shebang - `#!`

- Since the shell doesn't know by default that a text file contains Python code, you must include a Shebang as the very first line of the file
- Syntax: `#!<path_to_interpreter> [parameter]`
  - Python script `#!/usr/bin/python3` or the better way `#!/usr/bin/env python3`
- How it works: This line tells the operating system to use the `env` utility to find the `python3` interpreter and use it to execute the rest of the file.
- Why use `env`? Using `/usr/bin/env python3` is more flexible than hardcoding a path like `/usr/bin/python3`, as it finds the version of Python currently active in your environment (important for tools like Anaconda or virtual environments).

### Storing custom shell configurations

- The Four Shell Modes
  - Interactive Login Shell
  - Interactive Non-Login Shell
  - Non-Interactive Non-Login Shell
  - Non-Interactive Login Shell

#### Interactive Login Shell

- What it is: When you log in directly (e.g., via SSH or a TTY terminal using Ctrl+Alt+F1).

- Behavior: It loads system-wide configs first, then looks for the first available file among `~/.bash_profile`, `~/.bash_login`, or `~/.profile`.

![Interactive Login Shell](static/images/image_0002.png)

#### Interactive Non-Login Shell:

- What it is: Opening a standard terminal window inside a GUI (like Ubuntu's desktop) or typing bash inside an existing shell.

- Behavior: It primarily loads the `~/.bashrc` file.
- How to custom shell configurations

```bash
nano ~/.bashrc

# Scroll to the bottom of the .bashrc file
# Add your environment variable at the end:
export CITY='SONDA VO DOI'
```

#### Non-Interactive Non-Login Shell

- What it is: When a shell script is executed. (e.g run command `bash script.sh`)

- Behavior: It doesn't load the standard startup files unless a specific environment variable `BASH_ENV` is set.

#### Non-Interactive Login Shell

- What it is: Very rare; used for specific remote command executions. (e.g run command `bash --login -c "whoami"`)

## Alias

### What is an Alias?

- An alias is a user-defined shortcut for a command. For example, instead of typing a long path or a complex command every time, you can define a short keyword to do the work for you.

- Syntax: `alias name='<command>'`

- Example: `alias gohome='cd ~'` allows you to simply type gohome to return to your home directory.

- Note on Quotes: Using quotes (e.g., `'cd ~'`) prevents Bash from expanding special characters (like the tilde) immediately, ensuring the command is interpreted correctly every time the alias is run.

### Viewing Alias

- To see them, enter the alias command without arguments

```bash
alias
```

### Managing Aliases

- View all aliases: Simply type `alias` to see a list of all shortcuts currently active in your session.

- Remove an alias: Use the command `unalias <name>`.

- Scope: By default, an alias is temporary. It only exists in the current terminal session. If you start a "sub-shell" (typing bash inside your terminal) or restart your computer, the alias will disappear.

### Making Aliases Permanent

- To ensure your shortcuts are available every time you open a terminal, you must add them to your shell's startup file:
  - Open your `~/.bashrc` file by `nano ~/.bashrc`.
  - Add the alias definition line to the bottom of file.
  - Save and exit. The next time you start a shell, the alias will be loaded automatically.

## Configure the Bash shell

### `shopt` vs `set`: Why both?

- The instructor clarifies the distinction between these two mechanisms:
  - `set` command: Used for options inherited from the original **shell** (sh). These are maintained for compatibility across different shell environments.
  - `shopt` command: Used for options that are specific to **Bash**. These features were developed later and are not part of the standard POSIX shell definition.

### `set` Command

- The `set` command uses a somewhat counter-intuitive syntax for toggling features
- Enable a feature: Use a minus sign `set -[letter]`
- Disable a feature: Use a plus sign `set +[letter]`
- More detail: https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html

#### Key Feature: X-Trace

- Syntax: `set -x`
- Purpose: It prints every command the shell executes internally to the terminal before running it.
- Use Case: Debugging complex commands, aliases, and expansions.
- Example:

```bash
set -x
# Running ls might reveal it is actually executing ls --color=auto.
ls
# ls --color=auto

# it shows how the shell translates shorthand like ~/Desktop into the full absolute path (e.g., /home/user/Desktop).
cd ~/Desktop
#  /home/user/Desktop
```

### `shopt` command

- Enable an option: Use `-s` (set) followed by the option name `shopt -s [option]`
- Disable an option: Use `-u` (unset) followed by the option name `shopt -u [option]`

#### Practical Examples

- `autocd` Allows you to change directories by simply typing the folder path without the `cd` command
- `cdspell` Automatically corrects minor spelling errors (typos) in directory names when using the cd command

## Command substitution

- What is Command Substitution?
  - Command substitution tells Bash to: Run a specific command. Capture its output (the text it prints). Place that text exactly where the substitution was written.

- Syntax: Use a dollar sign followed by parentheses: `command "<text> $(command)"`
  - You should almost always wrap your command substitution in double quotes `" "`
  - Without quotes: Bash might try to "help" you by splitting your output into separate words or interpreting special characters, which often ruins the formatting.
  - With quotes: Bash treats the entire output of the substituted command as a single block of text, preserving its structure.

- Example:

```bash
echo -e "Directory Listing:\n$(ls)"
echo "My path is $(pwd)"
echo "Home size: $(du -sh ~)"
echo "There are $(ls | wc -l) files here."
echo 'The size of my house directory is: '"$(du -sh ~)"
echo 'There'"'"'re '"$(ls | wc -l)"' files in the current directory'
```

## Style terminal line use `tput` and `infocmp` command

## Shell expansions

- **Shell Expansion** is a process where **Bash** "rewrites" or parses your command before it is actually executed.

### Filename expansion or Pathname Expansion

- More detail in [Wildcards (File name expansion - Globbing)](#wildcards-file-name-expansion---globbing)

### Tilde expansion - `~`

- The character `~` (tilde) acts as a pointer to your home directory
  - **The Mechanism**: By default, the shell replaces `~` with the value stored in the `HOME` environment variable.
  - **Variable Dependency**: If you change the value of the `HOME` variable (e.g., `HOME='/'`), the `~` character will then expand to that new path instead.
  - Current Working Directory `~+`: Using `~+` expands to the value of $PWD (your current working directory). This is a quick way to reference where you are currently located in the file system.

```bash
echo ~
echo ~+
```

### Variable expansion - `$`

- More detail in [Viewing Variables](#viewing-variables)

| Priority                   | Syntax          | Why use it? (Pros)                                                                                                                            | Risks (Cons)                                                                                                            |
| -------------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 1. Highest (Best Practice) | `"${VARIABLE}"` | Maximum Safety. Combines curly braces and double quotes. Prevents Word Splitting, File Expansion (globbing), and ambiguity when joining text. | None (slightly more typing).                                                                                            |
| 2. High                    | `"$VARIABLE"`   | Prevents Word Splitting. Ensures the variable content is treated as a single string even if it contains spaces or special characters.         | Can be ambiguous if you want to append text directly to the variable name (e.g., `"$HOMEpath"`).                        |
| 3. Medium                  | `${VARIABLE}`   | Defines Boundaries. Clearly tells Bash where the variable name ends. Essential for appending text (e.g., `${NAME}ing`).                       | Vulnerable to Word Splitting and Globbing if the variable value contains spaces or `*`.                                 |
| 4. Lowest                  | `$VARIABLE`     | Simple & Quick. Only safe if you are 100% sure the variable contains no spaces and you don't need to join it with other text.                 | High Risk. Can cause scripts to crash or delete the wrong files if the variable contains spaces or wildcard characters. |

### Shell Parameter Expansion

- How to manipulate strings directly during expansion using the `${}` syntax

| Feature        | Syntax                   | Description                                          | Example                                                |
| -------------- | ------------------------ | ---------------------------------------------------- | ------------------------------------------------------ |
| String Length  | `${#VAR}`                | Returns the length of the string (number of bytes).  | `echo "${#HOME}"`                                      |
| Substring      | `${VAR:offset:length}`   | Extracts a portion of the string starting at offset. | `export VAR="hello" → echo "${VAR:1:3}" → "ell"`       |
| Replacement    | `${VAR/search/replace}`  | Replaces the first occurrence of a pattern.          | `export VAR="hello" → echo "${VAR/l/LL}" → "heLLo"`    |
| Global Replace | `${VAR//search/replace}` | Replaces all occurrences of a pattern.               | `export VAR="hello" → echo "${VAR//l/LL}" → "heLLLLo"` |

### Arithmetic Expansion

- The shell allows arithmetic to be performed by expansion. This allows us to use the shell prompt as a calculator
- Syntax: `$((expression))`

| Operator | Description                                         |
| -------- | --------------------------------------------------- |
| +        | Addition                                            |
| -        | Subtraction                                         |
| \*       | Multiplication                                      |
| /        | Division (integer arithmetic, result is an integer) |
| %        | Modulo (remainder)                                  |
| \*\*     | Exponentiation                                      |

```bash
echo $((2 + 2))
# 4

echo $(($((5**2)) * 3))
# 75
```

### Word Splitting

#### What is Word Splitting?

- Word splitting is the process where Bash divides a command line into separate segments or "words."
  - The first word is treated as the command (the program to execute).
  - The subsequent words are treated as individual arguments or parameters passed to that program.

```bash
touch a.txt b.txt
# is split into three words, telling the touch program to create two distinct files
```

- If you have multiple spaces or tabs between words, Bash treats the entire sequence as a single delimiter.

```bash
touch  file1.txt      file2.txt

# still only creates two files, because the extra spaces are collapsed during the splitting process
```

#### The Role of IFS

- The splitting happens based on the Internal Field Separator (IFS) variable. By default, Bash looks for three specific characters to determine where one word ends and the next begins:
  - Space -> Hex: 20
  - Tab -> Hex: 09
  - Newline -> Hex: 0a

```bash
echo "${IFS}" | hexdump

# 0000000 0920 0a0a
# 0000004
```

#### Disabling Splitting with Quotes - `' '`

- To prevent Bash from splitting a string that contains spaces, you must use quoting. This is essential when dealing with file names or data that contain spaces.
- Both single (`'`) and double (`"`) quotes disable word splitting, though they behave differently regarding other expansions (which is a deeper topic for later)

```bash
# Without Quotes

touch a file.txt

# creates two files: a and file.txt.
```

```bash
# With Quotes

touch 'a file.txt'

# creates exactly one file named a file.txt
```

### No Quotes vs Single Quotes `''` vs Double Quotes `""`

- No quotes: All available shell expansions are being applied
- Single quotes - `''`: All expansions are disabled, word splitting is disabled
- Double quotes:
  - Disables most expansions, such as tilde expansion `~`, filename expansion `*`, word splitting,...
  - However certain expansions are still enabled: Variable and Arithmetic expansion and substitution command are still working

- The Three Levels of Quoting

| Quoting Style       | Variable Expansion ($) | File Expansion (\*) | Word Splitting | Use Case                                                                         |
| ------------------- | ---------------------- | ------------------- | -------------- | -------------------------------------------------------------------------------- |
| No Quotes           | Yes                    | Yes                 | Yes            | Use when you want Bash to fully process everything (risky with spaces).          |
| Double Quotes `""`  | Yes                    | No                  | No             | Use to keep variables intact while preventing files from being globbed or split. |
| Single Quotes `' '` | No                     | No                  | No             | Use for "literal" text where you want Bash to ignore everything inside.          |

- To visualize the difference, imagine we have a variable `DIR="/home/user/my docs"` and a file named `report.txt`.

| Command Style                      | Behavior ("The Shield")                                                                  | Resulting Action                                                                                                                                                                                                                                 |
| ---------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| No Quotes `cat $DIR/*.txt`         | No Shield. Everything is fair game.                                                      | 1. `$DIR` expands to `/home/user/my docs`.<br>2. Word Splitting breaks that into two paths because of the space.<br>3. `*.txt` expands to `report.txt`.<br>**Result:** `cat` tries to find `/home/user/my`, `docs`, and `report.txt` separately. |
| Double Quotes `cat "${DIR}/*.txt"` | Partial Shield. Protects against word splitting and globbing, but allows `$` expansions. | 1. `$DIR` expands to `/home/user/my docs`.<br>2. No Word Splitting happens.<br>3. No Globbing happens; `*.txt` stays literal.<br>**Result:** `cat` looks for one literal file named `/home/user/my docs/*.txt` (and fails).                      |
| Single Quotes `cat '$DIR/*.txt'`   | Full Shield. Everything inside is literal. No exceptions.                                | 1. No expansion, no splitting, no globbing.<br>**Result:** `cat` looks for a file literally named `$DIR/*.txt`.                                                                                                                                  |

### Shell expensions: Be careful!

- The process: Bash follows a strict order
  - First, the command is being expanded
  - Then, word splitting is applied
  - Quotes are being removed
  - Command is being executed

#### The Danger of "Accidental" Commands

- Example 1: Let's say we got a folder and the filename of the first file was echo

```
bash_caution/
├── echo # first file in bash_caution folder
├── f.txt
└── g.txt
```

```bash
ls .
# echo  f.txt  g.txt
*
# f.txt g.txt
```

#### Filenames as Flags (The "Minus" Problem)

- Example 2 : If you want to create a file which is literally named -al

```bash
touch -al

# touch: invalid option -- 'l'
# Try 'touch --help' for more information.

# solution
touch ./-al
```

- Example 3 : If you have a file literally named -al, running `ls *` expands to `ls -al`

```
bash_caution/
├── -al
├── echo
├── f.txt
└── g.txt
```

```bash
# problem
ls *

# -rwxrwxrwx 1 sonda sonda 0 Apr  3 16:28 echo
# -rwxrwxrwx 1 sonda sonda 0 Apr  3 16:29 f.txt
# -rwxrwxrwx 1 sonda sonda 0 Apr  3 16:29 g.txt

# solution

ls ./*

# ./-al  ./echo  ./f.txt  ./g.txt
```

More detail: [The Problem: File Names as Commands](#the-problem-file-names-as-commands)

#### The "Golden Rule" of Variables

- You must always wrap your variables in double quotes: `"$VAR"`.

```
# If a folder name contains a space (e.g a folder)
a folder/
├──
```

```bash
touch $PWD/a.txt

# touch: cannot touch 'Guide/bash_caution/a': No such file or directory
# touch: cannot touch 'folder/file.txt': No such file or directory

# the command above fails because PWD have a white space

echo "${PWD}"
# /mnt/d/udemy/Mastering Linux The Comprehensive Guide/bash_caution/a folder
# Bash will perform word splitting after expanding the variable. This turns one path into two separate arguments, leading to "No such file or directory" errors.

# the solution

touch "$PWD/file.txt"
# With Quotes: "$PWD/file.txt" ensures the entire path is treated as a single word, even if the path contains spaces.
```

#### Best practice

- Try to refer to filenames in the same directory as `./file.txt`
- And, for the quotes: Always use the quoting style that is as restrictive as possible
  - Prefer single quotes: `'hello world'`
  - If this is not possible, use double quotes:
    - `echo "hello ${USER}"`
    - `echo 'hello '"${USER}"`
- Use no quoting only if there's no ambiguity, or you want all expansions to be applied:
  - Example for no ambiguity:
    - `ls -al` (would be annoying: 'ls' '-al')
    - Here we want all expansions: `echo ./*.txt`

### Escaping

#### Handling Whitespace

- The default action of a space in Bash is word splitting (separating arguments). To treat a filename with spaces as a single argument, you have two choices:

- Backslash Escaping: Placing a `\` before the space (e.g., `A\ folder/`).
- Quoting: Wrapping the entire path in double quotes (e.g., `"A folder/"` or `'A folder/'`).

#### Printing Quotes

- If you want to print a literal double quote (`"`), you cannot simply type `echo "`. Bash will think you are starting a "quoting area" and wait for you to close it. Instead, you can:

- Escape it: `echo \"`

- Nest it: Place the double quote inside single quotes: `echo '"'`.
- Nest it: Place the single quote inside double quotes: `echo "'"`.

#### The "Single Quote" Exception

- Escaping is also a feature that "rewrites" `/` expands our command as well
- The single quotes `'` disable all "rewrites" `/` expansions
- Thus, also the backslash is disabled
- Problem

```bash
# this one does not print out a single single quote
echo '\''
```

- Solution

```bash
echo '123'"'"'456'
echo '123'\''456'

# Close the current single-quoted area: '
# Insert the single quote using a backslash: \' (outside of any quotes) or double quotes: "'"
# Re-open a new single-quoted area: '
```

#### The Conflict: Shell vs. Command (Escaped parentheses `()`)

- By default, the Bash shell treats parentheses as a signal to start a Subshell. This means any command inside `()` will run in a separate process environment
- Bash interpretation: `(command)` -> Run in subshell.
- Your intent: You want to pass the parentheses to the `find` command so it can group logic.
- If you don't use `\`, Bash will try to execute the contents of the parentheses itself, leading to a syntax error.
- How it works in find: 

```bash 
find . \( -name "*.py" -o -name "*.sh" \)
```

- Alternatives to Escaping: 

```bash
sudo find / -type f '(' -name "*.c" -o -name "*.sh" ')' > findfile
```

### Brace expansion

- Brace expansion is a powerful feature in Bash 4 used to generate arbitrary strings or sequences. It allows users to streamline repetitive tasks, such as creating multiple files or listing specific extensions, by wrapping comma-separated strings or ranges in curly braces `{}`

- String Lists: You can provide a comma-separated list within braces to generate specific variations of a string

```bash
echo data.{csv,txt}

# data.csv data.txt
```

- Sequence Generation: Brace expansion can automatically generate a range of characters or numbers using the `..` syntax

```bash
echo {a..z}.txt

# a.txt b.txt c.txt ... z.txt
```

- Syntax Rules and Limitations
  - No Spaces: There must be no unquoted spaces inside the braces.
  - No Quotes: The braces themselves must not be inside single or double quotes

```bash
echo "{a,b}" # incorrect
# {a,b}

echo "data".{csv,txt}
# data.csv data.txt
```

### Command substitution

- More detail [Command substitution](#command-substitution)

### Process Substitution

- Process substitution is a powerful feature that allows you to treat the output (or input) of a command as if it were a temporary file
- This is especially useful for commands that expect file arguments rather than standard input (pipes)

#### Output-to-Input Substitution

- Syntax: `<(command)`
- This is the most common form. Bash executes command, saves the output to a temporary named pipe (or a file in `/dev/fd/`), and replaces the expression with the path to that "file.

```bash
echo <(true)

# /dev/fd/63
```

- The Problem: Some tools, like diff, require two files to compare. Normally, you would have to save command outputs to disk first

```bash
ls folder1 > f1.txt
ls folder2 > f2.txt
diff f1.txt f2.txt
```

- The Solution:
  - Use process substitution to do it in one line without creating manual garbage files:
  - Bash automatically creates the temporary path (e.g., /dev/fd/63) and cleans it up immediately after the command finishes.

```bash
diff <(ls folder1) <(ls folder2)
```

- Another example

```bash
wc -l < <(ls)

# `<`: redirection input
# `<(ls)`: process substitution
```

#### Input-from-Output Substitution

- Syntax: `>(command)`
- This syntax is used when you want to send the output of a process to another command that acts as a destination, treating that command like a file you are writing into

```
echo "test" > >(cat)

# `>`: redirection output
# `>(cat)`: another command that acts as a destination
```

- Asynchronous Behavior: Because the command inside the parentheses runs in a subshell, it may finish slightly after the main command. This is why you might see your terminal prompt ($) appear before the output of the subshell is printed

## Choosing the Right Tool: Pipe vs. Substitutions

### Use Pipe `|`

- When: The next command is designed to read from Standard Input (STDIN) (e.g., grep, awk, sed, cat, sort).

- Pro Tip: This is the most standard and efficient method in Linux because it streams data directly between processes without creating temporary files.

### Use Process Substitution `<(command)`

- When: The next command requires a physical file path as an argument, or when you need to compare the outputs of two commands simultaneously.

- Example: `diff <(ls folder1) <(ls folder2)`

- Why: You cannot use a pipe here because diff requires two separate files to perform a comparison. Process Substitution "tricks" the command into thinking the output is a file.

### Use Command Substitution `$()`

- When: You want to save the output into a variable or embed the result directly into another command as a text string.

- Example: `echo "The number of files is: $(ls | wc -l)"`

- Why: This evaluates the command inside the parentheses first and then replaces the `$()` block with the resulting text.

| Feature   | Pipe (`                                                | `)                                                              | Process Substitution (`<( )`) |
| --------- | ------------------------------------------------------ | --------------------------------------------------------------- | ----------------------------- |
| Usage     | Passes stdout of one command to stdin of another.      | Passes a file path to a command.                                |
| Limit     | Only connects one command to the next.                 | Can provide multiple inputs to a single command (e.g., `diff`). |
| Variables | Sometimes runs in a subshell, making variables tricky. | Allows more complex redirection in scripts.                     |

# Bash Shell

## Shell autocompletion

- To make use of shell autocompletion, start typing a file or directory name and **press Tab**
- The shell will progressively narrow your choices, displaying possible matches below the line you’re typing on

## How to execute several commands

- The semicolon allows you to chain commands together so they run sequentially (one after the other).

- Syntax: `command1 ; command2 ; command3`

- Execution: The shell runs command1, waits for it to finish, then runs command2, and so on.

- Trailing Semicolon: You can put a semicolon at the very end of the line, but it is optional and usually omitted.

-Example: `echo -n "Hello " ; echo "World"`

## Ending a Terminal Session

- We can end a terminal session by closing the terminal emulator window, by entering the `exit` command at the shell prompt, or by pressing **ctrl-D**

```bash
exit
```

## Searching History

- At any time, we can view the contents of the command history list by doing the following:

```bash
history | less
```

- By default, bash stores the last 500 commands we have entered, though most modern distributions set this value to 1,000.


## Essential Terminal Keyboard Shortcuts


### Command Editing Shortcuts

| Shortcut | Function |
|---|---|
| Ctrl + A | Move to the beginning of the line |
| Ctrl + E | Move to the end of the line |
| Ctrl + W | Delete the previous word |
| Ctrl + U | Delete text before the cursor |
| Ctrl + Y | Restore deleted text |
| Ctrl + R | Search command history |
| Ctrl + L | Clear the terminal screen |

## Other

### The `echo` command

- The primary purpose of echo is to output text to the terminal.
- **Quotes**: In Bash, single quotes are used to wrap strings
- Working with Options
  - `-n` (No newline): By default, echo adds a line break at the end. Using `-n` prevents this, causing the terminal prompt to appear immediately after the output.

  - `-e` (Enable backslash escapes): This allows the command to interpret special characters like `\n` as an actual line break within the string.

  - Combining Options: You can use options separately (e.g., `-n -e`) or combine them into a single block (e.g., `-ne` or `-en`). The order usually does not matter for most Unix commands

```
echo -e 'This is my car\nThis is my car'

# This is my car
# This is my car

echo -en "Danh sách mua sắm:\n\t* Táo\n\t* Chuối\n"

# Danh sách mua sắm:
#     * Táo
#     * Chuối
```

| Escape Sequence | Meaning                                                                 |
|----------------|-------------------------------------------------------------------------|
| `\a`           | Bell (an alert that causes the computer to beep)                        |
| `\b`           | Backspace                                                               |
| `\n`           | Newline; on Unix-like systems, this produces a line feed                |
| `\r`           | Carriage return                                                         |
| `\t`           | Tab                                                                     |


### The `date` command

- Beyond just showing the current time, it is vital for calculating time differences, time zone conversions, and especially for dynamic file naming (like log and backup files) in Bash scripting.
- Syntax: `date [OPTION]... [+FORMAT]`

#### Common Format Placeholders

- Crucial Note: When customizing the output format, you must start the format string with a plus sign `+`

| Format | Description | Example Output |
|--------|-------------|----------------|
| `%Y` | Year (4 digits) | `2026` |
| `%m` | Month (01–12) | `07` |
| `%d` | Day of the month (01–31) | `08` |
| `%H` | Hour (00–23) | `17` |
| `%M` | Minute (00–59) | `22` |
| `%S` | Second (00–60) | `48` |
| `%A` | Full weekday name | `Wednesday` |
| `%s` | Unix timestamp (seconds since 1970-01-01) | `1783506168` |

#### Adding/Subtracting Time from a Specific Date 

- Units: sec, second, min, minute, hour, day, week, month, year, fortnight (2 weeks).
- Time directions: ago, next, last or alternative way is `+` and `-`

| Use Case | Command Syntax | Example Command | Expected Output |
|----------|----------------|-----------------|-----------------|
| Add days to Date A | `date -d "YYYY-MM-DD +X days"` | `date -d "2026-05-10 +7 days"` | `Sun May 17 00:00:00 2026` |
| Subtract days from Date A | `date -d "YYYY-MM-DD -X days"` | `date -d "2026-05-10 -7 days"` | `Sun May 3 00:00:00 2026` |
| Add months to Date A | `date -d "YYYY-MM-DD +X months"` | `date -d "2026-05-10 +2 months"` | `Fri Jul 10 00:00:00 2026` |
| Complex date arithmetic | `date -d "YYYY-MM-DD +X weeks -Y days"` | `date -d "2026-05-10 +2 weeks -3 days"` | `Thu May 21 00:00:00 2026` |
| Date A including time | `date -d "YYYY-MM-DD HH:MM:SS +X days"` | `date -d "2026-05-10 14:30:00 +7 days"` | `Sun May 17 14:30:00 2026` |

#### Practical Problems & Solutions

- Problem 1: Standardizing Date/Time Formats (YYYY-MM-DD)

```bash
# Print just the date
date +"%Y-%m-%d"
# Output: 2026-07-08

# Print date with full time
date +"%Y-%m-%d %H:%M:%S"
# Output: 2026-07-08 17:22:48
```

- Problem 2: Time Travel (Past / Future Calculations)

```bash
date -d "2026-07-07 +1 days" +"%Y-%m-%d"

# Get yesterday's date
date -d "yesterday"

# Get next week's date
date -d "next week"

# Calculate exactly 2 months and 3 days ago
date -d "2 months ago 3 days ago"

# Format tomorrow's date directly
date -d "tomorrow" +"%Y-%m-%d"
```

- Problem 3: Finding the Weekday of a Specific Historical Date
  - If you want to know what day of the week a historical event occurred, pass that date (format `YYYY-MM-DD`) into the `-d` flag and request %A.

```bash
date -d "1945-09-02" +"%A"
# Output: Sunday
```

- Problem 4: Working with Unix Timestamps

```bash
# Get the current Unix timestamp
date +%s

# Convert a specific timestamp back to human-readable format (use the @ prefix)
date -d @1783506168 +"%Y-%m-%d %H:%M:%S"
```

## Basic file operations

### The `pwd` command

- `pwd` (Print Working Directory): Use this command to display the full path of your current location.

```bash
pwd
# home/sonda
```

### The `cd` command

- The `cd` command is used to move between folders. You can navigate using different types of paths:

- Linux/Unix Structure: There are no drive letters (like C:). Everything starts from the root folder (`/`).

- Home Directory: Represented by the tilde (`~`)` symbol, this is your user-specific folder (e.g., /home/username or /Users/username on macOS)

- Navigation Methods

| Command                | Result                                                                        |
| :--------------------- | :---------------------------------------------------------------------------- |
| **`pwd`**              | **Print Working Directory**: Displays the full path of the current directory. |
| **`cd [folder]`**      | Moves into a subfolder of your current directory (e.g., `cd Desktop`).        |
| **`cd /`**             | Moves to the **Root** directory (the base of the entire system).              |
| **`cd ..`**            | Moves up one level to the **Parent** directory.                               |
| **`cd ../..`**         | Moves up two levels.                                                          |
| **`cd ~`** or **`cd`** | Returns you instantly to your **Home** directory.                             |
| **`cd -`**             | Moves back to the previous directory you were in.                             |

- Pro-Tips for Efficiency
  - Tab Autocomplete: Type the first few letters of a folder name and press Tab. The shell will automatically complete the name for you, saving time and preventing typos.

- Example absolute path

```bash
[me@linuxbox usr]$ pwd
/# usr

[me@linuxbox usr]$ cd /usr/bin
[me@linuxbox bin]$ pwd
# /usr/bin
```

- Example relative path

```bash
[me@linuxbox usr]$ pwd
/# usr

[me@linuxbox usr]$ cd ./bin
[me@linuxbox bin]$ pwd
# /usr/bin
```


### Listing files - The `ls` Command

- The `ls` command shows the contents of your current working directory.
- Context: By default, it operates on your Present Working Directory (PWD), but it can be pointed at any path.
- Syntax: `ls [option] [file path]`

- Command Options (Flags)

| Command                | Description                                                         |
| :--------------------- | :------------------------------------------------------------------ |
| **`ls`**               | List files/folders in the current directory.                        |
| **`ls -a`**            | List **all** files (including hidden files starting with `.`).      |
| **`ls -t`**            | The -t option sorts files by their modification time,  showing the newest first|
| **`ls -r`**            | **Reverse** the sorting order.                                      |
| **`ls -rt`**           | Sort by time in reverse (useful to see newest files at the bottom). |
| **`ls [path]`**        | List contents of a **specific folder** (e.g., `ls /etc`).           |
| **`ls --color=never`** | Disable colorized output.                                           |
| **`ls -l`**            | Display results in long format (metadata)                                     |
| **`ls -h`**            | the -h option shows the size of the file in a human-readable format, with the size in kilobytes or megabytes rather than bytes.|
| **`ls -R`**            |The -R option shows the contents of the current or specified directory in recursive mode.|
| **`ls –S`**            |The -S option sorts the files by their size, with the largest file first.|
| **`ls -l --time-style=TIME_STYLE`**|The TIME_STYLE argument can be full-iso, long-iso, iso, locale|
| **`ls -F`**            |Display file type|
| **`ls -d`**            |list directories themselves, not their contents|

- Directory Arguments
  - You can provide a specific path as an argument to see what is inside a different folder without leaving your current location.

```bash
# will list everything in the root directory while you stay in your home folder

ls ~
```

- Combined Flags: `ls -la` is a very common shortcut to see all files in a detailed list format.

```bash
ls -la

# drwxr-xr-x  2 user user  4096 Mar 10 10:00 Desktop
# -rw-r--r--  1 user user   220 Mar 10 09:00 .bashrc
```

- Display full time (ISO format)
```bash
ls -l --time-style=full-iso
# -rw-rw-r-- 1 sonda sonda 0 2026-05-03 17:35:30.000000000 +0700 sonda.txt
```

- Display file type: `/` Directory, `*` Executable, `|` Named pipe, `=` Socket, `@` Symbolic link
```bash
ls -F /etc/
```

![Display file type](static/images/image_0037.png)


- Linux `ls -l` Output Breakdown

| Component                   | Example        | Description                                                                                                                                                                                                |
| :-------------------------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **File Type & Permissions** | `drwxr-xr-x`   | The first character indicates the type (`d` for directory, `-` for regular file). The next 9 characters represent permissions for **Owner**, **Group**, and **Others** ($r$=read, $w$=write, $x$=execute). |
| **Hard Links**              | `2`            | The number of hard links pointing to the file or directory.                                                                                                                                                |
| **Owner**                   | `user`         | The username of the account that owns the file.                                                                                                                                                            |
| **Group**                   | `user`         | The name of the group that has specific permissions for this file.                                                                                                                                         |
| **Size**                    | `4096`         | The file size in bytes. (Tip: Use `ls -lh` to see this in "human-readable" format like KB or MB).                                                                                                          |
| **Timestamp**               | `Mar 10 10:00` | The date and time the file was last modified.                                                                                                                                                              |
| **Name**                    | `Desktop`      | The actual name of the file or directory.                                                                                                                                                                  |
- Pro Tip: Instead of using `cd` to check if a move worked, use `ls [folder_name]` to peek into a directory without leaving your current one.

### Create files - The `touch` command

- While commonly used to create new files, its primary technical purpose is different.

- Primary Use: To create an empty file (or multiple files) quickly.

- Example:

```bash
# creates two empty files simultaneously.
touch file1 file2
```

- Technical Function: It modifies the timestamp of a file.
  - If the file does not exist, touch creates it.

  - If the file already exists, touch updates its "last modified" timestamp to the current time without changing the file's content.

- Change Only the Access Time The `-a` or `--time=atime` option causes touch to change the access time alone, not the modification time.
- Change Only the Modification Time The `-m` or `--time=mtime` option causes touch to change the modification time alone, not the access time.
- Do Not Create File If you don’t want touch to create any files that don’t already exist, pass it the `-c` or `--no-create` option.
- Set the Time as Specified The `-t timestamp` option sets the time to the value specified by timestamp. This value is given in the form `-t [[CC]YY]MMDDhhmm[.ss]`
  - MM is the month
  - DD is the day
  - hh is the hour (on a 24-hour clock), 
  - mm is the minute 
  - [CC]YY is the year (such as 2012 or 12, which are equivalent)
  - ss is the second

```bash
touch -t 202605031735.30 sonda.txt
```

### Creating directories - The `mkdir` Command

- This command stands for "make directory."

- Purpose: To create a new folder (directory).

- Example:

```bash
# creates a folder named "ready" in the current location.
mkdir ready
```

- If you want to create more directories and sub-directories at once, you will need to use the `-p` option (p from the parent)
```bash
mkdir -p sonda/reports/months
```

![create more directories and sub-directories at once](static/images/image_0038.png)

- Distinguishing Files vs. Folders: `*` In a standard terminal, they might look identical in plain text.
  - Colors: You can use `ls --color` to visually differentiate them (folders are typically blue, while files are white/grey). Most modern terminals support this by default.

### Moving and renaming files - The `mv` Command

- The `mv` command is versatile because it handles both moving and renaming in a single utility.

- Moving a File: To move a file into a folder, use `mv [filename] [destination_folder]`.

- Example:

```bash
mv ann.txt ready/
```

- Renaming a File: To rename a file, "move" it to a new name in the same location.

- Example:

```bash
mv max.txt maximilian.txt
```

- Move and Rename at Once: You can change both the location and the name simultaneously.

Example:

```bash
mv maximilian.txt ready/max.txt
```

### Copying and moving files - The `cp` Command

- The cp command creates duplicates of files or directories.

- Copying a File: Use `cp [source] [destination]`.

- Example:

```bash
cp laura.txt laura_backup.txt
cp laura.txt ./ready # cp laura.txt ready
```

- Copying to a Folder: You can copy a file into a different directory while optionally giving it a new name.

- Example:

```bash
cp laura.txt ready/lauren.txt
```

- Copying Directories (-R): By default, cp cannot copy folders. To copy a folder and all its contents, you must use the recursive flag: -R.

- Example:

```bash
cp -R ready ready_backup
```

- `cp -a`: The `-a` option copies an entire directory hierarchy in recursive mode by preserving
all the attributes and links
- `cp -r`: This option is similar to `-a`, but it does not preserve attributes, only symbolic links

| Use Case               | Recommended Command | Why?                                                                 |
|------------------------|--------------------|----------------------------------------------------------------------|
| Simple Copying         | cp -r              | Best for everyday tasks where you just need the files and don't care about original timestamps or permissions. |
| System Administration  | cp -a              | Essential for backups. It preserves the exact state of the directory, including hidden attributes. |
| Moving to Production   | cp -a              | Ensures that execution permissions and ownership remain intact so the application runs correctly. |
| Cross-Platform Scripts | cp -R              | More reliable for scripts that need to run on different Unix-like systems (Solaris, BSD, Linux) due to POSIX standards. |
| Copying Symlink        | cp -a              | Prevents the command from following links and copying the actual large data; it just copies the "shortcut" itself. |

### Deleting files - The `rm` Command

- The `rm` command is the standard way to delete files, but it comes with a major warning.

- Deleting Files: Use `rm [option] filename` or list multiple files to delete them at once.

- Example:

```bash
rm ann.txt eva.txt
```

- ⚠️ The Danger Zone: Unlike clicking "Delete" in a graphic interface, `rm` does not send files to a Trash or Bin. They are permanently deleted immediately.

- Deleting Directories (-r): To delete a folder and everything inside it, you must use the recursive flag -r (or -R).

- Example:

```bash
rm -r ready_backup/
```

- `rm -i`: This option enables interactive mode by asking you for acceptance before deleting

```bash
rm -i output.txt

# rm: remove regular file 'output.txt'?
```

- `rm -f` : The `-f` option deletes the file by force, without any interaction from the user

### Deleting directories - The `rmdir` Command

- Because rm -r is so powerful and risky, rmdir serves as a "safety first" alternative.

- Usage: `rmdir [folder_name]`

- The Safety Catch: This command only works if the directory is completely empty. If there is even one file inside, Bash will block the command and give you an error.

- Hidden Files: A folder might look empty in your file explorer but still fail to delete via rmdir. This is often due to hidden files (files starting with a dot, like .DS_Store or .thumbs.db). To see these, use ls -a.

- You must delete the hidden files first before rmdir will work.

### Disk Usage (`du` command)

- The `du` command tells you how much space a file or directory actually occupies on your storage.

- Behavior and Summaries:
  - Running `du` by itself shows the size of every item in the current directory - Example: `du`.
  - `du filename.txt` shows the size of a specific file.
  - `-s`: Provides a total summary of a directory rather than listing every subfolder.
  - To avoid confusion over block sizes, use the `-h` flag. 
    - This forces the output into a "Human Readable" format (e.g., 168K, 10M, 2G)


### Read file Command (`cat`,`head`, `tail`)

#### The `cat` Command

- The most basic way to view a file is cat (concatenate). It prints the entire content of a file directly into the terminal.

- Usage: `cat filename.txt`

- Pro Tip: You can use globbing (e.g., `cat *.txt`) to output multiple files at once.

- The "Binary" Warning: Avoid using `cat` on binary files (like JPEGs). This outputs gibberish and can send "special commands" to your terminal that may break its behavior, requiring a restart.

#### `head` and `tail` Commands


| Command | Function | Default | Customization / Common Pipelines | Example |
|---------|----------|---------|----------------------------------|---------|
| `head` | Displays the beginning of a file. | First 10 lines | `head -n [number] file.txt` | `head -n 20 file.txt` |
| `tail` | Displays the end of a file. | Last 10 lines | `tail -n [number] file.txt` | `tail -n 20 file.txt` |
| `tail -f` | Monitors a file in real time (essential for live server logs). | Continuous | Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to stop monitoring. | `tail -f /var/log/nginx/access.log` |
| `head \| tail` | Extracts specific lines from the middle of a file (e.g., lines 11–20). | N/A | Pipe `head` into `tail` to isolate a line range. | `head -n 20 file.txt \| tail -n 10` |
| `tail -n +[num]` | Skips the first **N - 1** lines and displays the rest of the file. | N/A | Starts output from the specified line number. | `tail -n +11 file.txt` *(Displays from line 11 to the end.)* |
| `tail -f \| grep` | Filters live log streams by specific keywords in real time. | N/A | Useful for monitoring only matching log entries. | `tail -f app.log \| grep "ERROR"` |
| `tail -f \| awk` / `cut` | Monitors live logs while extracting only specific columns or fields. | N/A | Use `awk` for column-based parsing or `cut` for delimiter-based extraction. | `tail -f access.log \| awk '{print $7}'` *(Streams only the 7th column, such as request URLs in Nginx logs.)* |

#### The `less` command

- The `less` command is a powerful tool for viewing large files (like books or log files) in the terminal without loading the entire file into memory at once, which avoids the performance issues common with the `cat `command.

- Key Navigation and Features
  - Basic Movement: Use the arrow keys to scroll line-by-line.
  - Paging: Press **F** to move forward a full page and **B** to move backward a full page.
  - Jumping to Content: You can navigate to a specific part of the file by typing a percentage (e.g., **50p**) to jump to the middle of the document.
  - Status Information: Pressing the equals sign `=` displays information about your current position in the file.
  - Line Numbers: Typing `-N` (uppercase) and pressing Enter toggles the display of row numbers for better orientation.

- Searching and Exiting
  - Use `/` followed by a keyword for a forward search (from your current position down).
  - Use `?` followed by a keyword for a backward search (from your current position up).

- Quitting: Simply press the `Q` key to exit the program and return to the command promp

#### The Word Count Program (`wc` command)

- The `wc` command provides information about the internal structure of a file. By default, running wc filename.txt outputs three values: line count, word count, and byte count.

- Key Flags:
  - `-l`: Counts only the lines (the most common use case).

  - `-w`: Counts only the words.

  - `-c`: Counts the bytes. (Note: Historically "c" stood for "character" when 1 character equaled 1 byte, a naming convention that remains today.)

- Example: `wc filename.txt`


## Commands for file properties

### The `stat` command

- The stat command gives you more information about the name, size, number of blocks, type of file, inode, number of links, permissions, UID and GID, and atime, mtime, and ctime

![stat command](static/images/image_0019.png)

## Commands for locating files

### The `which` command

- This command locates an executable file (program or command) in the shell’s search path

```bash
which python3
# /usr/bin/python3
```

- `which` works only for executable programs, not builtins or aliases that are substitutes for actual executable programs. When we try to use which on a shell builtin—for example, cd—we either get no response or get an error message

```bash
which cd
# no response
```

### The `find` Command

- The `find` program searches **a given directory (and its subdirectories)** for files based on a variety of attributes
- Unlike basic bash globbing (using wildcards like `*`), find allows for highly specific search queries based on file attributes
- The basic syntax requires the command followed by the starting path: `find [path]`
  - Performance Note: Searching large directories (like the root directory) can take a long time. You can terminate a hanging or long-running process by pressing **Ctrl + C**.


#### Operators

- For example, what if we needed to determine whether all the files and subdirectories in a directory had secure permissions? We would look for all the files with permissions that are not 0600 and the directories with permissions that are not 0700. Fortunately, find provides a way to combine tests using logical operators to create more complex logical relationships. To express the aforementioned test, we could do this

```bash
find ~ \( -type f -not -perm 0600 \) -or \( -type d -not -perm 0700 \)
```

- Explain example above

| Component         | Description                                                                                                                      |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `find ~`          | Starts the search from the current user's Home directory.                                                                        |
| `\( ... \)`       | Escaped parentheses used to group conditions together (similar to mathematical grouping) so that the logic is applied correctly. |
| `-type f`         | Filters the search to include only regular files.                                                                                |
| `-not -perm 0600` | Finds files that **do NOT** have `0600` permissions (Owner: Read/Write; Group/Others: None).                                     |
| `-or`             | Logical OR operator: returns results if either the file condition group **OR** the directory condition group is met.             |
| `-type d`         | Filters the search to include only directories.                                                                                  |
| `-not -perm 0700` | Finds directories that **do NOT** have `0700` permissions (Owner: Full Access; Group/Others: None).                              |

- Logical Operators

| Operator | Description                                                                                                                                                                                                                                                                       |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-and`   | Match if the tests on both sides of the operator are true. When no operator is specified, `-and` is implied by default. This can be shortened to `-a `                                                                                                                            |
| `-or`    | Match if a test on either side of the operator is true. This can be shortened to `-o`                                                                                                                                                                                             |
| `-not`   | Match if the test following the operator is false. This can be abbreviated with an exclamation point `!`                                                                                                                                                                          |
| `( )`    | Group tests and operators together to form larger expressions. This controls the precedence of logical evaluations. By default, `find` evaluates expressions from left to right. Parentheses often need to be escaped (`\(` `\)`) because they have special meaning to the shell. |

- Let’s say that we have two expressions separated by a logical operator.In all cases, expr1 will always be performed; however, the operator will determine whether expr2 is performed

```bash
expr1 -operator expr2
```

| Result of `expr1` | Operator | `expr2` is...    |
| ----------------- | -------- | ---------------- |
| True              | `-and`   | Always performed |
| False             | `-and`   | Never performed  |
| True              | `-or`    | Never performed  |
| False             | `-or`    | Always performed |

- When no operator is specified, `-and` is implied by default
```bash
# -type f and -not -perm 0600 to -type f -not -perm 0600
# -type d and -not -perm 0700 to -type d -not -perm 0700

find ~ \( -type f -not -perm 0600 \) -or \( -type d -not -perm 0700 \)
```

#### Predefined Actions

- Having a list of results from our `find` command is useful, but what we really want to do is act on the items on the list. Fortunately, find allows actions to be performed based on the search results.

| Action  | Description                                                                                                                   | Example Command                          |
| ------- | ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| -delete | Delete the currently matching file.                                                                                           | `find . -name "*.tmp" -delete`           |
| -ls     | Perform the equivalent of `ls -dils` on the matching file. Output is sent to standard output.                                 | `find . -type f -ls`                     |
| -print  | Output the full pathname of the matching file to standard output. This is the default action if no other action is specified. | `find . -name "*.txt" -print`            |
| -quit   | Quit immediately once a match has been made.                                                                                  | `find / -name "config.php" -print -quit` |

#### User-Defined Actions

- In addition to the predefined actions, we can also invoke arbitrary commands. The traditional way of doing this is with the `-exec` action
- Syntax: `find filepath -exec command '{}' ';'` or `find filepath -exec command \{\} \;`
  - `{}` is a symbolic representation of the current pathnames of the search results
  - The semicolon is a required delimiter indicating the end of the command
  - Again, because the brace and semicolon characters have special meaning to the shell, they must be quoted or escaped

```bash
find ~ -type f -name "123.*"
# /home/sonda/Desktop/CompanyShare/123.txt

find ~ -type f -name "123.*" -exec cp '{}' '{}'.copy ';'
# or find ~ -type f -name "123.*" -exec cp \{\} \{\}.copy \;
# {} is /home/sonda/Desktop/CompanyShare/123.txt
```

- Improving Efficiency: When the -exec action is used, it launches a new instance of the specified command each time a matching file is found. There are times when we might prefer to combine all of the search results and launch a single instance of the command. For example, rather than executing the commands like this:

```bash
ls -l file1
ls -l file2
```

- We may prefer to execute them this way:

```bash
ls -l file1 file2
```

- This causes the command to be executed only one time rather than multiple times. There are two ways we can do this: the traditional way, using the external command `xargs`, and the alternate way, using a new feature in `find` itself. We’ll talk about the alternate way first
- By changing the trailing semicolon character to a plus sign, we activate the capability of find to combine the results of the search into an argument list for a single execution of the desired command. Returning to our example, this will execute ls each time a matching file is found

```bash
find ~ -type f -name 'foo*' -exec ls -l '{}' ';'
```

- By changing the command to the following:
```bash
find ~ -type f -name 'foo*' -exec ls -l '{}' +
```

#### xargs

- The xargs command performs an interesting function. It accepts input from standard input and converts it into an argument list for a specified command. With our example, we would use it like this:

```bash
find ~ -type f -name 'foo*' -print | xargs ls -l

find ~ -type f -name 'foo*' -print | xargs cp -t /path/to/destination/
```

#### Find file types

- Syntax: `find filepath  -type file_type_option`

| File Type | Description                   | Example Command     |
| --------- | ----------------------------- | ------------------- |
| b         | Block special device file     | `find /dev -type b` |
| c         | Character special device file | `find /dev -type c` |
| d         | Directory                     | `find . -type d`    |
| f         | Regular file                  | `find . -type f`    |
| l         | Symbolic link                 | `find . -type l`    |

```bash
find ./Desktop/CompanyShare/ -type d

# ./Desktop/CompanyShare/
# ./Desktop/CompanyShare/Purchasing
# ./Desktop/CompanyShare/Purchasing/01 - January
# ./Desktop/CompanyShare/Purchasing/03 - March
# ./Desktop/CompanyShare/Purchasing/02 - February
# ./Desktop/CompanyShare/Sales
# ./Desktop/CompanyShare/Sales/01 - January
# ./Desktop/CompanyShare/Sales/03 - March
# ./Desktop/CompanyShare/Sales/02 - February
# ./Desktop/CompanyShare/sonda
# ./Desktop/CompanyShare/sonda/reports
# ./Desktop/CompanyShare/sonda/reports/months
```

- Find all the empty files and empty directories:

```bash
sudo find / -type f -empty
sudo find / -type d -empty
```

#### Search by filename

```bash
find ~ -type f -name "*.JPG" -size +1M
```

- In this example
  - We add the `-name` test followed by the wildcard pattern - For morde detail: [Wildcards (File name expansion - Globbing)](#wildcards-file-name-expansion---globbing)
  - Notice how we enclose it in quotes to prevent pathname expansion by the shell
  - We add the `-size` test followed by the string `+1M`. The leading plus `+` sign indicates that we are looking for files larger than the specified number. A leading minus `-` sign would change the meaning of the string to be smaller than the specified number. Using no sign means **“match the value exactly”**. The trailing letter `M` indicates that the unit of measurement is megabytes

- Find, inside the root directory, all the files that have the e100 string in the name and print them to the standard output:

```bash
sudo find / -name e100 -print
```

- Find, inside the root directory, all the files that have the file string in their name and are of type file, and print the results to the standard output:

```bash
sudo find / -name file -type f -print
```
- Find all the files that have the print string in their name, by looking only inside the `/opt`, `/usr`, and `/var` directories:

```bash
sudo find /opt /usr /var -name print -type f -print
```

- Find all the files in the root directory that have the .conf extension: 

```bash
sudo find / type f -name "*.conf"
```

- Find all the files in the root directory that have the file string in their name and no extension:

```bash
sudo find / -type f -name "file*.*"
```

- Find, in the root directory, all the files with the following extensions: .c, .sh, and .py, and
add the list to a file named findfile
```bash
sudo find / -type f \( -name "*.c" -o -name "*.sh" -o -name "*.py" \) > findfile
```

- Find, in the root directory, all the files with the .c extension, sort them, and add them to a file:
```bash
sudo find / -type f -name "*.c" -print | sort > findfile2
```

#### Find Permission Mode

- `-perm mode`: File's permission bits are exactly mode (octal or symbolic).  Since an exact match is required, if you  want  to  use  this form  for  symbolic  modes,  you may have to specify a rather complex mode string.  
  - Octal mode: `0777`
  - Symbolic mode: `o` other,`u` user,`g` group,`a` other + user + group
  - For example -perm g=w will only match files which have mode 0020 (that is, ones for which group write permission is the only permission set).  
  - It is more  likely that  you  will want to use the `/` or `-` forms, for example -perm -g=w, which matches any file with group write permission.
- `-perm -mode`: All of the permission bits mode are set for the file. It can have more permissions, but it cannot have less. Symbolic modes are accepted this form, and this  is  usually the way in which  you would want to use them. 
- `-perm /mode`: Any of the permission bits mode are set for the file. 
- `-perm +mode`: Any of the specified permission bits are set. This is no longer supported (and has been deprecated since 2005).  Use `-perm /mode` instead.

| File Name             | Actual Permissions | Matches `-perm -220` `(_w_-_w_-___)` (AND)                        | Matches `-perm /220 (_w_-_w_-___)` (OR)                         |
| --------------------- | ------------------ | ------------------------------------------------- | ------------------------------------------------- |
| `file_all.txt`        | `777 (rwx-rwx-rwx)`              | ✓ (Both user and group write permissions are set) | ✓ (Both user and group write permissions are set) |
| `file_user_group.txt` | `220 (_w_-_w_-___)`              | ✓ (Both user and group write permissions are set) | ✓ (Both user and group write permissions are set) |
| `file_user_only.txt`  | `200 (_w_-___-___)`              | ✗ (Missing group write permission)                | ✓ (User write permission is sufficient)           |
| `file_read_only.txt`  | `444 (r__-r__-r__)`              | ✗ (No write permissions)                          | ✗ (No write permissions)                          |


- Find all the files in the root directory, with the permission set to 0664:
```bash
sudo find / -type f -perm 0664
```
- Find all the files in the root directory that are read-only (have read-only permission) for their owner:
```bash
sudo find / -type f -perm /u=r
```
- Find all the files in the root directory that are executable:
```bash
sudo find / -type f -perm /a=x
```

#### Search by Group 
- The `-gid` GID expression searches for fi les whose group ID (GID) is set to GID. 
- The `-group` name option locates fi les whose group name is name. The former can be handy if the GID has been orphaned and has no name, but the latter is generally easier
to use.

```bash
find ~/Desktop/ -group 'sonda'
```

#### Search by User ID 

- The -uid UID expression searches for fi les owned by the user whose user ID (UID) is UID. 
- The -user name option searches for fi les owned by name. Searching
by UID is useful if the UID has been orphaned and has no name, but searching by username is generally easier.

#### Find Size Units

  | Character | Unit                                       | Example             |
  | --------- | ------------------------------------------ | ------------------- |
  | b         | 512-byte blocks (default if no unit given) | `find . -size 10b`  |
  | c         | Bytes                                      | `find . -size 100c` |
  | w         | 2-byte words                               | `find . -size 50w`  |
  | k         | Kilobytes (1,024 bytes)                    | `find . -size 10k`  |
  | M         | Megabytes (1,048,576 bytes)                | `find . -size 5M`   |
  | G         | Gigabytes (1,073,741,824 bytes)            | `find . -size 1G`   |


- `find ~ -type f -name "*.JPG" -size +1M | wc -l`
  - `+1M`: The leading plus sign indicates that we are looking for files larger than the specified number
  - `-1M`: A leading minus sign would change the meaning of the string to be smaller than the specified number

- Find all the files that are 5 MB in size:

```bash
sudo find / -type f -size 5M
```

- Find all the files that have a size between 5 and 10 MB:

```bash
sudo find / -type f -size +5M -size -10M
```

#### Search by modified or accessed or created time

- Find all the files inside the root directory that were modified two days ago:

```bash
sudo find / -type f -mtime 2
```

- Find all the files that have been modified in the last two to five days:

```bash
sudo find / -type f -mtime +2 -mtime -5
```

- Find all the files that have been modified in the last 10 minutes:

```bash
sudo find / -type f -mmin -10
```

- Find all the files in the root directory that have been accessed in the last two days:

```bash
sudo find / -type f -atime 2
```

- Find all the files that have been accessed in the last 10 minutes:

```bash
sudo find / -type f -amin -10
```


#### Find Tests

- Note that in cases where a numeric argument is required, the same `+` and `-` notation discussed previously can be applied

| Test           | Description                                                                                                                                                         | Example Command                |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| -cmin n        | Match files or directories whose content or attributes were last modified exactly n minutes ago. Use `-n` for less than n minutes and `+n` for more than n minutes. | `find . -cmin -10`             |
| -cnewer file   | Match files or directories whose contents or attributes were modified more recently than the specified file.                                                        | `find . -cnewer reference.txt` |
| -ctime n       | Match files or directories whose contents or attributes were last modified `n*24` hours ago.                                                                        | `find . -ctime 2`              |
| -empty         | Match empty files and directories.                                                                                                                                  | `find . -empty`                |
| -group name    | Match files or directories belonging to group `name` (group name or numeric GID).                                                                                   | `find . -group developers`     |
| -iname pattern | Same as `-name` but case-insensitive.                                                                                                                               | `find . -iname "*.txt"`        |
| -inum n        | Match files with inode number `n`. Useful for finding hard links.                                                                                                   | `find / -inum 12345`           |
| -mmin n        | Match files or directories whose contents were last modified `n` minutes ago.                                                                                       | `find . -mmin -30`             |
| -mtime n       | Match files or directories whose contents were last modified `n*24` hours ago.                                                                                      | `find . -mtime -1`             |
| -name pattern  | Match files and directories with the specified wildcard pattern.                                                                                                    | `find . -name "*.log"`         |
| -newer file    | Match files and directories modified more recently than the specified file.                                                                                         | `find . -newer backup.log`     |
| -nouser        | Match files and directories that do not belong to a valid user.                                                                                                     | `find / -nouser`               |
| -nogroup       | Match files and directories that do not belong to a valid group.                                                                                                    | `find / -nogroup`              |
| -perm mode     | Match files or directories whose permissions match the specified mode (octal or symbolic).                                                                          | `find . -perm 644`             |
| -samefile name | Match files that share the same inode number as `name`.                                                                                                             | `find . -samefile file.txt`    |
| -size n        | Match files of size `n`.                                                                                                                                            | `find . -size 100M`            |
| -type c        | Match files of type `c`.                                                                                                                                            | `find . -type f`               |
| -user name     | Match files or directories belonging to `user`.                                                                                                                     | `find /home -user john`        |
| -writable | Matches files or directories that are writable by the current user. | `find . -type f -writable` |

## How to edit files

- There's no build-in text editor for bash
- We have to install additional software for that
- 4 quite popular options are:
  - pico / nano: A simple editor for text files in bash
  - vi / vim: A more advanced text editor
- The install process depends on the system you're using
  - Mac `brew install nano`
  - Ubuntu `apt-get install -y nano`

## Pipelines

### The `tee` command

- The `tee` command reads **standard input-stdin 0** and copies it to both **standard output-stdout 1** (allowing the data to continue down the pipeline) and to one or more files

- Syntax
  - Basic usage: `command | tee output.txt`
  - Appending: `command | tee -a output.txt` (The `-a` flag prevents overwriting the file).

- How it looks in a chain `echo "Hello" | tee hello.txt | wc -c`
  - `echo` sends "Hello" to the pipe.

  - `tee` catches "Hello", writes it into hello.txt, and then passes "Hello" out to the next pipe.

  - `wc -c` receives "Hello" and counts the characters.

- Practical Use Case: Logging and Debugging: `ping google.com 2>&1 | tee network_log.txt`
  - `ping` command to troubleshoot internet issues
  - Why `2>&1` ? As we learned earlier, errors (stderr) usually bypass pipes. By redirecting stderr to stdout first, tee can "see" the error messages.
  - The Result: You can watch the ping results in real-time to see when your connection drops, but you also create a `network_log.txt` file that you can send to your ISP as proof of the failure

- Why is it called "tee"?
  - The name comes from a T-junction used in plumbing. Just like a pipe shaped like a "T" splits water into two directions, the tee command splits your data stream into two directions: the file and the terminal.

### The `grep` Command

- `grep` is a powerful program used to find text patterns within files

- Key Usage & Parameters:
  - Basic Syntax: grep -F "pattern" filename

  - The `-F` Flag (Fixed Strings): By default, grep uses "Regular Expressions" (complex search patterns). Using -F tells grep to treat the pattern as a plain, literal string, making it simpler to use for beginners.

  - Standard Input (stdin): Like sort and `uniq`, `grep` is frequently used in pipes: `command | grep "pattern"`

- Why Avoid Binary Data? While grep can technically scan any file (including images or archives), the lecture strongly advises against using it on binary files for three reasons:
  - False Positives: You might accidentally match a random byte sequence that isn't actually the text you're looking for.

  - Performance: `grep` is optimized for text; scanning large binary files can be extremely slow.

  - Terminal Corruption: Binary files contain non-printable characters. If grep finds a match and tries to print it, those characters can "break" your terminal, causing it to display gibberish or change settings unexpectedly

- Practical Examples
  - Filtering File Lists: `ls | grep -F "file"`. Only filenames containing the word "file" will be displayed

## Text Processing

### The `sort` command

- The sort program sorts the contents of standard input, or one or more files specified on the command line, and sends the results to standard output
- By default, it sorts lines in alphabetical order and prints the result to the screen (stdout) without modifying the original file
- Syntax: `sort [option] [file_path_1] [file_path_2] [file_path_3]` or `sort [option] [stdin(0)]`
- Key Parameters:
  - `-r` (Reverse): Sorts the data in descending order (Z to A).

  - `-n` (Numerical): Sorts based on numerical value rather than just the first digit (e.g., ensuring "10" comes after "2").

  - `-k` (Column/Key): Sorts by a specific column (e.g., -k 2 to sort by last names). Syntax: `-k field1[,field2]`
  
  - `-t` (field separator): Define the field-separator character. By default fields are separated by spaces or tabs. Syntax: `-t char`

  - `-c` (Check): Checks if a file is already sorted.

  - `-u` (Unique): Sorts the file and removes duplicates in a single step.

  - `b` (Ignore leading blanks): By default, sorting is performed on the entire line, starting with the first character in the line. This option causes sort to ignore leading spaces in lines and calculates sorting based on the first non-whitespace character on the line.

  - `-o` (output) Send sorted output to file rather than standard output. Syntax: `-o file`

  - `-f` fold lower case to upper case characters

  - `--debug`  annotate the part of the line used to sort, and warn about questionable usage to stderr

#### Practical Use Case - Standard:
 
```bash
sort users.txt
```

#### Practical Use Case - Using Pipes: 

```bash
cat users.txt | sort
```
  
- We pipe the results into `head` to limit the results to the first 10 lines. We can produce a numerically sorted list to show the 10 largest consumers of space this way 

```bash
du -s /usr/share/* | sort -nr | head
```

#### Practical Use Case - Check a file is already sorted

```bash
sort -c data.txt
# sort: data.txt:3: disorder: b
```

#### Practical Use Case - Sorts the file and removes duplicates in a single step

```bash
cat data.txt

# a
# f
# b
# c
# e
# f
# g
# h
# t
# a
# e
# c

sort -u data.txt

# a
# b
# c
# e
# f
# g
# h
# t
```

#### Practical Use Case - Sorts by a specific column

- Let’s consider the following simple text **William Shotts**: 
  - By default, `sort` sees this line as having two fields. The first field contains these characters: "William". The second field contains these characters: "Shotts". This means that whitespace characters (spaces and tabs) are used as delimiters between fields

```bash
du -s /usr/share/* | sort -nr | head

# 509940 /usr/share/locale-langpack
# 242660 /usr/share/doc
# 197560 /usr/share/fonts
# 179144 /usr/share/gnome
# 146764 /usr/share/myspell
# 144304 /usr/share/gimp
# 135880 /usr/share/dict
# 76508 /usr/share/icons
# 68072 /usr/share/apps
# 62844 /usr/share/foomatic
```

```bash
ls -l /usr/bin | sort -nrk 5 | head

# -rwxr-xr-x 1 root root 8234216 2016-04-07 17:42 inkscape
# -rwxr-xr-x 1 root root 8222692 2016-04-07 17:42 inkview
# -rwxr-xr-x 1 root root 3746508 2016-03-07 23:45 gimp-2.4
# -rwxr-xr-x 1 root root 3654020 2016-08-26 16:16 quanta
# -rwxr-xr-x 1 root root 2928760 2016-09-10 14:31 gdbtui
# -rwxr-xr-x 1 root root 2928756 2016-09-10 14:31 gdb
# -rwxr-xr-x 1 root root 2602236 2016-10-10 12:56 net
# -rwxr-xr-x 1 root root 2304684 2016-10-10 12:56 rpcclient
# -rwxr-xr-x 1 root root 2241832 2016-04-04 05:56 aptitude
# -rwxr-xr-x 1 root root 2202476 2016-10-10 12:56 smbcacls
```

#### Multiple sort keys

- distros.txt file

```
Distribution   Version   Release Date
SUSE           10.2      12/07/2006
Fedora         10        11/25/2008
SUSE           11.0      06/19/2008
Ubuntu         8.04      04/24/2008
Fedora         8         11/08/2007
SUSE           10.3      10/04/2007
Ubuntu         6.10      10/26/2006
Fedora         7         05/31/2007
Ubuntu         7.10      10/18/2007
Ubuntu         7.04      04/19/2007
SUSE           10.1      05/11/2006
Fedora         6         10/24/2006
Fedora         9         05/13/2008
Ubuntu         6.06      06/01/2006
Ubuntu         8.10      10/30/2008
Fedora         5         03/20/2006
```

- We want to perform an alphabetic sort on the first field and then a numeric sort on the second field. `sort` allows multiple instances of the `-k` option so that multiple sort keys can be specified
- Here is the syntax for our multikey sort `sort --key=1,1 --key=2n distros.txt`
  - The first key `--key=1,1`, we specified 1,1, which means “start at field 1 and end at field 1
  - The second key `--key=2n`, which means field 2 is the sort key and that the sort should be numeric
- An option letter may be included at the end of a key specifier to indicate the type of sort to
  be performed. These option letters are the same as the global options for the `sort` command
  - b (ignore leading blanks)
  - n (numeric sort)
  - r (reverse sort)

#### Offsets in `--key` or `-k`

- Syntax: `-k KEYDEF` or `--key KEYDEF`
- KEYDEF  is  `F[.C][OPTS][,F[.C][OPTS]]`  for  start  and  stop position, where F is a field number and C a character position in the field; both are origin 1, and the stop position defaults to the line's end.  If neither -t nor -b is in effect,  characters  in  a field  are  counted from the beginning of the preceding whitespace.  OPTS is one or more single-letter ordering options [bdfgiMhnRrV], which override global ordering options for that key.  
- If no key is given, use the entire line as the key. Use  `--debug`  to diagnose incorrect key usage.


- The key option allows specification of **offsets** within fields, so we can define keys within fields
  - By specifying `-k 3.7`, we instruct sort to use a sort key that begins at the seventh character within the third field, which corresponds to the start of the year
  - Likewise, we specify `-k 3.1` and `-k 3.4` to isolate the month and day portions of the date

```bash
sort -k 3.7nbr -k 3.1nbr -k 3.4nbr distros.txt` 
# or 
sort --key 3.7nbr -k 3.1nbr --key 3.4nbr distros.txt
# or recommended command line
sort -t ' ' -k 3.7,3.10nbr -k 3.1,3.2nbr -k 3.4,3.5nbr distros.txt
```

#### Some files don’t use tabs and spaces as field delimiters

```
head /etc/passwd

# root:x:0:0:root:/root:/bin/bash
# daemon:x:1:1:daemon:/usr/sbin:/bin/sh
# bin:x:2:2:bin:/bin:/bin/sh
# sys:x:3:3:sys:/dev:/bin/sh
# sync:x:4:65534:sync:/bin:/bin/sync
# games:x:5:60:games:/usr/games:/bin/sh
# man:x:6:12:man:/var/cache/man:/bin/sh
# lp:x:7:7:lp:/var/spool/lpd:/bin/sh
# mail:x:8:8:mail:/var/mail:/bin/sh
# news:x:9:9:news:/var/spool/news:/bin/sh
```

- So how would we `sort` this file using a key field? `sort` provides the `-t` option to define the
  field separator character ` sort -t ':' -k 7 /etc/passwd | head`. By specifying the colon character as the field separator, we can sort on the seventh field


#### Practical Use Case - Finding the part of the line used to sort


```bash
sort --debug -k 3.7bn distros.txt

# sort: text ordering performed using ‘C.UTF-8’ sorting rules
# sort: key 1 is numeric and spans multiple fields
# sort: note numbers use ‘.’ as a decimal point in this locale
# Distribution   Version   Release Date
#                                ^ no match for key
# _____________________________________
# Fedora         5         03/20/2006
#                                ____
# ___________________________________
# Fedora         6         10/24/2006
#                                ____
# ___________________________________
# SUSE           10.1      05/11/2006
#                                ____
# ___________________________________
# SUSE           10.2      12/07/2006
#                                ____
# ___________________________________
# Ubuntu         6.06      06/01/2006
#                                ____
# ___________________________________
# Ubuntu         6.10      10/26/2006
#                                ____
# ___________________________________
# Fedora         7         05/31/2007
#                                ____
# ___________________________________
# Fedora         8         11/08/2007
#                                ____
# ___________________________________
# SUSE           10.3      10/04/2007
#                                ____
# 
```

### The `uniq` command

- The `uniq` command is used to filter out or identify repeated lines in a dataset.

- **Important Limitation**: `uniq` only detects duplicate lines that are adjacent (directly below one another). Because of this, data must almost always be passed through the `sort` command before being piped into `uniq`.

- Common Use Cases:
  - **Removing Duplicates**: sort file.txt | uniq

  - **Finding Only Duplicates**: Using the `-d` flag (e.g., `sort file.txt | uniq -d`) will print only the lines that appeared more than once.

- The Efficient Method: `sort -u users.txt`. This uses the built-in unique flag within the sort command to handle both tasks at once

### The `tr` command

- The `tr` command is used for character-level replacements within a pipe. It does not look for whole words, but rather maps individual characters from one set to another.
- Basic Replacement: You can replace specific characters (e.g., changing 'B' to 'D').

```bash
echo 'bash' | tr 'b' 'd'

# dash
```

- Multiple Characters: If you provide multiple characters, `tr` maps them positionally (e.g., the 1st character of set A is replaced by the 1st of set B).

```bash
echo 'sonda vo doi' | tr 'sonda' 'haopt'

# haopt va pai
```

- Unequal Ranges: If the replacement set is smaller than the search set, tr typically uses the last character of the replacement set for all remaining matches.

```bash
echo 'sonda vo doi' | tr 'a-z' '1-2'

# 22221 22 222

echo 'sonda ban that vo doi' | tr 'a-z' '1-9.'

# ...41 21. .81. .. 4.9
# Because
# 1 2 3 4 5 6 7 8 9 .
# a b c d e f j h i j k ...
# so the characters outside the range a-i are replaced by .
```

- Character Ranges: You can use ranges like `a-z` and `A-Z`. This is a feature of the `tr` program itself, not the shell, and is commonly used to **convert text to uppercase**

```bash
echo 'awesome' | tr 'a-z' 'A-Z'

# AWESOME
```

- Deleting Characters: Using the -d flag allows you to remove specific characters, such as deleting all spaces in a string.

```bash
echo 'sonda vo doi' | tr -d ' '

# sondavodoi

echo 'sonda vo doi' | tr -d 's'

# onda vo doi
```

### The `rev` Command (Reverse Command)

- The `rev` command is a straightforward tool used to reverse the order of characters in a string.

```bash
echo 'sonda vo doi' | rev

# iod ov adnos
```

### The `cut` command

- The `cut` command, a powerful tool for extracting specific sections of data from files or standard input
- If the text contains Unicode characters (UTF-8), do not use `cut`. `cut`good for ASCII, `awk/perl` good for Unicode

#### Cutting by Bytes (-b)

- This mode extracts data based on exact byte positions.

- Usage: `cut -b 1-10` retrieves the first 10 bytes.

- System Differences: The instructor demonstrates that commands like uptime vary by operating system (e.g., Linux vs. macOS), often adding leading spaces. You must account for these variations when defining byte ranges.

#### Cutting by Characters (-c)

- While similar to byte-cutting, this mode is essential for multi-byte characters (like German umlauts ö or Emojis).

- The Difference: An Emoji might take up 3–4 bytes. If you use `-b` to cut in the middle of those bytes, the terminal will display a broken or "replacement" character. Using `-c` ensures you extract the full character regardless of its byte size.

- Ranges: You can specify a single character (`-c 2`), a range (`-c 1-5`), or everything from a point onward (`-c 2-`).

#### Cutting by Fields (-f)

- This is described as the most powerful mode, allowing you to extract data based on columns or "fields."

- Delimiters (`-d`): By default, cut expects **Tab** characters as separators. To use a different separator (like a space), you must define the delimiter using `-d`.

- Field Selection: You can pick specific columns, such as `-f 1` for the first field or `-f 1,3` for the first and third.

- The "Empty Field" Trap: If your data has consecutive delimiters (e.g., two spaces in a row), cut treats the space between them as an empty field. This requires careful counting to reach the correct data.

```bash
uptime
#   16:28:12 up  2:01,  1 user,  load average: 0.00, 0.00, 0.00
# The output above has one space at the beginning of the line.

uptime | cut -d " " -f 2
# 16:29:35
```

### The `sed` command

- The name `sed` is short for stream editor. It performs text editing on a stream of text, either a set of specified files or standard input
- A crucial takeaway is that sed is not identical across all systems:
  - macOS (OS X): Uses the **FreeBSD implementation**.
  - Linux: Typically uses **GNU sed**.
  - The Impact: While basic substitutions usually work the same way, complex scripts may behave differently depending on the operating system. It is best practice to test your sed commands on the specific platforms where they will run.

#### s (substitute) command.

- Syntax: `sed 's/search_pattern/replacement/flags'`
- Delimiters: While the forward slash (/) is the standard delimiter, you can technically use other characters as long as they are consistent throughout the command.
- The `g` (Global) Flag: By default, sed only replaces the first occurrence in a line. Adding the `g` flag ensures all occurrences are replaced.
- `sed` supports Regular Expressions (regex) for its search patterns
- Example:

```bash
echo 'hello world' | sed 's/world/bash/g'
# hello bash
```


