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

