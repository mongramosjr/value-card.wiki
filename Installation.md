## Ethereum

### Installing from PPA

    sudo apt-get install software-properties-common
    sudo add-apt-repository -y ppa:ethereum/ethereum
    sudo apt-get update
    sudo apt-get install ethereum
    sudo apt-get install cpp-ethereum


### Creating a new account
$ geth --datadir .valuecard account new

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
    ExecStart=/bin/sh -c '/usr/bin/bootnode --nodekey=/u01/cryptocoin/boot.key -verbosity 6  2>> /var/log/cryptocoin-bootnode.log'
    Restart=on-failure

    [Install]
    WantedBy=multi-user.target

Enable service.

    $ systemctl enable valuecard-bootnode.service
    $ systemctl start valuecard-bootnode.service