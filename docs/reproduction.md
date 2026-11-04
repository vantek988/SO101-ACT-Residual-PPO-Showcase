# SO-ARM101 项目复现说明

## 1. 项目定位

本仓库是 SO-ARM101 ACT + Residual PPO 项目的求职展示版本。

完整研发环境、训练数据及部分 LeRobot 集成代码保留在独立研发仓库中。

## 2. 技术环境

- Ubuntu 22.04
- Python
- PyTorch
- NumPy
- OpenCV
- Hugging Face LeRobot
- Gymnasium
- Stable-Baselines3

具体依赖版本应以对应实验环境为准。本展示仓库暂不提供完整锁定文件。

## 3. 项目模块

src/so101_residual/ 包含经过筛选的项目模块：

- action_guard.py：动作安全检查
- gripper_safety.py：夹爪安全检查
- residual_control.py：残差动作控制
- residual_normalization.py：残差归一化
- residual_observation.py：残差观测构建

## 4. 实验结果

项目真实数据集包含 70 条轨迹、25,128 帧。

ACT 已完成真实机械臂抓取实验和位置扰动评估。

Residual PPO 已完成离线训练、影子策略和软件安全验证。

## 5. 重要限制

本仓库是精选展示版本，不是完整的独立部署包。

部分实验模块依赖 LeRobot 内部组件，未包含完整训练数据、模型权重和机器人运行环境。

不能仅通过安装本仓库就完成真实机械臂部署。

Residual PPO 尚未完成安全真机部署及性能增益验证。

硬件首次 Torque Enable 尚未完成最终验收。

## 6. 安全要求

未经完整硬件安全审查，不得直接将本仓库代码用于真实机械臂动作控制。

离线模拟测试通过不代表真实硬件安全验收通过。
