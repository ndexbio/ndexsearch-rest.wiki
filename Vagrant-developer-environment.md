The following commands utilize [Vagrant](https://www.vagrantup.com/) to setup a virtual machine
with the NDEx Search REST Service installed. This version can serve as a guide for a full installation
on a production environment, but can also be used for testing.

## Requirements

* MacOS/Linux
* [Vagrant](https://www.vagrantup.com/)
* [Virtualbox](https://www.virtualbox.org/)

### 1. Open a terminal and run the following to download the code:
 
```Bash
# In lieu of git one can just download repo and unzip it
git clone https://github.com/cytoscape/ndexsearch-rest.git
cd ndexsearch-rest
```

### 2. In same terminal start [Vagrant](https://www.vagrantup.com/):

This step spins up a virtual machine and provisions it via the `bootstrap.sh` script
in the repo.

**NOTE:** This can take several minutes to run

```Bash
vagrant up
```

### 3. View site

In a browser visit http://localhost:8290/v1/status 

### 4. Where to go from here

#### Log into virtual machine

Run the following to log into the machine, become super user and navigate to the directory containing the installation

```Bash
vagrant ssh
sudo -u root /bin/bash
cd /opt/ndex/services/ndexsearch-rest
ls
```

**NOTE:** To leave the `root` account in the virtual machine just type `exit` and to leave the virtual machine type `exit` again

