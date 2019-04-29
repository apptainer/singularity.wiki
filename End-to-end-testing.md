# End-to-end testing framework

End-to-end tests and support code is found in the [e2e directory](https://github.com/sylabs/singularity/tree/master/e2e).

# Running end-to-end tests

# Implementing end-to-end tests

## Common patterns

## Libraries

You can use any package from the standard library, including [testing](https://godoc.org/testing) and [iotest](https://godoc.org/testing/iotest). Singularity already imports [gotest.tools](https://godoc.org/gotest.tools), too, so subpackages like golden, env and fs are also available.