---
layout: post
title_en: "Building a Practical Security Detection Pipeline: From Raw Logs to Incident Response"
title_cn: "构建实战检测管道：从原始日志到事件响应"
date: 2026-12-21 03:53:11 +0800
category: infosec
content_type: defensive_playbook
content_type_cn: "防御实操"
content_type_en: "Defensive Playbook"
tags:
  - "security detection"
  - "incident response"
  - "log analysis"
  - "SIEM"
  - "cloud security"
summary_en: "This playbook outlines how to build a detection pipeline that turns raw cloud telemetry into actionable security decisions, covering telemetry collection, detection logic, investigation workflows, and incident response. It provides practical steps for teams using AWS, Azure, or open-source tools, with caveats on false positives and operational risks."
summary_cn: "本防御实操指南讲解如何构建从原始云遥测到安全决策的检测管道，涵盖遥测收集、检测逻辑、调查工作流和事件响应。针对使用AWS、Azure或开源工具的团队提供可操作步骤，并指出误报和运营风险。"
view_count_seed: 0
---

<!-- Chinese Version -->
<div class="lang-cn" markdown="1">

## 构建实战检测管道：从原始日志到事件响应

# 构建实战检测管道：从原始日志到事件响应

## 风险是什么

大多数安全团队面临的核心问题不是缺少日志，而是**日志太多、信号太少**。原始日志堆积在S3、CloudTrail、Activity Logs或本地syslog中，等到事件发生时，分析师花数小时在原始数据里翻找，而不是做判断。

更隐蔽的风险是：**检测管道设计成“告警驱动”而非“调查驱动”**。告警规则只告诉你“有人失败了SSH登录”，但不告诉你“这个IP过去24小时扫描了哪些端口、访问了哪些S3桶、IAM角色是什么”。没有上下文，告警就是噪音。

## 谁会受影响

- **SOC分析师**：每天面对数百条孤立告警，没有关联路径。
- **检测工程师**：写了规则但不知道规则是否覆盖真实攻击路径。
- **DevSecOps团队**：CI/CD管道里插了安全扫描，但日志和事件响应流程脱节。
- **中小团队**：没有专职安全人员，依赖云厂商原生告警，但缺乏调查能力。

## 怎么检查：从原始日志到事件响应的五步管道

以下管道设计参考了AWS Builder Center的实践和社区SOC实验室项目（tobitedela/security-and-detection-engineering、sandeepmothukuri/Enterprise-Detection-Engineering-SOC-Lab）。核心原则：**从遥测开始，不是从告警开始**。

### 第一步：确认遥测覆盖范围

不是所有日志都有价值。优先收集以下三类：

| 日志类型 | 来源 | 最低保留期 |
|---------|------|-----------|
| 身份认证事件 | CloudTrail (AWS), Activity Logs (Azure), Cloud Audit Logs (GCP), /var/log/auth.log | 90天（合规要求），推荐180天 |
| API/控制平面调用 | CloudTrail管理事件, Azure Resource Logs | 90天 |
| 网络流日志 | VPC Flow Logs, NSG Flow Logs, 本地Zeek连接日志 | 30天（用于回溯） |

**检查动作**：
- 确认所有云账号/实例已启用以上日志，且发送到集中存储（S3/Log Analytics/GCS）。
- 确认日志存储为**不可变**（写一次读多次），防止攻击者清理痕迹。
- 确认日志格式可被SIEM或查询引擎解析（JSON > 原始文本）。

### 第二步：构建调查图，而不是告警列表

一个告警应该自动展开为调查图。以“SSH暴力破解”为例：

**原始事件**：`Failed password for root from 203.0.113.5 port 22`

**调查图应包含**：
- 源IP过去24小时访问了哪些资源（S3、EC2、RDS）？
- 该IP是否在其他账号/实例上有成功登录？
- 该IP关联的IAM角色/用户是什么？
- 该IP是否出现在威胁情报源中（AlienVault OTX、MISP、VirusTotal）？

