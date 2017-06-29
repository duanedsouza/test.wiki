# Building DC/OS
DCOS 1.8 branch has been successfully built on Linux on z Systems. The following instructions can be used on RHEL 7.3.

#### General Notes: ####
* When following the steps below please run as a root user.

* A directory  ```/<source_root>/ ``` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it.

* A directory  ```/<nginx_server_repo>/ ``` will be referred to in these instructions, this is a directory path where the tarfiles for any packages built locally and need to be hosted will be copied and hosted using nginx.

* A label ```<nginx_server_ip_hostname>``` will be referred to in these instructions, this is the ip-address or hostname of the server where nginx is running on.

* A label ```<nginx_server_port>``` will be referred to in these instructions, this is the port-number specified in ```/<nginx_server_repo>/nginx.conf``` of the server-port where nginx is listening. By default it is 8080.

* A label ```<sha1-checksum>``` will be referred to in these instructions, this is the sha1 checksum for the packages built from source and hosted o the nginx-server. To compute the sha1-sum of a file use the command ```sha1sum <file-name>```.

### Prerequisites: ###
*	**git 1.8.5** or above -- Instructions for building git from source can be found below:

	* Issue the following command to obtain additional pre-built dependencies

	```shell
	yum install autoconf perl-devel zlib-devel make curl-devel expat-devel gettext-devel openssl-devel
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

	The below command should display the version of git that has been built, i.e. "git version 2.2.1"   

	```shell
	git --version
	```

    _**Note:**_ git version 2.2.1 is preferred on RHEL 7.3.
	
 
*	**docker** -- Instructions for building Docker can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html).

	
*	**python 3.4** or above -- Instructions for building Python 3.4.3 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.4.3).

	_**Note:**_ Ensure that all python dependencies are installed, for example readline-devel, sqlite-devel, pyliblzma etc. These can be identified by looking at the log while running configure or at the end of the make logs where it mentions "optional modules were not found".
	
	
*	**s390x/ubuntu docker image** -- Create a container with the base image as s390x/ubuntu.

    Install the following dependencies:
	```
	apt-get update
	apt-get install -y wget tar xz-utils gcc make sudo patch tcl-tls libreadline-dev libssl-dev python-lzma libncurses5-dev libncurses5 ncurses-base libpcre3 libpcre3-dev
	```
	
	**Python 3.4** or above -- Instructions for building Python 3.4.3 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.4.3).
	
	_**Note:**_ Install Python 3.4 in the s390x/ubuntu image before saving/committing it. Verify pip and execute the below steps.
	```
	ln -s /usr/local/bin/pip3.4 /usr/local/bin/pip
	pip --version
	```

	
*	**golang 1.6 docker image** or above -- golang 1.6 is available in the repo for ubuntu, if not instructions for building golang image can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7).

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

	
*	**jplock/zookeeper docker image** -- Create a jplock/zookeeper image using the below dockerfile.

	Add the below content to the Dockerfile.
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


*	**alpine:3.4 docker image** -- Create a tag for the alpine image using the s390x/ubuntu image as shown below:
	```
	docker tag s390x/ubuntu alpine:3.4
	```

*	**node:4.4.4 docker image** -- Create a node image using the below dockerfile.

	Add the below content to the Dockerfile.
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

*	**nginx 1.10.3** -- Build, install and configure nginx to host packages, like exhibitor(jna), mesos-dns, openresty, java and dvdcli, which will be built from source. Instructions for building Nginx 1.10.3 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-NGINX).
	Also create the nginx.conf file in directory ```/<nginx_server_repo>/```

    _**Note:**_ While following above instructions modify the file ```/<nginx_server_repo>/nginx.conf``` to update the 'server' config for the nginx-server repo path and the port number it is listening on ```<nginx_server_port>``` and ```/<nginx_server_repo>/```.
	```
	server
    {
     listen <nginx_server_port>;
     root /<nginx_server_repo>/;
     location /
	```

*	**java 1.8 openjdk** -- Create a tarfile of java binaries built and add the tar.gz file to ```/<nginx_server_repo>/```. Instructions for building java OpenJDK8 can be found below:
	```
	yum install mercurial libtool tar zip gcc-c++ wget make java-1.7.0-openjdk-devel unzip libXtst-devel libXt-devel libXrender-devel libXi-devel freetype-devel alsa-lib-devel cups-devel which hg libffi-devel
	cd /<source_root>/
	hg clone http://hg.openjdk.java.net/jdk8u/jdk8u60/
	cd jdk8u60/
	bash ./get_source.sh
	bash ./configure --with-jvm-variants=zeroo
	make DEBUG_BINARIES=true all
	```
	
	_**Note:**_  Copy the contents of ```build/linux-s390x-normal-zero-release/images/j2sdk-image/``` into a folder java and create a tar.gz file of the same to be copied to ```/<nginx_server_repo>/```.
	
*	**jna 4.3.0** -- Build jna locally to generate jna.jar file to be copied to ```/<nginx_server_repo>/```. Instructions for building jna can be found below:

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
	
	_**Note:**_ The jna.jar file will be in ```/<source_root>/jna/dist```. Copy the jar to ```/<nginx_server_repo>/```.

*	**mesos-dns v0.5.3-rc1** -- Build mesos-dns locally to generate the binary to be copied to ```/<nginx_server_repo>/```. Instructions for building mesos-dns can be found [here](https://open.mesosphere.com/advanced-course/building-and-running-mesos-dns/).

	To build mesos-dns you need to install go. Instructions for building go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).
	
	_**Note:**_ The binary for mesos-dns will be generated in the mesos-dns source directory itself.

*	**openresty 1.9.15.1** -- Download the openresty tarfile and extract the contents of it. Download Luajit v2.1 and replace the contents of LuaJIT-2.1-* folder in openresty's bundle folder with the same as shown below:
	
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

*	**dvdcli v0.1.0-s390x** -- Create a tarfile of dvdcli by building it from source and add the tar.gz file to ```/<nginx_server_repo>/```. Instructions for building dvdcli can be found below:

	```
	cd /<source_root>/
	git clone https://github.com/linux-on-ibm-z/dvdcli
	cd dvdcli/
	git checkout v0.1.0-s390x
	make all
	```
	
	_**Note:**_ The dvdcli binary can be found by checking the path mentioned in the console log by looking for the following ```The dvdcli binary is 8MB and located at:```. Create a tar.gz of the binary and copy it to ```/<nginx_server_repo>/```.

*	**mesosphere/mesos** -- Create a tarfile of mesos source code by downloading it locally and modifying the 3rdparty/leveldb-1.4.patch file. Copy the tar.gz file to ```/<nginx_server_repo>/```.
	Clone mesos from mesosphere/mesos and checkout to branch dcos-mesos-1.0.x-7b322c9 as shown below:
	```
	cd /<source-root>/
	git clone https://github.com/mesosphere/mesos.git
	cd mesos
	git checkout dcos-mesos-1.0.x-7b322c9
	vi /<source-root>/mesos/3rdparty/leveldb-1.4.patch
	```
	Replace content of the existing leveldb-1.4.patch file with the below:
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
	Commit the changes to the mesos git repo and create a tar.gz file of the same. Copy the tarfile to ```/<nginx_server_repo>/```.

### 1. Install dependencies

RHEL 7.3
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

### 3. Edit the following files to replace ubuntu:14.04.4 with s390x/ubuntu image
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

### 4. Edit the gen installer Dockerfile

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
 
### 5. Edit the gen dcos-installer-ui packages buildinfo file to use node:4.4.4 image

Create a patch file with the following content:
```
diff --git a/packages/dcos-installer-ui/buildinfo.json b/packages/dcos-installer-ui/buildinfo.json
index 6640f8e..7315313 100644
--- a/packages/dcos-installer-ui/buildinfo.json
+++ b/packages/dcos-installer-ui/buildinfo.json
@@ -1,5 +1,5 @@
 {
-  "docker": "node:4.2.6",
+  "docker": "node:4.4.4",
   "single_source": {
     "kind": "git",
     "git": "https://github.com/dcos/dcos-installer-ui.git",
``` 
Run the patch file as shown below:
```
cd /<source_root>/dcos
git apply <path-to-patchfile>
``` 

### 6. Modify the dcos-builder dockerfile

Create a patch file with the following content:
```
diff --git a/pkgpanda/docker/dcos-builder/Dockerfile b/pkgpanda/docker/dcos-builder/Dockerfile
index 80ff5a5..00e59c3 100644
--- a/pkgpanda/docker/dcos-builder/Dockerfile
+++ b/pkgpanda/docker/dcos-builder/Dockerfile
@@ -1,4 +1,4 @@
-FROM ubuntu:14.04.4
+FROM s390x/ubuntu
 MAINTAINER help@dcos.io

 RUN apt-get -qq update && apt-get -y install \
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

### 7. Modify the build and buildinfo files for the packages that are hosted on nginx server in ```/<nginx_server_repo>/```

#### 7.1 Modify the below files to update the buildinfo.json files to include the updated url and sha1 of the packages hosted through nginx server in ```/<nginx_server_repo>/```
```
	/<source_root>/dcos/packages/dvdcli/buildinfo.json
	/<source_root>/dcos/packages/mesos-dns/buildinfo.json
	/<source_root>/dcos/packages/exhibitor/buildinfo.json
	/<source_root>/dcos/packages/java/buildinfo.json
	/<source_root>/dcos/packages/adminrouter/buildinfo.json 
```
_**Note:**_ Replace the url as well as the sha1 in the above files, for the packages built and stored in ```/<nginx_server_repo>/```. For jna refer to the exhibitor buildinfo.json file and for Openresty refer to the adminrouter's buildinfo.json file.

#### 7.2 Modify the below files to update the 'build' files for the packages that are built from source and hosted on nginx server in ```/<nginx_server_repo>/```
```
	/<source_root>/dcos/packages/dvdcli/build
	/<source_root>/dcos/packages/mesos-dns/build
	/<source_root>/dcos/packages/exhibitor/build
```
_**Note:**_ Replace the file-path/file-names with the appropriate name/path to the package, look for " /pkg/src/". For dvdcli and mesos-dns you will find x86_64 or amd64 appended to the filename, you could replace it with the appropriate name of the package in ```/<nginx_server_repo>/```.

#### 7.3 Modify the mesos buildinfo.json file to add the mesos tarfile that is hosted on nginx server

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

### 8. Configure, test and build DC/OS

_**Note:**_ Ensure all local repo changes have been committed or added to gitignore before proceeding to build.

#### 8.1 Run local code quality tests ####
```
cd /<source_root>/dcos
tox
```

_**Notes:**_ 
* If Test-case failures related to test_version are seen, do the following:

Edit the test_version test by creating a patch file with the following content:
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

* Tests may fail due to missing package azure-common 1.1.4, required by python.

Create a patch file to add azure-common 1.1.4, with the following content:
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

* For failures in py34-pkgpanda-build module with test_build.py::test_bootstrap failing with the error ```tarfile.ReadError: file could not be opened successfully```

Ensure that the pyenv is installed and that python 3.4.3 has been built without any missing dependencies.
pyenv can be installed using the below steps:
```
pip install --egg pyenv
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
pyenv install 3.4.3
pyenv virtualenv 3.4.3 dcos
pyenv activate dcos
```

_**Note:**_ Verify pip by running ```pip --version``` and execute the below steps if pip is not installed.
```
ln -s /usr/local/bin/pip3.4 /usr/local/bin/pip
pip --version
```


#### 8.2 Build DC/OS ####
```
cd /<source_root>/dcos
./build_local.sh
```
_**Notes:**_    

* If you encounter a failure with the error 'cp: cannot stat '/lib/x86_64-linux-gnu/libpcre.so.3': No such file or directory' in the adminrouter package do the below:

Create a patch file with the following content:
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

* If you get an error in the ncurses module in file lib_gen.c as follows 'error: expected ')' before 'int''. Add export CPPFLAGS="-P" to the build file as shown below:

Create a patch file with the below lines to export CPPFLAGS:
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
	
* For auto_ptr deprecated error for boost in mesos-modules do the below:

Add to the configure step to build using --with-boost option, by creating a patch file with the below:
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

* For an error in the logrotate module, where it fails to download the logrotate-3.9.1.tar.gz file. Change the download url and sha1 in the buildinfo.json file as shown below:

Replace the url and sha1 by creating a patch file with the following:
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
	
* For an error related to toybox, where it fails to download the toybox package. Download toybox 0.7.0 tar.gz file from an external source and host it on the nginx server.

	_**Note:**_ The download link works on some platforms.

### 9. Installing DC/OS
Instructions for installing DC/OS via the UI can be found [here](https://dcos.io/docs/1.8/administration/installing/custom/gui).

_**Notes:**_ 
* Install gcc 5.4 on all cluster nodes as the following error is noticed in the mesos-master logs "/lib64/libstdc++.so.6: version `GLIBCXX_3.4.21' not found".

* The installation may get stuck at the deploy step after succeeding for a master. If this happens do the following:

	Login to the master node and add the zoo.cfg file as shown below:
	```
	vi /opt/mesosphere/active/exhibitor/usr/zookeeper/bin/../conf/zoo.cfg
	```
	Add the below contents:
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


## References:
https://github.com/dcos/dcos/tree/master/packages

https://dcos.io/docs/1.8/overview/
