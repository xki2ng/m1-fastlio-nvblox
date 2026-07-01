# M1 FAST-LIO + NVBlox 完整部署

M1 四足机器人 GPU 加速 LiDAR-IMU SLAM + 实时体素建图。

## 架构

```
Airy96 LiDAR (M1主控) → /front_lidar, /front_lidar/imu
    ↓ Zenoh DDS
NX (Jetson Orin, 192.168.168.100)
  ├─ imu_rot.py: R_x(90°) → /livox/imu
  ├─ FAST-LIO GPU: → /Odometry, /cloud_registered
  └─ nvblox bridge: → /nvblox/mesh, /nvblox/esdf_slice
```

## 目录

| 目录 | 说明 |
|------|------|
| `fast_lio/` | FAST-LIO GPU 源码 (CuDA 12.6, Airy96适配) |
| `nvblox_fastlio_bridge/` | nvblox ROS2 bridge 源码 |
| `nvblox_src/` | nvblox 核心库源码 (NVIDIA) |
| `scripts/` | 启动脚本 + 配置文件 |

## 依赖

- ROS2 Humble
- CUDA 12.6 (Jetson Orin, arch=87)
- nvblox (先编译核心库)
- libgflags-dev, libgoogle-glog-dev, libeigen3-dev, libsqlite3-dev
- glslang-tools

## 编译

```bash
# 1. nvblox
cd nvblox_src && mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=87 \
  -DCMAKE_CUDA_COMPILER=/usr/local/cuda-12.6/bin/nvcc \
  -DCMAKE_POSITION_INDEPENDENT_CODE=ON -DBUILD_TESTING=OFF \
  -DBUILD_PYTORCH_WRAPPER=OFF \
  -DUSE_SYSTEM_GFLAGS=ON -DUSE_SYSTEM_GLOG=ON \
  -DUSE_SYSTEM_SQLITE=ON -DUSE_SYSTEM_EIGEN=ON \
  -DUSE_SYSTEM_GTEST=ON -DUSE_SYSTEM_BENCHMARK=ON
make -j4

# 2. FAST-LIO
cd fast_lio && colcon build

# 3. Bridge
cd nvblox_fastlio_bridge && colcon build
```

## 启动

```bash
bash scripts/start_fastlio.sh    # FAST-LIO
ros2 run nvblox_fastlio_bridge nvblox_fastlio_node \
  --ros-args --params-file config/nvblox_airy96.yaml  # nvblox bridge
```

## 关键修改

- `preprocess.h`: `PCL_ADD_POINT4D` → `float x,y,z` (Airy96紧凑布局)
- `CMakeLists.txt`: CUDA 12.8→12.6, 路径适配
- `CMakeLists.txt`: 禁用 executables/torch/benchmark
- `stdgpu.cmake`: 使用本地源码 + CUDA 12.6 patches
