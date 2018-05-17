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

    $ geth --datadir .valuecard init genesis.json

### Starting the first node

    $ geth --identity valuecard --rpc --rpcport 8080 --rpccorsdomain "*" --datadir .valuecard --ethash.dagdir ..valuecard/ethash --port 30303 --nodiscover --rpcapi "db,eth,net,web3" --networkid 555 console


### Setup bootnode

Generate a key for bootnode

    $ bootnode -genkey /u01/cryptocoin/bootnode.key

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

Create a file `/etc/systemd/system/valuecard-miner.service` to run it as systemd service.

    [Unit]
    Description=Value Card test daemon
    Requires=network.target
    
    [Service]
    Type=simple
    ExecStart=/bin/sh -c '/usr/bin/geth --identity valuecard --rpc --rpcport 8083 --rpccorsdomain "*" --datadir /u01/cryptocoin/.test_cryptocoin --ethash.dagdir /u01/cryptocoin/.test_cryptocoin/ethash --port 30303 --rpcapi "db,eth,net,web3,personal,txpool,admin" --networkid 555 --bootnodes "enode://140c4b3449f71612954b54bcf992e7766cc301c9b7247c8ba69c092edf04ff3dd5b4b69b6f6cc79b0d59472689add80989061f8577fee0d6910ee237eaf28d91@127.0.0.1:30301" 2>> /var/log/cryptocoin-node.log'
    Restart=on-failure

    [Install]
    WantedBy=multi-user.target

Enable service.

    $ systemctl enable valuecard-miner.service
    $ systemctl start valuecard-miner.service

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
    Description=Value Card test miner
    Requires=network.target
    
    [Service]
    Type=simple
    ExecStart=/bin/sh -c '/usr/bin/geth -mine --minerthreads=1 --identity valuecardminer --networkid 555 --datadir /u01/cryptocoin/.test_cryptocoin_miner --ethash.dagdir /u01/cryptocoin/.test_cryptocoin_miner/ethash --rpc --rpcport 8084 --rpcapi 'db,eth,net,web3,miner'  --port 30304 --etherbase eb7a18603f67fee28b8df67017d47e3f565a25ec 2>> /var/log/cryptocoin-miner.log'
    Restart=on-failure
    
    [Install]
    WantedBy=multi-user.target

Enable service.

    $ systemctl enable valuecard-miner.service
    $ systemctl start valuecard-miner.service
