# 迭代记录

> 这是开发阶段的视觉验证记录。公开仓库只保留原创验证样张，不包含原始参考图。

## v1

状态：已生成；SPACE-SCIENCE verdict：partially aligned；BUILDING-SYSTEM verdict：aligned with structure, not yet fully period-specific。

样张：

- examples/generated/round-1/cold-space-v1.png
- examples/generated/round-1/cold-building-v1.png

命中的部分：航天样张把红手、火箭、地球和轨道连成一个系统；建设样张有清晰的阶梯模块、工厂、课堂、桥和制图台，确实比普通“苏联滤镜”更结构化。

偏差：航天样张的黄色宽光束和立体阴影略像现代科幻；建设样张的摄影窗口太多，像当代复古编辑设计，社会关系被照片数量稀释；两张都需要更硬的平面套色和更明确的后期文字区。

## v2

修订位置：SKILL.md 的 Calibration notes 与 examples/prompt-v2.md。

只改三组变量：压平渐变与体积光；SPACE-SCIENCE 减少轨道装饰，BUILDING-SYSTEM 减少照片窗口；把空白文字区固定为结构模块，而不是最后剩下的空白。

状态：已生成，两个分支均达到 aligned。

样张：

- examples/generated/round-2/cold-space-v2.png
- examples/generated/round-2/cold-building-v2.png

SPACE-SCIENCE 验收：v2 与用户参考 7、8、10、12 的共同机制一致——深蓝公共背景、强上升轴、红色手势/火箭、地球和单一轨道带；黄色被压成平面几何支撑，不再像现代体积光。它是可用于短视频的无字底图，标题应后期加入。

BUILDING-SYSTEM 验收：v2 与用户参考 2、9 以及早期工业/教育旁支 11、15 的结构关系相容——课堂、齿轮、工人、工厂和制图台由大色块连接；摄影蒙太奇只作为一个被压平的证据窗，不再主导画面。底部留出了可以安全放中文标题的版式区。

最终判断：两张都先读出“大块关系”，再读出物件；没有 NASA、赛博朋克、战时母题或 1920 年代纯构成主义串味。若未来生成结果只剩火箭或普通复古拼贴，应回到 SKILL.md 的 Calibration notes 重新判定。

每轮只改一个主变量：

1. 火箭/人物比例；
2. 模块数量；
3. 深蓝与红色比例；
4. 轨道线数量；
5. 文字区位置；
6. 印刷磨损强度。

## 通过标准

- 火箭不是孤立的科幻物件；
- 没有 NASA、赛博朋克和 3D 游戏视觉；
- 模块是大色块而不是 UI 卡片；
- 颜色鲜明但像印刷，不像发光屏幕；
- 能读出科学、劳动和共同未来的关系。
- 视觉中心由大块关系决定，而不是物件堆叠；
- 去掉纹理后仍然像平面印刷海报；
- 文字区有明确的版式功能，后期可安全放入中文标题。
