# Building Mesosphere DC/OS
DC/OS is a distributed operating system which is based on the distributed systems kernel of Apache Mesos. It allows the user to manage several systems and their resources automatically including the process management as well as scheduling thereby making the management of distributed services a lot easier and simpler.

DCOS 1.8 has been successfully built and verified on Linux on IBM Z at the time of creation of these build instructions. Following instructions can be used on RHEL 7.3.

Please note that the following instructions are just for reference. Since this is not the latest version of DC/OS, you might face issues like failures while downloading some packages which might have been outdated by the time.

### _**General Notes:**_
* _Execute the following steps as a root user._
* _A directory  ```/<source_root>/ ``` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _A directory  ```/<nginx_server_repo>/ ``` will be referred to in these instructions, this is a directory path where the tar files for any packages built locally and need to be hosted will be copied and hosted using nginx._
* _A label ```<nginx_server_ip_hostname>``` will be referred to in these instructions, this is the ip-address or hostname of the server on which nginx is running._
* _A label ```<nginx_server_port>``` will be referred to in these instructions, this is the port-number specified in ```/<nginx_server_repo>/nginx.conf``` of the server-port where nginx is listening. By default it is 8080._
* _A label ```<sha1-checksum>``` will be referred to in these instructions, this is the sha1 checksum for the packages built from source and hosted on the nginx-server. To compute the sha1-sum of a file use the command ```sha1sum <file-name>```._
* _A label ```<agent-private-ip>``` will be referred to in these instructions, this is the private ip address of the private agent node of the DC/OS cluster._
* _A label ```<master-private-ip>``` will be referred to in these instructions, this is the private ip address of the master node of the DC/OS cluster._
* _A label ```<public-agent-private-ip>``` will be referred to in these instructions, this is the private ip address of the public agent node of the DC/OS cluster._
* _A label ```<dns-server>``` will be referred to in these instructions, this is the local DNS server._

## Prerequisites
#### 1) Git 1.8.5 or above

Instructions for building git from source can be found below:
* Use the following command to obtain additional pre-built dependencies

```shell
yum install autoconf perl-devel zlib-devel make curl-devel expat-devel gettext-devel openssl-devel gcc
```

* Download the git source code
```shell
cd /<source_root>/
wget https://github.com/git/git/archive/v2.2.1.tar.gz
tar -xf v2.2.1.tar.gz
```

* Build and install git
```shell
cd /<source_root>/git-2.2.1
make configure
./configure --prefix=/usr
make
make install
```

* **(Optional)** Verify the git installation 

Following command should display the version of git that has been built, i.e. "git version 2.2.1"   

```shell
git --version
```
 _**Note:**_ git version 2.2.1 is preferred on RHEL 7.3.
	
 
#### 2) Docker

Install docker on the bootstrap node as well as on all the nodes of cluster. Ensure that the docker version installed must be between 1.9.x - 1.11.x and the docker service should be started in overlay storage driver mode. 

Instructions for building Docker can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html).

	
#### 3) Python 3.4 or above

Instructions for building Python 3.4.3 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.4.3).

_**Note:**_ Ensure that all Python dependencies are installed, for example, readline-devel, sqlite-devel, pyliblzma etc. These can be identified by looking at the log while running configure or at the end of the make logs where it mentions "optional modules were not found".

	
#### 4) s390x/ubuntu docker image with Python 3.4.3

Create a container with the base image as s390x/ubuntu. Install the following dependencies:

```
apt-get update
apt-get install -y wget tar xz-utils gcc make sudo patch tcl-tls libreadline-dev libssl-dev python-lzma libncurses5-dev libncurses5 ncurses-base libpcre3 libpcre3-dev
```
	
Build and install Python 3.4.3 by following the instructions mentioned [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.4.3).
	
_**Note:**_ Install Python 3.4 in the s390x/ubuntu image before saving/committing it. Verify pip and execute the steps mentioned below.
```
ln -s /usr/local/bin/pip3.4 /usr/local/bin/pip
pip --version
```

	
#### 5) Golang 1.6 docker image 

Golang 1.6 is available in the repo for ubuntu, if not instructions for building golang image can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7).

Create a Dockerfile and execute it to add GOPATH to the environment as shown below:

Add the following content to the Dockerfile.
```
FROM s390x/ubuntu
RUN apt-get install -y git make golang
ENV GOPATH /go
```
Build the dockerfile
```
docker build -t golang:1.6 .
```

	
#### 6) jplock/zookeeper docker image 

Create a jplock/zookeeper image using the dockerfile with following content:
```
FROM s390x/ubuntu

ARG MIRROR=http://apache.mirrors.pair.com
ARG VERSION=3.4.8

LABEL name="zookeeper" version=$VERSION

RUN apt-get update -y
RUN apt-get upgrade -y
RUN apt-get install -y openjdk-8-jdk wget \
&& wget -q -O - $MIRROR/zookeeper/zookeeper-$VERSION/zookeeper-$VERSION.tar.gz | tar -xzf - -C /opt \
&& mv /opt/zookeeper-$VERSION /opt/zookeeper \
&& cp /opt/zookeeper/conf/zoo_sample.cfg /opt/zookeeper/conf/zoo.cfg \
&& mkdir -p /tmp/zookeeper

EXPOSE 2181 2888 3888

WORKDIR /opt/zookeeper

VOLUME ["/opt/zookeeper/conf", "/tmp/zookeeper"]

ENTRYPOINT ["/opt/zookeeper/bin/zkServer.sh"]
CMD ["start-foreground"]
```
	
