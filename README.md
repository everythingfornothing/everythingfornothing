<div align="center">

# Deng Wei

### 具身智能 · 端侧推理 · 算法研究与工程落地

[![Diffusion Policy](https://img.shields.io/badge/Diffusion_Policy-111827?style=for-the-badge)](https://github.com/everythingfornothing)
[![Human Preference](https://img.shields.io/badge/Human_Preference-1f2937?style=for-the-badge)](https://github.com/everythingfornothing)
[![具身智能](https://img.shields.io/badge/%E5%85%B7%E8%BA%AB%E6%99%BA%E8%83%BD-0f766e?style=for-the-badge)](https://github.com/everythingfornothing/MotrixArena-S1-VBot-RL)
[![端侧推理](https://img.shields.io/badge/%E7%AB%AF%E4%BE%A7%E6%8E%A8%E7%90%86-1d4ed8?style=for-the-badge)](https://github.com/everythingfornothing/Youtu-VL-ncnn)

> 🛰️ **你好，世界。**  
> 我是 **Deng Wei**，致力于把生成式策略、人类偏好对齐与端侧大模型推理真正跑在真实硬件与物理世界中。

</div>

---

## ✦ 精选项目

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>
        🎨 <a href="https://github.com/everythingfornothing/ernie-image-ncnn-vulkan">ernie-image-ncnn-vulkan</a>
      </h3>
      <p>
        <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF%E7%8A%80%E7%89%9B%E9%B8%9F%E5%BC%80%E6%BA%90%E4%BA%BA%E6%89%8D%E8%AE%A1%E5%88%92-%E4%BB%BB%E5%8A%A1%E5%A5%96%E9%87%91%E8%8E%B7%E5%BE%97%E4%BD%9C%E5%93%81-d97706?style=flat-square" alt="腾讯犀牛鸟开源人才计划任务奖金获得作品" />
      </p>
      <p>基于 <code>ERNIE-Image-Turbo</code> 的纯 C++ / ncnn 文生图推理引擎，支持 CPU 与 Vulkan GPU 双后端。</p>
      <ul>
        <li>完整打通 Tokenizer、Text Encoder、DiT、Scheduler、VAE 到 PNG 输出的本地链路</li>
        <li>支持中 / 英 / 日多语言动态 Prompt 与任意动态分辨率生成</li>
        <li>适配 <b>8 步 Turbo</b> 快速去噪，可在 Linux 环境无 Python 独立运行</li>
      </ul>
      <p>
        <code>C++17</code> <code>ncnn</code> <code>Vulkan</code> <code>tokenizers-cpp</code>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>
        👁️ <a href="https://github.com/everythingfornothing/Youtu-VL-ncnn">Youtu-VL-ncnn</a>
      </h3>
      <p>
        <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF%E7%8A%80%E7%89%9B%E9%B8%9F%E5%BC%80%E6%BA%90%E4%BA%BA%E6%89%8D%E8%AE%A1%E5%88%92-Issue_Top_3_%E6%88%90%E6%9E%9C-2563eb?style=flat-square" alt="腾讯犀牛鸟开源人才计划 Issue Top 3 成果" />
      </p>
      <p>面向 <code>Youtu-VL-4B-Instruct</code> 多模态大模型的 pnnx / ncnn 纯 C++ CPU 端侧迁移实现。</p>
      <ul>
        <li>推理阶段<b>零 Python / PyTorch / BLAS / MKL 依赖</b>，纯 C++17 独立执行</li>
        <li>自研图像预处理、Chat Template、ByteLevel-BPE、27 层视觉与 40 层 LLM KV-Cache 解码</li>
        <li>迁移与性能优化实践收录于 <a href="https://github.com/Tencent/ncnn/discussions/6871">ncnn Discussions #6871</a></li>
      </ul>
      <p>
        <code>C++17</code> <code>ncnn</code> <code>pnnx</code> <code>OpenMP</code>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>
        🐕 <a href="https://github.com/everythingfornothing/MotrixArena-S1-VBot-RL">MotrixArena-S1-VBot-RL</a>
      </h3>
      <p>
        <img src="https://img.shields.io/badge/MotrixArena--S1-%E5%9B%9B%E8%B6%B3%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%BC%BA%E5%8C%96%E5%AD%A6%E4%B9%A0-059669?style=flat-square" alt="MotrixArena-S1 四足机器人强化学习" />
      </p>
      <p>基于 MotrixSim 的 VBot 四足机器人盲走越障与定点稳停控制项目（无外部高程图）。</p>
      <ul>
        <li>仅凭本体感知与 <b>332 维</b>真实足端力历史观测，完成深坑攀爬与精准停靠</li>
        <li><b>1024 并行环境</b>三阶段课程训练（<code>0.25x → 0.5x → 1.0x</code>），融合分关节限幅解锁与对角步态激励</li>
        <li>原版 <code>1.0x</code> 赛道实现 <b>79.7%</b> 登顶率、<b>50.0%</b> 正式 1.00 秒稳停通关，双得分点最快 <b>21.16 秒</b></li>
      </ul>
      <p>
        <code>Python</code> <code>PyTorch</code> <code>SKRL PPO</code> <code>MotrixSim</code>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>
        🛒 <a href="https://github.com/everythingfornothing/minimall-vibecoding">minimall-vibecoding</a>
      </h3>
      <p>
        <img src="https://img.shields.io/badge/Vibe_Coding-%E5%85%A8%E6%A0%88%E5%B7%A5%E7%A8%8B%E5%AE%9E%E8%B7%B5-7c3aed?style=flat-square" alt="Vibe Coding 全栈工程实践" />
      </p>
      <p>以 AI 辅助从零构建的轻量级前后端分离微型电商平台，兼顾业务闭环与研发方法论沉淀。</p>
      <ul>
        <li>覆盖商品浏览、会话认证、购物车、事务下单与后台管理完整业务模块</li>
        <li>极简技术栈零重型组件库，SQLite 单文件即开即用</li>
        <li>沉淀「<b>模块拆分 → PRD → 开发 → Verify → Review → Commit</b>」可复用流程文档</li>
      </ul>
      <p>
        <code>Vue 3</code> <code>Vite</code> <code>Node.js</code> <code>Express</code> <code>SQLite</code>
      </p>
    </td>
  </tr>
</table>

---

## 🧭 方向与工程观

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🧠 我在关注</h4>
      <ul>
        <li><b>Diffusion Policy 与具身策略学习</b>：面向复杂操作与运动的生成式策略建模</li>
        <li><b>Human Preference 对齐</b>：将人类偏好融入轨迹规划与决策优化</li>
        <li><b>四足运动控制与强化学习</b>：无外部感知下的盲走越障与高鲁棒稳态控制</li>
        <li><b>端侧大模型与多模态推理</b>：基于 C++ / ncnn / Vulkan 的零依赖高效部署</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>💡 工程信条与构建</h4>
      <ul>
        <li>让模型真正跑在端侧硬件与物理世界里，比停留在纸面指标更重要</li>
        <li>从第一性原理拆解推理链路与控制机理，而不是盲目堆叠复杂度</li>
        <li>用清晰的实验记录、自动化验收与可复现管线支撑每一次迭代</li>
        <li>善用 AI 工具链提效，同时守住关键路径的确定性与代码质量</li>
      </ul>
    </td>
  </tr>
</table>

---

<div align="center">

### 🛠️ 核心技术栈

![C++](https://img.shields.io/badge/C++17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Vulkan](https://img.shields.io/badge/Vulkan-AC162C?style=flat-square&logo=vulkan&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>
