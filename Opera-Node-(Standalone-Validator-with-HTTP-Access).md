This page describes how a standalone opera validator node can be compiled, configured and used in a testing- / playground-setup.
Please remember that this is not an actual setup for a productive environment! Normally one would split up the http access and the actual backend node which handles the chain (and validation).

# Prerequisites:
* go installed (>=1.14)
* c-compiler installed 

# Steps:
* Clone the repository https://github.com/chain4travel/go-opera
* Execute `make` in the root directory of the working copy
* The executable `opera` is now located in the `build` directory
* Save it somewhere or just add the directory to the PATH variable (it's assumed in the next steps that the executable is reachable)
* Create a working directory somewhere, where all necessary files will be placed in the next steps and `cd` into it
* Create a new validator with
```
$ opera validator new
```
* Please note:
    * There will be a password prompt - save the password in a secure location
    * The public key of the validator is printed out - save it somewhere easily accessible as it will be needed later. (Named VALIDATOR_PUBKEY in the following steps)
    * The secret file is also needed later - just remember the path it's located
* Create a genesis block in the new chain via:
```
$ opera --validator.pubkey VALIDATOR_PUBKEY --creategenesis.chainid=555 creategenesis testnet.g
```
* Create the test configuration to work with via:
```
$ opera --validator.id 1 --validator.pubkey VALIDATOR_PUBKEY --genesis testnet.g dumpconfig config_test.toml
```
* Change the configuration:
    * Change the `DataDir` entry to `"/home/[username]/.opera/testnet"` (fill [username] with the actual username)
    * Remove all entries *inside of the arrays* of `BootstrapNodes` and `BootstrapNodesV5`
    * Set the `HTTPModules` and `WSModules` to `["eth", "ftm", "net", "personal", "web3"]`
    * Remove the whole `Cachescale` block at the end of the file
* Create a new folder `~/.opera/testnet`
    * Move the content of `~/.opera/` into `~/.opera/testnet`
* Execute the node with the commandline:
```
$ opera --genesis testnet.g --config config_test.toml --http
```

# Attaching a console to the running process to view/change things:
* Attach to the running process via:
```
$ opera attach --datadir=$HOME/.opera/testnet/
```