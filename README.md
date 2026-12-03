# GOSTSUM(2)
[![ISC License](http://img.shields.io/badge/license-ISC-blue.svg)](https://github.com/pedroalbanese/gostsum/blob/master/LICENSE.md) 
[![GitHub downloads](https://img.shields.io/github/downloads/pedroalbanese/gostsum/total.svg?logo=github&logoColor=white)](https://github.com/pedroalbanese/gostsum/releases)
[![GoDoc](https://godoc.org/github.com/pedroalbanese/gostsum?status.png)](http://godoc.org/github.com/pedroalbanese/gostsum)
[![Go Report Card](https://goreportcard.com/badge/github.com/pedroalbanese/gostsum)](https://goreportcard.com/report/github.com/pedroalbanese/gostsum)
[![GitHub go.mod Go version](https://img.shields.io/github/go-mod/go-version/pedroalbanese/gostsum)](https://golang.org)
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/pedroalbanese/gostsum)](https://github.com/pedroalbanese/gostsum/releases)
### GOST R 34.11-94 CryptoPro Recursive Hasher
<pre>
GOSTSUM(2) Copyright (c) 2020-2026 ALBANESE Research Lab
GOST R 34.11-94 CryptoPro Recursive Hasher written in Go

Usage of ./gostsum:
./gostsum [-c <hash.g94>] [-r] <file.ext>
  -c string
        Check hashsum file.
  -r    Process directories recursively.
</pre>

### Examples:

#### Generate hashsum list:
<pre>
$ ./gostsum [-r] "*.*" > hash.g94
</pre>
##### Always works in binary mode. 

#### Check hashsum file:
<pre>
$ ./gostsum -c hash.g94
</pre>
##### Exit code is always 0 in vebose mode. 

## License

This project is licensed under the ISC License.
##### Copyright (c) 2020-2021 Pedro F. Albanese - ALBANESE Research Lab.
