# BotBuddy 中的易来灯控

易来通过独立 CLI 提供服务。[包清单](../cfg/pkg.yaml)声明 `set_power`、参数类型和命令映射。[槽位声明](../cfg/slots.yaml)补充普通话首轮识别和本地约束。两种规划路径最终都调用同一个动作。

## 从清单到确认

1. `context` 只读取得真实房间与设备名。范围为房间时，房间必须唯一。范围为单灯时，灯名在全屋唯一即可，重名时加上房间再查。
2. `preview-power` 再次核对目标并返回 `question`。语音直传时 `--text` 传空字符串，不能把模型拟定的目标回填成用户原话。确认内容应包含动作、房间或灯名。未知目标、重名或清单不可用时先停下。
3. 等待用户单独确认后，宿主执行 `check-power`，预检通过才调用 `set-power`。模型的文字回复和用户上一句中的示例都不能授权写入。

下面的命令只演示命令行参数，使用 `--simulate` 不会发送开关。真实使用仍由宿主处理预览与授权。

普通开关命令：

```bash
python3 main.py --config /path/config.yaml --data-dir /path/data --runtime-dir /path/runtime \
  set-power --power false --scope device --room 客厅 --device 吸顶灯 --simulate
```

`--power` 为 `true/false` 或 `on/off`。`device` 范围需要设备名，可用房间消除重名；`room` 范围只提供房间；`home` 仅在用户明确要求全屋时使用，房间和设备为空。参数由宿主独立映射，业务程序不导入宿主模块。

## 结果、依赖与取消

多个操作共享家庭灯控资源时，由宿主声明先后。“音乐播完再关灯”由宿主安排灯控等待点歌成功结束；不要自动重发状态未确认的开关。

只有真实状态已核实才能报告“已打开/已关闭”。`auth_required` 表示需重新认证，`clarification_required` 表示需补充或确认目标。命令取消会结束等待并关闭自身 MCP；已经发出的控制不保证撤销，也不自动恢复原状态。

本技能没有持续灯效或独立停止命令，不能虚构 `stop/status/recover` 调用。配置和账号交给用户在终端处理，不能在语音控制任务中启动交互向导。

命令和测试见 [README](../README.md)，实际入口见 [main.py](../main.py)，业务见 [src/skill.py](../src/skill.py)。
