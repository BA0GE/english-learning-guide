# 01. Concept & Philosophy (核心概念与哲学)

## 1.1 The Kernel: SLA vs. Learning (二语习得 vs. 传统学习)

### Core Definition
**SLA (Second Language Acquisition, 二语习得)** 指的是在自然交际情境中，通过理解信息（Input）而潜意识地获得语言能力的过程。这与 **Learning (学得)**——即有意识地学习语法规则和单词列表——有着本质区别。

*   **Acquisition (习得)**: 类似于安装操作系统内核，是在潜意识层面建立语言直觉。
*   **Learning (学得)**: 类似于编写应用层脚本，仅仅是显性记忆规则，无法在实时对话（Runtime）中高效调用。

### Why It Matters (底层逻辑)
传统的“背单词+抠语法”模式实际上是在试图用 `Learning` 的方式去模拟 `Acquisition` 的结果。
*   **后果**: 导致 "Monitor Overuse" (监察过度)。在说话前，大脑需要先调用语法规则进行编译 (Compile)，导致流利度 (Latency) 极高，无法实现实时响应。
*   **正确路径**: 通过大量的 **Comprehensible Input (可理解性输入)**，直接向大脑投喂数据，训练神经网络。

### Visual Model (Mermaid)
```mermaid
graph LR
    A[Input Data] -->|i+1 Filter| B(LAD - Language Acquisition Device)
    B -->|Subconscious Processing| C{Implicit Knowledge}
    D[Grammar Rules] -->|Monitor/Editor| E[Output Speech]
    C --> E
    style C fill:#f9f,stroke:#333,stroke-width:4px
    style D fill:#ccf,stroke:#333,stroke-width:2px
```

## 1.2 The Algorithm: Input Hypothesis (i+1 理论)

*   **i**: 当前的语言水平 (Interlanguage level)。
*   **1**: 略高于当前水平的新知识 (New knowledge)。

**原理**: 只有当输入材料的难度处于 `i+1` 区间时，习得才会发生。
*   如果难度是 `i+0` (太简单): 无效重复，系统不升级。
*   如果难度是 `i+10` (太难): 变为噪音 (Noise)，被大脑过滤。

---

## 1.3 Troubleshooting (常见错误排查)

| Error Code | Symptom (症状) | Root Cause (根本原因) | Solution (解决方案) |
| :--- | :--- | :--- | :--- |
| **ERR_MUTE_LEARNER** | 能看懂文章，但完全张不开嘴 (哑巴英语) | 输入量足够，但缺乏“强制输出”回路；或者输入仅停留在视觉层，听觉层数据缺失。 | 1. 增加听力输入 (Listening Input)。<br>2. 启动 "Shadowing" (影子跟读) 进程。 |
| **ERR_GRAMMAR_MONITOR** | 说话卡顿，脑子里疯狂组词造句 | 过度依赖显性语法规则 (Monitor Overuse)。 | 停止背诵语法规则，转向大量阅读原版小说，建立语感 (Intuition)。 |
