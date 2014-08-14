This page may be out of date. Needs investigation and better documentation.

[This page](http://thrift.apache.org/docs/BuildingFromSource/) has official instructions for installing thrift. But it really just comes down to this:

```shell
sudo apt-get install libboost-dev libboost-test-dev libboost-program-options-dev libevent-dev automake libtool flex bison pkg-config g++ libssl-dev

wget http://archive.apache.org/dist/thrift/0.8.0/thrift-0.8.0.tar.gz
tar -xvf thrift-0.8.0.tar.gz

cd thrift-0.8.0
./configure
make
sudo make install
```