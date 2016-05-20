Welcome to the irods_2_figshare wiki!  Pre-req. before you can play with iRODS and figshare...

For building a iRODS server please see https://github.com/sunadtudk/irods_2_figshare/blob/master/Irods-install.sh

Then please do (before) playing with figshare: yum update ; yum -y install python-pip

pip install git+git://github.com/iPlantCollaborativeOpenSource/pycommands.git

pip install --upgrade pip

pip install --upgrade git+git://github.com/irods/python-irodsclient.git

pip install pigshare

Do a "pigshare -h"  to see the API ;-)