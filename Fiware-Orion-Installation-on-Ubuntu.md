* Update the system:

        sudo apt-get update
        sudo apt-get upgrade

* Install the packages which are considered essential for building Debian packages, `cmake` and `scons`:

        sudo apt-get install build-essential cmake scons

* Install git:

        sudo apt-get install git

* Install the required libraries (except the mongo driver and gmock, described in following steps):

        sudo apt-get install libcurl4-gnutls-dev libmicrohttpd-dev libboost-dev libboost-regex-dev libboost-thread-dev libboost-filesystem-dev libssl-dev

* Install the Mongo Driver from source:

        wget https://github.com/mongodb/mongo-cxx-driver/archive/legacy-1.0.2.tar.gz
        tar xfvz legacy-1.0.2.tar.gz
        cd mongo-cxx-driver-legacy-1.0.2
        scons                                         # The build/linux2/normal/libmongoclient.a library is generated as outcome
        sudo scons install --prefix=/usr/local        # This puts .h files in /usr/local/include/mongo and libmongoclient

* Install rapidjson from sources:

        wget https://github.com/miloyip/rapidjson/archive/v1.0.2.tar.gz
        tar xfvz v1.0.2.tar.gz
        sudo mv rapidjson-1.0.2/include/rapidjson/ /usr/local/include

* Get the code (alternatively you can download it using a zipped version or a different URL pattern, e.g `git clone git@github.com:telefonicaid/fiware-orion.git`):

        git clone https://github.com/telefonicaid/fiware-orion

* Build the source:

        cd fiware-orion
        make

* (Optional but highly recommended) run unit test. Firstly, you have to install MongoDB (as the unit tests rely on mongod running in localhost).

sudo yum install mongodb-server
sudo yum  update pcre            # otherwise, mongod crashes in CentOS 6.3
sudo /etc/init.d/mongod start
sudo /etc/init.d/mongod status   # to check that mongod is actually running
make unit_test