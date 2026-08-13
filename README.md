# 位姿估计 / ORB-SLAM2 变体合集

本仓库从 `E:\位姿估计` 中的 zip 解压得到，收集若干 ORB-SLAM2 位姿估计相关变体源码，便于统一查看与备份。

原始 zip **仍保留在** `E:\位姿估计`，本仓库未改动、未删除那些压缩包。

## 包含的项目

| 目录 | 说明（按包名） |
|------|----------------|
| `ORB_SLAM2_detailed_comments-master` | ORB-SLAM2 详细中文注释版 |
| `ORB_SLAM2_Modification_with-point-and-line-feature-master` | 点线特征改进版 |
| `orbslam2-with-KLT-master` | 结合 KLT 的 ORB-SLAM2 |
| `ORBSLAM2_With_YOLOV3-master` | 结合 YOLOv3 的 ORB-SLAM2 |
| `orbslam2-with-LK-optical-flow-master` | 结合 LK 光流的 ORB-SLAM2 |
| `SuperPoint_SLAM-master` | SuperPoint SLAM |

## 未纳入仓库的内容

为控制体积并避开 GitHub 单文件 100MB 限制，以下内容**未提交**（解压目录里可能仍有本地副本，已被 `.gitignore` 忽略）：

- 编译产物：`.vs`、`.idea`、`Debug`/`Release`/`x64`/`build`、`*.obj`/`*.pdb`/`*.exe`/`*.dll`，以及部分 Examples/ROS 下的无扩展名 ELF 可执行文件
- 词袋字典：`Vocabulary/ORBvoc*.tar.gz`、`ORBvoc.bin`（各约 37–43MB）
- 权重模型：YOLO `*.weights`、`*.onnx`、`SuperPoint_SLAM-master/superpoint.pt`
- 数据集目录 `datasets/`、以及 `*.zip`/`*.rar`

运行各项目前，请按对应 README 自行下载 ORB 词袋（ORBvoc）和 YOLO / SuperPoint 权重。

## 说明

- 各子项目为独立代码树，依赖与编译方式见各自 `README.md` / `CMakeLists.txt`。
- Thirdparty 源码已保留；仅排除构建输出。