Build the dockerfile
```
docker build -t jplock/zookeeper .
```


#### 7) Alpine:3.4 docker image 

Create a tag for the alpine image using the s390x/ubuntu image as shown below:
```
docker tag s390x/ubuntu alpine:3.4
```


#### 8)  node:4.4.4 docker image 

Create a node image using the dockerfile with following content:
```
# Base image
FROM s390x/ubuntu

# The author
MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

RUN apt-get update && apt-get install -y git make gcc g++ python clang npm

RUN apt-get update -y && apt-get install -y flex bison gperf ruby libssl-dev libicu-dev libpng12-dev libjpeg-dev git-core
RUN git clone git://github.com/ariya/phantomjs.git /phantomjs

WORKDIR /phantomjs
RUN git checkout 2.1.1 && python build.py && cp bin/phantomjs /usr/local/bin/

RUN apt-get install -y autoconf
RUN apt-get clean

RUN ln -s /usr/bin/nodejs /usr/bin/node

CMD ["node"]
# End of Dockerfile
```
	
Build the dockerfile
```
docker build -t node:4.4.4 .
```


#### 9) nginx 1.10.3 

Build, install and configure nginx to host packages, like exhibitor(jna), mesos-dns, openresty, java and dvdcli, which will be built from the source. Instructions for building Nginx 1.10.3 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-NGINX).

Also create the nginx.conf file in directory ```/<nginx_server_repo>/```

_**Note:**_ While following the above instructions, modify the file ```/<nginx_server_repo>/nginx.conf``` to update the 'server' config for the nginx-server repo path and the port number it is listening on ```<nginx_server_port>``` and ```/<nginx_server_repo>/```.

```
server
{
 listen <nginx_server_port>;
 root /<nginx_server_repo>/;
 location /
```


#### 10) Java 1.8 openjdk 

Create a tarfile of the java binaries built and add the tar.gz file to ```/<nginx_server_repo>/```. Instructions for building java OpenJDK8 can be found below:
```
yum install mercurial libtool tar zip gcc-c++ wget make java-1.7.0-openjdk-devel unzip libXtst-devel libXt-devel libXrender-devel libXi-devel freetype-devel alsa-lib-devel cups-devel which hg libffi-devel
cd /<source_root>/
hg clone http://hg.openjdk.java.net/jdk8u/jdk8u60/
cd jdk8u60/
bash ./get_source.sh
bash ./configure --with-jvm-variants=zero
make DEBUG_BINARIES=true all
```
	
_**Note:**_  Copy the contents of ```build/linux-s390x-normal-zero-release/images/j2sdk-image/``` into a folder java and create a tar.gz file of the same to be copied to ```/<nginx_server_repo>/```.

	
#### 11) jna 4.3.0  

Build jna locally to generate jna.jar file to be copied to ```/<nginx_server_repo>/```. Instructions for building jna can be found below:

```
yum install -y java-1.8.0-openjdk java-1.8.0-openjdk-devel tar wget unzip curl which git gcc-c++ make automake autoconf libtool libstdc++-static tar wget patch words libXt-devel libX11-devel texinfo ant ant-junit
cd /<source_root>/
unset JAVA_TOOL_OPTIONS
export LANG="en_US.UTF-8"
export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
export JAVA_HOME=/usr/lib/jvm/java
export _JAVA_OPTIONS="-Xmx10g"
git clone https://github.com/java-native-access/jna.git
cd jna
git checkout 4.3.0
ant
```
	
_**Note:**_ The build might fail due to some dependency issue, although jna.jar will still be created in ```/<source_root>/jna/dist```. Copy the jar to ```/<nginx_server_repo>/```.


#### 12) mesos-dns v0.5.3-rc1 

Build mesos-dns locally to generate the binary to be copied to ```/<nginx_server_repo>/```. Instructions for building mesos-dns can be found [here](https://open.mesosphere.com/advanced-course/building-and-running-mesos-dns/).

To build mesos-dns you need to install go. Instructions for building go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).
	
_**Note:**_ The binary for mesos-dns will be generated in the mesos-dns source directory itself.


#### 13) Openresty 1.9.15.1 

Download the openresty tarfile and extract it. Download Luajit v2.1 and replace the contents of LuaJIT-2.1-* folder in openresty's bundle folder with the same as shown below:
	
```
cd /<source_root>/
wget https://openresty.org/download/openresty-1.9.15.1.tar.gz
tar -xzf openresty-1.9.15.1.tar.gz
git clone https://github.com/linux-on-ibm-z/LuaJIT.git
cd LuaJIT
git checkout v2.1
rm -rf /<source_root>/openresty-1.9.15.1/bundle/LuaJIT-2.1-20160517/*
cp -r /<source_root>/LuaJIT/* /<source_root>/openresty-1.9.15.1/bundle/LuaJIT-2.1-20160517/
```

Create a tarfile of the openresty folder and copy the tar.gz file to ```/<nginx_server_repo>/```.


#### 14) dvdcli v0.1.0-s390x 

Create a tarfile of dvdcli by building it from source and add the tar.gz file to ```/<nginx_server_repo>/```. Instructions for building dvdcli can be found below:

```
cd /<source_root>/
git clone https://github.com/linux-on-ibm-z/dvdcli
cd dvdcli/
git checkout v0.1.0-s390x
make all
```
	
_**Note:**_ The dvdcli binary can be found by checking the path mentioned in the console log by looking for the following ```The dvdcli binary is 8MB and located at:```. Create a tar.gz of the binary and copy it to ```/<nginx_server_repo>/```.


