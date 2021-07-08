# Acknowledgements

NIST would like to thank the creators and maintainers of the packages listed below for their excellent contributions to the open source community. NEMO uses all of these packages, and we try to stay up to date with recent versions for NEMO's dependencies.

Latest stable NEMO version:

![](https://badge.fury.io/gh/usnistgov%2FNEMO.svg)

# Required dependencies
| Name | Language | Version in use for NEMO | Current version | Source |
| --- | --- | --- | --- | --- |
| [Python](https://www.python.org/) | C | 3.6.5 | ![](https://badge.fury.io/gh/python%2Fcpython.svg) | Direct download |
| [cryptography](https://cryptography.io/en/latest/) | Python | 3.4.7 | ![](https://badge.fury.io/py/cryptography.svg) | pip |
| [Django](https://www.djangoproject.com/) | Python | 2.2.24 | ![](https://badge.fury.io/py/Django.svg) | pip |
| [django-filter](https://django-filter.readthedocs.io) | Python | 2.4.0 | ![](https://badge.fury.io/py/django-filter.svg) | pip |
| [drf-flex-fields](https://github.com/rsinger86/drf-flex-fields) | Python | 0.9.1 | ![](https://badge.fury.io/py/drf-flex-fields.svg) | pip |
| [djangorestframework](http://www.django-rest-framework.org/) | Python | 3.12.4 | ![](https://badge.fury.io/py/djangorestframework.svg) | pip |
| [ldap3](https://ldap3.readthedocs.io) | Python | 2.9 | ![](https://badge.fury.io/py/ldap3.svg) | pip |
| [python-dateutil](https://dateutil.readthedocs.io) | Python | 2.8.1 | ![](https://badge.fury.io/py/python-dateutil.svg) | pip |
| [requests](http://docs.python-requests.org) | Python | 2.25.1 | ![](https://badge.fury.io/py/requests.svg) | pip |
| [Pillow](https://pillow.readthedocs.io) | Python | 8.2.0 | ![](https://badge.fury.io/py/Pillow.svg) | pip |
| [django-mptt](https://django-mptt.readthedocs.io) | Python | 0.12.0 | ![](https://badge.fury.io/py/django-mptt.svg) | pip |
| [Bootstrap](https://github.com/twbs/bootstrap) | JavaScript | 3.3.4 | ![](https://badge.fury.io/gh/twbs%2Fbootstrap.svg) | GitHub |
| [DateTimePicker](https://github.com/Eonasdan/bootstrap-datetimepicker) | JavaScript | 4.17.43 | ![](https://badge.fury.io/gh/Eonasdan%2Fbootstrap-datetimepicker.svg) | GitHub |
| [FullCalendar](http://fullcalendar.io/download/) | JavaScript | 2.7.3 | ![](https://badge.fury.io/js/fullcalendar.svg) | GitHub |
| [PickADate](http://amsul.github.io/pickadate.js) | JavaScript | 3.5.6 | ![](https://badge.fury.io/gh/amsul%2Fpickadate.js.svg) | GitHub |
| [jQuery](http://jquery.com/download/) | JavaScript | 2.1.3 | ![](https://badge.fury.io/js/jquery.svg) | GitHub |
| [Moment](http://momentjs.com/) | JavaScript | 2.10.2 | ![](https://badge.fury.io/js/moment.svg) | GitHub |
| [TypeAhead](https://twitter.github.io/typeahead.js/) | JavaScript | 0.10.5 | ![](https://badge.fury.io/gh/twitter%2Ftypeahead.js.svg) | GitHub |

# Planned transitions
Migrating from Bootstrap 3 to 4 will be a major dependency transition. [DateTimePicker](https://github.com/Eonasdan/bootstrap-datetimepicker) will have to be upgraded at the same time. DateTimePicker has been rebranded as [Tempus Dominus](https://tempusdominus.github.io/bootstrap-4/). It is currently in alpha release (as of May 2018), and we'll likely need to wait for a stable release before integrating it.

Twitter [TypeAhead](https://twitter.github.io/typeahead.js/) has not been updated for a long time (more than 3 years). Consider using the alternative: [Algolia](https://www.algolia.com/), or another package?

# Optional dependencies
| Name | Language | Current version | Source |
| --- | --- | --- | --- |
| cx_Oracle | Python | ![](https://badge.fury.io/py/cx_Oracle.svg) | pip |
| django-debug-toolbar | Python | ![](https://badge.fury.io/py/django-debug-toolbar.svg) | pip |
| gunicorn | Python | ![](https://badge.fury.io/py/gunicorn.svg) | pip |
| [Nginx](http://nginx.org/en/download.html) | C | 1.21.0 as of July 2021 | Direct download |
| [OpenSSL](https://www.openssl.org/source/) | C | 1.1.1 as of July 2021 | Direct download |

# Badges

Find out more about [Version Badges](https://badge.fury.io/). Embed a badge as an image.

For example:  
With the Django package on PyPI, use https://badge.fury.io/py/Django.svg  
With the NEMO package on GitHub, use https://badge.fury.io/gh/usnistgov%2FNEMO.svg  
