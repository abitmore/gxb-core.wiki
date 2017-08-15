Ubuntu 14.04 LTS Build and Install Instructions

===============================

1. Install gcc5
```
sudo apt-get install software-properties-common

# install gcc5 on ubuntu 14.04
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc-5 g++-5
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 60 --slave /usr/bin/g++ g++ /usr/bin/g++-5
```

2. Install dependencies:
```
sudo apt-get install cmake make python-dev libbz2-dev libdb++-dev libdb-dev libssl-dev openssl libreadline-dev autoconf libtool git ntp
```

3. Build Boost 1.57.0 
The Boost which ships with Ubuntu 14.04 is too old.  You need to download the Boost tarball for Boost 1.57.0.
```
wget 'https://raw.githubusercontent.com/gxchain/gxb-core/master/script/boost_install.sh' -O boost_install.sh
sudo bash boost_install.sh
```

4. Build GXB-Core
```
git clone https://github.com/gxchain/gxb-core.git
cd gxb-core
git submodule update --init --recursive
cmake -DOPENSSL_ROOT_DIR=/usr/bin -DOPENSSL_INCLUDE_DIR=/usr/include/openssl -DOPENSSL_LIBRARIES=/usr/lib/openssh -DCMAKE_BUILD_TYPE=RelWithDebInfo .
make
```
