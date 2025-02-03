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
    "publicKey": "809e09d049f6d261716764b5d980811e3ffff518f34ca5819a851a5ce08dfdee",
    "endpoint": {
      "host": "replicator-1.dfms.io",
      "port": 7904
    },
    "metadata": {
      "name": "replicator-1",
      "roles": "Peer"
    }
  },
  {
    "publicKey": "809efd4148639c0528a4bfd80ed73dc11a9171876e8f03f4d1762e9ef2a966be",
    "endpoint": {
      "host": "replicator-2.dfms.io",
      "port": 7904
    },
    "metadata": {
      "name": "replicator-2",
      "roles": "Peer"
    }
  },
  {
    "publicKey": "dde11a5e38a3b9186c8f0daf2bb5a6963ac6a0613b765e73895aa9b5eedfbf33",
    "endpoint": {
      "host": "replicator-3.dfms.io",
      "port": 7904
    },
    "metadata": {
      "name": "replicator-3",
      "roles": "Peer"
    }
  },
  {
    "publicKey": "562d4edf5e0ada67cc1c9543bfed87d44e238552b04c93ff22110c0578b1f799",
    "endpoint": {
      "host": "replicator-4.dfms.io",
      "port": 7904
    },
    "metadata": {
      "name": "replicator-4",
      "roles": "Peer"
    }
  },
  {
    "publicKey": "6c9aef2d552d9ceb2ff5fe8d91e19563326cb0af9a21119635bf7b4e7c47892b",
    "endpoint": {
      "host": "replicator-5.dfms.io",
      "port": 7904
    },
    "metadata": {
      "name": "replicator-5",
      "roles": "Peer"
    }
  },
  {
    "publicKey": "9df804c570c0b7782992b8b2563c0eccc712fc9d1427fd69ae078d679f7e3381",
    "endpoint": {
      "host": "replicator-6.dfms.io",
      "port": 7904
    },
    "metadata": {
      "name": "replicator-6",
      "roles": "Peer"
    }
  },
  {
    "publicKey": "22d531f84c8a2435aae9c26b4d963493658da5cf614f38c8204f4b642fc38ab5",
    "endpoint": {
      "host": "replicator-7.dfms.io",
      "port": 7904
    },
    "metadata": {
      "name": "replicator-7",
      "roles": "Peer"
    }
  },
  {
    "publicKey": "c56d859ab7e6df8df903268ae360a8b1d7fa51d760af317bb4971fa1215c60a2",
    "endpoint": {
      "host": "replicator-8.dfms.io",
      "port": 7904
    },
    "metadata": {
      "name": "replicator-8",
      "roles": "Peer"
    }
  },
  {
    "publicKey": "faf2437e23194a5b590bb9350a2efbf4a4f40020fdd259a61fa8486bfd83625a",
    "endpoint": {
      "host": "replicator-9.dfms.io",
      "port": 7904
    },
    "metadata": {
      "name": "replicator-9",
      "roles": "Peer"
    }
  },
  {
    "publicKey": "6a13c17707a83addab4b97a05659e4ce346265180654535931838df4668e9ef6",
    "endpoint": {
      "host": "replicator-10.dfms.io",
      "port": 7904
    },
    "metadata": {
      "name": "replicator-10",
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
