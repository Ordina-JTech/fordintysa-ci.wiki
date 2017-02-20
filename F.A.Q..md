# Frequently Asked Questions

### Why is `sudo` needed for the `open.sh` script?

> Eventually you're in a Boot2Docker kernel environment. This is tweaked to contain a bare minimum of tools, which alas does not contain `docker-compose`. Sudo is needed to get that installed. The `open.sh` script will run fine without sudo when docker-compose already is installed.