# Deng Wei — 具身智能与端侧推理

🛰️ **你好，世界。**  
我是 **Deng Wei**，主要关注 **Diffusion Policy**、**Human Preference**、**具身智能** 与 **端侧推理** 的算法研究与工程落地。

---

### 💡 我坚信
* 让模型真正跑在端侧硬件与物理世界里，比停留在纸面指标更重要
* 清晰的工程结构与可复现实验，是一切复杂系统的底座
* 从第一性原理拆解推理链路与控制机理，而不是盲目堆叠复杂度
* 善用 AI 工具链加速迭代，同时把关关键路径的确定性与代码质量

---

### 🧠 我在思考
* **Diffusion Policy 与具身策略学习**：面向复杂操作与运动的生成式策略建模
* **Human Preference 对齐**：将人类偏好融入轨迹规划与决策优化
* **具身智能与强化学习**：无外部感知下的四足机器人盲走越障与高鲁棒运动控制
* **端侧推理工程**：基于 C++ / ncnn / Vulkan 的多模态大模型与生成模型零依赖部署

---

### 🛠️ 我在构建
* **端侧 AI 推理引擎移植**：面向生图与视觉语言模型的纯 C++ / ncnn 高效推理管线
* **机器人强化学习控制系统**：基于物理仿真的多阶段课程学习与奖励塑形方案
* **人类偏好驱动的规划实验**：结合扩散模型与偏好优化的轨迹规划探索
* **Vibe Coding 工程工作流**：从需求拆解到验证交付的轻量全栈 AI 辅助开发实践

---

### ✦ 精选项目

* **[ernie-image-ncnn-vulkan](https://github.com/everythingfornothing/ernie-image-ncnn-vulkan)**  
  **腾讯犀牛鸟开源人才计划任务奖金获得作品**。基于 `ERNIE-Image-Turbo` 的纯 C++ / ncnn 文生图引擎，支持 CPU 与 Vulkan GPU 双后端推理。完整打通 Tokenizer、Text Encoder、DiT、Scheduler、VAE 到 PNG 输出的本地链路，支持中/英/日文动态 Prompt、动态分辨率及 8 步 Turbo 快速生成。

* **[Youtu-VL-ncnn](https://github.com/everythingfornothing/Youtu-VL-ncnn)**  
  **腾讯犀牛鸟开源人才计划课题成果（Issue Top 3）**。面向 `Youtu-VL-4B-Instruct` 多模态大模型的 pnnx / ncnn 纯 C++ CPU 端侧推理实现。推理阶段零 Python、PyTorch 与 BLAS 依赖，完整实现图像预处理、Chat Template、ByteLevel-BPE、27 层视觉编码器与 40 层 LLM KV-Cache 解码全链路；迁移与性能优化总结见 [ncnn Discussions #6871](https://github.com/Tencent/ncnn/discussions/6871)。

* **[MotrixArena-S1-VBot-RL](https://github.com/everythingfornothing/MotrixArena-S1-VBot-RL)**  
  基于 MotrixSim 的 VBot 四足机器人盲走越障与定点稳停强化学习项目。仅依靠本体感知与 332 维真实足端力历史观测（无外部高程图），结合分关节动作行程解锁、对角步态激励与 1024 并行环境三阶段课程训练，在原版 `1.0x` 复杂赛道实现 79.7% 登顶率与 50.0% 正式 1.00 秒稳停通关，双得分点进阶路线最快 21.16 秒全通关。

* **[minimall-vibecoding](https://github.com/everythingfornothing/minimall-vibecoding)**  
  个人 Vibe Coding 工程实战项目：以极简技术栈（Vue 3 + Vite + Express + better-sqlite3）从零构建前后端分离的微型电商平台，覆盖商品、认证、购物车、订单事务与后台管理全模块，并沉淀了完整的「模块拆分 → PRD → 开发 → Verify → Review → Commit」实战流程文档。
