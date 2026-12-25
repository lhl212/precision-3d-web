---
name: precision-3d-web
description: Improve fidelity, accuracy, interaction and real-world performance in 3D models and WebGL/WebGPU experiences. Use for reference-driven vehicle or product modeling, Blender/glTF asset repair, Three.js scene refinement, cinematic design iteration, clipping/collision fixes, loading and runtime optimization, and regression-tested 3D web delivery. 不用于无关的普通网页或纯文字任务。
---

# Precision 3D Web / 高精度 3D 网页工作流

以真实参考、可复现证据和已验收版本为依据，减少反复修改与无效算力消耗。工具、面数、画质档位及代理数量由实际项目决定，不以特定软件或模型为前提。

## 1. 锁定任务合同

- 找到最新**已验收**的基线；记录版本/提交、关键资源、启动方式、测试环境。文件任务可记录 SHA-256；不要把临时概念稿当正式源文件。
- 将反馈转成「位置/动作 → 观察到的问题 → 期望 → 不得改变的项」。检查同类对象，但不未经授权改其他设计。
- 若用户只是要方案、参考或设计图，输出可比较概念稿；不要部署或修改正式版本。已否决的方案保留为约束，不能悄悄恢复。
- 明确参考图、目标平台、必须保留的功能、可接受性能预算。不知道的关键尺寸或设备能力标为不确定。

## 2. 先定位根因，再修改

- 用原场景、相同视角与操作复现；记录基线截图和数据。
- 以最小、可撤销实验区分几何/法线、材质/贴图、光照/阴影、变换/相交、透明排序、交互状态、资源加载/渲染性能。一次只改变一个关键变量。
- 优先修真正原因，不用加遮挡物、加灯、放大贴图、全局改参数或堆特效掩盖错误。
- 同一类缺陷建立清单并复查所有适用对象。保留合理的结构差异，不机械地统一所有对象。

## 3. 按任务选读参考

仅加载本次任务相关的文件：

| 任务 | 参考 |
|---|---|
| 车模、产品、曲面、开口、内饰、LOD | [geometry.md](references/geometry.md) |
| 写实材质、建筑、布局、电影化设计、过渡 | [visual-quality.md](references/visual-quality.md) |
| WebGL/WebGPU 性能、上线、交互、统计 | [web-performance.md](references/web-performance.md) |
| 并行协作、版本管理、回归验收 | [delivery.md](references/delivery.md) |
| 根因实验、量化评价、验收及经验记录表 | [measurement.md](references/measurement.md) |

## 4. 小范围验证 → 同类推广 → 整体复测

先在可回滚副本验证代表样例。通过后才推广。对真实参考的几何验收必须早于材质验收；视觉概念获得认可后才正式制作；涉及同一共享场景的独立补丁先各自跑测试，再集中合并。

视觉与性能目标冲突时，优先维持主角和近景特征、交互正确性及清晰度，通过重复资源合批、远景简化、加载时序和自适应档位解决预算。不要因为单一高性能电脑能运行就认定达到上线标准。

## 5. 完成定义

交付前逐项确认：

- 已复现的问题有同机位/同操作的前后证据；同类问题已检查，未重引入被拒绝功能。
- 主要用户路径和受影响动作成功，未修改的主要功能可正常使用；检查控制台、资源请求和渲染错误。
- 性能有同条件指标和测试环境；实机、模拟、估计明确区分。未测项不能标为通过。
- 新交付与旧版可并存；实际打开最终文件或发布构建验证，而不仅检查源代码。未经明确授权不覆盖线上版本。
- 输出少量可复用经验：现象、真实根因、有效修复、证据、何时可重用与反例。只有有证据的经验才升级为长期规则。

报告最小格式：修改项 / 验证结果 / 性能或资源差异 / 未测与限制 / 交付版本。对要求方案的用户交付方案，对要求文件的用户交付可用文件。
