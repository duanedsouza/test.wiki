**Apache ActiveMQ** is an open source message broker written in Java together with a full Java Message Service (JMS) client. The stable release of ActiveMQ 5.13.1 has been built and tested on Linux on z Systems. The following instructions can be used for RHEL 7.1 and SLES 12.

##Prerequisites: ##
*    Maven v3.0.0 or above -- Instructions for building Maven can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Maven).

    _**Note:** Maven location is required to build AcitveMQ (see Step 2 below).

_**General Notes:**_

_i) When following the steps below please use a standard permission user unless otherwise specified._

_ii) A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and Installing Apache ActiveMQ

### Step 1: Install the Dependencies

For RHEL 7.1

```
sudo yum install git java-1.7.0-openjdk-devel.s390x tar
```

For SLES 12

```
sudo zypper install git java-1.7.0-openjdk tar
```