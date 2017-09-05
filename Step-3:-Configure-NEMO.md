# Set up filesystem and external dependencies

You will need a place to store [media](https://docs.djangoproject.com/en/1.11/ref/settings/#std:setting-MEDIA_ROOT) and [static](https://docs.djangoproject.com/en/1.11/ref/settings/#std:setting-STATIC_ROOT) contact that NEMO uses:

```
cd /home/nemo
mkdir media static
```

You'll need to generate a [secret key](https://docs.djangoproject.com/en/1.11/ref/settings/#std:setting-SECRET_KEY) which is used by Django for password and session hashing. Here is a small Python snippet that would help you generate a secret key that's 50 characters long.

```
from django.core.management import BaseCommand
from django.utils.crypto import get_random_string
print(get_random_string(50, "abcdefghijklmnopqrstuvwxyz0123456789!@$%&=-+#(*_^)"))
```

You can run the code, and paste the result into a file named `django_secret_key.txt`. Reference this file in your `settings.py`.

# Create the database

```
cd /home/nemo/NEMO
/home/nemo/python/bin/python3 manage.py makemigrations NEMO
/home/nemo/python/bin/python3 manage.py migrate
```