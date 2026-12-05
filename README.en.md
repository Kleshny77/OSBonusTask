# Two-Way Messaging Through One Pipe

[Русский](readme.md) · **English**

**Author:** Artem Samsonov.

A second report for the same solution as [OSBonus](https://github.com/Kleshny77/OSBonus).

## Assignment

Implement bidirectional communication between a parent and child process with one unnamed pipe and alternating access coordinated by Unix System V semaphores. The pipe stays open throughout the exchange. Send messages at one-second intervals. After each process has sent ten messages, close the pipe and remove the semaphores.

### Optional: Two Additional Points

Let the processes alternate until a keyboard interrupt reaches either process. Both processes should exit cleanly, close the pipe, and remove the semaphores.

---

## Solution

The parent and child processes exchange messages using:

- One **unnamed pipe**
- Two System V semaphores, `SEM_PARENT` and `SEM_CHILD`
- Alternating access coordinated by `semop`
- A `SIGINT` handler registered through `signal`

### How it Works

- The `Message` struct has a `type` field.
  - `1` identifies a message from the parent to the child.
  - `2` identifies a message from the child to the parent.
- Both processes read from and write to the same pipe.
- The processes take turns sending messages.
- Pressing `Ctrl+C` triggers a clean shutdown.

### Key Elements

- `pipe_fd` holds the pipe's file descriptors.
- `semaphore_id` identifies the semaphore set.
- The `SIGINT` handler sets the global `terminate_flag`.
- Both processes exit when `terminate_flag == 1`.

---

## Run

### Compile

```bash
gcc os_bonus.c -o os_bonus
```

### Example Output

Translated from the program's Russian output.

```text
$ gcc os_bonus.c -o os_bonus && ./os_bonus
[Parent] Process started
[Child] Process started
[Parent] Sent: Parent message 1
[Child] Received: Parent message 1
[Child] Sent: Child message 1
[Parent] Received: Child message 1
[Parent] Sent: Parent message 2
[Child] Received: Parent message 2
[Child] Sent: Child message 2
[Parent] Received: Child message 2
[Parent] Sent: Parent message 3
[Child] Received: Parent message 3
[Child] Sent: Child message 3
[Parent] Received: Child message 3
[Parent] Sent: Parent message 4
[Child] Received: Parent message 4
[Child] Sent: Child message 4
[Parent] Received: Child message 4
[Parent] Sent: Parent message 5
[Child] Received: Parent message 5
^C
Received termination signal (SIGINT)

Received termination signal (SIGINT)
[Child] Sent: Child message 5
[Child] Received termination signal. Shutting down...
[Child] Releasing resources...
[Child] Resources released. Exiting.
[Parent] Received termination signal. Shutting down...
[Parent] Signaling the child process (PID: <child-pid>)
[Parent] Child process exited
[Parent] Releasing resources...
[Parent] Semaphore removed
[Parent] Resources released. Exiting.
[Parent] Program finished successfully
$
```
