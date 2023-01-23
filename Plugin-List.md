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
      bash -c "pip install NEMO-allauth==1.8.0 &&
               pip install psycopg2-binary==2.9.3 &&
               /usr/local/bin/start_NEMO_in_Docker.sh"
```

## NEMO Plugins
Here is a list of plugins for NEMO that we know of:
* [NEMO-allauth](https://gitlab.com/nemo-community/prometheus-computing/nemo-allauth): plugin to use social authentication with NEMO [![Latest Release](https://gitlab.com/nemo-community/prometheus-computing/nemo-allauth/-/badges/release.svg)](https://gitlab.com/nemo-community/prometheus-computing/nemo-allauth/-/releases)<br>
Developer: [Prometheus Computing](https://nemo.prometheuscomputing.com/)
* [NEMO-billing](https://gitlab.com/nemo-community/prometheus-computing/nemo-billing): plugin to create rates and invoices in NEMO [![Latest Release](https://gitlab.com/nemo-community/prometheus-computing/nemo-billing/-/badges/release.svg)](https://gitlab.com/nemo-community/prometheus-computing/nemo-billing/-/releases)<br>
Developer: [Prometheus Computing](https://nemo.prometheuscomputing.com/)
* [NEMO-group-email](https://gitlab.com/nemo-community/prometheus-computing/nemo-group-email): plugin to email different users using Django Groups [![Latest Release](https://gitlab.com/nemo-community/prometheus-computing/nemo-group-email/-/badges/release.svg)](https://gitlab.com/nemo-community/prometheus-computing/nemo-group-email/-/releases)<br>
Developer: [Prometheus Computing](https://nemo.prometheuscomputing.com/)
* [NEMO-user-details](https://gitlab.com/nemo-community/prometheus-computing/nemo-user-details): plugin to add details to NEMO users [![Latest Release](https://gitlab.com/nemo-community/prometheus-computing/nemo-user-details/-/badges/release.svg)](https://gitlab.com/nemo-community/prometheus-computing/nemo-user-details/-/releases)<br>
Developer: [Prometheus Computing](https://nemo.prometheuscomputing.com/)
* [NEMO-periodic-table-question](https://gitlab.com/nemo-community/prometheus-computing/nemo-periodic-table-question): plugin to add a periodic table widget for NEMO questions [![Latest Release](https://gitlab.com/nemo-community/prometheus-computing/nemo-periodic-table-question/-/badges/release.svg)](https://gitlab.com/nemo-community/prometheus-computing/nemo-periodic-table-question/-/releases)<br>
Developer: [Prometheus Computing](https://nemo.prometheuscomputing.com/)
* [NEMO-reports](https://gitlab.com/nemo-community/prometheus-computing/nemo-reports): plugin adding a variety of reports to NEMO [![Latest Release](https://gitlab.com/nemo-community/prometheus-computing/nemo-reports/-/badges/release.svg)](https://gitlab.com/nemo-community/prometheus-computing/nemo-reports/-/releases)<br>
Developer: [Prometheus Computing](https://nemo.prometheuscomputing.com/)
* [NEMO-reporting](https://gitlab.com/nemo-community/4d-labs/nemo-reporting): plugin adding a variety of reports to NEMO [![Latest Release](https://gitlab.com/nemo-community/4d-labs/nemo-reporting/-/badges/release.svg)](https://gitlab.com/nemo-community/4d-labs/nemo-reporting/-/releases)<br>
Developer: [4D Labs](http://www.4dlabs.ca/)