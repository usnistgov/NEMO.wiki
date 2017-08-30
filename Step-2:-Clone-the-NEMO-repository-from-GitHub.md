# Generate a key pair for GitHub authentication (only needed during the beta test - this step will be removed when NEMO is fully open source)

Run this command from the `/home/nemo/` directory:

`ssh-keygen -t rsa -b 4096 -C "University NEMO key"`

Send the **public** key (`.ssh/id_rsa.pub`) to NIST. You'll be able to clone the repository once access is granted by NIST.

# Clone the repository

Run this command from the `/home/nemo/` directory. The code will be downloaded from GitHub and deposited in a new folder named `/home/nemo/NEMO`:

`git clone git@github.com:usnistgov/NEMO.git`