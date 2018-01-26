# What you will need

NEMO is a standard Django/Python web application. The following components are **required** for a production NEMO deployment:

* **[Python 3.6](https://www.python.org/)** interpreter
* TLS certificate for encrypted communication
* An external authentication server (usually LDAP or Kerberos) for NEMO to authenticate users against
  * A Kerberos keytab and service account if you choose to authenticate with Kerberos
* A **database** to suit your organization's expected usage load of NEMO
  * **[SQLite](https://www.sqlite.org/)** will suffice for most organizations
  * **[PostgreSQL](https://www.postgresql.org/)** is recommended for larger organizations with hundreds of concurrent users

# Recommended infrastructure

These components are recommended for NEMO to work well:

* A dedicated computer or virtual machine to run NEMO
* [CentOS](https://www.centos.org/) 7 operating system or [Docker](https://www.docker.com/) on any operating system
* DNS name to point to the web server (such as https://nemo.example.org)

# Recommended web server packages

NEMO can be deployed with any Python WSGI compatible web server, including Apache HTTPD, Nginx, Gunicorn, and more. Considerable effort was invested into evaluating these options, and the following configuration is the recommended deployment for NEMO:

* [Gunicorn](http://gunicorn.org/) - Python WSGI web server, chosen for its simplicity and robustness
* [Nginx](https://www.nginx.com/) - static content server and reverse proxy, chosen for its ease of customization and minimal dependencies