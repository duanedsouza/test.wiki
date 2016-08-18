# Building DC/OS
DC/OS master branch has been successfully built on Linux on z Systems. The following instructions can be used on RHEL 7.2, SLES 12(SP1) and Ubuntu 16.04.

#### General Notes: ####
i) When following the steps below please use a standard permission user unless otherwise specified.

ii) A directory  ```/<source_root>/ ``` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it.

### Prerequisites: ###
*	**git 1.8.5** or above -- Instructions for building git can be found [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

    _**Note:**_ git version 2.2.1 is preferred on RHEL 7.2.
	
 
*	 **Docker** -- Instructions for building Docker can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html).

	
*	 **Python 3.4** -- Instructions for building Python 3.4.3 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.4.3).

    _**Note:**_ Python 3.4 and pip3 should be the default python/pip available.
	
	
*	 **s390x/debian image**(For RHEL & SLES only) -- Create a container with the following s390x/debian image installed on it.

    Install the following dependencies:
	```
	docker run --name debian -it s390x/debian /bin/bash
	
	apt-get install sudo libreadline-dev libncurses5-dev
	apt-get remove openssl curl
	```
	
	_**Note:**_ Remove any installed versions of curl and openssl as we will install both packages from source as the versions available in the repo are older than required for RHEL 7.2.
	
	* Install OpenSSL version 1.0.2g in ur s390x/debian image using following steps:
	```
	mkdir /<source_root>/
	cd /<source_root>/
	git clone https://github.com/openssl/openssl.git
	cd openssl
	git checkout OpenSSL_1_0_2g
	./Configure
	./config
	make depend
	make
	make install
	```
	
	* Build Curl from source
	```
	cd /<source_root>/
	git clone https://github.com/curl/curl.git
	cd curl
	git checkout 7_42
	export LD_LIBRARY_PATH="/<source_root>/openssl":$LD_LIBRARY_PATH 	// PATH where openssl lib files are stored.
	./configure --with-ssl
	make
	make test
	make install
	curl --version
	```
	
	_**Note:**_ After building curl and openssl from source verify the output of curl --version, it will show the openssl version linked with it, it should match with the currently built from source version.


*	 **golang 1.5.2 image** or above -- Instructions for building golang image can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).

	_**Note:**_ For RHEL 7.2 we need to install 'make', as well as install git 2.2.1 from source in the golang image as a dependency.

	To create an image of the golang container do the following for example:
	```
	docker commit <container-id> golang:1.6
	```
	
	_**Note:**_ GOPATH variable needs to be set. Create a dockerfile and execute it to add GOPATH to the environment as shown below:

	```
	$vi Dockerfile
	```
	
	Add the following:
	```
	FROM golang:1.6
	ENV GOPATH /go
	```
	
	Build the dockerfile
	```
	docker build -t golang:1.6 .
	```

	
*	 **jplock/zookeeper image** -- Instructions for building zookeeper image can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-ZooKeeper).


### 1. Install dependencies
SLES12(SP1):
```
sudo zypper install -y 
```

RHEL7:
```
sudo pip3 install tox
```

Ubuntu 16.04:
```
apt-get install -y 
```

### 2. Edit the following files to replace s390x/ubuntu with s390X/debian image(For RHEL & SLES only).
```
 /<source_root>/dcos/pkgpanda/build/__init__.py
 /<source_root>/dcos/pkgpanda/build/tests/resources-nonbootstrapable/single_source_corrupt/buildinfo.json
 /<source_root>/dcos/pkgpanda/build/tests/resources/base/buildinfo.json
 /<source_root>/dcos/pkgpanda/build/tests/resources/single_source/buildinfo.json
 /<source_root>/dcos/pkgpanda/build/tests/resources/single_source_extra/buildinfo.json
 /<source_root>/dcos/pkgpanda/build/tests/resources/url_extract-tar/buildinfo.json
 /<source_root>/dcos/pkgpanda/build/tests/resources/url_extract-zip/buildinfo.json
 /<source_root>/dcos/pkgpanda/build/tests/test_build.py
 /<source_root>/dcos/pkgpanda/docker/dcos-builder/Dockerfile
 /<source_root>/dcos/gen/installer/bash/Dockerfile.in
```


### 3. Modify the dcos-builder dockerfile(For RHEL & SLES only).

```
$ vi /<source_root>/dcos/pkgpanda/docker/dcos-builder/Dockerfile 
```

Modify the file with the following and also add the below 2 environment variables:
```
FROM s390x/debian
.
.
.

#  libcurl4-openssl-dev \
.
#  curl \
.
linux-headers-3.16.0-4-all-s390x
.
gettext-base \
unzip

ENV SASL_PATH /usr/lib/s390x-linux-gnu/sasl2
ENV LD_LIBRARY_PATH /<source_root>/openssl
```

_**Note:**_ Also replace the linux-headers-3.19.* with linux-headers-3.16.0-4-all-s390x(available for s390x/debian). Not to forget commenting out curl and libcurl4-openssl-dev.
 

### 4. Configure, test and build DC/OS

* Get the source

```
cd /<source_root>/
git clone https://github.com/dcos/dcos.git
cd dcos/
```

* Run local code quality tests
```
cd /<source_root>/dcos
tox
```

_**Note:**_ 
If Test-case failures related to ssh are seen, do the following:

Edit the sshd config file 

In /etc/ssh/sshd_config  change the value of following 2 parameters:
```
$vi /etc/ssh/sshd_config

PermitRootLogin without-password
PermitEmptyPasswords yes
```
	
Restart the service
```
Service sshd restart
```
	

* Build DC/OS
```
cd /<source_root>/dcos
./build_local.sh
```

_**Note:**_ 

i) If u get an error with luaJIT in the adminrouter package do the below:

```
$vi /<source_root>/dcos/packages/adminrouter/build
```
Add the below line 
```
--without-http_rewrite_module \
```
Replace '--with-luajit' and '/lib/*-linux-gnu/libpcre.so.3' with the below:
```
--with-lua51
/lib/s390x-linux-gnu/libpcre.so.3
```

ii) For dcos-oauth and mesos packages, the buildinfo.json file needs to refer to the gitlab link.

iii) For exec format error at package mesos-dns do the following:

```
$ vi /<source_root>/dcos/packages/mesos-dns/buildinfo.json
```
Change to the appropriate golang image as shown below.
```
  "docker": "golang:1.6",
  "single_source" : {
    "kind": "git",
    "git": "https://github.com/mesosphere/mesos-dns.git",
    "ref": "3d42620a12936fccf77435526f5aaee0fb409416",
    "ref_origin": "master"
  },
  "username": "dcos_mesos_dns"
```

## Reference:

(https://github.com/dcos/dcos/tree/master/packages)

