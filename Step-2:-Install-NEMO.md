# Configure environment variables

You'll need to set some environment variables to specify the location of the Python interpreter, and where NEMO should read its settings from.

All Django projects (including NEMO) read in their configuration from one important file: `settings.py`. The Django [documentation states](https://docs.djangoproject.com/en/1.11/topics/settings/#designating-the-settings) you should specify the settings location using the environment variable `DJANGO_SETTINGS_MODULE`. The value of `DJANGO_SETTINGS_MODULE` should be in Python path syntax.

Additionally, the settings file should be on the Python import search path. You will probably also need to set `PYTHONPATH` to the directory that contains the settings file. For example, if the file `settings.py` resides in the directory `/home/nemo/`, you would set `PYTHONPATH=/home/nemo` and `DJANGO_SETTINGS_MODULE=settings`.

Edit `/home/nemo/.bashrc` to set environment variables to point to the correct Python interpreter for the `nemo` user by adding:

```
PATH=/home/nemo/python/bin:$PATH
PYTHONPATH=/home/nemo
DJANGO_SETTINGS_MODULE="settings"
export PATH PYTHONPATH DJANGO_SETTINGS_MODULE
```

Refresh the environment variables by closing the bash terminal and reopening it. Ensure the proper Python interpreter is available in your `PATH` environment variable using `which python`... the first line of output should be `/home/nemo/python/bin`.

# Install NEMO

`pip3 install NEMO-0.0.0-py3-none-any.whl`