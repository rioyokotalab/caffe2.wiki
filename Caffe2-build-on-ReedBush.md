```bash
pip install numpy
pip install future
pip install protobuf

CMAKE_PREFIX_PATH=/lustre/gi75/i75012/env/local/opencv-2.4.13:/lustre/gi75/i75012/env/local/snappy-1.1.4:/lustre/gi75/i75012/env/local/redis-4.0.0 cmake .. \
-DBLAS=Eigen \
-DUSE_CUDA=ON \
-DUSE_ROCKSDB=OFF \
-DUSE_GLOO=ON \
-DUSE_REDIS=ON \
-DUSE_OPENCV=ON \
-DUSE_GFLAGS=OFF \
-DCUDNN_INCLUDE_DIR=/lustre/gi75/i75012/env/local/cudnn7/cuda/include \
-DCUDNN_LIBRARY=/lustre/gi75/i75012/env/local/cudnn7/cuda/lib/libcudnn.so \
-DCMAKE_INSTALL_PREFIX=/lustre/gi75/i75012/dl/caffe2/local \
-DMPI_C_COMPILER=/lustre/app/openmpi/2.1.1/ofed3.4/gnu/bin/mpicc \
-DMPI_CXX_COMPILER=/lustre/app/openmpi/2.1.1/ofed3.4/gnu/bin/mpicxx
```

after CMAKE

```bash
-- Found CUDNN: /lustre/gi75/i75012/env/local/cudnn7/cuda/include  
-- Found cuDNN: v7.0.1  (include: /lustre/gi75/i75012/env/local/cudnn7/cuda/include, library: /lustre/gi75/i75012/env/local/cudnn7/cuda/lib/libcudnn.so)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
-- ******** Summary ********
-- General:
--   Git version           : 
--   System                : Linux
--   C++ compiler          : /usr/bin/c++
--   C++ compiler version  : 4.8.5
--   Protobuf compiler     : /lustre/gi75/i75012/env/local/protobuf-3.3.0/bin/protoc
--   CXX flags             :  -fopenmp -std=c++11 -O2 -fPIC -Wno-narrowing
--   Build type            : Release
--   Compile definitions   : CAFFE2_USE_EIGEN_FOR_BLAS;CAFFE2_USE_GOOGLE_GLOG;EIGEN_MPL2_ONLY;CAFFE2_PERF_WITH_AVX;CAFFE2_PERF_WITH_AVX2
-- 
--   BUILD_SHARED_LIBS     : ON
--   BUILD_PYTHON          : ON
--     Python version      : 2.7.5
--     Python library      : /usr/lib64/libpython2.7.so
--   BUILD_TEST            : ON
--   USE_CUDA              : ON
--     CUDA version        : 8.0
--   USE_CNMEM             : OFF
--   USE_NERVANA_GPU       : OFF
--   USE_GLOG              : ON
--   USE_GFLAGS            : OFF
--   USE_LMDB              : ON
--     LMDB version        : 0.9.18
--   USE_LEVELDB           : OFF
--   USE_OPENCV            : ON
--     OpenCV version      : 2.4.13
--   USE_FFMPEG            : 
--   USE_ZMQ               : OFF
--   USE_ROCKSDB           : OFF
--   USE_MPI               : ON
--   USE_NCCL              : ON
--   USE_NNPACK            : OFF
--   USE_OPENMP            : ON
--   USE_REDIS             : ON
--   USE_GLOO              : ON
-- Configuring done
-- Generating done
-- Build files have been written to: /lustre/gi75/i75012/dl/caffe2/build
```

then 

```bash
make -j 128 install
```

try it

```bash
python -c 'from caffe2.python import core' 2>/dev/null && echo "Success" || echo "Failure"
python -m caffe2.python.operator_test.relu_op_test
```