**实现方式**：
- 在SIEM（Microsoft Sentinel、OpenSearch、Splunk）中创建**调查书签**或**实体关联规则**。
- 使用KQL/SQL/S3 Select在查询时自动JOIN多个日志源。
- 社区项目推荐：用Velociraptor做端点调查，用MISP做威胁情报关联。

### 第三步：检测逻辑分层

不要只依赖单一规则。分层检测：

| 层级 | 检测内容 | 示例 |
|------|---------|------|
| L1: 已知攻击模式 | 签名/规则匹配 | Suricata规则、Sigma规则、YARA |
| L2: 行为异常 | 基线偏离 | 异常时间登录、异常地域API调用 |
| L3: 攻击链关联 | MITRE ATT&CK映射 | T1078（有效账号）→ T1110（暴力破解）→ T1531（数据加密） |

**检查动作**：
- 确认每条检测规则映射到至少一个MITRE ATT&CK技术ID。
- 确认规则有**测试覆盖**：用Caldera或Atomic Red Team模拟攻击，验证规则触发。
- 确认规则有**假阳性处理机制**：设置静默期、排除已知合法行为（如内部扫描器）。

### 第四步：自动化响应，但要有“人闸”

自动化响应可以加速事件处理，但**不能完全信任**。推荐分级：

| 自动化级别 | 动作 | 适用场景 |
|-----------|------|---------|
| 自动 | 隔离已知恶意IP（基于威胁情报） | 高置信度、低误报风险 |
| 半自动 | 暂停异常IAM用户，通知分析师确认 | 中等置信度 |
| 手动 | 隔离EC2实例、回滚容器部署 | 需要人工判断影响范围 |

**检查动作**：
- 确认自动化响应有**回滚机制**（如解除隔离、恢复IAM权限）。
- 确认自动化响应记录到审计日志（谁触发了、做了什么、结果如何）。
- 确认“人闸”超时后自动升级（分析师30分钟未响应，通知值班经理）。

### 第五步：反馈闭环

每次事件处理后，必须回答三个问题：
1. **检测管道是否捕获了攻击**？如果没捕获，是遥测缺失还是规则缺失？
2. **调查路径是否高效**？分析师花了多少时间在数据查找上？
3. **自动化响应是否有效**？有没有误封合法流量或用户？

**检查动作**：
- 每次事件后更新检测规则和调查书签。
- 每季度进行**桌面推演**（tabletop exercise），模拟多账号、容器逃逸、Serverless攻击场景。
- 将反馈写入CI/CD管道：新规则部署前必须通过历史事件回测。

## 怎么修 / 怎么接入流程

### 对中小团队（1-5人安全/运维）

**最小可行管道**：
1. 启用云厂商原生日志（CloudTrail + VPC Flow Logs + GuardDuty）。
2. 用OpenSearch（免费）或Azure Sentinel（按量付费）集中查询。
3. 部署一个开源调查书签脚本（参考sandeepmothukuri/Enterprise-Detection-Engineering-SOC-Lab的Docker Compose）。
4. 每周花1小时做一次“日志狩猎”：随机挑一个IP，手动构建调查图。

### 对成熟团队（有专职检测工程师）

**推荐架构**：
1. 遥测层：CloudTrail + Zeek + Osquery + Velociraptor。
2. 归一化层：OpenSearch + Logstash / Fluentd。
3. 检测层：Sigma规则 + MITRE ATT&CK映射 + 自定义KQL。
4. 调查层：MISP威胁情报 + Velociraptor端点调查 + 自动化书签。
5. 响应层：SOAR（Shuffle、Tines或自建） + 人闸。

### CI/CD集成

在GitHub Actions或GitLab CI中增加检测管道验证：
- 每次PR提交检测规则时，自动用历史日志回测。
- 每次部署新基础设施时，自动生成遥测覆盖报告。
- 每次安全更新后，自动运行Caldera模拟攻击验证规则有效性。

## 注意事项

### 工具限制

