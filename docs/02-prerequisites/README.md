# 02. Prerequisites (环境准备)

## 2.1 Hardware Stack (硬件层)

### 1. High-Fidelity Audio Output (高保真音频输出)
*   **Device**: 推荐 **ANC (Active Noise Cancellation, 主动降噪)** 耳机 (如 AirPods Pro, Sony WH-1000XM系列)。
*   **Why**: 英语中的许多连读 (Linking)、弱读 (Weak forms) 和爆破音 (Plosives) 在低信噪比环境下极易丢失。降噪耳机能显著提高 **SNR (Signal-to-Noise Ratio, 信噪比)**，确保输入数据的完整性。
*   **如果不做**: 你可能会把 `an apple` 听成 `and apple`，导致底层语音数据库污染。

### 2. Dedicated Reading Device (沉浸式阅读终端)
*   **Device**: Kindle 或其他 E-ink 设备。
*   **Why**: 物理隔离社交网络干扰 (Notification Shielding)。
*   **Deep Dive**: 深度阅读需要进入 **Flow State (心流状态)**。手机上的弹窗通知会频繁触发上下文切换 (Context Switch)，不仅消耗认知资源，还会打断语言内化进程。

## 2.2 Software Stack (软件层)

### 1. SRS Engine: Anki (间隔重复系统)
*   **Definition**: Anki 是一个基于 **SM-2 算法** 的开源记忆库软件。
*   **Role**: 负责管理“词汇生命周期”。它根据你的遗忘曲线，计算出每个单词的最佳复习时间点。
*   **Configuration**:
    *   **Deck**: 创建一个名为 `English_Mining` 的牌组。
    *   **Note Type**: 使用 `Basic (Reverse card)`，确保双向链接 (EN->CN, CN->EN)。

### 2. Dictionary Service (查词服务)
*   **Tool**: 欧路词典 (Eudic) 或 MDict。
*   **Requirement**: 必须安装 **English-English (英英)** 词典库 (如 *Collins COBUILD* 或 *Longman Dictionary of Contemporary English*)。
*   **Why**: 英汉词典存在“语义有损压缩”。例如，`sensitive` 被翻译为“敏感的”，但忽略了其在不同语境下的褒贬义。使用英英词典能获取原始的语义元数据。

---

## 2.3 Troubleshooting (环境配置排查)

| Issue | Diagnosis | Fix |
| :--- | :--- | :--- |
| **Anki Sync Error** | AnkiWeb 同步失败或冲突 | 通常由于多端操作导致的时间戳冲突。 | 1. 强制单向同步 (Upload to AnkiWeb)。<br>2. 检查网络连接。<br>3. 查看 `Tools -> Check Database` 修复索引。 |
| **Audio Distortion** | 听力材料声音模糊 | 音源码率过低或耳机频响不足。 | 1. 确保音频文件至少为 128kbps MP3 或 AAC。<br>2. 关闭系统级的“音效增强” (EQ)，追求监听级还原。 |
