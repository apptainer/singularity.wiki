# End-to-end testing framework

End-to-end tests and support code is found in the [e2e directory](https://github.com/sylabs/singularity/tree/master/e2e).

# Good Practices for creating tests

- Use our helper libraries for executing commands instead of the standard library

Package: `github.com/sylabs/singularity/internal/pkg/test/exec`

- Verbose struct declarations for test cases

Example
```
        {
                desc:            "signed image known signature require authenticated",
                srcURI:          "library://alpine:3.8",
                unauthenticated: false,
                expectSuccess:   true,
        }
```

# Running end-to-end tests

# Common patterns that could be refactored into libraries

- Temporary file/directory creation and clean up.

## Environment set up

The main test harness sets up some environment variables so that tests can access common values:

- E2E_CMD_PATH: path to singularity's binary
- E2E_RUN_DISABLED: run disabled tests
- E2E_IMAGE_PATH: path to test image
- E2E_TEST_DIR: path to temporary test directory

In order to make it easy to access these values, include a call like the following near the top of the test:

```
	e2e.LoadEnv(t, &testenv)
```

where `testenv` has been declared like this:

```
var testenv struct {
	CmdPath     string `split_words:"true"`
	ImagePath   string `split_words:"true"`
	RunDisabled bool   `split_words:"true",default:"false"`
	TestDir     string `split_words:"true"`
}
```

## Libraries

You can use any package from the standard library, including [testing](https://godoc.org/testing) and [iotest](https://godoc.org/testing/iotest). Singularity already imports [gotest.tools](https://godoc.org/gotest.tools), too, so subpackages like golden, env and fs are also available.