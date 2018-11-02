##### 下载代码

```
git clone https://github.com/gxchain/gxb-core
cd gxb-core && git checkout dev_master
git submodule update --init --recursive
```

##### 确保当前目录在源码根目录下
```
export LANG=en_US.UTF-8
bash ./script/gxchain_setup_dev_env_centos.sh
```

根据提示交互并等待执行完成
执行完毕后，执行echo $?确保返回0，如果不是0请根据错误提示重新运行脚本直到成功为止

##### 开始编译
```
export LLVM_DIR=${HOME}/opt/wasm/lib/cmake/llvm
export BOOST_ROOT=${HOME}/opt/boost
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=/opt/rh/devtoolset-7/root/bin/g++ -DCMAKE_C_COMPILER=/opt/rh/devtoolset-7/root/bin/gcc -DWASM_ROOT=${HOME}/opt/wasm  -DOPENSSL_ROOT_DIR=/usr/include/openssl ..

make -j4
```