#### 15) Mesosphere/mesos  

Create a tarfile of mesos source code by downloading it locally and modifying the 3rdparty/leveldb-1.4.patch file. Copy the tar.gz file to ```/<nginx_server_repo>/```.

Clone mesos from mesosphere/mesos and checkout to branch dcos-mesos-1.0.x-7b322c9 as shown below:
```
cd /<source-root>/
git clone https://github.com/mesosphere/mesos.git
cd mesos
git checkout dcos-mesos-1.0.x-7b322c9
vi /<source-root>/mesos/3rdparty/leveldb-1.4.patch
```

Replace the content of the existing leveldb-1.4.patch file with the below:
```
	diff --git a/build_detect_platform b/build_detect_platform
	index b71bf02..864e5fb 100755
	--- a/build_detect_platform
	+++ b/build_detect_platform
	@@ -128,24 +128,8 @@ EOF
			 COMMON_FLAGS="$COMMON_FLAGS -DLEVELDB_PLATFORM_POSIX"
		 fi
	 
	-    # Test whether Snappy library is installed
	-    # http://code.google.com/p/snappy/
	-    $CXX $CFLAGS -x c++ - -o /dev/null 2>/dev/null  <<EOF
	-      #include <snappy.h>
	-      int main() {}
	-EOF
	-    if [ "$?" = 0 ]; then
	-        COMMON_FLAGS="$COMMON_FLAGS -DSNAPPY"
	-        PLATFORM_LDFLAGS="$PLATFORM_LDFLAGS -lsnappy"
	-    fi
	+# Removed tests for TCMALLOC and SNAPPY to prevent additional dependencies.
	 
	-    # Test whether tcmalloc is available
	-    $CXX $CFLAGS -x c++ - -o /dev/null -ltcmalloc 2>/dev/null  <<EOF
	-      int main() {}
	-EOF
	-    if [ "$?" = 0 ]; then
	-        PLATFORM_LDFLAGS="$PLATFORM_LDFLAGS -ltcmalloc"
	-    fi
	 fi
	 
	 PLATFORM_CCFLAGS="$PLATFORM_CCFLAGS $COMMON_FLAGS"
	diff --git a/port/build_detect_platform b/port/build_detect_platform
	--- a/port/atomic_pointer.h  2016-03-08 13:44:18.301665963 +0000
	+++ b/port/atomic_pointer.h  2016-03-08 13:44:41.051665963 +0000
	@@ -36,6 +36,8 @@
	 #define ARCH_CPU_X86_FAMILY 1
	 #elif defined(__ARMEL__)
	 #define ARCH_CPU_ARM_FAMILY 1
	+#elif defined(__s390x__) || defined(__s390__)
	+#define ARCH_CPU_S390_FAMILY 1
	 #endif

	 namespace leveldb {
	@@ -83,6 +85,14 @@
	 }
	 #define LEVELDB_HAVE_MEMORY_BARRIER

	+// S390
	+#elif defined(ARCH_CPU_S390_FAMILY)
	+
	+inline void MemoryBarrier() {
	+  asm volatile("bcr 15,0" : : : "memory");
	+}
	+#define LEVELDB_HAVE_MEMORY_BARRIER
	+
	 #endif

	 // AtomicPointer built using platform-specific MemoryBarrier()
	@@ -137,6 +147,7 @@
	 #undef LEVELDB_HAVE_MEMORY_BARRIER
	 #undef ARCH_CPU_X86_FAMILY
	 #undef ARCH_CPU_ARM_FAMILY
	+#undef ARCH_CPU_S390_FAMILY

	 }  // namespace port
	 }  // namespace leveldb
	diff --git a/port/port_posix.h b/port/port_posix.h
	index 485ad10..6a81431 100644
	--- a/port/port_posix.h
	+++ b/port/port_posix.h
	@@ -7,14 +7,19 @@
	 #ifndef STORAGE_LEVELDB_PORT_PORT_POSIX_H_
	 #define STORAGE_LEVELDB_PORT_PORT_POSIX_H_
	 
	+#undef PLATFORM_IS_LITTLE_ENDIAN
	 #if defined(OS_MACOSX)
	   #include <machine/endian.h>
	+  #if defined(__DARWIN_LITTLE_ENDIAN) && defined(__DARWIN_BYTE_ORDER)
	+    #define PLATFORM_IS_LITTLE_ENDIAN \
	+        (__DARWIN_BYTE_ORDER == __DARWIN_LITTLE_ENDIAN)
	+  #endif
	 #elif defined(OS_SOLARIS)
	   #include <sys/isa_defs.h>
	   #ifdef _LITTLE_ENDIAN
	-    #define LITTLE_ENDIAN
	+    #define PLATFORM_IS_LITTLE_ENDIAN true
	   #else
	-    #define BIG_ENDIAN
	+    #define PLATFORM_IS_LITTLE_ENDIAN false
	   #endif
	 #elif defined(OS_FREEBSD) || defined(OS_OPENBSD) || defined(OS_NETBSD) ||\
		   defined(OS_DRAGONFLYBSD)
	@@ -31,10 +36,8 @@
	 #include <string>
	 #include "port/atomic_pointer.h"
	 
	-#ifdef LITTLE_ENDIAN
	-#define IS_LITTLE_ENDIAN true
	-#else
	-#define IS_LITTLE_ENDIAN (__BYTE_ORDER == __LITTLE_ENDIAN)
	+#ifndef PLATFORM_IS_LITTLE_ENDIAN
	+  #define PLATFORM_IS_LITTLE_ENDIAN (__BYTE_ORDER == __LITTLE_ENDIAN)
	 #endif
	 
	 #if defined(OS_MACOSX) || defined(OS_SOLARIS) || defined(OS_FREEBSD) ||\
	@@ -54,7 +57,8 @@
	 namespace leveldb {
	 namespace port {
	 
	-static const bool kLittleEndian = IS_LITTLE_ENDIAN;
	+static const bool kLittleEndian = PLATFORM_IS_LITTLE_ENDIAN;
	+#undef PLATFORM_IS_LITTLE_ENDIAN
	 
	 class CondVar;
	 
	diff --git a/util/coding_test.cc b/util/coding_test.cc
	index 4cc856c..2c52b17 100644
	--- a/util/coding_test.cc
	+++ b/util/coding_test.cc
	@@ -51,6 +51,29 @@ TEST(Coding, Fixed64) {
	   }
	 }
	 
	+// Test that encoding routines generate little-endian encodings
	+TEST(Coding, EncodingOutput) {
	+  std::string dst;
	+  PutFixed32(&dst, 0x04030201);
	+  ASSERT_EQ(4, dst.size());
	+  ASSERT_EQ(0x01, static_cast<int>(dst[0]));
	+  ASSERT_EQ(0x02, static_cast<int>(dst[1]));
	+  ASSERT_EQ(0x03, static_cast<int>(dst[2]));
	+  ASSERT_EQ(0x04, static_cast<int>(dst[3]));
	+
	+  dst.clear();
	+  PutFixed64(&dst, 0x0807060504030201ull);
	+  ASSERT_EQ(8, dst.size());
	+  ASSERT_EQ(0x01, static_cast<int>(dst[0]));
	+  ASSERT_EQ(0x02, static_cast<int>(dst[1]));
	+  ASSERT_EQ(0x03, static_cast<int>(dst[2]));
	+  ASSERT_EQ(0x04, static_cast<int>(dst[3]));
	+  ASSERT_EQ(0x05, static_cast<int>(dst[4]));
	+  ASSERT_EQ(0x06, static_cast<int>(dst[5]));
	+  ASSERT_EQ(0x07, static_cast<int>(dst[6]));
	+  ASSERT_EQ(0x08, static_cast<int>(dst[7]));
	+}
	+
	 TEST(Coding, Varint32) {
	   std::string s;
	   for (uint32_t i = 0; i < (32 * 32); i++) {
```

