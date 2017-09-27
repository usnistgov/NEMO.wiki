# Recommended environment
For the sake of simplicity, this guide assumes the following environment:

* CentOS 7 (operating system)
* Python 3.6
* Gunicorn (Python WSGI server)
* Nginx (static content server and reverse proxy)
* SQLite (database)

There is nothing to prevent you from using NEMO in a different environment, however, we have only tested NEMO in this production environment.

# Install the Python 3.6 interpreter

Download and install the following packages in order to compile Python. Also create a `nemo` user which will run the NEMO application and web server.

## Execute these commands with root privileges:
```
yum -y install gcc wget sqlite-devel openssl-devel git
useradd -c "NEMO" nemo
```

## Execute these commands as the `nemo` user (unprivileged):

To compile and install Python...

```
cd /home/nemo
wget https://www.python.org/ftp/python/3.6.2/Python-3.6.2.tgz
tar xf Python-3.6.2.tgz
cd Python-3.6.2/
./configure --prefix=/home/nemo/python
make
make install
cd /home/nemo
rm -rf Python-3.6.2 Python-3.6.2.tgz
```