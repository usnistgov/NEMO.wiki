# Set up filesystem and external dependencies

You will need a place to store [media](https://docs.djangoproject.com/en/1.11/ref/settings/#std:setting-MEDIA_ROOT) and [static](https://docs.djangoproject.com/en/1.11/ref/settings/#std:setting-STATIC_ROOT) contact that NEMO uses:

```
cd /home/nemo
mkdir media static
```

You'll need to generate a [secret key](https://docs.djangoproject.com/en/1.11/ref/settings/#std:setting-SECRET_KEY) which is used by Django for password and session hashing. The NEMO package comes with an executable script that assists with this. `nemo generate_secret_key` will output a random 50 character key to standard output, which can be redirected to a file. Reference this file in your `settings.py`.

`nemo generate_secret_key > django_secret_key.txt`

# Create the database

```
cd /home/nemo/NEMO
/home/nemo/python/bin/python3 manage.py makemigrations NEMO
/home/nemo/python/bin/python3 manage.py migrate
```