Commit the changes to the local mesos git repo using the commands mentioned below inside directory ```/<source-root>/mesos/```:
```
git add .
git commit -m "commit message"
```

Create a tar.gz file of the same. Copy the tarfile to ```/<nginx_server_repo>/```.


#### 16) GCC 5.4.0 

The following error is noticed in the mesos-master logs if gcc requirement is not met:
```"/lib64/libstdc++.so.6: version `GLIBCXX_3.4.21' not found"```.
	
GCC 5.4.0 needs to be installed on all the cluster nodes. Follow the instructions below:
```
yum install wget tar make flex gcc gcc-c++ gcc-devel.s390 binutils-devel bzip2
cd /<source_root>/
wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-5.4.0/gcc-5.4.0.tar.gz
tar xzf gcc-5.4.0.tar.gz
cd /<source_root>/gcc-5.4.0/
./contrib/download_prerequisites

mkdir -p /<source_root>/gccbuild
cd /<source_root>/gccbuild

../gcc-5.4.0/configure \
--prefix="/usr" \
--enable-shared --with-system-zlib --enable-threads=posix \
--enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function \
--enable-languages="c,c++" --disable-bootstrap --disable-multilib

make all
make install

export LD_LIBRARY_PATH='/usr/$LIB'
```

Make sure the default gcc libraries point to gcc 5.4.0. To achieve this, specify an installation directory like ```/usr``` or whichever is the default gcc installation directory, to be passed to the ```--prefix``` flag while executing the above mentioned ```../gcc-5.4.0/configure``` step.


#### 17) Additional requirements for the DC/OS cluster nodes

Run the following commands on all the nodes of cluster which are necessary for the installation of DC/OS.
```
# Disable SELinux
sed -i 's/SELINUX=enforcing/SELINUX=permissive/g' /etc/selinux/config

# Install necessary dependencies
yum install --assumeyes --tolerant perl tar xz unzip curl bind-utils net-tools ipset libtool-ltdl rsync

# Create a group named docker
/usr/sbin/groupadd -f docker

# Create a group named nogroup
/usr/sbin/groupadd -f nogroup
```
Reboot all the cluster nodes using command ```reboot -f``` to take the SELinux change into effect .


#### 18) Copy ssh_key to all the DC/OS cluster nodes
	
While installing DC/OS, bootstrap node needs to connect to cluster and install the dcos for which public ssh_key of bootstrap node is needed to be copied to known hosts of cluster nodes. Follow the below mentioned command to achieve the same for all cluster nodes:
```
ssh-copy-id -i /root/.ssh/id_rsa.pub root@<node-ip-address>
```

Replace the ```<node-ip-address>``` with the ip address of the cluster node for which you are copying the ssh_key. This has to be done for all the cluster nodes.


## Build and Install DC/OS

### 1. Install dependencies 
```
pip3 install tox
```

### 2. Get the source
```
cd /<source_root>/
git clone https://github.com/linux-on-ibm-z/dcos.git
cd dcos/
git checkout 1.8_s390x
```

