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

Repo dep

```bash
$ make dep
```

## Setting MySQL database

### Database

file: golang-website-example.sql -> new database: golang-website-example

### Testing

file: golang-website-example.sql -> new database: golang-website-example-test

## Users Table

| Username | Password | is Admin |
| -------- | -------- | -------- |
| admin    | admin123 | yes      |
| sugriwa  | user123  | no       |
| subali   | user123  | no       |

## Running app

### Compile and run Go program

```
$ make run
```

or,

### Build compiles the packages

```
$ make build
```

- On Linux or Mac:

  ```
  $ ./main
  ```

- On Windows:

  ```
  $ main.exe
  ```

## Router

This using router.

### Test the packages

Example,

#### test all flag

```bash
$ make test
```

#### test controller flag

```bash
$ make test-ctrl
```

or, verbose output (-v) flag:

#### test verbose all flag

```bash
$ make test-verbose
```

#### test verbose controller flag

```bash
$ make test-verbose-ctrl
```

or, cover all flag

#### test cover

```bash
$ make cover
```

#### cover show flag:

```bash
$ make cover-show
```

#### cover html flag:

```bash
$ make cover-html
```

#### cover select function (-func) flag:

```bash
$ make cover-func
```

## Air: cloud Live reload for Go apps

Air is yet another live-reloading command line utility for Go applications in development.

## Live Server (npm)

[Live Server](https://www.npmjs.com/package/live-server) this is a little development server with live reload capability. Use it for hacking your HTML/JavaScript/CSS files, but not for deploying the final site.

## TODO List

- too much

## Operating System (with me)

### macOS:

- macOS Ventura 13.3.1 (a)

### Go:

- go version go1.20.3 darwin/arm64

### MySQL:

- Active Instance: MySQL 8.0.32-arm64

- MySQL Workbench Community (GPL) for macOS version 8.0.33 CE build 2947366 (64 bit)
