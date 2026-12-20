# LiDAR-SLAM-Windows

A Windows-native framework for offline LiDAR SLAM testing and evaluation, integrating 14 SLAM algorithms into a unified workflow without requiring ROS or Ubuntu.

## Download

**[Download LiDAR-SLAM-Windows v1.0.0 (Windows x64)](https://github.com/BubuRoboLab/LiDAR-SLAM-Windows/releases/download/v1.0.0/LiDAR-SLAM-Windows-v1.0.0-x64.zip)**

The release package includes precompiled binaries, source files, offline dependencies and documentation.

## Features

- Native Windows x64 support
- 14 integrated SLAM algorithms
- No ROS or Ubuntu installation required
- No manual compilation required
- ROS1 bag data processing
- Offline dependency installation
- Single and batch algorithm execution
- Interactive 3D point cloud visualization
- Standardized trajectory export and comparison

## Supported Algorithms

| Algorithm | Algorithm |
|---|---|
| A-LOAM | RKO-LIO |
| LIO-SAM | DLIO |
| FAST-LIO2 | BIEVR-LIO |
| Faster-LIO | Voxel-SLAM |
| Point-LIO | GenZ-LIO |
| SR-LIO | GLIM |
| Super-LIO | SE3-LIO |

## Requirements

- Windows x64
- Python 3.10 (64-bit)
- Python 3.12 (64-bit, additionally required for RKO-LIO)

## Quick Start

### 1. Installation

Download and extract the release package.

Double-click `setup.cmd` to create a virtual environment and install dependencies automatically.

Open PowerShell in the project directory and check the available algorithms.

```powershell
.\slam.cmd list
```

### 2. Prepare Your Dataset

Place your ROS1 bag file in the `data` directory.

Generate a configuration file.

```powershell
.\slam.cmd inspect --bag data\my_run.bag --template config\local_my_run.yaml
```

Edit the generated YAML file according to your sensor specifications, topic names, timestamp format and extrinsic calibration.

Prepare and validate the dataset.

```powershell
.\slam.cmd prepare --config config\local_my_run.yaml
.\slam.cmd validate processed\my_run
```

### 3. Run SLAM

Run a single algorithm.

```powershell
.\slam.cmd run --config config\local_my_run.yaml --algorithm fast_lio2
```

Run multiple algorithms.

```powershell
.\slam.cmd run --config config\local_my_run.yaml --algorithm fast_lio2 sr_lio voxel_slam
```

Run all available algorithms.

```powershell
.\slam.cmd run --config config\local_my_run.yaml --algorithm all
```

### 4. View Results

Open the generated HTML report in the results directory.

```text
results/my_run/standard/index.html
```

The output includes:

- Point cloud maps (.pcd)
- Estimated trajectories (.tum)
- Standardized trajectory data (.csv)
- Interactive 3D map visualization
- HTML comparison reports
- Algorithm execution logs

## Notes

- Input data must contain compatible LiDAR point clouds with valid per-point timestamps and ring information.
- LiDAR-inertial algorithms require IMU measurements and appropriate extrinsic calibration.
- A-LOAM supports LiDAR-only input.
- Different algorithms may require different initialization conditions.
- Detailed configuration instructions are included in the release package.
- Additional source files and build scripts are provided in `sources.zip`.

## Acknowledgements

This project provides independent Windows adaptations of existing open-source SLAM algorithms.

The main contributions include Windows compatibility, unified data preprocessing, algorithm integration, batch execution, trajectory standardization and result visualization.

All original algorithms remain subject to their respective licenses. The original authors and contributors are gratefully acknowledged.

Third-party license notices and source files are included in the release package.