### 3. Replace ubuntu:14.04.4 with s390x/ubuntu image
Edit the respective files using commands mentioned below for DCOS to work for s390x architecture:
```
sed -i 's/ubuntu\:14\.04\.4/s390x\/ubuntu/g' /<source_root>/dcos/pkgpanda/build/__init__.py
sed -i 's/ubuntu\:14\.04\.4/s390x\/ubuntu/g' /<source_root>/dcos/pkgpanda/build/tests/resources-nonbootstrapable/single_source_corrupt/buildinfo.json
sed -i 's/ubuntu\:14\.04\.4/s390x\/ubuntu/g' /<source_root>/dcos/pkgpanda/build/tests/resources/base/buildinfo.json
sed -i 's/ubuntu\:14\.04\.4/s390x\/ubuntu/g' /<source_root>/dcos/pkgpanda/build/tests/resources/single_source/buildinfo.json
sed -i 's/ubuntu\:14\.04\.4/s390x\/ubuntu/g' /<source_root>/dcos/pkgpanda/build/tests/resources/single_source_extra/buildinfo.json
sed -i 's/ubuntu\:14\.04\.4/s390x\/ubuntu/g' /<source_root>/dcos/pkgpanda/build/tests/resources/url_extract-tar/buildinfo.json
sed -i 's/ubuntu\:14\.04\.4/s390x\/ubuntu/g' /<source_root>/dcos/pkgpanda/build/tests/resources/url_extract-zip/buildinfo.json
sed -i 's/ubuntu\:14\.04\.4/s390x\/ubuntu/g' /<source_root>/dcos/pkgpanda/build/tests/test_build.py
sed -i 's/ubuntu\:14\.04\.4/s390x\/ubuntu/g' /<source_root>/dcos/pkgpanda/docker/dcos-builder/Dockerfile
sed -i 's/ubuntu\:14\.04\.4/s390x\/ubuntu/g' /<source_root>/dcos/pkgpanda/build/tests/resources/variant/ee.buildinfo.json
sed -i 's/ubuntu\:14\.04\.4/s390x\/ubuntu/g' /<source_root>/dcos/pkgpanda/build/tests/resources/variant/downstream.buildinfo.json
```
_**Note:**_ The file "ee.buildinfo.json" is for 1.8 branch whereas "downstream.buildinfo.json" is in 1.8.7 branch.

### 4. Add additional dependencies to gen installer Dockerfile
Create a patch file with the following content:
```
diff --git a/gen/installer/bash/Dockerfile.in b/gen/installer/bash/Dockerfile.in
index 35bc92b..6bb9cc8 100644
--- a/gen/installer/bash/Dockerfile.in
+++ b/gen/installer/bash/Dockerfile.in
@@ -2,8 +2,8 @@ FROM alpine:3.4
 MAINTAINER help@dcos.io

 WORKDIR /
-RUN apk add --update curl ca-certificates git openssh tar xz zlib && rm -rf /var/cache/apk/*
-RUN curl -fLsS --retry 20 -Y 100000 -y 60 -o glibc-2.23-r3.apk https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-2.23-r3.apk && apk --allow-untrusted add glibc-2.23-r3.apk && rm glibc-2.23-r3.apk && rm -rf /var/cache/apk/*
+RUN apt-get update
+RUN apt-get install -y curl ca-certificates git ssh tar xz-utils glibc-source zlib1g-dev zlibc
 VOLUME ["/genconf"]

 EXPOSE 9000
```
Run the patch file as shown below:
```
cd /<source_root>/dcos
git apply <path-to-patchfile>
``` 
 
### 5. Change git URL of dcos-installer-ui and use node:4.4.4 image in dcos-installer-ui package buildinfo file

To use node:4.4.4 image instead of node:4.2.6 and update URL for ansi-styles package, create a patch file with the following content:
```
diff --git a/packages/dcos-installer-ui/buildinfo.json b/packages/dcos-installer-ui/buildinfo.json
index 6640f8e..050b56a 100644
--- a/packages/dcos-installer-ui/buildinfo.json
+++ b/packages/dcos-installer-ui/buildinfo.json
@@ -1,9 +1,9 @@
 {
-  "docker": "node:4.2.6",
+  "docker": "node:4.4.4",
   "single_source": {
     "kind": "git",
-    "git": "https://github.com/dcos/dcos-installer-ui.git",
-    "ref": "323de0ef8bf8ce67f91e3f12a33e0d8ba8f4a2c3",
+    "git": "https://github.com/linux-on-ibm-z/dcos-installer-ui.git",
+    "ref": "d0bad94244a22f2fd6a7465345fca2440b8f6d80",
     "ref_origin": "release/1.7"
   }
 }
``` 
Run the patch file as shown below:
```
cd /<source_root>/dcos
git apply <path-to-patchfile>
``` 

### 6. Add required dependencies to the dcos-builder dockerfile
To add libboost, libpcre3 as dependencies and change version of linux-headers to latest one, create a patch file with the following content:
```
diff --git a/pkgpanda/docker/dcos-builder/Dockerfile b/pkgpanda/docker/dcos-builder/Dockerfile
index bc9d8b4..cc58f6c 100644
--- a/pkgpanda/docker/dcos-builder/Dockerfile
+++ b/pkgpanda/docker/dcos-builder/Dockerfile
@@ -32,8 +32,10 @@ RUN apt-get -qq update && apt-get -y install \
   libpopt-dev \
   libnl-3-dev \
   libnl-genl-3-dev \
-  linux-headers-3.19.0-21-generic \
+  linux-headers-4.4.0-57-generic \
   pkg-config \
   gettext-base \
-  unzip
+  unzip \
+  libboost-dev \
+  libpcre3-dev
 RUN pip install awscli
```
Run the patch file as shown below:
```
cd /<source_root>/dcos
git apply <path-to-patchfile>
``` 

