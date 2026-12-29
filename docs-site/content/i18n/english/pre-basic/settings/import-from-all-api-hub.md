---
icon: key
---
# Import credentials from All API Hub

[All API Hub](https://github.com/qixing-jk/all-api-hub) is a browser extension for managing API credentials. You can import a saved **provider address and API key** into Cherry Studio Desktop on the same computer without typing them again.

Start in **API Credential Library** in All API Hub. After importing the credential, add a model in **Settings** → **Model Provider** in Cherry Studio.

This guide covers **OpenAI Chat Completions**. Lab Qwen is a local example. Use your own provider’s address. Tests, connection checks and chats may use credits.

### Test the Credential

1. Open **API Credential Library**. If needed, click **Add API credential**, enter a name, select **OpenAI-compatible**, fill in **Base URL** and **API key**, then save.
2. Click **Test API** on the credential. Run **Model list**, select a model, then run **Text generation**. Note which model returns a reply.

If you get `401`, close the test window, edit the credential, check the key and API type, then save and retry.

### Import into Cherry Studio

{% hint style="warning" %}
The link that opens the app contains your API key. Only allow a trusted copy of Cherry Studio to open it. Keep the link out of chats, logs and issue reports.
{% endhint %}

1. Click the **Export** icon at the bottom right of the same credential. Under **Chat clients**, select **Use in Cherry Studio**.

<figure><img src="../../../../assets/all-api-hub-export-menu-en.webp" alt="Export menu below the upward arrow with Use in Cherry Studio first under Chat clients"><figcaption><p>Open the export menu with the upward arrow, then select Use in Cherry Studio.</p></figcaption></figure>

2. If the browser asks to open Cherry Studio, you can allow it just once. If the app does not open, [add a custom provider manually](../providers/zi-ding-yi-fu-wu-shang.md).
3. In Cherry Studio, check **Provider Name**, **Provider ID** and **Base URL**. Verify where the key will be sent, then click **Add**. If you cancel, you can export again.

{% hint style="info" %}
**Does the provider ID already exist?** The default **Merge** option adds a new key and keeps the existing name and endpoint. **Replace** overwrites the name and endpoint. To create a separate provider, change the ID.

If the key already exists and **Confirm** is disabled, click **Cancel** and use the existing provider.
{% endhint %}

### Add a Model and Try It in Chat

1. Open **Settings** → **Model Provider** and select the imported provider. A new provider uses OpenAI Chat Completions by default. The key is saved, but the model list is empty.

<figure><img src="../../../../assets/all-api-hub-provider-en.webp" alt="Lab Qwen with a saved API key, the switch off at the top right and Sync models beside an empty list"><figcaption><p>Click Sync models to see which models you can add.</p></figcaption></figure>

2. Click **Sync models**, click **+** on the row for the model you tested, then close the list. If the provider cannot list models, [add the model ID manually](../../cherrystudio/preview/settings/providers.md).
3. Turn on the switch at the top right if it is still off. Click **Model Check**, verify the model, click **Start** and wait for “Connection successful”.
4. In chat, click the model name or **Select Model** below the message box. Choose the model under your imported provider, send “Reply with exactly: OK” and check the reply.

**Still asked to sign in to Cherry AI after a successful check?** Check the selected model below the message box. In this example, choose Qwen2.5 0.5b Instruct under Lab Qwen. A similar model under CherryAI can require sign-in.

***

### Get Help and Submit Feedback

If you have any questions, bugs, or feature improvement suggestions during configuration or usage, please refer to the official channels provided in [Feedback and Suggestions](../../question-contact/suggestions.md).
