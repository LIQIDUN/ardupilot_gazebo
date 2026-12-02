# 新版 am SELICON 全栈接入

## 入口和场景

AM 的正常入口仍为 `trajectory_planner/test/start_quadtilt_am_ros.sh`。该脚本从 AM 的 `overactuated_driver/config/traj_params.yaml` 解析 World，向 ROS 控制、规划和机械臂节点传递同一路径。规划和机械臂节点同时核对文件 SHA-256。选定的场景与目标顺序在本次在线会话内固定。

`worlds/am_selicon.world` 在原 SELICON 场景中直接包含 `model://am`，实例名为 `am`。旧场景中的飞机包装模型由该 include 替代。飞机出生位姿仍为 `0 0 0.25 0 0 0`。地面、环境、障碍物和 `target_1` 原样保留。按用户决定沿用 SDF 原始关节初态，机械臂无碰撞体，启动时的视觉网格位置无需通过修改物理模型补偿。

在另行批准启动后，从图形交互终端使用 AM 的正常入口。首次在线检查应读回 FCU 参数，确认 Gazebo 生效实体和实际收纳状态。当前配置保持 `/planner/plan`、RViz Goal 和原有独立执行准入。

如需复现旧 SELICON，使用独立工作区重建 AM 提交 `6b949a34099199e037a125c6d63383d8980ecb99` 的代码、统一配置和 ROS overlay，并将该版本脚本的 overlay、RViz 路径指向该独立工作区。配对 AG 提交 `09154f58b0522661611741539bb20bf69ecd96a7` 中既有的 `worlds/quadtilt_am_selicon.world`，保留旧版飞机实体与输出 7。旧飞行运行数据和 EEPROM 应按该次实验的归档单独复现。

## 机械臂和执行身份

规划器、TaskPlanner 和机械臂控制器的 WorldObserver 共用 `arm_observation`。末端作用域为 `am::robotic_arm::link_5`，TCP 仍为 link_5 局部 `[0, 0, 0.082]` m。AP 输出 8、9、10 分别对应三个规划关节，11 对应腕部，12 对应夹爪。新版配置省略 `base_yaw`，控制节点保留 PWM 向量中的历史槽位并跳过对应发送。开环映射及其余输出值沿用原值。

执行协调器使用 YAML 解析同一 World 和模型，要求实时场景包含新飞机和配置中的目标。指纹仍包含其余模型的位置和姿态，并排除活动飞机。规划上下文关联 World、飞机 SDF 和机械臂 SDF 的 SHA-256。执行准入检查实际 Gazebo 命令的 World 路径及模型搜索路径首项，继续核对 ROS run ID、SITL 和 ROS 进程、MAVLink 路由、轨迹来源、证书及参数门槛。

RViz 使用旧机身 mesh 的单 Link URDF，里面没有机械臂或底部转盘关节。URDF 仅用于 RobotModel/TF 显示。Gazebo TCP 真值与规划几何分别由 WorldObserver 与规划配置提供。

## AP 参数来源和过滤

正常入口使用 AP 的 `Sim_start/param/am_v1_zero_tilt_sitl/am_v1_full.parm`。每次启动新建 `${XDG_STATE_HOME:-$HOME/.local/state}/aerial_manipulator/am_selicon/run.XXXXXXXX`，由源归档生成 `am_v1_startup.parm`，并保存 `excluded_params.parm` 和 `inputs.sha256`。SITL 在该目录运行，使用 `--no-rebuild --use-dir <run_dir> --add-param-file <am_v1_startup.parm>`。旧 EEPROM、参数归档和 AP 源码留存。

`sim_vehicle.py` 将附加文件置于 `copter.parm`、`gazebo-iris.parm` 之后。AP 按顺序把默认参数应用到无 EEPROM 配置的键，随后加载已有存储值。每次新建目录可排除旧 EEPROM 覆盖。运行时生成的参数文件保留 1,442 项原值。保留的控制配置包括已验证九项 PID、`TILT_MAX/TILT_RATE/TILT_ACCEL=25/2/10`、Quad X、SERVO1–4 的电机映射、SERVO5/6 功能 156、SERVO8–12 功能 0，以及常规 `LOG_BITMASK=176126`。

排除的 25 项如下。

| 参数 | 原因 |
|---|---|
| `FORMAT_VERSION` | SITL 自身管理的存储格式版本，AP 默认文件解析器也会跳过 |
| `MIS_TOTAL`、`STAT_BOOTCNT`、`STAT_FLTTIME`、`STAT_RESET`、`STAT_RUNTIME` | 历史任务计数及运行统计 |
| `BARO1/2/3_DEVID`、`BARO1/2/3_GND_PRESS` | 启动时由驱动发现设备、建立气压零点 |
| `INS_GYROFFS_X/Y/Z`、`INS_GYR2OFFS_X/Y/Z`、`INS_GYR3OFFS_X/Y/Z`、`INS_GYR1/2/3_CALTEMP` | 上一会话的陀螺仪零偏及校准温度，保留 `INS_GYR_CAL=1` 以进行开机校准 |
| `COMPASS_DEC` | 上一会话的磁偏角，保留 `COMPASS_AUTODEC=1` |

同一模拟传感器的加速度计和磁罗盘校准种子保留，避免用实机或其他模拟器的校准数据替换。PID、舵机、电机、飞行模式、实验安全与模型参数均沿用封版值。实际启动后的生效参数及设备读回留待下一轮。

## 离线边界

本轮对新 World 做了 XML、SDF 检查和展开对比，确认 `am` 下共有 15 个 Link 和 14 个 Joint，且末端 Link 的展开作用域正确。离线执行启动脚本的前置配置逻辑，在临时目录核对了真实参数筛选和 ROS launch 实参。执行身份、场景指纹和机械臂输出均使用离线替身检查。

本轮没有启动 ROS 全栈、Gazebo 或 SITL，也没有发起场景规划任务或飞行。BFCE 新版几何验证、Phase II 规划速率与 AP 速率差异、Full3D 姿态与 TCP 诊断、作业轨迹速率与失败回退仍属后续工作。
