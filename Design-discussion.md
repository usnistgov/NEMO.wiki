# Contributions
If you would like to propose design decisions then please add it below with a title, your name, and the month & year. This page will be a repository for ongoing discussion.

# Organizing for extensibility
## Contributed by Aaron Kitzmiller, September 2017

It would be nice if a single code base could be created that served a number of NanoFabs "as is", but I think that is unlikely.  Even if different organizations were willing to put in the time to develop a single system, change management would force an unnecessarily tight coupling between the operations of several independent labs.

For NEMO to be useful for other organizations, it must be possible to add, remove, and extend / modify models, urls, views, and templates from a core of reusable code.  The core has to be substantial enough to make the project worthwhile; simply having a User and a Tool table that have a handful of columns in common is not really worth the effort.  And the core must be easily extensible- applying diffs to a single views.py file won't work.

This URL [describes a Django app organization](https://docs.djangoproject.com/en/1.11/intro/reusable-apps/) that would help make that possible.  Essentially, concepts like "User", "Tool", "Consumables", etc. would be setup as separate, individual "apps".  The "User" or "Tool" directory would look like it's own Django app with urls.py, models.py, views.py, and templates.  Then each app could be packaged like any other python application by writing the appropriate setup.py.  Installation would work the same as any other package- create a virtual environment and then `python setup.py install`.

To create an actual web application, you would setup a new Django application with a manage.py and settings.py, activate your virtual environment, then add your installed apps to the INSTALLED_APPLICATIONS list.  I believe there is a template finder that can operate on eggs that may be necessary.  For development purposes, the individual apps could be checked out directly into an application directory structure.

Besides allowing an organization to choose functionality ala carte-ish, it makes it possible to replace an app wholesale if need be.  I could use an entirely different Calendar model and app, for example.

Some of the key models would probably have to be "extendable" as well.  Everyone agrees that User should have name, email, etc., but we have an extensive list of demographic information, for example, that no one else really needs.  This would either require subclassing User or having some OneToOne relationship with a table of "extended attributes".


