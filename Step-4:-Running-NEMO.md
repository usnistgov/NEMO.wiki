# "Run once" command

`/home/nemo/python/bin/gunicorn --chdir /home/nemo/NEMO/ --bind 127.0.0.1:9000 NEMO.wsgi:application`

# TODO: add instructions for
* systemd configuration (automatic startup on boot, and more)
* ensure the firewall is open on TCP port 443
* Nginx reverse proxy and static content server