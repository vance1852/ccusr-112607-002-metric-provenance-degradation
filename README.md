# 监测口径换代中的证据修订与窗口降级

这里的设备、合作方及业务记录均为合成资料。两份记录分别从同一清册开始，可独立读取。记录包含申请、通知及实际观察，申请可能未获准。

## 资料字段

`records/inventory.json` 是初始清册。两份 `.jsonl` 文件均以每行一个 JSON 对象保存观察。`at` 是记录进入值班侧的演练秒，同一秒按原文件顺序。`kind` 标识记录类别。另有字段时，业务发生时间由记录自身给出。

累计端点在同一 boot 内从前一个可信读数计算区间差。delta 端点直接给出 [from,to) 区间值。origin_seq 标识同一端点所生产的读数，via 只是路径。阈值作用于本地窗口的失败率，分子是 calls-success。window_seconds、min_calls、failure_threshold 和 late_until 约束统计；protected 是必须优先保有的指标名，active_series 是按站点的指标身份上限。路径状态变更以实际 apply 成功为准。

## 运行

在仓库根目录使用 Python 3.11 标准库。

```sh
python3 source_reader.py records/shift.jsonl
python3 source_reader.py records/comparison.jsonl
python3 -m unittest discover -s tests -v
```

读取工具按记录到达顺序显示原始资料，`--kind` 可按类别筛选。
