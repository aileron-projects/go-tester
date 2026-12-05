<!-- markdownlint-disable MD033 MD041 -->

<div align="center">

[![Release](https://img.shields.io/github/v/release/aileron-projects/go-tester?sort=semver)](https://github.com/aileron-projects/go-tester/releases)
[![Reference](https://pkg.go.dev/badge/github.com/aileron-projects/go-tester.svg)](https://pkg.go.dev/github.com/aileron-projects/go-tester)
[![Test](https://github.com/aileron-projects/go-tester/actions/workflows/test.yaml/badge.svg)](https://github.com/aileron-projects/go-tester/actions/workflows/test.yaml)

[![Wiki](https://img.shields.io/badge/-DeepWiki-grey?logo=github)](https://deepwiki.com/aileron-projects/go-tester)
[![Insights](https://img.shields.io/badge/-OSS%20Insights-grey?logo=github)](https://deps.dev/go/github.com%2Faileron-projects%2Fgo-tester)

</div>

# go-tester

**Go library for testing.**

## Features

- Assertion
- Global variable replacer (os.Stdout, os.Stderr, os.Stdin, rand.Reader)
- io.Reader and io.Writer that can throw errors
- Minimal dependency (only [davecgh/go-spew](https://github.com/davecgh/go-spew))

## Installation

```sh
go get github.com/aileron-projects/go-tester
```

## Usages

### Assertion

All assertion functions report failures with `t.Error` (the test continues)
and return `true` when the assertion succeeded.
Values are printed with [go-spew](https://github.com/davecgh/go-spew) on failure.

| Function          | Comparison                       |
| ----------------- | -------------------------------- |
| `AssertEqual`     | `==` operator                    |
| `AssertDeepEqual` | `reflect.DeepEqual`              |
| `AssertEqualErr`  | `errors.Is(got, want)`           |
| `AssertPanic`     | Checks that the function panics  |

```go
func TestSomething(t *testing.T) {
	tester.AssertEqual(t, 3, 1+2)
	tester.AssertDeepEqual(t, []string{"a", "b"}, strings.Split("a,b", ","))

	_, err := os.Open("not-exist")
	tester.AssertEqualErr(t, fs.ErrNotExist, err)

	r, panicked := tester.AssertPanic(t, func() { panic("oops") })
	if panicked {
		tester.AssertEqual(t, "oops", r.(string))
	}
}
```

### Replacing global variables

`ReplaceStdout`, `ReplaceStderr`, `ReplaceStdin` and `ReplaceRandReader`
replace the global variables and return a `done` function that restores the originals.
They modify global state, so do not run such tests in parallel.

```go
func TestStdout(t *testing.T) {
	r, done := tester.ReplaceStdout()
	fmt.Print("hello")
	done() // Restores os.Stdout and closes the write side of the pipe.

	out, _ := io.ReadAll(r)
	tester.AssertEqual(t, "hello", string(out))
}

func TestStdin(t *testing.T) {
	w, done := tester.ReplaceStdin()
	defer done()
	w.Write([]byte("hello\n"))

	line, _ := bufio.NewReader(os.Stdin).ReadString('\n')
	tester.AssertEqual(t, "hello\n", line)
}

func TestRand(t *testing.T) {
	done := tester.ReplaceRandReader(strings.NewReader("12345"))
	defer done()

	b := make([]byte, 5)
	rand.Read(b) // crypto/rand
	tester.AssertEqual(t, "12345", string(b))
}
```

> [!NOTE]
> Captured output is held in the OS pipe buffer (typically 16-64KiB) until it is read.
> When the output can be larger, read `r` concurrently in another goroutine.

> [!WARNING]
> Since Go 1.24, `crypto/rand.Read` crashes the process with an unrecoverable fatal error
> when the reader returns an error. Pass a reader that has enough bytes to `ReplaceRandReader`.

### Readers and writers that throw errors

`MaxReader` and `MaxWriter` stop reading/writing after n bytes.
They are useful for testing error handling and partial reads/writes.

| Constructor                         | Behavior after n bytes         |
| ----------------------------------- | ------------------------------ |
| `MaxErrorReader(r, n)`              | Returns `ErrMaxRead`           |
| `MaxSilentReader(r, n)`             | Returns `0, nil`               |
| `NewMaxReader(r, n, err)`           | Returns the given `err`        |
| `MaxErrorWriter(n)`                 | Returns `ErrMaxWritten`        |
| `MaxSilentWriter(n)`                | Returns `0, nil`               |
| `NewMaxWriter(n, err)`              | Returns the given `err`        |

Bytes read or written so far can be obtained with `Bytes()` or `String()`.

```go
func TestCopyError(t *testing.T) {
	src := strings.NewReader("1234567890")
	dst := tester.MaxErrorWriter(5)

	n, err := io.Copy(dst, src)
	tester.AssertEqual(t, 5, n)
	tester.AssertEqualErr(t, tester.ErrMaxWritten, err)
	tester.AssertEqual(t, "12345", dst.String())
}

func TestReadError(t *testing.T) {
	r := tester.NewMaxReader(strings.NewReader("1234567890"), 3, io.ErrUnexpectedEOF)

	_, err := io.ReadAll(r)
	tester.AssertEqualErr(t, io.ErrUnexpectedEOF, err)
	tester.AssertEqual(t, "123", r.String())
}
```

> [!NOTE]
> Silent readers and writers return `0, nil` after the limit,
> which does not follow the `io.Reader` / `io.Writer` conventions.
> For example, `io.ReadAll` with `MaxSilentReader` never returns.

## Docs & Examples

- GoDoc: <https://pkg.go.dev/github.com/aileron-projects/go-tester>
- Examples: [example_test.go](./example_test.go)

## References

- [testing package](https://pkg.go.dev/testing)
- [stretchr/testify](https://github.com/stretchr/testify)
- [google/go-cmp](https://github.com/google/go-cmp)
- [onsi/ginkgo](https://github.com/onsi/ginkgo)
- [onsi/gomega](https://github.com/onsi/gomega)