### 7. Update the download URL for libsodium package
To edit the buildinfo file of libsodium package, create a patch file with the following content:
```
diff --git a/packages/libsodium/buildinfo.json b/packages/libsodium/buildinfo.json
index 19e9cf8..654e1d1 100644
--- a/packages/libsodium/buildinfo.json
+++ b/packages/libsodium/buildinfo.json
@@ -1,7 +1,7 @@
 {
   "single_source" : {
     "kind": "url_extract",
-    "url": "https://download.libsodium.org/libsodium/releases/libsodium-1.0.9.tar.gz",
-    "sha1": "6e886fa6c7b0c0dc8a9039f49e1b04532401a6ae"
+    "url": "https://download.libsodium.org/libsodium/releases/old/libsodium-1.0.9.tar.gz",
+    "sha1": "6e886fa6c7b0c0dc8a9039f49e1b04532401a6ae"
   }
 }
```
Run the patch file as shown below:
```
cd /<source_root>/dcos
git apply <path-to-patchfile>
``` 

### 8. Modify the build and buildinfo files for the packages that are hosted on nginx server in ```/<nginx_server_repo>/```

**8.1)** Modify the files listed below to update the buildinfo.json files to include the updated URL and sha1 of the packages hosted through nginx server in ```/<nginx_server_repo>/```.
```
/<source_root>/dcos/packages/dvdcli/buildinfo.json
/<source_root>/dcos/packages/mesos-dns/buildinfo.json
/<source_root>/dcos/packages/exhibitor/buildinfo.json
/<source_root>/dcos/packages/java/buildinfo.json
/<source_root>/dcos/packages/adminrouter/buildinfo.json 
```
_**Note:**_ Replace the URL as well as the sha1 in the above files, for the packages built and stored in ```/<nginx_server_repo>/```. For jna refer to the exhibitor buildinfo.json file and for Openresty refer to the adminrouter's buildinfo.json file.

**8.2)** Modify the files listed below to update the 'build' files for the packages that are built from source and hosted on nginx server in ```/<nginx_server_repo>/```
```
/<source_root>/dcos/packages/dvdcli/build
/<source_root>/dcos/packages/mesos-dns/build
/<source_root>/dcos/packages/exhibitor/build
```
_**Note:**_ Replace the file-path/file-names with the appropriate name/path to the package, look for " /pkg/src/". For dvdcli and mesos-dns you will find x86_64 or amd64 appended to the filename, you could replace it with the appropriate name of the package as hosted in ```/<nginx_server_repo>/```.

**8.3)** Modify the mesos buildinfo.json file to add the mesos tarfile that is hosted on nginx server
Create a patch file with the following content:
```
diff --git a/packages/mesos/buildinfo.json b/packages/mesos/buildinfo.json
index d449669..b3cb837 100644
--- a/packages/mesos/buildinfo.json
+++ b/packages/mesos/buildinfo.json
@@ -2,10 +2,9 @@
   "requires": ["openssl", "libevent", "curl"],
   "docker": "dcos-builder",
   "single_source" : {
-    "kind": "git",
-    "git": "https://github.com/linux-on-ibm-z/mesos.git",
-    "ref": "6921af97ff5173144025a142c65b9b834f05396d",
-    "ref_origin" : "0.28.x"
+    "kind": "url_extract",
+    "url": "http://<nginx_server_ip_hostname>:<nginx_server_port>/mesos.tar.gz",
+    "sha1": "<sha1-checksum>"
   },
   "environment": {
     "JAVA_LIBRARY_PATH": "/opt/mesosphere/lib",
```
_**Notes:**_ 
* In the above patch file replace ```<nginx_server_ip_hostname>:<nginx_server_port>``` and ```<sha1-checksum>``` with its corresponding values of the server where the mesos.tar.gz file is hosted.
* The sha1 checksum can be computed by running the command ```sha1sum <file-name>```.

Run the patch file as shown below:
```
cd /<source_root>/dcos
git apply <path-to-patchfile>
``` 

### 9. Additional patches
 Ensure all the patches specified below are applied before testing and building DC/OS.

**9.1)** Add version 1.8-dev instead of 1.8 to test_installer_backend.py.

To avoid test-case failures related to test_version, create a patch file with the following content:
```
diff --git a/pytest/test_installer_backend.py b/pytest/test_installer_backend.py
index e65d173..2d9d35c 100644
--- a/pytest/test_installer_backend.py
+++ b/pytest/test_installer_backend.py
@@ -23,7 +23,7 @@ def test_version(monkeypatch):
     monkeypatch.setenv('BOOTSTRAP_VARIANT', 'some-variant')
     version_data = subprocess.check_output(['dcos_installer', '--version']).decode()
     assert json.loads(version_data) == {
-        'version': '1.8-dev',
+        'version': '1.8',
         'variant': 'some-variant'
     }

```
Run the patch file as shown below:
```
cd /<source_root>/dcos
git apply <path-to-patchfile>
``` 

**9.2)** Add missing package azure-common 1.1.4 to dcos setup.py.

