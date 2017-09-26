# Install the Python 3.6 interpreter

## Execute these commands with root privileges:
```
yum -y install gcc wget sqlite-devel openssl-devel git
useradd -c "NEMO" nemo
```

## Execute these commands as the `nemo` user (unprivileged):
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