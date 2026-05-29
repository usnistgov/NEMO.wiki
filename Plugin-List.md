## How to install plugins using Docker
If you are using the NEMO docker container, we recommend using docker-compose. With docker-compose, you can install plugins using the following example:

```
services:
  nemo:
    container_name: nemo
    image: nanofab/nemo:8.0.0
    # Install NEMO-allauth and postgres driver
    environment:
      - NEMO_EXTRA_PIP_PACKAGES=NEMO-allauth==2.1.1 psycopg["binary"]==3.3.4
```

## NEMO Plugins
Here is a list of plugins for NEMO that we know of:
* [NEMO-sensors](https://github.com/usnistgov/nemo-sensors/): plugin to connect and display sensor data with NEMO [![Latest Release](https://img.shields.io/pypi/v/nemo-sensors?label=Latest%20Release&color=blue
)](https://github.com/usnistgov/nemo-sensors/tags)<br>
Maintainer: [NIST CNST](https://www.nist.gov/cnst)
* [NEMO-contracts](https://github.com/usnistgov/nemo-contracts/): plugin to keep track of service contracts and procurements with NEMO [![Latest Release](https://img.shields.io/pypi/v/nemo-contracts?label=Latest%20Release&color=blue
)](https://github.com/usnistgov/nemo-contracts/tags)<br>
Maintainer: [NIST CNST](https://www.nist.gov/cnst)
* [NEMO-custom-forms](https://github.com/usnistgov/nemo-custom-forms/): plugin to create custom forms in NEMO from a PDF form and manage approvals and custom actions [![Latest Release](https://img.shields.io/pypi/v/nemo-custom-forms?label=Latest%20Release&color=blue
)](https://github.com/usnistgov/nemo-custom-forms/tags)<br>
Maintainer: [NIST CNST](https://www.nist.gov/cnst)
* [NEMO-online-training](https://github.com/usnistgov/nemo-online-training/): plugin to create online trainings in NEMO for prospective and existing users [![Latest Release](https://img.shields.io/pypi/v/nemo-online-training?label=Latest%20Release&color=blue
)](https://github.com/usnistgov/nemo-online-training/tags)<br>
Maintainer: [NIST CNST](https://www.nist.gov/cnst)
* [NEMO-allauth](https://gitlab.com/nemo-community/atlantis-labs/nemo-allauth): plugin to use social authentication with NEMO [![Latest Release](https://img.shields.io/pypi/v/nemo-allauth?label=Latest%20Release&color=blue
)](https://gitlab.com/nemo-community/atlantis-labs/nemo-allauth/-/releases)<br>
Maintainer: [Atlantis Labs](https://atlantislabs.io/)
* [NEMO-billing](https://gitlab.com/nemo-community/atlantis-labs/nemo-billing): plugin to create rates and invoices in NEMO [![Latest Release](https://img.shields.io/pypi/v/nemo-billing?label=Latest%20Release&color=blue
)](https://gitlab.com/nemo-community/atlantis-labs/nemo-billing/-/releases)<br>
Maintainer: [Atlantis Labs](https://atlantislabs.io/)
* [NEMO-user-details](https://gitlab.com/nemo-community/atlantis-labs/nemo-user-details): plugin to add details to NEMO users [![Latest Release](https://img.shields.io/pypi/v/nemo-user-details?label=Latest%20Release&color=blue
)](https://gitlab.com/nemo-community/atlantis-labs/nemo-user-details/-/releases)<br>
Maintainer: [Atlantis Labs](https://atlantislabs.io/)
* [NEMO-periodic-table-question](https://gitlab.com/nemo-community/atlantis-labs/nemo-periodic-table-question): plugin to add a periodic table widget for NEMO questions [![Latest Release](https://img.shields.io/pypi/v/nemo-periodic-table-question?label=Latest%20Release&color=blue
)](https://gitlab.com/nemo-community/atlantis-labs/nemo-periodic-table-question/-/releases)<br>
Maintainer: [Atlantis Labs](https://atlantislabs.io/)
* [NEMO-reports](https://gitlab.com/nemo-community/atlantis-labs/nemo-reports): plugin adding a variety of reports to NEMO [![Latest Release](https://img.shields.io/pypi/v/nemo-reports?label=Latest%20Release&color=blue
)](https://gitlab.com/nemo-community/atlantis-labs/nemo-reports/-/releases)<br>
Maintainer: [Atlantis Labs](https://atlantislabs.io/)
* [NEMO-publications](https://gitlab.com/nemo-community/atlantis-labs/nemo-publications): plugin allowing users to report their publications by DOI and link tools and projects [![Latest Release](https://img.shields.io/pypi/v/nemo-publications?label=Latest%20Release&color=blue
)](https://gitlab.com/nemo-community/atlantis-labs/nemo-publications/-/releases)<br>
Maintainer: [Atlantis Labs](https://atlantislabs.io/)
* [NEMO-floor-plans](https://gitlab.com/nemo-community/atlantis-labs/nemo-floor-plans): plugin to create facility floor plans with sensor data and custom icons [![Latest Release](https://img.shields.io/pypi/v/nemo-floor-plans?label=Latest%20Release&color=blue
)](https://gitlab.com/nemo-community/atlantis-labs/nemo-floor-plans/-/releases)<br>
Maintainer: [Atlantis Labs](https://atlantislabs.io/)
* [NEMO-rs2-access](https://gitlab.com/nemo-community/atlantis-labs/nemo-rs2-access): plugin syncing area access records with RS2 Access control software [![Latest Release](https://img.shields.io/pypi/v/nemo-rs2-access?label=Latest%20Release&color=blue
)](https://gitlab.com/nemo-community/atlantis-labs/nemo-rs2-access/-/releases)<br>
Maintainer: [Atlantis Labs](https://atlantislabs.io/)
* [NEMO-osticket](https://gitlab.com/nemo-community/atlantis-labs/nemo-osticket): plugin integrating osTicket with NEMO, allowing users to create and search for tickets directly in NEMO [![Latest Release](https://img.shields.io/pypi/v/nemo-osticket?label=Latest%20Release&color=blue
)](https://gitlab.com/nemo-community/atlantis-labs/nemo-osticket/-/releases)<br>
Maintainer: [Atlantis Labs](https://atlantislabs.io/)
* [NEMO-wago-interlocks](https://gitlab.com/nemo-community/atlantis-labs/nemo-wago-interlocks): plugin allowing support for WAGO interlocks in NEMO [![Latest Release](https://img.shields.io/pypi/v/nemo-wago-interlocks?label=Latest%20Release&color=blue
)](https://gitlab.com/nemo-community/atlantis-labs/nemo-wago-interlocks/-/releases)<br>
Maintainer: [Atlantis Labs](https://atlantislabs.io/)
* [NEMO-reporting](https://gitlab.com/nemo-community/4d-labs/nemo-reporting): plugin adding a variety of reports to NEMO [![Latest Release](https://gitlab.com/nemo-community/4d-labs/nemo-reporting/-/badges/release.svg)](https://gitlab.com/nemo-community/4d-labs/nemo-reporting/-/releases)<br>
Maintainer: [4D Labs](http://www.4dlabs.ca/)
* [NEMO-stockroom](https://gitlab.com/nemo-community/upenn/nemo-stockroom-cart): plugin allowing users to request consumables and staff to keep track and fulfill requests [![Latest Release](https://img.shields.io/pypi/v/nemo-stockroom?label=Latest%20Release&color=blue
)](https://gitlab.com/nemo-community/upenn/nemo-stockroom-cart/-/releases)<br>
Maintainer: [UPenn Singh Center](http://www.nano.upenn.edu/)
* [NEMO-mqtt](https://gitlab.com/r-xyz/nemo-mqtt): plugin allowing support for MQTT interlocks [![Latest Release](https://img.shields.io/pypi/v/nemo-mqtt?label=Latest%20Release&color=blue
)](https://gitlab.com/r-xyz/nemo-mqtt/-/releases)<br>
Maintainer: [r-xyz](http://www.github.com/r-xyz)