## Testing email settings
Much of NEMO's functionality relies on sending emails, so it is important to ensure it interfaces correctly with your organization's email server. The Django documentation contains a [reference of all email related settings](https://docs.djangoproject.com/en/1.11/ref/settings/#email-backend) that can be configured for NEMO. All the relevant settings begin with `EMAIL_`. The most important ones to configure are, `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS`, and `EMAIL_SSL_CERTFILE`.

We highly recommend using TLS when sending email. This prevents unauthorized parties from intercepting, reading, or modifying emails.

When you're ready to test your settings, you can [use `manage.py` to send a test email](https://docs.djangoproject.com/en/1.11/ref/django-admin/#sendtestemail). Configure your settings.py first. Then, from the command line, source any environment variables you might need, and invoke `manage.py`:

`python manage.py sendtestemail you@example.org`

If you get an error, or do not receive the test email, you can ask questions on the [NEMO email list](https://groups.google.com/a/list.nist.gov/forum/#!forum/nemo). If you encounter a problem that you think is particularly common, please help us by improving the documentation on this wiki.

## Allowed hosts
In a production deployment of NEMO, the site should be served from a domain name such as `nemo.example.org`. `ALLOWED_HOSTS` controls where NEMO site content can come from.

_TO DO: discuss email, LDAP servers, allowed hosts, database (with dbshell), external certs_

# Django secret key

You'll need to generate a [secret key](https://docs.djangoproject.com/en/1.11/ref/settings/#std:setting-SECRET_KEY) which is used by Django for password and session hashing. The NEMO package comes with an executable script that assists with this. `nemo generate_secret_key` will output a random 50 character key to standard output, which can be redirected to a file.

`nemo generate_secret_key > django_secret_key.txt`

Reference this file in your `settings.py` by assigning  
`SECRET_KEY = get_file_contents('/path/to/django_secret_key.txt')`.

# Create the database

```
cd /home/nemo/
python3 manage.py makemigrations NEMO
python3 manage.py migrate
```

# "Run once" command

To start NEMO on the command line: `gunicorn NEMO.wsgi:application`

This will serve NEMO on the default address for Gunicorn: `127.0.0.1:8000`.

To test NEMO by fetching the root URL, use: `curl 127.0.0.1:8000` or `curl localhost:8000`

# TODO: add instructions for
* systemd configuration (automatic startup on boot, and more)
* ensure the firewall is open on TCP port 443
* Nginx reverse proxy and static content server