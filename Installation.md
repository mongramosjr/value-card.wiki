## Ethereum

### Installing from PPA

    sudo apt-get install software-properties-common
    sudo add-apt-repository -y ppa:ethereum/ethereum
    sudo apt-get update
    sudo apt-get install ethereum
    sudo apt-get install cpp-ethereum


### Creating a new account

    $ geth --datadir .valuecard account new
    Your new account is locked with a password. Please give a password. Do not forget this password.
    Passphrase: *******
    Repeat passphrase: *******
    Address: {02e162547dc22378b5c4b73401ccfc4bb9f7d095}

### Initialization of Ethereum new network

Create a genesis block `genesis.json`

    {
        "config": {
            "chainId": 555,
            "homesteadBlock": 0,
            "eip155Block": 0,
            "eip158Block": 0
        },
        "mixhash": "0x1f1427f99654c6fb02ad644bd640a75bcd9835be369665e73547f7057b624113",
        "extraData": "0x36eab0b9397eec17bf59c4354bf4a77ebd0e1dede83bb21d983a3356ee060e8af7e3957d7e17a8719901786fdc28b17acea05e70e7921eceeb4b4f80c548d150",
        "nonce": "23",
        "difficulty": "0x0400",
        "gasLimit": "16777216",
        "alloc": {
            "02e162547dc22378b5c4b73401ccfc4bb9f7d095":
            { "balance": "20000000000000000000000" }
        }
    }

Initialize the block

    $ geth --datadir .valuecard init genesis.json

### Starting the first node

    $ geth --identity valuecard --rpc --rpcport 8080 --rpccorsdomain "*" --datadir .valuecard --ethash.dagdir ..valuecard/ethash --port 30303 --nodiscover --rpcapi "db,eth,net,web3" --networkid 555 console


### Setup bootnode

Generate a key for bootnode

    $ bootnode -genkey /u01/cryptocoin/bootnode.key
    $ bootnode -nodekey /u01/cryptocoin/bootnode.key

This will start bootnode and we will have our bootnode address 

`INFO [12-27|15:22:12] UDP listener up self=enode://140c4b3449f71612954b54bcf992e7766cc301c9b7247c8ba69c092edf04ff3dd5b4b69b6f6cc79b0d59472689add80989061f8577fee0d6910ee237eaf28d91@[::]:30301`

Create a file `/etc/systemd/system/valuecard-bootnode.service` to run it as systemd service.

    [Unit]
    Description=Value Card - Bootnode
    Requires=network.target

    [Service]
    Type=simple
    ExecStart=/bin/sh -c '/usr/bin/bootnode --nodekey=/u01/cryptocoin/bootnode.key -verbosity 6  2>> /var/log/cryptocoin-bootnode.log'
    Restart=on-failure

    [Install]
    WantedBy=multi-user.target

Enable service.

    $ systemctl enable valuecard-bootnode.service
    $ systemctl start valuecard-bootnode.service

### Running first node as systemd daemon

Create a file `/etc/systemd/system/valuecard-node.service` to run it as systemd service.

    [Unit]
    Description=Value Card - Node daemon
    Requires=network.target
    
    [Service]
    Type=simple
    ExecStart=/bin/sh -c '/usr/bin/geth --identity valuecard --rpc --rpcport 8083 --rpccorsdomain "*" --datadir /u01/cryptocoin/.valuecard --ethash.dagdir /u01/cryptocoin/.valuecard/ethash --port 30303 --rpcapi "db,eth,net,web3,personal,txpool,admin" --networkid 555 --bootnodes "enode://140c4b3449f71612954b54bcf992e7766cc301c9b7247c8ba69c092edf04ff3dd5b4b69b6f6cc79b0d59472689add80989061f8577fee0d6910ee237eaf28d91@127.0.0.1:30301" 2>> /var/log/cryptocoin-node.log'
    Restart=on-failure

    [Install]
    WantedBy=multi-user.target

Enable service.

    $ systemctl enable valuecard-node.service
    $ systemctl start valuecard-node.service

### Setup miner

Creating a new account

    $ geth --datadir .valuecard_miner account new
    Your new account is locked with a password. Please give a password. Do not forget this password.
    Passphrase: *******
    Repeat passphrase: *******
    Address: {eb7a18603f67fee28b8df67017d47e3f565a25ec}

Initialize the miner database

    $ geth --datadir .valuecard_miner init genesis.json



Create a file `/etc/systemd/system/valuecard-miner.service` to run it as systemd service.

    [Unit]
    Description=Value Card - Miner
    Requires=network.target
    
    [Service]
    Type=simple
    ExecStart=/bin/sh -c '/usr/bin/geth -mine --minerthreads=1 --identity valuecardminer --networkid 555 --datadir /u01/cryptocoin/.valuecard_miner --ethash.dagdir /u01/cryptocoin/.valuecard_miner/ethash --rpc --rpcport 8084 --rpcapi 'db,eth,net,web3,miner'  --port 30304 --etherbase eb7a18603f67fee28b8df67017d47e3f565a25ec 2>> /var/log/cryptocoin-miner.log'
    Restart=on-failure
    
    [Install]
    WantedBy=multi-user.target

Enable service.

    $ systemctl enable valuecard-miner.service
    $ systemctl start valuecard-miner.service
