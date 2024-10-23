# Hello
Golang Echo templates.

## Visual Studio Code

### Run and Debug: launch.json.

## MySQL Database

### Database
file: hello.sql -> new database: hello

### Testing
file: hello.sql -> new database: hello_test

## User Tables

| Username | Password |
| --- | --- |
| ockibagusp | user123 |
| sugriwa | user123 |
| subali | user123 |

## Router
This using router.

## httpexpect: Test for Debug
This using debug.

Optional. Default value @debug: {true} or {1}.

1. function debug (bool)

    @function debug: {true} or {false}

2. os.Setenv("debug", ...)

    - @debug: {true} or {1}

        ```
        os.Setenv("debug", "true")
        ```
        or,
        ```
        os.Setenv("debug", "1")
        ```

    - @debug: {false} or {0}
        ```
        os.Setenv("debug", "false")
        ```
        or,
        ```
        os.Setenv("debug", "0")
        ```

## Use it

### Compile and run Go program
```
$ go run main.go
```

or,

#### Build compiles the packages

```
$ go build
```

- On Linux or Mac:

    ```
    $ ./hello
    ```

- On  Windows:

    ```
    $ hello.exe
    ```

#### Test the packages

```
$ go test github.com/ockibagusp/hello/test
```

or, verbose output (-v) flag:

```
$ go test github.com/ockibagusp/hello/test -v
```

## TODO List
- mock unit test
- session.GetUser() to session.GetAuth()
- session: IsAdmin, IsUser and IsAuth
- list pagination with next, previous, first and last
- Mutex: BankAccount
- too much

## Operating System (with me)
### Linux:
- Fedora 35 Workstation

### Go:
- go1.16.11 linux/amd64

### MySQL:
- mysql  Ver 8.0.27 for Linux on x86_64 (Source distribution)
