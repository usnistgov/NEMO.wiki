This page aims to provide guidelines and best practices for developing plugins and contributing to NEMO's codebase

# Plugin Development
NEMO is built on top of Django (2.2 at the time of this writing) and thus can be extended with the use of plugins, which are known in Django terms as `App`. In Django terms, NEMO is the `Project` to which you can add functionality by writing `Apps`

## Getting started
* clone or fork NEMO's repository on your computer.
* open a terminal and navigate to NEMO's app folder (NEMO/NEMO/apps)
* create a new app folder for you app using `mkdir NEMO/apps/<app_name>` where `<app_name>` is the name of your app
* execute the following command:<br>
`python NEMO/manage.py startapp <app_name> NEMO/apps/<app_name> --template=resources/conf/app_template --extension py,html`
* in your `settings.py` file, add `'NEMO.apps.<app_name>'` in your `INSTALLED_APPS` setting
* in your project's master `urls.py` (NEMO/urls.py) add the following:

```
if 'NEMO.apps.<app_name>' in settings.INSTALLED_APPS:
    urlpatterns += [path('<app_path>', include('NEMO.apps.<app_name>.urls'))]
```
where `<app_path>` is the path you want to organize your app urls under.