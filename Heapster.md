# Building Heapster 1.1.0


The instructions provided below specify the steps to build Heapster 1.1.0 on Linux on the IBM z Systems for RHEL 7.2 and Ubuntu 16.04.

_**General Notes:**_  
i) _When following the steps below please use a standard permission user unless otherwise specified._


#### Section 1: Install the Dependencies

* RHEL7.2
       ```
        sudo yum install -y git make wget gcc
       ```       
   
    Install the go using the build instructions

      ```
        https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7
      ```
		
		
* Ubuntu 16.04
		
		    sudo apt-get install -y golang git make
		
#### Section 2: Build and Install Heapster
1. Get the source.

      ```
	    export GOPATH=$HOME/workplace
        export PATH=$GOPATH/bin:$PATH
        mkdir -p $HOME/workplace/src/k8s.io/
        cd $HOME/workplace/src/k8s.io/
        git clone https://github.com/kubernetes/heapster.git
        cd $HOME/workplace/src/k8s.io/heapster
        git checkout v1.1.0
      ```   

2. Checkout the dependency `boltdb/bolt v1.3.0` otherwise build will fail with `undefined: maxMapSize & invalid array bound maxMapSize`

       ```
        rm -rf $HOME/workplace/src/k8s.io/heapster/vendor/github.com/boltdb/bolt
        cd $HOME/workplace/src/k8s.io/heapster/vendor/github.com/boltdb/
        git clone https://github.com/boltdb/bolt.git
        cd $HOME/workplace/src/k8s.io/heapster/vendor/github.com/boltdb/bolt
        git checkout v1.3.0
      ```
    
3. Add the following changes to give support for s390x system

      vi `$HOME/workplace/src/k8s.io/heapster/Makefile`
        

       i)  Change the following section 
               
       from
        

       ```  
        build: clean deps
        
        GOOS=linux GOARCH=amd64 CGO_ENABLED=0 godep go build ./...
        GOOS=linux GOARCH=amd64 CGO_ENABLED=0 godep go build -o heapster k8s.io/heapster/metrics
        GOOS=linux GOARCH=amd64 CGO_ENABLED=0 godep go build -o eventer k8s.io/heapster/events
       ```
        

       to
        

       ```
        export ARCH=$(shell uname -i)

        build: clean deps

        GOOS=linux GOARCH=$(ARCH) CGO_ENABLED=0 godep go build ./...
        GOOS=linux GOARCH=$(ARCH) CGO_ENABLED=0 godep go build -o heapster k8s.io/heapster/metrics
        GOOS=linux GOARCH=$(ARCH) CGO_ENABLED=0 godep go build -o eventer k8s.io/heapster/events
       ```
        
       ii) Change the following section 
        
       from
               
           GOOS=linux GOARCH=amd64 godep go test --test.short -race ./... $(FLAGS)
      
        
       to
        
           test-unit: clean deps sanitize build
           ifeq ($(ARCH),s390x)
                   GOOS=linux GOARCH=$(ARCH) godep go test --test.short ./... $(FLAGS)
           else
                   GOOS=linux GOARCH=$(ARCH) godep go test --test.short -race ./... $(FLAGS)
           endif
              
        
4. Build heapster

        cd $HOME/workplace/src/k8s.io/heapster
        make

5. Running Testcases
        
        cd $HOME/workplace/src/k8s.io/heapster
        make test-unit test-unit-cov

