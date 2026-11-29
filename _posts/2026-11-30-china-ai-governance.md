---
layout: post
title_en: "China's Generative AI, Algorithm, and Deep Synthesis Governance: A Product Team Compliance Playbook"
title_cn: "生成式AI与算法治理：产品团队合规实操指南"
date: 2026-11-30 06:37:28 +0800
category: infosec
content_type: regulation_watch
content_type_cn: "法规追踪"
content_type_en: "Regulation Watch"
tags:
  - "China AI regulation"
  - "generative AI compliance"
  - "algorithm registration"
  - "deep synthesis"
  - "product team playbook"
summary_en: "China's regulatory framework for generative AI, algorithm recommendation, and deep synthesis has matured, requiring product teams to navigate a two-tier registration process (algorithm + model) and content compliance obligations. This article translates these requirements into actionable engineering, security, and data actions for teams building or deploying AI products in China."
summary_cn: "中国生成式AI、算法推荐与深度合成监管框架已趋成熟，产品团队需应对算法备案与大模型备案两级流程及内容合规义务。本文将这些要求转化为面向工程、安全、数据团队的可执行行动项。"
view_count_seed: 0
---

<!-- Chinese Version -->
<div class="lang-cn" markdown="1">

## 生成式AI与算法治理：产品团队合规实操指南

# 生成式AI与算法治理：产品团队合规实操指南

截至2026年11月，中国生成式AI监管框架已运行三年有余。从2023年《生成式人工智能服务管理暂行办法》施行到常态化执行，合规要求已从“建议”变为“准入条件”。本文面向产品、工程、安全与合规团队，梳理当前的核心义务、落地检查清单与实操建议。

## 发生了什么

- **监管框架成熟**：2023年8月《暂行办法》正式施行，全球首部生成式AI专项法规落地中国。截至2025年底，累计超过700项生成式AI服务完成国家级备案，另有数百项完成地方级登记。
- **重心转向执行**：监管重心从立法转向常态化执行。上线前必须通过省级网信办的实质性技术测试，上线后持续接受检查，发现违规内容要求立即整改，模型优化训练后需重新报告。
- **两级合规流程成型**：形成了“算法推荐备案 + 大模型备案”的两级合规流程，覆盖推荐算法、深度合成与生成式AI三类服务。大模型备案需提交安全自评估报告、数据标注规则、关键词拦截列表和评估测试题集。

## 为什么现在重要

- **准入前置**：未完成备案即上线，面临行政处罚风险。合规不再是上线后补办的手续。
- **持续监管**：监管机构对已上线服务进行常态化检查，非一次性过关。
- **叠加合规**：AI监管与数据监管（PIPL、CSL、数据出境）形成叠加要求，跨境产品合规成本显著上升。
- **责任压实**：监管明确“服务提供者”为核心责任主体。即使采用第三方技术（MaaS模式或私有化部署），服务提供者仍需确保合规义务履行，需通过合同严格约束技术支持方。

## 影响谁

- **AI产品团队**：直接负责模型训练、内容生成、用户交互的产品设计，需将合规要求融入产品流程。
- **SaaS/Outbound团队**：若服务面向中国境内用户，或使用中国境内数据训练模型，均需纳入合规范围。
- **安全/数据团队**：负责数据标注合规、训练数据来源合法性审查、内容安全过滤机制、用户数据保护。
- **法律/合规团队**：负责算法备案、大模型备案、安全评估报告撰写、与技术支持方的责任划分。

## 工程/安全/数据团队要做什么

### 1. 训练数据合规
- 确保训练数据来源合法，不侵犯著作权、肖像权、声音权益。
- 建立并执行数据标注规则，标注人员需接受培训。
- 对训练数据进行过滤，剔除违法和不良信息。

### 2. 内容管理
- 建立内容安全过滤机制（关键词拦截、模型微调、输出过滤）。
- 对生成内容进行合规性评估，重要决策场景保留人工审核（Human-in-the-loop）。
- 对生成内容进行主动标识（水印、元数据、声明）。

### 3. 用户数据保护
- 不得非法留存能够识别用户身份的输入信息。
- 提供用户查阅、更正、删除个人信息的机制。
- 处理用户数据需遵循PIPL最小必要原则。

