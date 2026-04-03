# 微信小程序虚拟支付开发者 Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-8B5CF6)](https://code.claude.com/docs/skills)

一个专为微信小程序虚拟支付开发设计的 Claude Code Skill，提供完整的接入指导、签名调试和错误排查能力。

## ✨ 功能特性

- 🚀 **快速接入指导** - 从零开始的虚拟支付接入流程
- 🔐 **签名生成调试** - paySig 和 signature 双签名完整实现
- ❌ **错误码解析** - 覆盖 -15001 到 -15012 全部错误码
- 📋 **代码模板** - 开箱即用的前后端代码示例
- 🔄 **支持多种模式** - 道具直购、代币充值、会员订阅

## 📦 安装

### 方式一：个人安装（推荐）

适用于所有项目：

```bash
# 创建 skills 目录
mkdir -p ~/.claude/skills

# 克隆或复制此 Skill
cp -r virtual-payment-skill ~/.claude/skills/virtual-payment
```

### 方式二：项目安装

仅适用于当前项目：

```bash
# 在项目根目录创建 skills 目录
mkdir -p .claude/skills

# 复制 Skill
cp -r virtual-payment-skill .claude/skills/virtual-payment
```

## 🎯 使用方式

### 自动触发

当你的问题包含以下关键词时，Skill 会自动激活：

- 「接入虚拟支付」「虚拟支付开发」
- 「道具直购」「代币充值」「会员订阅」
- 「requestVirtualPayment」「paySig」「signature」
- 「-15005」「-15006」等错误码

### 手动调用

```
/virtual-payment [你的问题]
```

示例：
```
/virtual-payment paySig 签名失败怎么排查
/virtual-payment 道具直购的完整接入流程
/virtual-payment -15005 错误如何解决
```

## 📖 支持的场景

| 场景 | 说明 |
|------|------|
| 道具直购 | 用户直接购买虚拟道具（如皮肤、装备） |
| 代币充值 | 用户充值平台代币/金币 |
| 会员订阅 | 自动续费的周期性订阅服务 |

## 🛠 技术栈支持

- **前端**: 微信小程序原生、Taro、uni-app
- **后端**: Node.js、Python、Java、Go、PHP

## 📝 Skill 文件结构

```
virtual-payment-skill/
├── SKILL.md          # Skill 主文件（Claude Code 读取）
├── README.md         # 项目说明
├── LICENSE           # MIT 许可证
└── .gitignore        # Git 忽略配置
```

## 🔗 相关资源

- [微信小程序虚拟支付官方文档](https://developers.weixin.qq.com/miniprogram/dev/platform-capabilities/industry/virtual-payment.html)
- [Claude Code Skills 官方指南](https://code.claude.com/docs/skills)
- [虚拟支付接入 FAQ](https://developers.weixin.qq.com/community/minihome/doc/000ce2ab0e4b28cffec0f14d151c01)

## 📄 许可证

本项目采用 [MIT 许可证](LICENSE)。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

**Made with ❤️ for WeChat Mini Program Developers**
