If you want to track who and what changes are made to NEMO's data, we recommend setting up and using the excellent plugin [Django Auditlog](https://django-auditlog.readthedocs.org)

It can be set in 4 steps:

1. `pip install django-auditlog`
2. Add `'auditlog'` in your settings' `INSTALLED_APPS`
3. Add `'NEMO.middleware.NEMOAuditlogMiddleware'` to your settings' `MIDDLEWARE`
4. Define what you want to track in your `settings.py`:

```python
AUDITLOG_INCLUDE_TRACKING_MODELS = [
    # Track access expiration for users
    {
        "model": "NEMO.User",
        "include_fields": ["access_expiration"],
    },
    # Track all changes on PhysicalAccessLevel
    "NEMO.PhysicalAccessLevel",
]

```

The log entries will be available in Detailed administration -> AUDIT LOG -> Log entries
For Users, the user history will include the user's tracked data