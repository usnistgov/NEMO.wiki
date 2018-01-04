NEMO is also available as Docker images. NEMO Docker images can be found at [TODO](https://hub.docker.com/).

# Install and run NEMO
Install and run NEMO with Docker is a quick and easy way for you to get start. Assuming you already have [Docker](https://docs.docker.com/engine/installation/) installed, you can download and run NEMO with following command:

```
$ docker run -p 9000:9000 nanofab/nemo
```

where `-p 9000:9000` map the Docker container's 9000 port to your host's 9000.

Now you can open NEMO with your web browser at address http://localhost:9000. You should be able to see the login page.

[TODO]: default username and password

# Customized configurations
