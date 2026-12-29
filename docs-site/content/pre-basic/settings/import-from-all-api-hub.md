---
icon: key
---

# 从 All API Hub 导入凭据

[All API Hub](https://github.com/qixing-jk/all-api-hub) 是管理 API 凭据的浏览器扩展。你可以把已保存的 **服务商地址和 API 密钥** 导入同一台电脑上的 Cherry Studio 桌面版，省去手动填写的步骤。

导入从 All API Hub 的【API 凭据库】开始。导入后，还需要在 Cherry Studio 的【设置】→【模型服务】中添加模型。

本文以支持 **OpenAI Chat Completions** 的服务为例。图中的 Lab Qwen 是本地示例，请使用自己的服务商地址。测试、检测和对话可能消耗额度。

### 测试凭据

1. 打开【API 凭据库】。如果还没有凭据，点击【添加 API 凭据】，填写名称，选择【OpenAI 兼容】，输入 Base URL 和密钥后保存。
2. 点击这条凭据的【测试 API】，运行【模型列表】，选中目标模型，再运行【文本生成】。记下能收到回复的模型。

如果返回 `401`，关闭测试窗口，编辑凭据，核对密钥和接口类型，保存后重试。

### 导入到 Cherry Studio

{% hint style="warning" %}
打开应用的链接含有 API 密钥。只允许你信任的 Cherry Studio 打开它。不要把链接贴到聊天、日志或问题反馈中。
{% endhint %}

1. 点击同一条凭据右下方的【导出】图标，在【聊天客户端】下选择【在 Cherry Studio 中使用】。

<figure><img src="../../assets/all-api-hub-export-menu-zh.webp" alt="向上箭头下方展开的导出菜单，第一项为在 Cherry Studio 中使用"><figcaption><p>点击向上箭头，在【聊天客户端】下选择【在 Cherry Studio 中使用】。</p></figcaption></figure>

2. 如果浏览器询问是否打开 Cherry Studio，允许本次打开即可。若无法打开，可[手动添加自定义服务商](../providers/zi-ding-yi-fu-wu-shang.md)。
3. 在 Cherry Studio 中核对【服务商名称】、【服务商 ID】和【基础 URL】，确认密钥会发往预期地址后点击【添加】。取消后可重新导出。

{% hint style="info" %}
**已存在相同 ID 的服务商？** 默认的【合并】会添加新密钥，保留原名称和端点。【替换】会覆盖名称和端点。要单独添加服务商，可修改 ID。

如果提示已有相同密钥且【确认】不可用，点击【取消】，直接使用已有服务商。
{% endhint %}

### 添加模型并试聊

1. 打开【设置】→【模型服务】，选择刚导入的服务商。新建的服务商默认使用 OpenAI Chat Completions，密钥已保存，模型列表仍为空。

<figure><img src="../../assets/all-api-hub-provider-zh.webp" alt="Lab Qwen 已保存 API 密钥，右上角开关关闭，模型列表右侧有同步模型按钮"><figcaption><p>点击【同步模型】获取列表，再添加要用的模型。</p></figcaption></figure>

2. 点击【同步模型】，在刚才测试过的模型那一行点击【+】，再关闭列表。如果服务商不提供列表，可[手动添加模型 ID](providers.md)。
3. 如果右上角的开关仍处于关闭状态，打开它。点击【检测】，核对模型后点击【开始】，等待显示“连接成功”。
4. 在对话输入框下方点击模型名称或【选择模型】，在导入的服务商名下选择模型，发送“只回复 OK”，查看回复。

**检测成功，对话仍提示登录 CherryAI？** 检查输入框下方选中的模型。以图中的服务商为例，请选择 Lab Qwen 下的 Qwen2.5 0.5b Instruct。CherryAI 下的同类模型可能需要登录。

***

### 获取帮助与提交反馈

如果您在配置或使用过程中遇到任何疑问、Bug 或有功能改进建议，请参考 [反馈与建议](../../question-contact/suggestions.md) 中提供的官方渠道。
