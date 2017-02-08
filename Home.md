# Introduction

ZipPy is a work in progress Python 3 implementation as one of the Truffle languages. It currently borrows the same project setup as [FastR](https://github.com/graalvm/fastr), in which the guest language code is managed in its own repository splitting ZipPy and Graal in two different repositories. This arrangement is made possible by [`mx`](https://github.com/graalvm/mx).

Because of the commonalities on project setup, this introduction borrows materials from the [FastR](https://github.com/graalvm/fastr).

## System Requirements

ZipPy is developed and tested on Mac OS X (10.11/10.10) and Linux Ubuntu 14.04.
> Building on **Windows** is currently *not supported*.

## Prerequisites:

* Install the most recent [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and store its path on `$JAVA_HOME`.
```sh
$ export JAVA_HOME=/path/to/jdk
```

## Getting ZipPy

1. Create a new directory. We will refer to this as `$ZIPPY_HOME` in what follows.
> ZipPy requires Truffle and both projects are hosted in different repositories. `$ZIPPY_HOME` will serve as a root directory for both projcets.

      ```sh
      $ mkdir zippy_project
      $ cd zippy_project
      $ export ZIPPY_HOME=$PWD
      ```

2. Install `mx` build tool and append it to your `PATH`:
> `mx` build tool, which is used in all projects built around Graal. `mx` requires Python 2.7 (not exactly ZipPy at this point...).

      ```sh
      $ git clone https://github.com/graalvm/mx.git
      $ export PATH=$ZIPPY_HOME/mx:$PATH
      ```
> Its strongly recommended to add `mx` to your shell config file e.g. `.bashrc` for bash.
>```sh
> $ echo "export PATH=$ZIPPY_HOME/mx:$PATH" >> ~/.bashrc
>```
> For more information about `mx` please refer to the [mx](https://github.com/graalvm/mx).

3. Clone `ZipPy`:
      ```sh
      $ git clone https://github.com/securesystemslab/zippy.git
      ```
4. Add environment variables to `zippy/mx.zippy/env`:
      ```sh
      $ echo "JAVA_HOME=$JAVA_HOME" > $ZIPPY_HOME/zippy/mx.zippy/env
      $ echo "DEFAULT_VM=server" >> $ZIPPY_HOME/zippy/mx.zippy/env
      ```

5. Pull the required projects:
      ```sh
      $ cd $ZIPPY_HOME/zippy
      $ mx spull
      ```

>Now you should have `zippy` and `truffle` under the project root `$ZIPPY_HOME`.
If everything looks good at this point, you should be able to move on to the building step.


### Using Graal JVM (recommended):

1. Install the most recent [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and store its path on `$JAVA_HOME`:
  ```sh
    $ export JAVA_HOME=/path/to/jdk
  ```
2. Install **JVMCI JDK** by ether:
  * Download and install [JVMCI JDK 8](http://www.oracle.com/technetwork/oracle-labs/program-languages/downloads/index.html) binary.
  ```sh
    $ export JVMCI_HOME=/path/to/jvmci_jdk
  ```
  * Build JVMCI from source (requires standard JDK and a C/C++ compiler tool chain):
  ```sh
    $ cd $ZIPPY_HOME
    $ hg clone http://hg.openjdk.java.net/graal/graal-jvmci-8
    $ echo "JAVA_HOME=$JAVA_HOME" > $ZIPPY_HOME/graal-jvmci-8/mx.jvmci/env
    $ cd graal-jvmci-8
    $ hg update jvmci-0.23
    $ mx build
    $ export JVMCI_HOME=$(mx jdkhome)
  ```
3. Clone and build `graal-core`:

  ```sh
    $ cd $ZIPPY_HOME
    $ git clone https://github.com/graalvm/graal-core.git
    $ echo "JAVA_HOME=$JVMCI_HOME" > $ZIPPY_HOME/graal-core/mx.graal-core/env
    $ echo "DEFAULT_VM=server" >> $ZIPPY_HOME/graal-core/mx.graal-core/env
    $ cd graal-core
    $ git checkout graal-vm-0.20
    $ mx build
  ```
4. Add environment variables to `ZipPy` to make it aware of `Graal JVM`:

  ```sh
    $ echo "JAVA_HOME=$JVMCI_HOME" > $ZIPPY_HOME/zippy/mx.zippy/env
    $ echo "DEFAULT_VM=server" >> $ZIPPY_HOME/zippy/mx.zippy/env
    $ echo "DEFAULT_DYNAMIC_IMPORTS=graal-core" >> $ZIPPY_HOME/zippy/mx.zippy/env
    $ echo "ZIPPY_MUST_USE_GRAAL=1" >> $ZIPPY_HOME/zippy/mx.zippy/env
  ```

>Now you should have `zippy`, `truffle`, `graal-core` and `graal-jvmci-8` under the project root `$ZIPPY_HOME`.

## Building ZipPy

To build a suite and the suites it depends on, the `mx build` command is used:
```sh
    $ cd $ZIPPY_HOME/zippy
    $ mx spull
    $ mx build
```

The first build will also download various required libraries, so there must be a network connection.

> When using **Graal JVM**:

> On the first build, the build script might prompt you for a VM configuration to build.

> In general, choosing the `server` configuration is advised.

> For details, see [Graal Instructions](https://wiki.openjdk.java.net/display/Graal/Instructions).


### With an existing ZipPy checkout:

If your starting point is an existing checkout of ZipPy, please refer to the following steps.

1. Make sure that you have `mx` installed (refer to the section above to installed it) and updated `cd $MX_HOME; git pull`.

>This is necessary because `mx`'s default _suite model_ is _sibling model_, which means that imported suites are placed with the primary suite under the same directory (`$ZIPPY_HOME`). It is better to keep the entire project in its own directory (`$ZIPPY_HOME`).

2. Update imported suites:
```sh
    $ cd $ZIPPY_HOME/zippy
    $ mx spull
```


## Running ZipPy

After building, running ZipPy can be done with `mx python`.

    $ mx python <file.py>

Sadly, interactive shell and many of the CPython command line options are not yet implemented...

## Unittest

The subproject `edu.uci.python.test` includes a set of tests that we currently use. The `mx unittest` command runs all JUnit test it can find in the current _suite_. The following command runs all the unit tests with their class paths matching the pattern, `python.test`.

    $ mx unittest python.test

Alternatively, you can run

    $ mx gate --tags pythontest


## Benchmarking

Benchmarks are located in `zippy/benchmark`. One can use the `mx python` command to run each benchmark separately.

## Build Status
-------

## ZipPy [![Build Status](https://travis-ci.org/securesystemslab/zippy.svg?branch=master)](https://travis-ci.org/securesystemslab/zippy) ##

|                 | Standard JVM  | Graal JVM   |
| :------------------: |:-------------:| :----------:|
| Linux Ubuntu 14.04.4  | [![Build Status](https://badges.herokuapp.com/travis/securesystemslab/zippy?env=ZIPPY_JDK_TYPE=STANDARD_LINUX&label=Standard%20JVM)](https://travis-ci.org/securesystemslab/zippy)  | [![Build Status](https://badges.herokuapp.com/travis/securesystemslab/zippy?env=ZIPPY_JDK_TYPE=GRAALJVM_LINUX&label=Graal%20JVM)](https://travis-ci.org/securesystemslab/zippy) |
| Mac OSX 10.11 | [![Build Status](https://badges.herokuapp.com/travis/securesystemslab/zippy?env=ZIPPY_JDK_TYPE=STANDARD_OSX&label=Standard%20JVM)](https://travis-ci.org/securesystemslab/zippy)  | [![Build Status](https://badges.herokuapp.com/travis/securesystemslab/zippy?env=ZIPPY_JDK_TYPE=GRAALJVM_OSX&label=Graal%20JVM)](https://travis-ci.org/securesystemslab/zippy) |

-------
## Contribution

Yes we need help to push the completeness of ZipPy!

No lawyer BS. Simply raise an issue or submit a pull request when you feel like to.

## Author

Wei Zhang, Facebook, Inc.

Mohaned Qunaibit, University of California Irvine
