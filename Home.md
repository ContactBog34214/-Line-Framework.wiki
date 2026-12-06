# -Line-Framework Wiki

基于 .NET 的游戏 / 交互应用框架，重点在节奏游戏与自定义 UI。

## 从这里开始

- [快速开始](Getting-Started) —— 构建、运行示例、常用命令行参数
- [UI 系统](UI-System) —— `UIContainer`、布局、内容缓存、裁剪
- [ShaderContainer](ShaderContainer) —— 子树渲染到离屏材质
- [UIWindow](UIWindow) —— UI 内部的嵌套窗口
- [输入与手势](Input-and-Gestures) —— 鼠标 / 触摸 / 拖拽 / 惯性
- [图形与虚拟设备](Graphics-and-VirtualGPU) —— 后端、资源所有权、fence
- [Entry 与取消](Entry-and-Cancellation) —— 应用生命周期与多应用调度
- [已知限制](Known-Limitations)

## 项目结构

```
Line.Framework          Core：UI 抽象、布局、裁剪、输入事件、图形接口
Line.Framework.Default  实现：SDL3 / Veldrid 后端、UIWidgets、App 模块
SimpleGame              示例应用
```

## 状态

- 窗口系统、图形抽象、UIContainer UI 体系已完成
- 音频系统重写尚未开始
