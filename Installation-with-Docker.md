# Install and run NEMO
Installing and running NEMO with Docker is a quick and easy way to get start. NEMO Docker images can be found at [TODO DockerHub](https://hub.docker.com/r/dylanklomparens/nemo/).

Assuming you already have [Docker](https://docs.docker.com/engine/installation/) installed, you can download and run NEMO with following command:

```
$ docker run -p 9000:9000 dylanklomparens/nemo
```

where `-p 9000:9000` option maps the Docker container's 9000 port to your host's 9000 port.

Now you can open NEMO with your web browser at address http://localhost:9000. You should be able to see the login page.

# Customize configurations

There are several configurations can be customized including NEMO's settings file and binding address.

### Settings file

You can attach your setting file in your host file system to NEMO container and set environment variables to let the container use your setting file. The command is as follow:

```
$ docker run -p 9000:9000 \
  -v /home/user/mysettings.py:/root/NEMO/mysettings.py \
  -e "PYTHONPATH=/root/NEMO" \
  -e "DJANGO_SETTINGS_MODULE=mysettings" \
  dylanklomparens/nemo
```

The `-v` option mounts your settings file `/home/user/mysettings.py` to container at `/root/NEMO/mysettings.py`; `-e "PYTHONPATH=/root/NEMO"` option tells NEMO where to search your settings file (it's a Python file); `-e "DJANGO_SETTINGS_MODULE=mysettings"` option specifies the module name `mysettings` of the settings file.

### Binding address

NEMO in the container is running behind Gunicorn which is a Python WSGI http server. The default binding address of Gunicorn server is `0.0.0.0:9000`. It can be modified by setting `BIND_ADDR` environment variable when starting the container. For instance, changing the address to `0.0.0.0:8080`:

```
$ docker run -p 8080:8080 -e "BIND_ADDR=0.0.0.0:8080" dylanklomparens/nemo
```