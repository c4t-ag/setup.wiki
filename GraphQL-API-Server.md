Steps to get the API Server up-and-running:

Prerequisites:
* A MongoDB instance is already up-and-running

Build, Configure, Execute:
* Clone the git repository: https://github.com/chain4travel/fantom-api-graphql
* Make sure a recent version of Go (>= 1.13) is installed
* Build the `apiserver` executable by executing `make` in the repository root directory 
* The executable is now located in `build/apiserver`
* Copy the sample configuration from `internal/config/default_config.json` to `build/config.json`
* Change the configuration:
    * Change the path to the ipc file in the configuration from `"url": "/path/to/opera.ipc"` to (maybe an expansion of the home directory is needed) :
    ```
       "opera": {
           "url": "~/.opera/testnet/opera.ipc"
       },
    ```
    * (optional) Change the `"server"` attributes in the configuration to match the listen-ip the server shall accept requests for. `localhost` is fine for local testing, a playground should be accessible from other hosts depending on the setup.
    * (optional) Change the `"db"` attribute to match the `"url"` to the mongodb instance. Default is `mongodb://localhost:27017`
* Start the API Server in the `build` directory with `./apiserver -cfg config.json`