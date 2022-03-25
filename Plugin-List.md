## How to install plugins using Docker
If you are using the NEMO docker container, we recommend using docker-compose. With docker-compose, you can install plugins using the following example:

```
version: "3.5"
services:
  nemo:
    container_name: nemo
    image: nanofab/nemo:3.7.0
    # Install NEMO-allauth and postgres driver
    command: >
      bash -c "pip install NEMO-allauth==1.4.0 &&
               pip install psycopg2-binary==2.8.6 &&
               /usr/local/bin/start_NEMO_in_Docker.sh"
```

## NEMO Plugins
Here is a list of plugins for NEMO that we know of:
* [NEMO-allauth](https://gitlab.com/nemo-community/prometheus-computing/nemo-allauth): plugin to use social authentication with NEMO<br>
Latest version: [![PyPI version](https://badge.fury.io/py/NEMO-allauth.svg)](https://badge.fury.io/py/NEMO-allauth)<br>
Developer: [Prometheus Computing](https://nemo.prometheuscomputing.com/)
* [NEMO-billing](https://gitlab.com/nemo-community/prometheus-computing/nemo-billing): plugin to create rates and invoices in NEMO<br>
Latest version: [![PyPI version](https://badge.fury.io/py/NEMO-billing.svg)](https://badge.fury.io/py/NEMO-billing)<br>
Developer: [Prometheus Computing](https://nemo.prometheuscomputing.com/)
* [NEMO-reporting](https://gitlab.com/nemo-community/4d-labs/nemo-reporting): plugin adding a variety of reports to NEMO<br>
Developer: [4D Labs](http://www.4dlabs.ca/)