# 🤖 AI

AI runs language models on your own Ignis, on its graphics card where it has one, beside the online services you already use (OpenAI, Anthropic, Gemini and others), all in one chat. Ask questions about your own documents without sending them anywhere, try open models on the GPU you have, and give other apps one address for every model.

<img alt="AI: the engine on the GPU, local models and online providers" src="../../assets/screenshots/apps/ai.png" width="100%">

## Installing

Install **AI** from the [Extensions](../apps.md) page. It needs no other app. Its page is for accounts with the System permission.

* **A graphics card** makes local models many times faster. AI uses NVIDIA, Intel (from Skylake on) and AMD cards. Without one, models run on the CPU: that works, but slower.
* **NVIDIA cards** need the [NVIDIA GPU](nvidia.md) app (or NVIDIA GPU Legacy for an older card). AI recommends it on the Extensions page and works without it.
* **Online providers** need only an API key of your own from that provider.

The engine that runs local models (Ollama) is not part of the app. You download it from the page, and only the parts your hardware can use are kept.

## First steps

Until everything is set up, the **Overview** tab shows **Getting started** with these steps:

1. **Install the engine** under the gear, on **Engine**.
2. **Set up GPU acceleration** under the gear, on **Acceleration**, if a graphics card was found. For NVIDIA, that means enabling the NVIDIA GPU app.
3. **Pull a model** on the **Models** tab. `llama3.2:3b` is a good first one on a CPU.
4. If you like, **Connect an online provider** under the gear, on **Providers**.

Then open **Chat**, pick a model at the top and write.

## What you find on its page

The **?** on the page opens its help. **New chat** in the page header starts a conversation.

* **Overview**: the engine, what it computes on, your local models and the connected providers. Each figure opens its tab.
* **Chat**: pick a local model or a provider's model, and write. Enter sends, Shift+Enter starts a new line. **Attach files** (or drop or paste them) adds text files, PDFs and pictures. The globe button turns **Web search** on for the conversation, once a search engine is set up. **Conversations** lists your saved chats to open, **Rename** or **Delete**. **Chat settings** holds the conversation's **System prompt**, **Temperature**, **Max answer tokens** and **Context (local)**. Under an answer: **Copy the answer**, **Ask again**, and how fast it was.
* **Models**: the downloaded models. **Pull** downloads one by name from the Ollama library (**Library** opens it) or from Hugging Face; **Suggestions** offers a few with one click. **In memory** shows the loaded models with **Unload**. **Installed** lists every model with **Chat**, **Load**, **Details** and **Delete**.
The **gear** opens the settings, with tabs of their own:

* **Engine**: **Start**, **Stop** and **Restart**; **Install or update** with the **GPU backends to keep** (NVIDIA CUDA, Vulkan for Intel and AMD, AMD ROCm as a separate 1 GB download) and the **Version**; **Remove the engine**, which keeps your models and chats. **Settings** holds the **Compute backend**, **Context length**, **Keep models loaded for**, the **Models folder** and more; **Save and restart** applies them.
* **Acceleration**: every graphics card and what it still needs, with buttons to fix it.
* **Providers**: online services, each with your own API key: OpenAI, Anthropic and Google Gemini, and Azure OpenAI, Mistral, Groq, OpenRouter, xAI, DeepSeek, Together, Fireworks, Perplexity, Cerebras, Cohere and Hugging Face. **Test connection** lists the models your key can use. **Custom endpoints** connects anything else, such as LM Studio or Ollama on another computer.
* **API**: the **Universal API** (see below).
* **Log**: the engine's own output. It says why a model failed to load or a card was skipped.

**Web search**, the search engine the chat's globe button uses, is set up from that globe button: **Built-in SearXNG**, your own SearXNG, or the Brave Search API with your key.

## Connecting devices and apps

* **The Ignis app**: on a computer (Windows, macOS, Linux), the Ignis app has an **AI** tab with the same chat and conversations, for accounts with the System permission.
* **Other apps** (Open WebUI, Home Assistant, code editors, scripts) use every model here through the **Universal API**, without ever holding a provider's key. Switch it on under the gear, on **API**, and create a token under **Access tokens**. An OpenAI app gets the `/v1` address, for example `http://192.168.1.10:11480/v1`, as its base URL and the token as its API key; an Ollama app gets the Ollama address shown there. **Using it** shows ready-made examples.
* Models are named like `local/llama3.2:3b` or `anthropic/…`. **Can use** limits a token to **Everything** or **Only these** providers, and **Delete** locks that app out at once.
* The API listens on port 11480. Without **Reachable from the network**, only programs on Ignis itself can reach it. This is set here, not with the adapter chips of the firewall.

> [!WARNING]
> A token is shown once: copy it then. The API speaks plain HTTP, and anyone with a token can use it and spend your providers' credit. Keep it on a network you trust, open port 11480 in the firewall only from where it is used, and give each app its own token.

## Good to know

* A model needs about its file size in memory, plus some for its context. With a graphics card, pick one that fits its memory: what does not fit runs on the CPU, slower.
* On a CPU, models with 1 to 4 billion parameters answer at a readable pace; 7 to 8 billion are slow but usable on a recent CPU.
* A local model's first answer includes loading it into memory, which can take a while from a hard disk.
* What you send an online provider is covered by its terms and billed to your account with it.
* With web search on, what you type goes to the search engine, also when the chat uses a local model.
* A graphics card given to a virtual machine (passthrough) cannot be used by AI at the same time.
* With AI installed, the firewall's **Unusual traffic** check (**Network & Firewall › Firewall › Protection**) can explain what it finds with a local model, and offers to download the small one made for it (gemma3:4b, about 3 GB, no graphics card needed).
* Integrated graphics are left out by **Automatic**, because on many CPUs they are slower than the CPU. To try them, choose Vulkan as the **Compute backend**.
* A conversation with a local model never leaves your Ignis. Every account allowed to open the page sees the same conversations, from any browser. Provider keys are never sent back to the browser.
* Updates keep everything. Uninstalling AI removes the engine, SearXNG, the conversations, the provider keys, the API tokens and the settings. Only the models are kept, so installing AI again finds them.

[All apps](README.md) · [Extensions page](../apps.md)
