# Configure environment variables

Edit `/home/nemo/.bashrc` to set environment variables to point to the correct Python interpreter for the `nemo` user by adding:

```
PATH=/home/nemo/python/bin:$PATH
PYTHONPATH=/home/nemo
DJANGO_SETTINGS_MODULE="settings"
export PATH PYTHONPATH DJANGO_SETTINGS_MODULE
```

Refresh the environment variables by closing the bash terminal and reopening it. Ensure the proper Python interpreter is available in your `PATH` environment variable using `which python`... the first line of output should be `/home/nemo/python/bin`.

Finally, to install NEMO:

`pip3 install NEMO-0.0.0-py3-none-any.whl`