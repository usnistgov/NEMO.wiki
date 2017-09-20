# Set up filesystem and external dependencies

You will need a place to store [media](https://docs.djangoproject.com/en/1.11/ref/settings/#std:setting-MEDIA_ROOT) and [static](https://docs.djangoproject.com/en/1.11/ref/settings/#std:setting-STATIC_ROOT) contact that NEMO uses:

```
cd /home/nemo
mkdir media static
```

You'll need to generate a [secret key](https://docs.djangoproject.com/en/1.11/ref/settings/#std:setting-SECRET_KEY) which is used by Django for password and session hashing. Here is a small Python snippet that would help you generate a secret key that's 50 characters long.

```
from django.utils.crypto import get_random_string
print(get_random_string(50, "abcdefghijklmnopqrstuvwxyz0123456789!@$%&=-+#(*_^)"))
```

You can run the code, and paste the result into a file named `django_secret_key.txt`. Reference this file in your `settings.py`.

# Configure environment variables
All Django projects (including NEMO) read in their configuration from one important file: `settings.py`. The Django [documentation states](https://docs.djangoproject.com/en/1.11/topics/settings/#designating-the-settings) you should specify the settings location using the environment variable `DJANGO_SETTINGS_MODULE`. The value of `DJANGO_SETTINGS_MODULE` should be in Python path syntax.

Additionally, the settings file should be on the Python import search path. You will probably also need to set `PYTHONPATH` to the directory that contains the settings file. For example, if the file `settings.py` resides in the directory `/home/nemo/`, you would set `PYTHONPATH=/home/nemo` and `DJANGO_SETTINGS_MODULE=settings`.

You will need to set these environment variables appropriately, based on your organization's preferred method. If you're using the Bash shell then you add these lines to `/home/nemo/.bashrc`:

```
PYTHONPATH=/home/nemo
DJANGO_SETTINGS_MODULE="settings"
export PYTHONPATH DJANGO_SETTINGS_MODULE
```

# Create the database

```
cd /home/nemo/NEMO
/home/nemo/python/bin/python3 manage.py makemigrations NEMO
/home/nemo/python/bin/python3 manage.py migrate
```