- **Microsoft Sentinel**：KQL学习曲线陡峭，查询成本随数据量线性增长。
- **OpenSearch**：免费但需要运维，集群规模管理复杂。
- **Velociraptor**：端点调查能力强，但部署需要域管理员权限，小团队慎用。
- **Caldera/Atomic Red Team**：模拟攻击可能触发生产环境告警，建议在隔离环境运行。

### 假阳性/假阴性

- **假阳性**：基线偏离类规则（如异常时间登录）在远程团队中常见。建议设置学习期（7-14天）后再启用告警。
- **假阴性**：加密流量（TLS）、内存攻击、无文件攻击难以被网络日志捕获。需要补充端点检测（EDR）和进程监控。

### 运营风险

- **自动化隔离IP**：如果误封CDN出口IP或SaaS服务IP，可能导致业务中断。建议先隔离到“低权限组”而不是完全阻断。
- **日志存储成本**：CloudTrail管理事件免费，但数据事件（S3、Lambda）成本高。建议只启用关键桶/函数的详细日志。
- **合规冲突**：某些行业（金融、医疗）要求日志保留7年，但存储成本可能超出预算。建议分层存储：热数据（30天）→ 温数据（1年）→ 冷数据（7年）。

## 我的判断

**检测管道的核心不是工具，是流程**。大多数团队失败的原因不是没有SIEM，而是没有“从遥测到决策”的闭环。

**推荐优先做的三件事**：
1. **确认遥测覆盖**：至少90天不可变日志，涵盖身份认证、API调用、网络流。
2. **构建调查图**：每个告警自动关联IP、用户、资源、威胁情报。
3. **建立反馈闭环**：每次事件后更新规则和调查路径。

**不推荐**：
- 一上来就买高价SIEM/SOAR，团队没有成熟流程前，工具只会放大噪音。
- 完全依赖自动化响应，没有“人闸”和回滚机制。

**适合人群**：SOC分析师、检测工程师、DevSecOps团队、中小团队安全负责人。
**不适合人群**：没有日志基础的团队（先解决日志收集再谈检测）、纯合规导向的团队（检测管道需要运营投入）。

---

## English Brief: Building a Practical Detection Pipeline

**Risk**: Most teams drown in raw logs but lack investigation context. Alerts fire without correlation, analysts waste time on data discovery instead of decision-making.

**Affected Teams**: SOC analysts, detection engineers, DevSecOps teams, small security teams.

**Checklist**:
1. **Telemetry coverage**: Enable CloudTrail/Azure Activity Logs/GCP Cloud Audit Logs with 90-day immutable retention.
2. **Investigation graph**: Each alert auto-correlates IP, user, resource, and threat intel (use KQL, OpenSearch, or MISP).
3. **Layered detection**: L1 (signature) → L2 (behavioral baseline) → L3 (MITRE ATT&CK chain).
4. **Scoped automation**: Auto-isolate high-confidence threats, semi-auto for medium, manual for high-impact actions.
5. **Feedback loop**: Post-incident update rules, quarterly tabletop exercises, CI/CD rule validation.

**Remediation Workflow**:
- Small teams: Native cloud logs + OpenSearch + weekly log hunts.
- Mature teams: Zeek + Osquery + Velociraptor + Sigma rules + SOAR with human-in-the-loop.
- CI/CD: Validate detection rules with historical logs on every PR.

**Caveats**:
- False positives common with behavioral rules (set 7-14 day learning period).
- False negatives for encrypted/memory/fileless attacks (need EDR).
- Automation risk: blocking CDN IPs can break production. Isolate to low-privilege group first.
- Log storage costs: tier hot (30d) → warm (1y) → cold (7y).

**Take**: Pipeline is about process, not tools. Prioritize telemetry coverage, investigation graph, and feedback loop. Don't buy expensive SIEM before you have a mature workflow.

</div>

---

<!-- English Version -->
<div class="lang-en" markdown="1">

## Building a Practical Security Detection Pipeline: From Raw Logs to Incident Response

**Building a Practical Security Detection Pipeline: From Raw Logs to Incident Response**

**What it is**

