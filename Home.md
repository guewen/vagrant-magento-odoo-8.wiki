Setup
=====

Vagrant update
--------------

Download latest version of vargant: https://www.vagrantup.com/downloads.html
Install downloaded package

    cd Downloads
    sudo dpkg -i vagrant_1.x.x_x86_64.deb

Adding Ubuntu base box
----------------------

Before running the configuration of vagrant you have to add the Ubuntu base image:

    vagrant box add ubuntu/trusty32 --provider virtualbox

Cloning Vagrant setup
---------------------

    cd to/your/no/backup/folder
    git clone git@github.com:guewen/vagrant-magento-odoo-8.git

Bootstrapping the box
---------------------

    cd vagrant-magento-odoo-8
    vagrant up

The previous commands may take a while to execute

Force run the provision
-----------------------

    vagrant up --provision 
    # or if vagrant is running
    vagrant provision
    # or if you want to only run one provision
    vagrant --provision-with name_of_provision

