# Generate a key pair for GitHub authentication

This step is only needed during the NEMO beta test, and will be removed when NEMO is fully open source. Generating a key pair allows NIST to control access to the source code and proves the identity of your organization.

Run this command from the `/home/nemo/` directory:

`ssh-keygen -t rsa -b 4096 -C "University NEMO key"`

Send the **public** key (`.ssh/id_rsa.pub`) to NIST via email. You'll be able to clone the repository once access is granted by NIST.

# Clone the repository

Run this command from the `/home/nemo/` directory. The code will be downloaded from GitHub and deposited in a new folder named `/home/nemo/NEMO`:

`git clone git@github.com:usnistgov/NEMO.git`