A security detection pipeline is the structured process of turning raw cloud and endpoint telemetry into actionable security decisions. It spans telemetry collection, normalization, detection logic, investigation, incident response, and feedback loops. Recent open-source projects and cloud vendor guides demonstrate how to build such pipelines using tools like Microsoft Sentinel, AWS CloudTrail, OpenSearch, Suricata, Zeek, MISP, and Velociraptor — often in lab environments that simulate the full SOC workflow.

**Why it matters now**

Collecting logs is easy; using them to make timely, accurate security decisions is hard. Most organizations still struggle with alert fatigue, disconnected tools, and slow incident response. A practical detection pipeline bridges this gap by enforcing a repeatable workflow: attack → evidence → telemetry → detection → investigation → response → gap analysis. As cloud-native attacks grow, so does the need for cloud-specific detection engineering that accounts for ephemeral resources, API-driven threats, and multi-cloud identity boundaries.

**Practical next steps**

1. **Start with telemetry, not alerts.** Ensure all critical sources (CloudTrail, Azure Activity Logs, GCP Audit Logs, VPC flow logs, application logs) are collected with sufficient retention (≥90 days) and immutable storage.
2. **Build investigation graphs.** Every detection should produce a path for an analyst to follow — sensor → event → enrichment → timeline → root cause. Avoid isolated alert entries.
3. **Apply MITRE ATT&CK mappings** to telemetry so detection logic is tied to known adversary techniques. This helps prioritize and correlate events.
4. **Scope automation carefully.** Automate only well-understood containment actions (e.g., blocking a compromised IAM key). Use AI as analyst assistance, not as an autonomous decision-maker.
5. **Conduct quarterly cloud-specific tabletop exercises** that cover serverless attacks, container escapes, and multi-cloud scenarios. Use the results to tune detection rules and close telemetry gaps.
6. **Implement a feedback loop:** after each incident, identify missing logs, tuning opportunities, and policy drift. Update detection rules and CI/CD guardrails accordingly.

**Risks and operational notes**

- **Incomplete telemetry** leads to blind spots. Prioritize data sources that cover authentication, API calls, network activity, and configuration changes.
- **Alert volume** can overwhelm analysts. Use correlation rules and risk scoring to surface only what needs immediate investigation.
- **Automation pitfalls** — misconfigured auto-remediation can cause outages. Always have a human-in-the-loop for complex decisions.
- **Cloud ephemerality** — short-lived resources may vanish before you collect logs. Ensure logging and retention are configured at account/org level, not just per resource.
- **False positives** erode trust. Regularly baseline normal activity and tune detection rules to reduce noise.

**Take**

A detection pipeline is not a tool installation — it’s a continuous engineering discipline. The most effective approach starts with telemetry, enriches with threat intelligence, maps to attack frameworks, and closes the loop with lessons learned. Build it iteratively, validate with simulations, and adapt as your cloud environment evolves. Any organization with cloud infrastructure can begin today by auditing their log coverage and running a simple tabletop exercise.

</div>

---

### 参考来源 / Sources

- [GitHub - tobitedela/security-and-detection-engineering: A hands-on cybersecurity project focused on attack simulation, telemetry engineering, detection, investi](https://github.com/tobitedela/security-and-detection-engineering)
- [From Cloud Logs to Security Decisions: Building a Practical Detection Pipeline on AWS | AWS Builder Center](https://builder.aws.com/content/3JIQjSUJrbDv1u44W5nf3boYIaP/from-cloud-logs-to-security-decisions-building-a-practical-detection-pipeline-on-aws)
- [GitHub - sandeepmothukuri/Enterprise-Detection-Engineering-SOC-Lab: 🔐 Hands-on SOC lab - 12 tools (OpenSearch, Suricata, Zeek, MISP, Caldera, Velociraptor + AI ](https://github.com/sandeepmothukuri/Enterprise-Detection-Engineering-SOC-Lab)
- [Incident Response Checklist: 6-Phase Cloud-Native IR | Wiz](https://www.wiz.io/academy/detection-and-response/incident-response-checklist)
- [Incident Response Checklist: 6-Phase Cloud-Native IR | Wiz](https://www.wiz.io/academy/incident-response-checklist)
