# Generate the NEMO secret key

`cd /home/nemo`

`mkdir media static`

`/home/nemo/python/bin/python3 /home/nemo/NEMO/manage.py generate_secret_key`

^ this doesn't really work well...

# Create the database

`cd /home/nemo/NEMO`

`/home/nemo/python/bin/python3 manage.py makemigrations NEMO`

`/home/nemo/python/bin/python3 manage.py migrate`