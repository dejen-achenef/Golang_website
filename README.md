# golang-website-example
Golang Echo and html template.

> move GitHub repository for hello to [golang-website-example](#)

### Visual Studio Code

#### Run and Debug: launch.json.

## Getting Started
First, clone the repo:
```bash
$ git clone <repository-url>
```

### Setting MySQL database

#### Database
file: golang-website-example.sql -> new database: golang-website-example

#### Testing
file: golang-website-example.sql -> new database: golang-website-example_test

## User Tables

| Username | Password | is Admin |
| --- | --- | --- |
| admin | admin123 | yes |
| sugriwa | user123 | no |
| subali | user123 | no |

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

### Running app

#### Compile and run Go program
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
    $ ./golang-website-example
    ```

- On  Windows:

    ```
    $ golang-website-example.exe
    ```

#### Test the packages

```
$ go test github.com/ockibagusp/golang-website-example/test
```

or, verbose output (-v) flag:

```
$ go test github.com/ockibagusp/golang-website-example/test -v
```

## TODO List
- Table database Users to testing: admin, user and no-auth
- Admin Users: delete table User `deleted_at` @route: /users/admin/delete

    button:
    Restore | Delete Permanently

- Admin user button: delete not for admin
- Admin user search
- move test to tests
- mock unit test
- list pagination with next, previous, first and last
- moves files function Server and NewServer, etc.
- Mutex: BankAccount
- docker
- too much

## Operating System (with me)
### Linux:
- Fedora 35 Workstation

### Go:
- go1.16.11 linux/amd64

### MySQL:
- mysql  Ver 8.0.27 for Linux on x86_64 (Source distribution)
