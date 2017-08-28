# How to deploy NEMO on CentOS 7

## What you will need

NEMO is a standard Django/Python web application. The following components are **required** with a basic NEMO deployment:

* **Python 3.6** interpreter
* TLS certificate
* LDAP or Kerberos authentication server for NEMO to authenticate users against
  * A Kerberos keytab and service account if you choose to authenticate with Kerberos

These components are recommended for NEMO to work well:

* A dedicated computer or virtual machine to run NEMO
* CentOS 7 operating system
* DNS name to point to the web server (such as https://nemo.example.org)
* A **database** to suit your organization's expected usage load of NEMO
  * **SQLite** will suffice for most organizations
  * **Postgres** is recommended for larger organizations with hundreds of concurrent users

## Recommended web server packages

NEMO can be deployed with any Python WSGI compatible web server, including Apache HTTPD, Nginx, Gunicorn, and more. Considerable effort was invested into evaluating these options, and the following configuration is the recommended deployment for NEMO:

* Gunicorn - Python WSGI web server, chosen for its simplicity and robustness
* Nginx - static content server and reverse proxy, chosen for its ease of customization and minimal dependencies

