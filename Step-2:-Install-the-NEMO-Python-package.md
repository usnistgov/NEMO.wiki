Ensure the proper Python interpreter is available in your `PATH` environment variable using `which python`.

If you need to, edit your `.bashrc` to set environment variables to point to the correct Python interpreter for the `nemo` user.

```
PATH=/home/nemo/python/bin:$PATH
PYTHONPATH=/home/nemo
DJANGO_SETTINGS_MODULE="settings"
export PATH PYTHONPATH DJANGO_SETTINGS_MODULE
```

Finally, to install NEMO:

`pip install NEMO-0.0.0-py3-none-any.whl`