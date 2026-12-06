# 补天平台 SRC 漏洞报告生成 Skill

一个跨 agent 的中文 Skill, 用于把真实、已人工验证的漏洞测试整理成可直接提交补天平台的 SRC 报告包.

## 功能

- 按补天实际提交页面字段生成报告, 覆盖 Web 漏洞与 IoT 漏洞
- 覆盖事件型与通用型, SQL 注入 POST 数据包, 资产测绘指纹, 独立 IP 数, 漏洞权重
- 覆盖移动 App 历史字段与漏洞情报模式
- 内置合规预检: 收录范围, 权重规则, 等级定义, 忽略项, AI 报告人工验证要求
- 调用 humanizer-zh 优化简要描述, 详细细节叙述与修复方案
- 使用浏览器自动化采集截图, 再用 Pillow 裁剪与标注
- 输出 zip, 内含 main.md 与附件, 图片位置使用 `[请将此处替换为{附加文件名称}]`
- 报告正文使用英文半角标点, 句末不使用句号

## 目录结构

```text
butian-src-report.zip
├── SKILL.md
└── resources/
    └── humanizer-zh/
        └── SKILL.md
```

## 安装

本 Skill 是纯 Markdown 加资源文件, 不依赖特定 agent.

### Trae

把 zip 解压到项目的 `.trae/skills/` 目录, 保持 `SKILL.md` 与 `resources` 同级:

```text
.trae/skills/butian-src-report/SKILL.md
.trae/skills/butian-src-report/resources/humanizer-zh/SKILL.md
```

### Claude Code 与 Claude.ai

- Claude Code: 放到 `.claude/skills/butian-src-report/`, 保持 `SKILL.md` 与 `resources` 同级
- Claude.ai: 按平台要求上传 zip, 或在 Skills 页面创建

### Cursor

放到 `.cursor/skills/butian-src-report/`, 保持 `SKILL.md` 与 `resources` 同级.

### 通用 agent

- 使用 agent 自己的 skill 目录
- 或设置环境变量 `AGENT_SKILLS_DIR` 指向 skill 根目录
- 若 agent 不支持 skill 机制, 直接把 `SKILL.md` 作为提示词读取, `resources` 目录随包放置

## 依赖

`humanizer-zh` 已放在 `resources/humanizer-zh/SKILL.md`, 不需要单独安装.

首次生成报告时, Skill 会自动检测 `humanizer-zh` 是否可用:

- 已安装: 按当前 agent 的方式调用
- 未安装: 从同级 `resources/humanizer-zh/SKILL.md` 复制到当前 agent 的 skill 目录
- 无法写入: 直接读取 resources 内的规则并执行, 不中断报告生成

## 使用

在支持 skill 的 agent 中直接说:

```text
用补天 SRC 技能生成漏洞报告
```

然后提供:

- 厂商名称与备案主体
- 主域名或 IP
- 漏洞类别与漏洞类型
- 漏洞 URL
- 完整数据包与注入参数
- 复现步骤与验证结果
- 归属证明与截图
- 修复方案
- 行业与地区

Skill 会先做真实性与合规预检, 缺证据时会停下来让你补充, 不编造 URL、数据包、截图或危害.

## 输出

```text
output/
  {厂商简称}_{漏洞类型}_SRC报告_{YYYYMMDD}/
    main.md
    attachments/
      01-漏洞页面.png
      02-漏洞证明.png
      03-归属证明-备案.png
      04-归属证明-反查.png
      05-权重证明.png
  {厂商简称}_{漏洞类型}_SRC报告_{YYYYMMDD}.zip
```

`main.md` 第一节是提交表单字段对照表, 可逐项复制到补天提交页面.

## 合规声明

- 本 Skill 只整理真实、已人工验证的漏洞测试
- 不生成未经验证的 AI 报告, 不编造证据
- 提交前请遵守补天平台《白帽子行为规范与漏洞提交须知》与《AI 生成漏洞报告提交规范》
- 截图必须本地上传, 敏感数据需打码, 不得下载或外传敏感数据

## 参考资料

- 补天漏洞报告提交规范: https://www.butian.net/Article/content/id/656
- 补天漏洞收录范围及奖励标准: https://www.butian.net/Help/plan
