This page aims to provide guidelines and best practices for developing plugins and contributing to NEMO's codebase

# Plugin Development
NEMO is built on top of Django (2.2 at the time of this writing) and thus can be extended with the use of plugins, which are known in Django terms as `App`. In Django terms, NEMO is the `Project` to which you can add functionality by writing `Apps`

## Getting started
* follow the instructions on [NEMO's Development Setup](https://github.com/usnistgov/NEMO/wiki/Development-Setup)
* clone or fork NEMO's repository on your computer.
* open the terminal tab within PyCharm (or open your own command line outside of PyCharm)
* create a new app folder for your app using `mkdir NEMO/apps/<app_name>` where `<app_name>` is the name of your app
* execute the following command:<br>
`python NEMO/manage.py startapp <app_name> NEMO/apps/<app_name> --template=resources/conf/app_template --extension py,html`
* in your `settings.py` file, add `'NEMO.apps.<app_name>'` in your `INSTALLED_APPS` setting
* in your project's master `urls.py` (NEMO/urls.py) add the following:

```
if 'NEMO.apps.<app_name>' in settings.INSTALLED_APPS:
    urlpatterns += [path('<app_path>', include('NEMO.apps.<app_name>.urls'))]
```
where `<app_path>` is the path you want to organize your app urls under.

That's it! you can now start NEMO and navigate to `/<app_path>` and see your first plugin page!

## Overriding NEMO's pages and static files
In your app/plugin, you can override NEMO's template files and static files.
For example, if you wanted to override `nemo.css`, you can simply copy the file onto your `NEMO/apps/<app_name>/static` folder, change anything you want, and it will replace the original file when deployed.
Make sure your app is set BEFORE `NEMO` in your `INSTALLED_APPS` setting.

The same can be done for any `.html` files, by replacing them in the `templates` folder of your app.

for more information, see [Overriding templates in Django](https://docs.djangoproject.com/en/2.2/howto/overriding-templates/)
