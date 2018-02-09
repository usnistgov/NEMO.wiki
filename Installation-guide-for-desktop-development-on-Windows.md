This guide covers how to install NEMO on your **Microsoft Windows personal computer**, and what tools are most useful for testing and development. Once installed, you can safely try out new features and settings for NEMO, and gain insight into NEMO's internal operation with a debugger. Best practices and helpful tips are also discussed.

It can take up to 4 hours to completely work through this guide. Make sure you're comfortable, and preferably can't be interrupted.

# Upfront requirements

**You will need Administrator access to your computer to proceed.**

**You will need a GitHub account to proceed.** You can create an account at [https://github.com/](https://github.com/).

Three software programs are necessary to run NEMO on your personal computer:
* The Python programming language
* Git version control
* PyCharm Integrated Development Environment

If you already have this software installed then proceed to step # to download, configure, and run NEMO.

# Install Python 3.6+
Open your web browser and navigate to [https://www.python.org/](https://www.python.org/). Find `Download` from the site's menubar, and download the latest version of Python 3.

![Python.org](https://github.com/usnistgov/NEMO/blob/master/documentation/python.org.png)

Run the installer. The following tweaks are recommended when installing Python, and this guide will assume you follow these recommendations:
* Click "Customize installation"
* Under Optional Features
  * Check the following boxes
    * Documentation
    * pip
    * Python test suite
  * Uncheck the following boxes
    * tcl/tk and IDLE
    * py launcher
    * for all users (requires elevation)
  * Change the install location to `C:\Python36`
* Under Advanced Options
  * Check the following boxes
    * Precompile standard library
    * Install for all users
  * Uncheck all other boxes for Advanced Options

![Customize installation](https://github.com/usnistgov/NEMO/blob/master/documentation/install_python_1.png)

![Configure appropriate checkboxes](https://github.com/usnistgov/NEMO/blob/master/documentation/install_python_2.png)

![Change install location](https://github.com/usnistgov/NEMO/blob/master/documentation/install_python_3.png)

Complete the installation process. **Python is now installed.**

# Install Git version control
Download Git from [https://git-scm.com/downloads](https://git-scm.com/downloads). Run the installer. There are many preferences to choose, however they do not affect this guide substantially. If you are unsure which preferences to choose, some recommended choices are shown below.

# Install PyCharm IDE (Professional Edition)
The PyCharm Integrated Development Environment (IDE) is a fantastic tool for Python development. You can configure runtime settings for NEMO, debug the program, and much more. There are two versions of PyCharm: community edition which is free, and professional edition which is not. This guide assumes you download and use the professional edition. If you plan to do any serious work with Python then you will want the professional edition. The professional edition comes with a 30 day evaluation period, so you do not need to purchase it immediately.

Run the installer. This guide recommends associating `.py` files with PyCharm, so that when you open a `.py` file, it opens it in the PyCharm editor rather than running the code. Also check "Download and install JRE x86 by JetBrains", which will help ensure PyCharm runs correctly. Other than those tweaks, proceed with the defaults for the PyCharm installation.

![Install PyCharm](https://github.com/usnistgov/NEMO/blob/master/documentation/pycharm_setup.png)

**PyCharm is now installed.**

# Run PyCharm

Search for "PyCharm" in the Windows Start Menu and start it.

You may be prompted with a Windows Security Alert. Click "Allow access". This allows PyCharm to access the network.

![Windows Security Alert](https://github.com/usnistgov/NEMO/blob/master/documentation/windows_security_alert.png)

There are a number of introductory screens for PyCharm, such as selecting a visual style. Select your preferences and proceed.

# Runtime information and settings customization

Below is a sample `settings.py` file that will allow NEMO to run on your personal computer. These settings can be used without modification for development and testing of NEMO.

The settings reference particular locations on the disk that must exist. You can either create these directories and files so that the settings will work, or you can change the settings to point to a new location. For this settings file, all NEMO runtime data is kept in the NEMO folder of the root directory (`C:\` in Windows or `/` in Linux/Mac). To use the development `settings.py` file, create these directories and files first...

```
nemo/
|
|--- email/         # All emails NEMO would normally send are instead written here as text files
|--- media/         # Images and files uploaded to NEMO are stored here
|--- secrets/       # Contains all passwords, certificates, and keys that NEMO uses
|--- settings.py    # NEMO settings file
|--- sqlite.db      # SQLite database - you do not need to create this file, it will be created by Django in subsequent steps
```

These development settings are not intended to be used with a static content server or reverse proxy. Static content is served by the Python WSGI server when `DEBUG = True`. This is a major difference between the development and production settings. You should use a static content server and reverse proxy in production. Nginx is recommended because it is easy to configure and use.

Copy the content below and paste it into `settings.py`.

## **Do not use these settings for a production NEMO deployment. Many of the security settings have been disabled.**

```
# -------------------- Django settings for NEMO --------------------
# Customize these to suit your needs. Documentation can be found at:
# https://docs.djangoproject.com/en/1.11/ref/settings/

# Core settings

# DANGER: SETTING "DEBUG = True" ON A PRODUCTION SYSTEM IS EXTREMELY DANGEROUS.
# ONLY SET "DEBUG = True" FOR DEVELOPMENT AND TESTING!!!
DEBUG = True
AUTH_USER_MODEL = 'NEMO.User'
WSGI_APPLICATION = 'NEMO.wsgi.application'
ROOT_URLCONF = 'NEMO.urls'

# Authentication
LOGIN_URL = 'login'
LOGIN_REDIRECT_URL = 'login'

# Date and time formats
DATETIME_FORMAT = "l, F jS, Y @ g:i A"
DATE_FORMAT = "m/d/Y"
TIME_FORMAT = "g:i A"
DATETIME_INPUT_FORMATS = ['%m/%d/%Y %I:%M %p']
DATE_INPUT_FORMATS = ['%m/%d/%Y']
TIME_INPUT_FORMATS = ['%I:%M %p']

USE_I18N = False
USE_L10N = False
USE_TZ = True

INSTALLED_APPS = [
	'django.contrib.auth',
	'django.contrib.contenttypes',
	'django.contrib.sessions',
	'django.contrib.messages',
	'django.contrib.staticfiles',
	'django.contrib.admin',
	'django.contrib.humanize',
	'NEMO',
	'rest_framework',
	'django_filters',
]

MIDDLEWARE = [
	'django.middleware.security.SecurityMiddleware',
	'django.middleware.common.CommonMiddleware',
	'django.contrib.sessions.middleware.SessionMiddleware',
	'django.middleware.csrf.CsrfViewMiddleware',
	'django.contrib.auth.middleware.AuthenticationMiddleware',
	'django.contrib.auth.middleware.RemoteUserMiddleware',
	'django.contrib.messages.middleware.MessageMiddleware',
	'django.middleware.clickjacking.XFrameOptionsMiddleware',
	'django.middleware.common.BrokenLinkEmailsMiddleware',
	'NEMO.middleware.DeviceDetectionMiddleware',
]

TEMPLATES = [
	{
		'BACKEND': 'django.template.backends.django.DjangoTemplates',
		'APP_DIRS': True,
		'OPTIONS': {
			'context_processors': [
				'NEMO.context_processors.hide_logout_button',  # Add a 'request context processor' in order to figure out whether to display the logout button. If the site is configured to use the LDAP authentication backend then we want to provide a logoff button (in the menu bar). Otherwise the Kerberos authentication backend is used and no logoff button is necessary.
				'NEMO.context_processors.device',  # Informs the templating engine whether the template is being rendered for a desktop or mobile device.
				'django.contrib.auth.context_processors.auth',
				'django.template.context_processors.debug',
				'django.template.context_processors.media',
				'django.template.context_processors.static',
				'django.template.context_processors.tz',
				'django.contrib.messages.context_processors.messages',
			],
		},
	},
]

EMAIL_BACKEND = 'django.core.mail.backends.filebased.EmailBackend'
EMAIL_FILE_PATH = '/nemo/email'

TIME_ZONE = 'America/New_York'

DATABASES = {
	'default': {
		'ENGINE': 'django.db.backends.sqlite3',
		'NAME': '/nemo/sqlite.db',
	}
}

STATIC_ROOT = '/nemo/static'
STATIC_URL = '/static/'
MEDIA_ROOT = '/nemo/media'
MEDIA_URL = '/media/'

# Make this unique, and don't share it with anybody.
SECRET_KEY = None

# -------------------- Third party Django addons for NEMO --------------------
# These are third party capabilities that NEMO employs. They are documented on
# the respective project sites. Only customize these if you know what you're doing.

# Django REST framework:
# http://www.django-rest-framework.org/
REST_FRAMEWORK = {
	'DEFAULT_PERMISSION_CLASSES': ('NEMO.permissions.BillingAPI',),
	'DEFAULT_FILTER_BACKENDS': ('django_filters.rest_framework.DjangoFilterBackend',),
	'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
	'PAGE_SIZE': 1000,
}

# ------------ Organization specific settings (NEMO specific; NOT supported by Django) ------------
# Customize these to suit your needs

# When true, all available URLs and NEMO functionality is enabled.
# When false, conditional URLs are removed to reduce the attack surface of NEMO.
# Reduced functionality for NEMO is desirable for the public facing version
# of the site in order to mitigate security risks.
ALLOW_CONDITIONAL_URLS = True

# There are two options to authenticate users:
#   1) A decoupled "REMOTE_USER" method (such as Kerberos authentication from a reverse proxy)
#   2) LDAP authentication from NEMO itself
AUTHENTICATION_BACKENDS = ['NEMO.views.authentication.RemoteUserAuthenticationBackend']

# Specify your list of LDAP authentication servers only if you choose to use LDAP authentication.
# If you are not using LDAP then set this to be an empty list [].
LDAP_SERVERS = [
	{
		'url': 'ldap.another.org',
		'domain': 'ANOTHER',
		'certificate': '/nemo/secrets/root.crt',
	},
	{
		'url': 'ldap.example.org',
		'domain': 'EXAMPLE',
		'certificate': '/nemo/secrets/root.crt',
	},
]

# NEMO can integrate with a custom Identity Service to manage user accounts on
# related computer systems, which streamlines user onboarding and offboarding.
IDENTITY_SERVICE = {
	'available': False,
	'url': 'https://identity.example.org/',
	'domains': ['ANOTHER', 'EXAMPLE'],
}
```

# TODO: more to come, this guide is not yet complete...