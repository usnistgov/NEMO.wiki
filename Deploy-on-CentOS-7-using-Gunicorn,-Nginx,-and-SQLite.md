# Deploy on CentOS 7 using Gunicorn, Nginx, and SQLite

## Execute this command with root privileges:
`yum -y install gcc wget sqlite-devel openssl-devel git`

## Execute these commands as the `nemo` user (unprivileged):

`cd /home/nemo`

`wget https://www.python.org/ftp/python/3.6.2/Python-3.6.2.tgz`

`tar xf Python-3.6.2.tgz`

`cd Python-3.6.2/`

`./configure --prefix=/home/nemo/python`

`make`

`make install`

`cd /home/nemo`

`rm -rf Python-3.6.2 Python-3.6.2.tgz`

