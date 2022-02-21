Steps to get the Frontend server up-and-running:

Prerequisites:
* Docker available

Build, Configure, Execute:
* Clone the git repository: https://github.com/chain4travel/Fantom-PWA-Explorer
* Change the configuration `app.config.js`:
    * Change the URL of the GraphQL server:
    ```
        providers: [
            {
                http: 'http://GRAPHQLSERVER:PORT/api',
                ws: '',
            },
        ],    
    ```
* (Optional) For local testing just execute `make localrun` which creates and executes the docker container locally and skip the following steps
* Execute `make container` in the base directory of the repository - The new container is tagged locally as `camino-frontend-nginx`
* Retag the container and upload it to a docker repository
* Start the docker container on a host which is able to reach the GraphQL server