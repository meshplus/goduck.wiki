Goduck is a command-line management tool that can help to run BitXHub.
# 1 Installation

## 1.1 Get the Source Code
```
git clone git@github.com:meshplus/goduck
```

## 1.2 Compile and Install
```
cd goduck
sudo make install
```

## 1.3 Initialization
```
goduck init
```
Be sure to initialize before use.

# 2 Usage
## 2.1 Format of Command
```
goduck [global options] command [command options] [arguments...]
```
**command**
- `version`          goduck version
- `init`          init config home for goduck
- `status`          list the status of instantiated components
- `fabric`          operation about fabric network
- `ether`          operation about ethereum chain
- `key`          create and show key information
- `bitxhub`          start or stop BitXHub nodes
- `pier`          operation about pier
- `help, h`          shows a list of commands or help for one command  

Among these commands, the relatively important ones are `init` (be sure to initialize before use), `status` (view the status of current running component), `bitxhub`, and `pier`. Both `fabric` and `ether` are used to start the application chain. And the start of the application chain is included when starting the pier.  

**global options**
- `--repo value`          goduck storage repo path
- `--help, -h`

## 2.2 Operation about BitXHub
```
goduck bitxhub command [command options] [arguments...]
```
### 2.2.1 Start BitXHub Nodes
```
goduck bitxhub start
```
The command will initialize and start the bitxhub node. If there are bitxhub nodes that have been started, the execution fails. After successful execution, the prompt is as follows:
```
1 BitXHub nodes at /Users/fangbaozhu/.goduck are initialized successfully
===> Script version: 1.0
Start bitxhub solo by binary
```
This is the default startup mode. You can also carry parameters for custom startup. The parameter settings are as follows:  
- `--type value`          configuration type, one of binary or docker (default: "binary")
- `--mode value`          configuration mode, one of solo or cluster (default: "solo")
- `--num value`          node number, only useful in cluster mode, ignored in solo mode (default: 4)
- `--help, -h`          show help (default: false)

### 2.2.2 Generate Configuration for BitXHub Nodes
```
goduck bitxhub config
```
The command initializes 4 bitxhub nodes by default mode. After successful execution, the current folder will generate related certificates, private key files and folders of four nodes. The success prompt is as follows:
```
initializing 4 BitXHub nodes at .
4 BitXHub nodes at . are initialized successfully
```
You can customize the configuration by carrying parameters.
- `--num value`          node number, only useful in cluster mode, ignored in solo mode (default: 4)
- `--type value`         configuration type, one of binary or docker (default: "binary")
- `--mode value`          configuration mode, one of solo or cluster (default: "cluster")
- `--ips value`          nodes' IP, use 127.0.0.1 for all nodes by default
- `--target value`          where to put the generated configuration files (default: ".")
- `--help, -h`          show help (default: false)

### 2.2.3 Stop BitXHub Nodes
```
goduck bitxhub stop
```
The command will shut down all started bitxhub nodes. After successful execution, a prompt will show the ID of the node to be closed as follow:
```
===> Script version: 1.0
node pid:1972 exit
```

## 2.3 Operation about Fabric
```
GoDuck fabric - Operation about fabric network
```
### 2.3.1 Start Fabric Network
```
goduck fabric start
```
Before starting, pay attention to whether there is an unclosed fabric network running. If there is a running network it will fail to start. You can close the running fabric network by relevant command about pier.
### 2.3.2 Deploy Chain Code on Fabric Network
```
goduck fabric chaincode
```
The location of the network configuration file can be specified with the parameter `- config value`.  

## 2.4 Operation about Pier
```
GoDuck pier command [command options] [arguments...]
```
### 2.4.1 Start Pier
```
goduck pier start
```
The command will start the pier and the connected application chain. The Ethereum application chain is started by default. You can also define the appchain type and starting method by carrying parameters. The parameter settings are as follows:
- `--chain value`          specify appchain type, ethereum(default) or fabric (default: "ethereum")
- `--chain-type value`          specify appchain up type, docker(default) or binary (default: "docker")
- `--pier-type value`          specify pier up type, docker(default) or binary (default: "docker")
- `--help, -h`          show help (default: false)

### 2.4.2 Stop Pier
```
goduck pier stop
```
The command will close the pier with its appchain. By default, the chain of Ethereum can be closed.The specified Ethereum or fabric application chain can be closed with the parameter `-- chain value`.

### 2.4.3 Generate configuration for Pier
```
goduck pier config
```
- `--mode value`          configuration mode, one of direct or relay (default: "direct")
- `--type value`          configuration type, one of binary or docker (default: "binary")
- `--bitxhub value`       BitXHub's address, only useful when in relay mode
- `--validators value`    BitXHub's validators, only useful when in relay mode
- `--port value`          pier's port, only useful when in direct mode (default: 5001)
- `--peers value`         peers' address, only useful when in direct mode
- `--appchain-type value`  appchain type, one of ether or fabric (default: "ether")
- `--appchain-IP value`    appchain IP address (default: "127.0.0.1")
- `--target value`        where to put the generated configuration files (default: ".")
- `--help, -h` 