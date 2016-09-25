### Step by step guide to deploy Odoo 8.0 on Ubuntu server 14.04 LTS.
To proceed with this guide you need a clean Ubuntu server 14.04 LTS installation where you wish to deploy Odoo.

#### Upgrade Ubuntu
    sudo apt-get update
    sudo apt-get dist-upgrade
    sudo reboot

#### Install OpenSSH (optional)
    sudo apt-get install openssh-server
    sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.factory-defaults
    sudo chmod a-w /etc/ssh/sshd_config.factory-defaults
    sudo vi /etc/ssh/sshd_config
    sudo restart ssh

#### Digital Ocean 
    sudo locale-gen en_US.UTF-8
    dpkg-reconfigure locales 
    sudo vi /etc/environment
        LC_ALL="en_US.UTF-8"
        LANG="en_US.UTF-8"
    sudo reboot

#### Install PostgreSQL 9.3    
    sudo apt-get install postgresql
    sudo pg_createcluster 9.3 main --start
    sudo su - postgres
    createuser --createdb --username postgres --no-createrole --no-superuser --pwprompt odoo
    # You will be prompted for *password* here. Remember the *password* since you'll need it later on.
    exit

#### Install Odoo dependencies
    sudo apt-get install python-dateutil python-decorator python-docutils python-feedparser python-gdata python-gevent python-imaging python-jinja2 python-ldap python-libxslt1 python-lxml python-mako python-mock python-openid python-passlib python-psutil python-psycopg2 python-pybabel python-pychart python-pydot python-pyparsing python-pypdf python-reportlab python-requests python-simplejson python-tz python-unittest2 python-vatnumber python-vobject python-werkzeug python-xlwt python-yaml git
    wget http://download.gna.org/wkhtmltopdf/0.12/0.12.3/wkhtmltox-0.12.3_linux-generic-amd64.tar.xz
    sudo ln -s /home/wilton/wkhtmltox/bin/wkhtmltopdf /usr/bin/wkhtmltopdf [or whatever path ...]
    sudo apt-get install xfonts-utils xfonts-base xfonts-75dpi xfonts-encodings libxfont1 libfontenc1

#### Clone code from Lombritz GIT repo
    sudo adduser --system --home=/opt/odoo --group odoo
    sudo su - odoo -s /bin/bash
    git clone https://www.github.com/lombritz/odoo --depth 1 --branch 8.0 --single-branch .
    exit

#### Configure Odoo server
    sudo mkdir /etc/odoo
    sudo cp /opt/odoo/debian/openerp-server.conf /etc/odoo/odoo-server.conf
    sudo chown odoo: /etc/odoo/odoo-server.conf
    sudo chmod 640 /etc/odoo/odoo-server.conf
    sudo vi /etc/odoo/odoo-server.conf
Remember db_password should be the same *password* you chose earlier on the install. Edit `/etc/odoo/odoo-server.conf` so it looks like this:

![example1](https://raw.githubusercontent.com/lombritz/odoo/8.0/wiki/etc_odoo_odoo-server_conf.png)

#### Configure DAEMON service
    sudo cp /opt/odoo/debian/init /etc/init.d/odoo-server
    sudo chown root: /etc/init.d/odoo-server
    sudo chmod 755 /etc/init.d/odoo-server
    sudo vi /etc/init.d/odoo-server
Edit `/etc/init.d/odoo-server` set **DAEMON=/opt/odoo/openerp-server** and **CONFIG=/etc/odoo/odoo-server.conf** and that's it.

#### Configure Logging
    sudo mkdir /var/log/odoo
    sudo chown odoo:root /var/log/odoo

#### Start DAEMON service
    sudo /etc/init.d/odoo-server start

#### Diagnose status
    netstat -a | more
    ps aux | grep odoo

#### Automating Odoo startup and shutdown
    sudo update-rc.d odoo-server defaults

#### Reboot machine
    sudo /etc/init.d/odoo-server stop
    sudo reboot