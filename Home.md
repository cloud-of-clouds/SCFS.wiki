SCFS is a cloud-backed file system that provides strong consistency even on top of eventually-consistent cloud storage services. It is build on top of [FUSE](http://fuse.sourceforge.net/), thus providing a POSIX-like interface.
SCFS provides also a pluggable backend that allows it to work with a single cloud or with a cloud-of-clouds.
The design, implementation and evaluation of the system is described in our [USENIX ATC'14 paper](http://www.di.fc.ul.pt/~bessani/publications/usenix14-scfs.pdf).

Its main concern is address some of the problems presented on the other existing cloud-backed file systems:

1. Most of them not support controlled file sharing among clients.
2. Some, use a proxy to connect with the cloud storage, which is a single point of failure, once if it is down, no client can access to the data stored at the cloud side.
3. Almost all file systems use only a single cloud as backend.

## Architecture
The figure bellow presents the architecture of SCFS with its three main components: the backend cloud storage for maintaining the file data; the coordination service for managing the metadata and to support synchronization; and the SCFS Agent that implements most of the SCFS functionality, and corresponds to the file system client mounted at the user machine.

`<FIGURE>`

The figure shows the backend cloud storage as cloud-of-clouds formed by Amazon S3, Google Storage, RackSpace Cloud Files and Windows Azure. To store data in this clouds, SCFS uses DepSky. More specifically, uses DepSky-CA protocol once we want address the main cloud storage limitations (see DepSky). SCFS allows also a different backend formed by only one cloud.

The coordination services used by SCFS are DepSpace and ZooKepper. In the figure above they are installed in computing clouds, but they can be installed on any IaaS or in any server. To get more information about theses system please read the referred papers. [DepSpace](https://github.com/bft-smart/depspace) is described on a [EuroSys'08 paper](http://www.di.fc.ul.pt/~bessani/publications/eurosys08-depspace.pdf) and ZooKepper on a [Usenix'10 paper](https://www.usenix.org/legacy/event/usenix10/tech/full_papers/Hunt.pdf).

The SCFS Agent component is the one that implements the most features of the file system. It makes a lot of usage of cache techniques to improve the system performance, to reduce the monetary costs and to increase the data availability. More Specifically it uses a temporary small memory cache to absorb some metadata update bursts, a main memory cache to maintain data of open files, and a bigger disk cache to save all the most recents files used by the client. The last one uses all the free space in disk. After the disk is full it uses LRU policies to create new space.

## Operation Modes
SCFS is a very configurable file system, once clients can use it according with their needs. There is four main configurations that change both the file system behaviour as the provided guarantees:

The system can be configured to use only one cloud or a cloud-of-clouds for both the backend cloud storage as to the coordination service.
The client can choose if it uses the main memory cache to store open files data, or not.
The sending of data to the clouds can be synchronous or asynchronous.
The system can be sharing or non-sharing. If non-sharing configuration is used the system does not uses none coordination service. Is considered that all files are private (not shared), therefore all the metadata can be stored in the storage clouds.

***
## Getting Started with SCFS

Here you can find how to configure, install and use the available version of SCFS. The version we provide uses DepSpace as coordination service and Amazon S3 as single cloud storage backend. 

The first step is downloadd the latest version available of SCFS. After that you need to extract the archive downloaded. Make sure you have java 1.7 or later installed.

Next, you need to link the system with the Fuse on your machine. To do that, you just need to run a script we provide in the project's root directory. If you have a x64 Java installed, you just need to run:

`./configure_x64.sh`

In the other hand, if your java is a x86 version, please run:

`./configure_x86.sh`

In the next step you just need to set your JAVA_HOME and FUSE_HOME in the build.conf file. Usually, your fuse home will be in /usr/local. The JAVA_HOME will depend on the java version you have installed on your machine.

The next step is to configure the remain configuration files. More specifically, it is necessary to fill configuration files for DepSky and DepSpace. The following subsections explain how to do it.

### Setting up DepSky
To fill DepSky configuration files please read the _'Getting Started with DepSky'_ section in DepSky page. Here you can learn how to create the cloud storage accounts and where you can find the necessary API keys.

If you want to share files with other users, you have also to fill the canonicalId field in each entry of the accounts.properties. The version avilable of the system only allows sharing files between different accounts if you use only Amazon S3 (both in one single cloud and cloud-of-clouds backends). You can find your canonical Id in the Security Credentials page of your AWS Management Console.

You can use also SCFS with only one cloud storage as backend. For now, we only support Amazon S3. To configure it you just need to delete the last three entries in the account.properties file (see HowToUseDepSky). Your file must be equal to the content below:

```
#AMAZON
driver.type=AMAZON-S3
driver.id=cloud1
accessKey=********************
secretKey=****************************************
location=EU_Ireland
canonicalId=******************************************************
```

### Setting up DepSpace

[DepSpace](https://github.com/bft-smart/depspace) configuration consists in two main steps; the address and port configuration of all DepSpace's replicas, and the configuration of system parameters. This could be done in config/hosts.config and config/system.config files respectively. To comment out a configuration parameter in those files, the line must start with the character #.

DepSpace is built on top of BFT-SMaRt. Please take a look at How to configure BFT-SMaRt replicas.

In hosts.config file you can set the address and port of all DepSpace replicas. The configuration file should look like this: