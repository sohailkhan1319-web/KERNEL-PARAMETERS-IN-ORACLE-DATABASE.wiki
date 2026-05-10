**********************************************Welcome to the KERNEL-PARAMETERS-IN-ORACLE-DATABASE wiki!**********************************************

WHAT ARE KERNEL PARAMETERS?

Kernel parameters are OS-level settings that control:

Memory
Processes
Files
Network resources

Oracle database heavily depends on these resources.

If parameters are incorrect:
 Oracle installation may fail
 Performance issues occur
 Memory/process allocation problems happen

                                                                      MAIN CATEGORIES

                                   CATEGORY                                                              PURPOSE
                                     fs                                                               File handling
                                   kernel                                                             Memory & process management
                                    net                                                               Network management

**FS PARAMETERS**   
                       fs.aio-max-nr
PURPOSE

Maximum asynchronous I/O operations allowed.

SIMPLE UNDERSTANDING

Oracle performs read/write operations in background without waiting.

BENEFIT

Better disk I/O performance

ERROR IF LOW
ORA-27090: Unable to reserve kernel resources for asynchronous disk I/O

**fs.file-max**
                       
PURPOSE

        Maximum number of files OS can open.

Oracle opens:

Datafiles
Redolog files
Control files
Trace files

IF LOW:
Too many open files error

                                                          ****KERNEL MEMORY PARAMETERS****

Oracle SGA uses shared memory

                                                         ****SHARED MEMORY PARAMETERS****

                        PARAMETER                                                                                 PURPOSE

                         SHMMAX                                                                   Maximum size of one shared memory segment
                         SHMALL                                                                   Total shared memory available in server
                         SHMMNI                                                                   Number of shared memory segments

                                                                **kernel.shmmax**

PURPOSE

Maximum size of ONE shared memory segment.

SIMPLE UNDERSTANDING

If SGA = 5GB
Then SHMMAX should be ≥ 5GB.

IF LOW

Oracle splits SGA into multiple segments → performance issue.

                                                                 **kernel.shmall**

PURPOSE

 Total shared memory pages available system-wide.

SIMPLE UNDERSTANDING

Total memory all Oracle databases can use together.

                                                                **kernel.shmmni**

PURPOSE

 Maximum number of shared memory segments allowed.

ORACLE RECOMMENDED - 4096

                                                               ****SEMAPHORES****

                                Semaphore is an OS synchronization mechanism used to control and manage processes.

SIMPLE UNDERSTANDING

Oracle uses semaphores for:

User sessions
Background processes
Process synchronization

                                                         **SEMAPHORE PARAMETERS**

                           PARAMETER                                                                   PURPOSE

                           SEMMSL                                                              Max semaphores per set
                           SEMMNS                                                              Total semaphores in server
                           SEMOPM                                                              Max operations per semaphore call
                           SEMMNI                                                              Number of semaphore sets

                                                         **NETWORK PARAMETERS**

**net.ipv4.ip_local_port_range**

PURPOSE

 Defines port range for network connections.


**net.core.rmem_default / rmem_max**

PURPOSE

 TCP receive socket memory.

Used for:

RAC
Data Guard
Large data transfer


**net.core.wmem_default / wmem_max**

PURPOSE

 TCP send socket memory.


**LIMITS.CONF FILE**

File:

/etc/security/limits.conf

Used to configure:

Process limits
Open file limits
Memory limits

                                                                   **TYPES**

                                     soft                                               Temporary/user-modifiable limit
                                     hard                                               Maximum fixed limit


                                                             **IMPORTANT ITEMS **
 

                                    ITEM                                                      PURPOSE
     
                                   nofile                                                   Max open files
                                   nproc                                                    Max processes
                                   memlock                                                  Locked memory
                                   stack                                                    Stack size   
                                   fsize                                                    Max file size


**SELINUX**

CONFIG FILE
/etc/selinux/config
 PURPOSE

SELinux provides Linux security policies.

Sometimes Oracle installation issues happen because of SELinux restrictions.

 COMMON DBA PRACTICE
SELINUX=disabled

or

SELINUX=permissive



**************************************************************IMPORTANT INTERVIEW QUESTIONS**************************************************************Why are kernel parameters important for Oracle?

Oracle depends on:

Memory
Processes
File handling
Network communication

Incorrect values may cause:

Installation failure
Performance issues
Process/session problems

Difference between SHMMAX and SHMALL?

SHMMAX - One shared memory segment size
SHMALL - Total shared memory

What happens if SHMMAX is low?
 Oracle splits SGA into multiple segments.

Why are semaphores important?
 Oracle background/user processes use semaphores for synchronization.

Why is fs.file-max important?
 Oracle opens many database files simultaneously.

What happens if SHMMAX is low?
 Oracle splits SGA into multiple memory segments.
 Causes performance degradation.