Tests may fail due to missing package azure-common 1.1.4, required by python. Create a patch file with the following content to avoid the same:
```
diff --git a/setup.py b/setup.py
index 7c0edcb..54ccf40 100644
--- a/setup.py
+++ b/setup.py
@@ -37,6 +37,7 @@ setup(
         # Pins taken from 'azure==2.0.0rc4'
         'msrest==0.4.0',
         'msrestazure==0.4.1',
+        'azure-common==1.1.4',
         'azure-storage==0.32.0',
         'azure-mgmt-network==0.30.0rc4',
         'azure-mgmt-resource==0.30.0rc4',
```
Run the patch file as shown below:
```
cd /<source_root>/dcos
git apply <path-to-patchfile>
``` 

**9.3)** To avoid failures in py34-pkgpanda-build module with ```test_build.py::test_bootstrap``` failing with the error ```tarfile.ReadError: file could not be opened successfully```, do the following:

Ensure that pyenv is installed and python 3.4.3 has been built without any missing dependencies.
pyenv can be installed using the steps below:
```
pip install --egg pyenv
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
pyenv install 3.4.3
pyenv virtualenv 3.4.3 dcos
pyenv activate dcos
```

_**Note:**_ Verify pip by running ```pip --version``` and execute the steps below if pip is not installed.
```
ln -s /usr/local/bin/pip3.4 /usr/local/bin/pip
pip --version
```

**9.4)** Add s390x-linux-gnu/libpcre.so.3 to the build file of adminrouter.

To avoid the failure with the error ```'cp: cannot stat '/lib/x86_64-linux-gnu/libpcre.so.3': No such file or directory'``` in the adminrouter package, libpcre.so.3 needs to be replaced with the one for s390x architecture. Create a patch file with the following content:
```
diff --git a/packages/adminrouter/build b/packages/adminrouter/build
index a1c56fa..4d22d4a 100755
--- a/packages/adminrouter/build
+++ b/packages/adminrouter/build
@@ -34,7 +34,7 @@ popd

 # Copy in needed libraries.
 mkdir -p "$PKG_PATH/lib"
-cp /lib/x86_64-linux-gnu/libpcre.so.3 "$PKG_PATH/lib/libpcre.so.3"
+cp /lib/s390x-linux-gnu/libpcre.so.3 "$PKG_PATH/lib/libpcre.so.3"

 systemd_master="$PKG_PATH"/dcos.target.wants_master/dcos-adminrouter.service
 mkdir -p "$(dirname "$systemd_master")"
```
Run the patch file as shown below:
```
cd /<source_root>/dcos
git apply <path-to-patchfile>
```

**9.5)** Add CPPFLAGS to the build file of ncurses package.

To bypass the error ```error: expected ')' before 'int'``` in the ncurses module in file lib_gen.c, add export CPPFLAGS="-P" to the build file of ncurses package. Create a patch file with the below content:
```
diff --git a/packages/ncurses/build b/packages/ncurses/build
index 28b87a6..e0bb43d 100755
--- a/packages/ncurses/build
+++ b/packages/ncurses/build
@@ -1,4 +1,5 @@
 #!/bin/bash
+export CPPFLAGS="-P"

 mkdir -p build
 pushd build
```
Run the patch file as shown below:
```
cd /<source_root>/dcos
git apply <path-to-patchfile>
```
	
**9.6)** Add boost to the build file of mesos package.

For auto_ptr deprecated error in mesos-modules, boost needs to be added to mesos build file using ```--with-boost``` parameter. Create a patch file with the following content:
```
diff --git a/packages/mesos/build b/packages/mesos/build
index d4098e6..48bc331 100755
--- a/packages/mesos/build
+++ b/packages/mesos/build
@@ -16,7 +16,8 @@ LIBS="-lssl -lcrypto" LDFLAGS="-L/opt/mesosphere/active/openssl/lib" "/pkg/src/m
   --with-ssl=/opt/mesosphere/active/openssl \
   --with-libevent=/opt/mesosphere/active/libevent \
   --with-curl=/opt/mesosphere/active/curl \
-  --sbindir="$PKG_PATH/bin"
+  --sbindir="$PKG_PATH/bin" \
+  --with-boost=/usr/include/boost
 # TODO(cmaloney): -j8 is almost certainly wrong.
 make -j8

```
Run the patch file as shown below:
```
cd /<source_root>/dcos
git apply <path-to-patchfile>
```
    
**9.7) Update the download URL for logrotate package.

For the error in the logrotate module where it fails to download the logrotate-3.9.1.tar.gz file, change the download URL  in the buildinfo.json file. Create a patch file with the following content:
```
diff --git a/packages/logrotate/buildinfo.json b/packages/logrotate/buildinfo.json
index 10f955e..a034940 100644
--- a/packages/logrotate/buildinfo.json
+++ b/packages/logrotate/buildinfo.json
@@ -1,7 +1,7 @@
 {
   "single_source": {
     "kind": "url_extract",
-    "url": "https://fedorahosted.org/releases/l/o/logrotate/logrotate-3.9.1.tar.gz",
+    "url": "http://pkgs.fedoraproject.org/repo/pkgs/logrotate/logrotate-3.9.1.tar.gz/4492b145b6d542e4a2f41e77fa199ab0/logrotate-3.9.1.tar.gz",
     "sha1": "7ba734cd1ffa7198b66edc4bca17a28ea8999386"
   }
 }
```
Run the patch file as shown below:
```
cd /<source_root>/dcos
git apply <path-to-patchfile>
```

