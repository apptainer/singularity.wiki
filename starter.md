# High level description

starter's code is found in `cmd/starter`. It's a [CGO](https://golang.org/cmd/cgo/) program, with high-level configuration management implemented in Go and low-level system-access implemented in C.

An `init` function is used to make sure the Go runtime is configured to [use a single goroutine](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/main_linux.go#L87) and to pin the main function to a single thread.

The C portion of the code runs _before_ the Go runtime by way of a [constructor function](https://github.com/sylabs/singularity/blob/2ce7d31827b0d3fe2f7d68e627d3ce4d9e234775/cmd/starter/c/starter.c#L862).

Two environment variables affect the program's behavior:

- SINGULARITY_MESSAGELEVEL: the log level
- PIPE_EXEC_FD: the file descriptor used to pass the configuration (in JSON format) to starter



# Implementation

## Logging