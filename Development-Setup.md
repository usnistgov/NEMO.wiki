For Windows Users, it is recommended to install all the programs as Administrator

### Download and Install Python
1. Check if you have Python (3.6+) installed by running `python --version`
2. If you don't have python on your system, download the latest version on [Python's Website](https://www.python.org/downloads/)
3. Install it. Make sure to check "Add Python to PATH" on Windows

### Download and Install Git
1. Check if you have git installed by running `git --version`
2. If you don't have it already, install Git using `apt-get install git`, `dnf install git` or `yum install git`.
If you are running MacOS, simply run `git --version` and it should prompt you to install it
If you are running Windows, I recommend installing [git bash](https://git-scm.com/download/win)

### Download and Install Pycharm
1. Go to [Pycharm Download Page](https://www.jetbrains.com/pycharm/download/)
2. Download the right version of Pycharm for your system
3. Install it

### Checkout NEMO github
1. Start Pycharm and select "Checkout from Version Control", then select "Git"
2. Use the following parameters:
* URL: `https://github.com/usnistgov/NEMO.git`
* Directory: <the directory where you want NEMO's code to be>
3. The code should now be downloaded and the project should be available in Pycharm

### Add Python Interpreter for NEMO
1. Go to "File -> Settings" (windows) or "Pycharm -> Preferences" on MacOS
2. Go to "Project: NEMO -> Project Interpreter"
3. Click on "No Interpreter" then "Show All..."
4. Click on "+" to create a new interpreter.
5. Select "Virtualenv Environment". Base Interpreter should be already selected as the version you installed in step 1
6. Click "Ok"

### Create Settings for NEMO
1. In the left side panel, right click on the second NEMO folder (NEMO -> NEMO) and select "New -> Python File"
2. Enter the name `settings` and confirm.
3. In the settings.py file, if you see a notification to install package requirements, do it.
4. In settings.py, paste:
```
# -------------------- Django settings for NEMO --------------------
import os

BASE_DIR = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))

# Core settings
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
    'rest_framework.authtoken',
    'django_filters',
    'mptt',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'NEMO.middleware.SessionTimeout',
    # Add a middleware to identify when the user's session has expired. This works in conjunction with LDAPS authentication on the public facing web server. Kerberos does not need this middleware on the internal facing web server.
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    # 'NEMO.middleware.HTTPHeaderAuthenticationMiddleware',
    # RemoteUser middleware to authenticate using env var REMOTE_USER
    'NEMO.middleware.RemoteUserAuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    'django.middleware.common.BrokenLinkEmailsMiddleware',
    'NEMO.middleware.DeviceDetectionMiddleware',
    'NEMO.middleware.ImpersonateMiddleware',
]

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'NEMO.context_processors.hide_logout_button',
                # Add a 'request context processor' in order to figure out whether to display the logout button. If the site is configured to use the LDAP authentication backend (public facing NEMO) then we want to provide a logoff button (in the menu bar). Otherwise the Kerberos authentication backend is used (internal to NIST) and no logoff button is necessary.
                'NEMO.context_processors.base_context',
                'django.contrib.auth.context_processors.auth',
                'django.template.context_processors.debug',
                'django.template.context_processors.media',
                'django.template.context_processors.static',
                'django.template.context_processors.tz',
                'django.template.context_processors.request',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

# -------------------- Third party Django addons for NEMO --------------------
# These are third party capabilities that NEMO employs. They are documented on
# the respective project sites. Only customize these if you know what you're doing.

REST_FRAMEWORK = {
    'DEFAULT_PERMISSION_CLASSES': ('NEMO.permissions.BillingAPI',),
    'DEFAULT_FILTER_BACKENDS': ('django_filters.rest_framework.DjangoFilterBackend',),
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'DEFAULT_AUTHENTICATION_CLASSES': ('rest_framework.authentication.TokenAuthentication',),
}

# ------------ Organization specific settings (officially supported by Django) ------------
# Customize these to suit your needs. Documentation can be found at:
# https://docs.djangoproject.com/en/1.11/ref/settings/

ALLOWED_HOSTS = ['localhost', '0.0.0.0']

SERVER_EMAIL = 'NEMO Server Administrator <nemo.admin@nist.gov>'

ADMINS = []
MANAGERS = ADMINS

EMAIL_BACKEND = 'django.core.mail.backends.filebased.EmailBackend'
EMAIL_FILE_PATH = os.path.join(BASE_DIR, 'email_sink/')

TIME_ZONE = 'America/New_York'

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'nemo.db'),
    }
}

STATICFILES_STORAGE = 'django.contrib.staticfiles.storage.ManifestStaticFilesStorage'
STATIC_ROOT = os.path.join(BASE_DIR, 'static')
STATIC_URL = '/static/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'resources/icons')
MEDIA_URL = '/media/'

# Make this unique, and don't share it with anybody.
SECRET_KEY = 'test'

LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'default': {
            'format': 'NEMO %(levelname)s %(message)s',
        },
        'verbose': {
            'format': '%(levelname)s %(asctime)s %(module)s %(process)d %(thread)d %(message)s',
            'datefmt': "%d/%b/%Y %H:%M:%S",
        },
        'simple': {
            'format': '[%(asctime)s] %(name)s %(levelname)s %(message)s',
            'datefmt': '%d/%b/%Y %H:%M:%S'
        },
    },
    'handlers': {
        'file': {
            'level': 'DEBUG',
            'class': 'logging.FileHandler',
            'filename': os.path.join(BASE_DIR, 'nemo.log'),
            'formatter': 'simple',
        },
        'console': {
            'formatter': 'simple',
            'class': 'logging.StreamHandler',
        }
    },
    'loggers': {
        '': {
            'handlers': ['file', 'console'],
            'level': 'DEBUG',
            'propagate': True,
        },
        'django.request': {
            'handlers': ['file', 'console'],
            'level': 'WARNING',
            'propagate': True,
        },
        'NEMO': {
            'level': 'DEBUG',
            'handlers': ['file', 'console'],
            'propagate': True,
        },
        'django': {
            'handlers': ['file', 'console'],
            'level': 'DEBUG',
            'propagate': True,
        },
    }
}

# ------------ Organization specific settings (NEMO specific; NOT supported by Django) ------------
# Customize these to suit your needs

# When true, all available URLs and NEMO functionality is enabled.
# When false, conditional URLs are removed to reduce the attack surface of NEMO.
# Reduced functionality for NEMO is desirable for the public facing version
# of the site in order to mitigate security risks.
ALLOW_CONDITIONAL_URLS = True

# When true, interlock function will be enabled and request will be made to lock/unlock interlocks.
# When false, the feature will be disabled
INTERLOCKS_ENABLED = True

# There are two options to authenticate users:
#   1) A decoupled "REMOTE_USER" method (such as Kerberos authentication from a reverse proxy)
#   2) LDAP authentication from NEMO itself
# AUTHENTICATION_BACKENDS = ['NEMO.views.authentication.LDAPAuthenticationBackend']
AUTHENTICATION_BACKENDS = ['NEMO.views.authentication.RemoteUserAuthenticationBackend']
# AUTHENTICATION_BACKENDS = ['NEMO.views.authentication.NginxKerberosAuthorizationHeaderAuthenticationBackend']
```
### Initialize NEMO and populate database
1. in the bottom of the Pycharm IDE, click "Terminal"
2. execute `pip install .` (this step can take several minutes)
3. execute `cd NEMO` then `python manage.py migrate`
4. execute `python manage.py loaddata fixtures/splash_pad.json`

### Start NEMO
1. In the top right corner of Pycharm, click "Add Configuration..."
2. Click "+" and select "Python", then enter the following:
* "Name": `start nemo`
* "Script Path": `manage.py`
* "Parameters": `runserver localhost:8000`
2. In "Environment Variables", add `REMOTE_USER` key and value `captain`
3. In "working directory", select the second NEMO folder (NEMO/NEMO)
4. Click "Apply"

You can now run your saved configuration and access NEMO at http://localhost:8000

If you want to login as someone else, simply change the REMOTE_USER environment variable to another username (like "ned" or "professor")


