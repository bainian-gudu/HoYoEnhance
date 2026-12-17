# 参与 HoYoEnhance

HoYoEnhance 是个人自用的第三方工具，欢迎通过 Issue 反馈问题和建议，也欢迎提交 Pull Request。

## 反馈问题

- 通过 [Issue 表单](https://github.com/bainian-gudu/HoYoEnhance/issues/new/choose) 提交，并按模板填写版本、环境、复现步骤和日志。
- 提交前先搜索已有 Issue，并确认使用的是[最新版本](https://github.com/bainian-gudu/HoYoEnhance/releases/latest)。
- 请勿在 Issue、日志或 PR 中粘贴密码、令牌、私钥、签名文件内容或完整凭据。
- 安全问题不要公开披露，请按 [SECURITY.md](SECURITY.md) 报告。

## 提交 PR

1. 从 `main` 创建分支，一个 PR 只做一件事。
2. 按 [README](README.md) 的「从源码构建」准备环境。
3. 运行快速体检：`pwsh tools/devcheck/devcheck.ps1`。UI 层等其它检查见 [tools/devcheck/README.md](tools/devcheck/README.md)。
4. 在 PR 模板中写清行为变化、验证结果和实际限制。

### 提交信息

提交标题使用中文，准确概括本次修改的主要目的；提交正文必填，每条说明单独成行并以 `-` 开头，说明行为变化、验证结果和实际限制（没有实际限制时省略）。

可以在本地设置提交模板：

```powershell
git config commit.template .gitmessage
```

之后 `git commit` 会自动带出模板。提交信息中不得写入密码、令牌、私钥、签名文件内容或完整凭据。

### 兼容性

- 不得无迁移地删除或重命名已发布版本的配置 JSON 字段、注册表值、命令行参数、IPC 字段及用户数据。
- 配置 JSON 变化必须兼容读取旧字段和缺失字段，并在安全写回后再逐步淘汰旧结构。
- Host 与 Stub 的共享内存布局、状态枚举和注入协议变化必须两端同步更新，并补对应检查。

### 文档

- 文档只描述当前公开功能、使用方法、构建方式、安全说明和许可证，不写内部任务记录或临时调试内容。
- 文档必须与当前界面和已实现功能一致，不保留过时文案。

## 许可

本项目代码采用 [MIT](LICENSE) 许可。第三方素材按其各自许可处理。
