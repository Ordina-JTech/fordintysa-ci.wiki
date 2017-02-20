# Frequently Asked Questions

### Why is `sudo` needed for the `open.sh` script?

> Eventually you're in a Boot2Docker kernel environment. This is tweaked to contain a bare minimum of tools, which alas does not contain `docker-compose`. Sudo is needed to get that installed. The `open.sh` script will run fine without sudo when docker-compose already is installed.

### What is that `sesame.yml` file needed by the `open.sh` script?

> `sesame.yml` is by the script symlinked to `docker-compose.yml`, so this is the configuration for docker-compose. Early on in development of the project we needed to do some templating in there to put in the IP address. Later refinements made that step obsolete, but we did keep the `open sesame` sequence as a joke.

