# Install and run NEMO
Installing and running NEMO with Docker is a quick and easy way to get started. NEMO Docker images are hosted on [Docker Hub](https://hub.docker.com/r/dylanklomparens/nemo/).

Assuming you already have [Docker](https://docs.docker.com/engine/installation/) installed, you can download and run NEMO with following command:

```
$ docker run --publish 8000:8000 dylanklomparens/nemo
```

where `--publish 8000:8000` option maps the Docker container's port 8000 to your host's 8000 port.

Now you can open NEMO with your web browser at address http://localhost:8000. You should be able to see the login page.

# Customizations

NEMO's `settings.py` file and environment variables can be customized.

These command line arguments:
* Attach your setting file in your host file system to the NEMO container, and...
* Set environment variables to use the `settings.py` file

```
$ docker run --publish 8000:8000 \
  --volume /home/user/settings.py:/root/NEMO/settings.py \
  --env "PYTHONPATH=/root/NEMO" \
  --env "DJANGO_SETTINGS_MODULE=settings" \
  dylanklomparens/nemo
```

The `--volume` option mounts your settings file `/home/user/settings.py` to container at `/root/NEMO/settings.py`.

The `--env "PYTHONPATH=/root/NEMO"` option tells NEMO where to search your settings file (it's a Python file)

The `--env "DJANGO_SETTINGS_MODULE=settings"` option specifies the module name `settings` of the settings file.