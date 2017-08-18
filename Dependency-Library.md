At first, you should install pyenv
http://keisanbutsuriya.hateblo.jp/entry/2015/03/21/183323

Boost

```
wget https://sourceforge.net/projects/boost/files/boost/1.63.0/boost_1_63_0.tar.gz
  tar -zxf boost_1_63_0.tar.gz
  cd boost_1_63_0
  ./bootstrap.sh --prefix=$LOCAL_DIR/boost_1_63_0 --with-toolset=gcc
  ./b2 -j 64
  ./b2 install --prefix=$LOCAL_DIR/boost_1_63_0
```

Gflags

```
wget https://github.com/gflags/gflags/archive/v2.2.0.tar.gz -O gflags_2.2.0.tar.gz
  tar -xf gflags_2.2.0.tar.gz
  cd gflags-2.2.0
  mkdir build
  cd build
  cmake -DCMAKE_INSTALL_PREFIX=$LOCAL_DIR/gflags-2.2.0 \
    -DBUILD_SHARED_LIBS=ON -DBUILD_STATIC_LIBS=ON ..
  make -j $J
  make install
```



opencv

```
wget https://github.com/Itseez/opencv/archive/2.4.13.zip -O opencv-2.4.13.zip
  unzip opencv-2.4.13.zip
  cd opencv-2.4.13
  mkdir build
  cd build
  cmake -DCMAKE_INSTALL_PREFIX=$LOCAL_DIR/opencv-2.4.13 \
        -DCMAKE_BUILD_TYPE=RELEASE \
        -D CUDA_NVCC_FLAGS='-std=c++11' \
        -DCUDA_ARCH_BIN="2.0 2.1(2.0) 3.0 3.5 3.7 5.0 5.2 6.0 6.1" \
        -DWITH_FFMPEG=OFF \
        -DCMAKE_CXX_FLAGS=-D_FORCE_INLINES \
        -DCUDA_TOOLKIT_ROOT_DIR=$CUDA_ROOT \
        ..
  make -j $J
  make install
```

snappy

```
wget https://github.com/google/snappy/releases/download/1.1.4/snappy-1.1.4.tar.gz
  tar zxvf snappy-1.1.4.tar.gz
  cd snappy-1.1.4
  ./autogen.sh
  ./configure --prefix=$LOCAL_DIR/snappy-1.1.4
  make -j $J
  make install
```

lmdb

```
wget https://github.com/LMDB/lmdb/archive/LMDB_0.9.18.tar.gz
  tar zxvf LMDB_0.9.18.tar.gz
  cd lmdb-LMDB_0.9.18/libraries/liblmdb
  make -j $J
  make install prefix= $LOCAL_DIR/lmdb-LMDB_0.9.18
```

nccl

```
wget https://github.com/NVIDIA/nccl/archive/v1.3.4-1.tar.gz \
       -O nccl-1.3.4.tar.gz
  tar zxvf nccl-1.3.4.tar.gz
  cd nccl-1.3.4-1
  make CUDA_HOME=$CUDA_ROOT PREFIX=$LOCAL_DIR/nccl-1.3.4-1 install
```

Glog

```
 wget https://github.com/google/glog/archive/v0.3.4.tar.gz -O glog-0.3.4.tar.gz
  tar zxvf glog-0.3.4.tar.gz
  cd glog-0.3.4
  ./configure --prefix=$LOCAL_DIR/glog-0.3.4  --with-gflags=.
  make -j $J
  make install
```

HDF5

```
  wget https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.10/hdf5-1.10.0-patch1/src/hdf5-1.10.0-patch1.tar.bz2
  tar xvjf hdf5-1.10.0-patch1.tar.bz2
  cd hdf5-1.10.0-patch1
  ./configure --prefix=$LOCAL_DIR/hdf5-1.10.0-patch1 \
              --enable-fortran \
              --enable-cxx
  make -j $J
  make install
```

Succeeded

Protobuf & ATLAS

https://github.com/rioyokotalab/caffe2/issues/3