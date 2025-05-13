NEMO can be deployed on a subpath/subfolder `nemo`, as long as you set the following variables:

1. in `settings.py`:

```
STATIC_URL = '/nemo/static/'
MEDIA_URL = '/nemo/media/'
FORCE_SCRIPT_NAME = '/nemo'
```

2. make sure the `location` in nginx is set to `/nemo`

3. and set the environment variable `GUNICORN_SCRIPT_NAME` to `/nemo` in docker/docker-compose