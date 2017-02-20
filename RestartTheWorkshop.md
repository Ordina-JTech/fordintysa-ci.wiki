  * Open the Docker QuickStart Terminal
  * Start the environment with the following command:

    ```
docker-machine start fordintysa-ci
    ```

  * Query the IP address of docker-machine:

    ```
docker-machine ip fordintysa-ci
    ```

  * Start a SSH shell session:

    ```
docker-machine ssh fordintysa-ci
    ```

  * Navigate to the persistent workshop folder:

    ```
cd /mnt/sda1/fordintysa-ci/
    ```

  * Reinstall docker-compose with an included script:

    ```
sudo ./installDockerCompose
    ```

  * Start the docker compose servers

    ```
docker-compose up -d
    ```

  * Use your internet browser to navigate to your build server on the IP address you received with the `docker-machine ip` command (usually 192.168.99.100)