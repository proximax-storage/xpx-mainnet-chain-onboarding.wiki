## 1. Create new public/private key pair for the replicator account
You can use [ProximaX MAINNET Wallet](https://wallet.xpxsirius.io/) to do it.

## 2. Configure your own node

### 2.1 Add Storage and Liquidity provider mongo plugins into `config-database.properties`: 
```
catapult.mongo.plugins.liquidityprovider = true
catapult.mongo.plugins.storage = true
```
### 2.2 Enable storage extension in `config-extensions-server.properties`:
```
extension.storage = true
```
### 2.3 Add new config file `config-storage.properties`:

**IMPORTANT**: file should be exists for each node(even for API nodes). 
Can be fill with dummy data for API nodes. Key SHOULD NOT be multisig and SHOULD be unique. 
RpcHost SHOULD be 127.0.0.1 by security reason. Host SHOULD be set as following: host = 0.0.0.0
```
[replicator]

# replicator private key created on the step 1
key = 0000000000000000000000000000000000000000000000000000000000000000
# default for all replicators
host = 0.0.0.0
# default for all replicators
port = 7904
# default for all replicators
transactionTimeout = 1h

# DO NOT CHANGE BOTH PATHS BELOW TO AVOID 'RENAME' ISSUES
# DOCKER DO NOT SUPPORT 'RENAME' OPERATION BETWEEN TWO OR MORE VOLUMES
storageDirectory = /data/drives
sandboxDirectory = /data/drives/drive-sandboxes

useTcpSocket = true
useRpcReplicator = true

# default for all replicators
rpcHost = 127.0.0.1

# default for all replicators
rpcPort = 7905
rpcHandleLostConnection = false
rpcDbgChildCrash = true
```
### 2.4 Add new config file `replicators.json`:
**IMPORTANT**: file should be exists for each node(even for API nodes). 
Can be fill with dummy data for API nodes. The publicKey SHOULD be 
extracted from the `config-storage.properties` file from field 'key'.
All data below filled for local network. To fill it for MAINNET you need to
know real ip addresses, public keys of replicators.

```
{
  "_info": "this file contains a list of bootstrap replicators",
  "knownPeers": [
    {
      "publicKey": "E8D4B7BEB2A531ECA8CC7FD93F79A4C828C24BE33F99CF7C5609FF5CE14605F4",
      "endpoint": {
        "host": "10.0.0.15",
        "port": 7904
      },
      "metadata": {
        "name": "peer-node-0",
        "roles": "Peer"
      }
    },
    {
      "publicKey": "7C756F2D5E9F21E7215851FC26C9F6819DB7992F0CDD22D822AFBE764404E976",
      "endpoint": {
        "host": "192.168.20.21",
        "port": 7904
      },
      "metadata": {
        "name": "peer-node-1",
        "roles": "Peer"
      }
    }
  ]
}
```
### 2.5 Do expose the following ports for the replicator peer:
```
7904:7904/udp
7904:7904/tcp
25401:25401/tcp
25401:25401/udp
6881-6889:6881-6889/tcp
6881-6889:6881-6889/udp
```

## 3. Register replicator on mainnet

### 3.1 Transfer XPX to replicator account
You can top up balance via [web-wallet](https://wallet.xpxsirius.io/) or [command line tool](https://github.com/proximax-storage/go-xpx-chain-sdk/blob/master/tools/transfer/README.md).

### 3.2 Replicator onboarding
The Replicator pays for Storage Deposit according to the current rate of SO. Later, when the rate changes, the Replicator’s Deposit DOES NOT change. To provide the Storage to the System, the Replicator should release `ReplicatorOnboardingTransaction` and Prove its Space with collateral. The real free space on the Replicator’s hard Drive MUST be at least twice larger than the mentioned in the `ReplicatorOnboardingTransaction` to provide the possibility of rollbacks.
You can onboard replicator via [command line tool](https://github.com/proximax-storage/go-xpx-chain-sdk/blob/master/tools/replicator_onboarding/README.md) or Storage Tool([User Manual](https://github.com/proximax-storage/cpp-xpx-storage-user-app#user-manual), [Get Started](https://github.com/proximax-storage/xpx-testnet-chain-onboarding/tree/master/storage-tool#get-started))

### 3.3 Replicator's deposit

The size of a replicator's deposit depends on several factors. Specific values for the storage deposit and streaming depositare not numerically provided in the text, as they depend on the amount of storage space the replicator provides.

**Here are the key points on which the size of a replicator's deposit depends:**

* StorageProviding: The size of the storage that the replicator provides to the system. This is the primary factor determining the size of the deposit. More provided space means a larger deposit as proof of space.

* Storage Deposit: The storage deposit serves as proof of space and involves a certain amount of currency (XPX → Storage Units) being locked as a guarantee from the replicator. This deposit serves as confirmation of the replicator's ability to store data.

* Streaming Deposit: The deposit for streaming also serves as proof of space and is doubled for verification. This is due to the need to pay for the data download by a new replicator in case a malicious replicator is replaced.

* Fee for the Harvester: In addition to the deposits, the replicator also pays a fee to the Harvester (XPX), which is part of the transaction process.

Therefore, the size of a replicator's deposit depends on the amount of storage provided and includes locking a certain number of storage and streaming units, as well as paying a fee to the Harvester. The specific values of the deposits are determined based on the volume of storage space the replicator provides.
