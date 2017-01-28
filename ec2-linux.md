## Install developer packages and upgrade:
    $ sudo yum groupinstall "Development Tools"
    $ sudo yum mysql-devel
    $ sudo pip install six --upgrade
    $ sudo pip install -U setuptools
## Install ElementTree
    $ wget http://effbot.org/media/downloads/elementtree-1.2.6-20050316.tar.gz
    $ tar -xf elementtree-1.2.6-20050316.tar.gz
    $ cd elementtree-1.2.6-20050316
    $ sudo python setup.py install
