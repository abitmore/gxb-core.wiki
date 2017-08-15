OS X Build Instructions

===============================

1. Install Homebrew by following the instructions here: http://brew.sh/

2. Initialize Homebrew:
   ```
   brew doctor
   brew update
   ```

3. Install dependencies:
   ```
   brew install openssl cmake git openssl autoconf automake doxygen autoreconfls libtool wget
   ```

4. Install boost 1.57
   ```
   wget 'https://raw.githubusercontent.com/gxchain/gxb-core/master/script/boost_install.sh' -O boost_install.sh
   bash boost_install
   ```

5. Build GXB-Core:
   ```
   git clone https://github.com/gxchain/gxb-core.git
   cd gxb-core
   git submodule update --init --recursive
   cmake -DOPENSSL_ROOT_DIR=/usr/local/opt/openssl -DOPENSSL_INCLUDE_DIR=/usr/local/opt/openssl/include -DOPENSSL_LIBRARIES=/usr/local/opt/openssl/lib -DCMAKE_BUILD_TYPE=RelWithDebInfo .
   make
   ```