### 4.

</div>

---

<!-- English Version -->
<div class="lang-en" markdown="1">

## China's Generative AI, Algorithm, and Deep Synthesis Governance: A Product Team Compliance Playbook

# China's Generative AI, Algorithm, and Deep Synthesis Governance: A Product Team Compliance Playbook

## What It Is

China has built a three-tiered regulatory framework for AI services: the **Algorithm Recommendation Management Provisions** (2022), the **Deep Synthesis Provisions** (2023), and the **Provisional Measures for Generative AI Services** (2023). Together, they govern any AI service that generates or recommends content to the public within China. The key compliance obligations fall on the "service provider" — the entity that offers the AI service to end users, including through APIs or programmable interfaces.

## Why It Matters Now

As of late 2024, 302 generative AI services had completed national-level registration, and 105 had completed local-level registration. The registration process has evolved into a two-tier system: a standard algorithm registration (for the algorithm itself) and a more rigorous "large model registration" (for the entire system, including training data, model architecture, and safety measures). Services must pass substantive technical testing by provincial or national authorities before going live. Non-compliance risks service shutdown, fines, and reputational damage.

## Practical Next Steps for Product Teams

1. **Determine your compliance tier**: If your service has "opinion attributes or social mobilization ability" (most public-facing AI services do), you must complete both algorithm registration and large model registration. Internal-only tools may be exempt, but the line is blurry.

2. **Prepare a safety self-assessment report**: This must cover training data sources, data labeling rules, keyword filtering lists, model evaluation test sets, and content compliance measures. Engage a qualified third-party evaluator if needed.

3. **Implement content compliance controls**: Your service must be able to detect and stop generation of illegal or harmful content, apply watermarks or labels to AI-generated content (especially synthetic images, audio, and video), and prevent minors from overusing or becoming addicted to the service.

4. **Set up user data protection**: Do not retain user input that can identify an individual. Provide users with rights to access, correct, supplement, and delete their personal information. Document your data processing activities.

5. **Clarify contractual responsibilities**: If you use a third-party AI model (e.g., via MaaS or API), your contract must clearly allocate compliance obligations. The service provider remains ultimately responsible.

6. **Register before launch**: Submit your application to the provincial cyberspace administration at least 10 working days before service launch. Provide test accounts and conditions for technical evaluation.

## Risks and Operational Notes

- **Regional variation**: Different provinces may have different operational requirements. Maintain direct communication with your local cyberspace authority.
- **Continuous monitoring**: Even after registration, your service is subject to ongoing inspection. Any compliance gaps must be fixed immediately.
- **Human oversight**: Do not rely solely on AI outputs for important decisions. Implement human review for high-stakes content.
- **Legal advice**: This is not legal advice. Engage a law firm familiar with China's AI regulation for your specific use case.

## Take

China's AI governance is not a one-time checkbox. It is a continuous compliance process that requires product teams to embed content safety, data protection, and transparency into the product lifecycle from day one. The regulatory trend is toward more scrutiny, not less. Start your compliance work early, and treat it as a product requirement, not an afterthought.

</div>

---

### 参考来源 / Sources

- [“卧看星河尽意明”——全球首部生成式人工智能法规解读 - 金杜律师事务所 - 宁宣凤 - 吴涵](https://www.kingandwood.com/cn/zh/insights/latest-thinking/china-first-interim-regulatory-measure-on-aigc.html)
- [广东广悦律师事务所](https://www.wjngh.cn/jofacolumn/info.aspx?itemid=3747)
- [生成式人工智能服务管理暂行办法 - 维基百科，自由的百科全书](https://zh.wikipedia.org/wiki/%E7%94%9F%E6%88%90%E5%BC%8F%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E6%9A%82%E8%A1%8C%E5%8A%9E%E6%B3%95)
- [中国人工智能监管全景：算法推荐、深度合成与生成式AI的备案要求 - by oranKer](https://oranker.com/p/china-ai-regulation-algorithm-deepfake-generative-ai)
- [算法推荐技术合规要点梳理与备案指引](https://www.landinglawyer.com/en/research/1075.html)