### 10. Configure, test and build DC/OS
Tests and build will fail if the changes made so far are not committed. Ensure all the local repo changes have been committed or added to gitignore before proceeding to build. Follow the commands mentioned below to do the same:
```
cd /<source_root>/dcos
git add .
git commit -m "commit message"
```

**10.1)** Run local code quality tests 
  ```
  cd /<source_root>/dcos
  tox
  ```

**10.2)** Build DC/OS 
  ```
  cd /<source_root>/dcos
  ./build_local.sh
  ```

### 11. Installing DC/OS
After the build is complete and successful, all the artifacts needed for installation of DC/OS across the cluster will be generated at path ```$HOME/dcos-artifacts```. The DC/OS installation script will be generated inside directory ```$HOME/dcos-artifacts/testing/root/```.

Use the following commands to proceed through the installation of DC/OS:

**11.1)** Create a directory namely genconf that will hold three files, namely ssh-key, ip-detect and config.yaml, which are needed for installation of DC/OS through CLI.
  
  Execute the commands mentioned below:
  ```
  cd $HOME/dcos-artifacts/testing/root/
  mkdir -p genconf
  cd genconf
  ```

**11.2)** Create the ip-detect script
    
  The ip-detect script prints the ip address of every node to standard output when DC/OS is started which is needed for communication between nodes. Create a file named ```ip-detect``` with the following content:
  ```
  #!/bin/sh
  set -o nounset -o errexit
  
  # Get COREOS COREOS_PRIVATE_IPV4
  if [ -e /etc/environment ]
  then
    set -o allexport
    . /etc/environment
    set +o allexport
  fi
  
  # Get the IP address of the interface specified by $1
  get_ip_from_interface()
  {
     ip addr show "$1" | grep -Po 'inet \K[\d.]+'
  }
  
  echo ${COREOS_PRIVATE_IPV4:-$(get_ip_from_interface enccw0.0.0900)}
  ```

**11.3)** Add config.yaml to genconf directory.
  
  Create a file named ```config.yaml``` which will hold all the information related to the cluster, master, agents etc. with the following content:
  ```
  ---
  agent_list:
  - <agent-private-ip-1>
  - <agent-private-ip-2>
  - <agent-private-ip-3>
  bootstrap_url: file:///opt/dcos_install_tmp
  cluster_name: DC/OS
  exhibitor_storage_backend: static
  ip_detect_filename: /genconf/ip-detect
  master_discovery: static
  master_list:
  - <master-private-ip-1>
  - <master-private-ip-2>
  - <master-private-ip-3>
  process_timeout: 10000
  public_agent_list:
  - <public-agent-private-ip>
  resolvers:
  - <dns-server-1>
  - <dns-server-2>
  ssh_port: 22
  ssh_user: root
  
  ```
  Replace ```<agent-private-ip>```, ```<master-private-ip>```, ```<public-agent-private-ip>``` and ```<dns-server>``` mentioned above with their corresponding values. For more information related to the above configuration and parameters, you can refer this [link](https://dcos.io/docs/1.8/administration/installing/custom/cli/).

**11.4)** Copy your private SSH key to ```genconf/ssh_key```.
  ```
  cd $HOME/dcos-artifacts/testing/root/
  cp <path-to-ssh_key> genconf/ssh_key && chmod 0600 genconf/ssh_key
  ```
  Replace ```<path-to-ssh_key>``` mentioned above with the path to your private ssh_key which can be found in ```$HOME/.ssh/id_rsa``` usually.

**11.5)** Run the DC/OS installer script with argument ```--genconf``` as shown below which will generate build files for the cluster in directory ```./genconf/serve```.
  ```
  sudo bash dcos_generate_config.sh --genconf
  ```

**11.6)** Run the script with argument ```--preflight``` to verify if the installation is good to go.
  ```
  sudo bash dcos_generate_config.sh --preflight
  ```

**11.7)** Install the DC/OS cluster by running the script with argument ```--deploy```.
  ```
  sudo bash dcos_generate_config.sh --deploy
  ```

**11.8)** Run the script with argument ```--postflight``` to validate that all the services are running.
  ```
  sudo bash dcos_generate_config.sh --postflight
  ```

_**Note:**_ The installation may get stuck at the deploy step after succeeding for master. If this happens do the following:

Login to the master node and add the zoo.cfg file as shown below:
```
vi /opt/mesosphere/active/exhibitor/usr/zookeeper/bin/../conf/zoo.cfg
```
Add the below content:
```
autopurge.purgeInterval=6
server.1=<master-ip>\:2888\:3888
initLimit=10
syncLimit=5
autopurge.snapRetainCount=5
maxClientCnxns=0
clientPort=2181
tickTime=2000
quorumListenOnAllIPs=true
dataDir=/var/lib/dcos/exhibitor/zookeeper/snapshot
dataLogDir=/var/lib/dcos/exhibitor/zookeeper/transaction
```
Start zookeeper on master using the below command:
```
/opt/mesosphere/active/exhibitor/usr/zookeeper/bin/zkServer.sh start
```
Check for the zookeeper status by running the following command on master:
```
/opt/mesosphere/active/exhibitor/usr/zookeeper/bin/zkServer.sh status
```
If zookeeper is still not running, this could be because it is unable to find java. In that case check for java on all cluster nodes, if not found, execute the following commands and proceed with the installation:
```
export JAVA_HOME=/opt/mesosphere/active/java/usr/java
export PATH=$PATH:/opt/mesosphere/active/java/usr/java/bin
```

## References:
https://github.com/dcos/dcos/tree/master/packages

https://dcos.io/docs/1.8/overview/
