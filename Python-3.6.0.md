# Building Python 3.6.x

Below versions of Python are available in respective distributions at the time of this recipe creation:
*    SLES 12, 12 SP1 and 12 SP2 have `3.4.5`
*    Ubuntu 16.04 and 16.10 have `3.5.1`

The instructions provided below specify the steps to build Python version 3.6.0 on IBM z Systems for following distributions:
* RHEL (6.8, 7.1, 7.2, 7.3)
* SLES (11 SP4, 12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and installing Python 3.x
#### 1.1) Install dependencies

* RHEL (6.8)
  ```bash
  sudo yum install gcc gcc-c++ make ncurses patch xz xz-devel wget tar
  ```

* RHEL (7.1, 7.2, 7.3)
  ```bash
  sudo yum install gcc gcc-c++ make ncurses patch wget tar
  ```

* SLES (11 SP4)
  ```bash
  sudo zypper install gcc gcc-c++ make ncurses patch zlib zlib-devel wget tar xz awk
  ```

* SLES (12, 12 SP1, 12 SP2)
  ```bash
  sudo zypper install gcc gcc-c++ make ncurses patch wget tar
  ```

* Ubuntu (16.04, 16.10)
  ```bash
  sudo apt-get update
  sudo apt-get install gcc g++ make libncurses5-dev libreadline6-dev libssl-dev libgdbm-dev libc6-dev libsqlite3-dev libbz2-dev xz-utils patch wget tar curl patch bzip2
  ```

#### 1.2) Download source code
```bash
cd /<source_root>/
wget https://www.python.org/ftp/python/3.6.0/Python-3.6.0.tar.xz
tar -xvf Python-3.6.0.tar.xz
```

#### 1.3) Configure the build
Skipping the prefix will result in installing Python in default location `/usr/local`.
```bash
cd /<source_root>/Python-3.6.0
./configure --prefix=<build-location> --exec-prefix=<build-location>
```
For instance,
```bash
cd /<source_root>/Python-3.6.0
./configure --prefix=/usr/local --exec-prefix=/usr/local
```

#### 1.4) Build the source
```bash
cd /<source_root>/Python-3.6.0
make
```

#### 1.5) Install the binaries
```bash
cd /<source_root>/Python-3.6.0
sudo make install
```

## Step 2: Testing (Optional)
#### 2.1) Run the functional verification test suites
```bash
cd /<source_root>/Python-3.6.0
make test
```

#### 2.2) Make verbose test suite (Optional)
```bash
cd /<source_root>/Python-3.6.0
./python Lib/test/regrtest.py -v test_<suite_name>
```
For instance,
```bash
cd /<source_root>/Python-3.6.0
./python Lib/test/regrtest.py -v test_posix
```

## References:
[Release notes for Python 3.6.0](https://www.python.org/downloads/release/python-360/).