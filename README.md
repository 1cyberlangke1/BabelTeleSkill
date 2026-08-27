# BabelTele (巴别电报) 技能库

基于论文 [Large Language Models Do Not Always Need Readable Language](https://arxiv.org/abs/2606.19857) (arXiv:2606.19857) 构建的超高密度模型间文本通信与上下文压缩 Skill。

## 目录结构

```text
skills/babeltele/
├── SKILL.md                              # 核心技能入口（快速工作流、常用核心 Prompt、阅读规范）
└── references/                           # 按业务场景分类的模块化提示词参考库
    ├── canonical_prompts.md              # 1. 通用与标准模板族 (C.1, BT-P7, BT-P5, BT-P10)
    ├── symbolic_code_prompts.md          # 2. 符号锚点与代码库模板族 (BT-P8, BT-P13)
    ├── memory_checklist_prompts.md       # 3. 潜空间检查清单与 Agent 记忆模板族 (BT-P1, BT-P12)
    └── zero_overhead_prompts.md          # 4. 零开销扁平与结构规约模板族 (BT-P2, BT-P11, BT-P3, BT-P4/6/9)
```

## 核心特性

1. **超高信息密度**：文本体积压缩至 ~27.9%，保持 **99.5% 语义保真度**。
2. **零样本跨模型通用**：由 Gemini、GPT-5.4、Claude 等压缩的电报体，可被 DeepSeek、Qwen、Kimi 等异构模型零样本直接读取。
3. **适度模块化设计**：按四大典型场景组织参考提示词，既不碎片化也不臃肿，实现真正的按需渐进式加载。

## 开源协议

本项目采用 [MIT License](LICENSE) 开源协议，版权所有 (c) 2026 1cyberlangke1。
