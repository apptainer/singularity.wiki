# High level description

starter's code is found in `cmd/starter`. It's a [CGO](https://golang.org/cmd/cgo/) program, with high-level configuration management implemented in Go and low-level system-access implemented in C.

An `init` function is used to make sure the Go runtime is configured to [use a single goroutine](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/main_linux.go#L87) and to pin the main function to a single thread.

The C portion of the code runs _before_ the Go runtime by way of a [constructor function](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L862).

Two environment variables affect the program's behavior:

- SINGULARITY_MESSAGELEVEL: the log level
- PIPE_EXEC_FD: the file descriptor used to pass the configuration (in JSON format) to starter

# Flow

## Set up

The configuration is [placed in shared memory](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L901) so that the child processes can access it.

The program determines whether [its setuid bit is set](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L906) by [examining the auxiliary vector looking for the AT_SECURE attribute](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L610). The kernel sets this attribute to a non-zero value to indicate that the program should be _treated securely_, and this usually means the setuid bit was set.

> Why isn't getauxval used? It's been available since glibc 2.16.

If the program is running as root or setuid, it tries to [mount an overlay](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L910) in order to get the kernel to load the overlay module.

> Why not `modprobe overlay`? Probably to account to built-in module (comment should be added to the code).

[Privileges are dropped temporarily](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L921).

[Environment is cleared](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L927).

[Configuration is read](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L937) and the configuration file descriptor is closed.

Each of stdin, stdout and stderr is [pointed to /dev/null _if they are closed_](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L942). This is done because some programs do not work properly if file descriptors 0, 1 and 2 are closed at start up.

The [list of open file descriptors is saved](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L942).

[SIGCHLD is blocked](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L948).

[Stage 1 thread is launched](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L961) sharing open files and filesystem with the main thread _both ways_. This is achieved by passing `CLONE_FILES` to the `clone` call, causing _both processes_ to share the _same file descriptor table_. `CLONE_FS` is also passed to `clone`, causing both processes to the the same filesystem information, including root of the filesystem, current working directory and umask.

## Stage 1

Stage 1 is responsible for singularity configuration file parsing, handle user input, read capabilities, check what namespaces is required.

If the binary is setuid, [root privileges are restored](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L968) and prepare stage 1

## Return to master

The master thread [waits for stage 1 to be done](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L982).

The master thread check the exit status of the stage 1 process. [If it's non-zero, it exits](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L986). If it got a signal, [it sends the same signal to itself](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L991).

[Create a socket pair](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L995).

[If the container to be started is an instance](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L999), [fork](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1001):
- Child:
    - Set itself as session leader
    - Set process mask to 0
- Parent (master):
    - [Close both file descriptors from socket pair](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1014).
    - Set signal handler for [SIGUSR1](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1027) (exit with status 0) and [SIGUSR2](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1024) (exit with status 1)
    - [Wait for child](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1033)
    - [Exit with same status as child](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1036)

[Yield CPU](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1041)
> What is this and why is it necessary?

[The new list of open file descriptors is captured](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1043)

[The two file descriptor lists are compared](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1045) and any new file descriptors that correspond to tty devices; anonymous inodes (obtained from calling epoll_create, inotify_init, eventfd, etc); and any that cannot be resolved (/proc/$pid/fd/$fd symlink is broken or cannot be read) are all closed. The file descriptors corresponding to the socket pair are ignored. For all the other file descriptors, the close-on-exec flag is set.
> Why?

[User namespace is initialized](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1047). This elevates privileges if any of these conditions are true:
- [A user namespace is *not* specified *and* a new user namespace is *not* requested](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L449)
- [A user namespace is *not* specified, a new user namespace *is* requested, and a shared mount is *not* requested](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L471)

_Note that from here on the process *might* be operating with elevated privileges (see above)._

In the same step, if a new user namespace *is* requested, a user namespace is *not* specified and shared mount is *not* requested, [then CLONE_NEWUSER is added to fork flags](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L470).

[Mount propagation is set up](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1049).

If fork flags is _exactly_ CLONE_NEWUSER, [a file descriptor for event notification is set up](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1052).

If a join mount is *not* requested, [the RPC socket pair is set up](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1060).

If the process is running suid, [the filesystem ID is reset to the real ID of the calling process](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1067).

[A pipe is created for synchronization](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1071).

[PID namespace is set up](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1075). This adds CLONE_NEWPID to fork flags if a new PID namespace is requested.

## Stage 2

[Stage 2 is started](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1077).

[Set up process to be killed if parent dies](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1081).

[Rendezvous with master on user namespace mappings](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1085) and [apply user namespace mappings](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1088).

[Close one end of the master socket pair](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1091).

[Initialize network namespace](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1093).

[Initialize hostname (UTS) namespace](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1095).

[Initialize IPC namespace](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1095).

[Initialize cgroup namespace](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1099).

[Initialize mount namespace](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1101).

[Rendezvous with master process on sync pipe](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1105).


## Master

[If a new PID namespace is requested and a new mount namespace is requested](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1143), [a new PID namespace is created](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1144).

If a new user namespace is requested, [set up the new user namespace mappings for the stage 2 process](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1150). [It rendezvous with the stage 2 process](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1152).

[Terminal control is passed to stage 2 process](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1156).

[Close one end of the master socket pair](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1162).

[Rendezvous with stage 2 process on sync pipe](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L1167).

# Stage preparation

Stage preparation is the same for all the stages, it only changes as a function of the current configuration.

TBD

# Configuration

The configuration structure consists of:

- capabilities: the set of permitted, effective, inheritable, bounding and ambient Linux capabilities
- namespace: the network, mount, user, IPC, UTS, cgroup and PID namespace information
- container
- json: the entire configuration as a JSON object

# Implementation

## Logging