# AI Agent for Moodle™

[![MDL Shield](https://img.shields.io/endpoint?url=https%3A%2F%2Fmdlshield.com%2Fapi%2Fbadge%2Fpublisher%2Flmscloud%2Ftool_aiagent)](https://mdlshield.com/reviews/publisher/lmscloud/tool_aiagent)

**Describe the task in plain words. The agent does it in your Moodle site.**

A chat assistant that does the work inside Moodle, not just answers questions: it calls Moodle's own functions as
the user who asks, with that user's permissions, and you approve each action.

For Moodle 4.5 to 5.3. Works with the AI provider you already have. Built by [LMSCloud](https://lmscloud.io).

[Product page](https://lmscloud.io/products/ai-agent) · [**Try the live demo**](https://demo.lmscloud.io/) · [Changelog](CHANGELOG.md) · [Issues](https://github.com/lmscloud-io/moodle-tool_aiagent-docs/issues)

> **Issue tracker, changelog, language packs and screenshots for AI Agent for Moodle (`tool_aiagent`).**
> This repository carries no plugin source code; the plugin is distributed separately. Please use the
> issues here to report bugs and request features. The plugin's language packs are in [`lang/`](lang)
> and a screenshot of every screen in every language is in [`screenshots/`](screenshots), both
> refreshed at each release; translation fixes are welcome as pull requests.

## See it work

<a href="https://www.youtube.com/playlist?list=PLK0o1EnryDfY"><img src="https://lmscloud.io/images/aiagent/playlists/en.png" alt="AI agent for Moodle: watch the videos in English" width="600"></a>

Also in:
<a href="https://www.youtube.com/playlist?list=PLUKvCPDVXOxg"><img src="https://lmscloud.io/images/aiagent/playlists/flags/es.svg" alt="" width="20"> Español</a> ·
<a href="https://www.youtube.com/playlist?list=PLEdJsPrvPYHw"><img src="https://lmscloud.io/images/aiagent/playlists/flags/dk.svg" alt="" width="20"> Dansk</a> ·
<a href="https://www.youtube.com/playlist?list=PLJYQ8D7j_fyw"><img src="https://lmscloud.io/images/aiagent/playlists/flags/fr.svg" alt="" width="20"> Français</a> ·
<a href="https://www.youtube.com/playlist?list=PLVxd9fwxT7mA"><img src="https://lmscloud.io/images/aiagent/playlists/flags/de.svg" alt="" width="20"> Deutsch</a> ·
<a href="https://www.youtube.com/playlist?list=PLB_VigAs98hE"><img src="https://lmscloud.io/images/aiagent/playlists/flags/globe.svg" alt="" width="15"> العربية</a> ·
<a href="https://www.youtube.com/playlist?list=PLF3JtkFxpYNE"><img src="https://lmscloud.io/images/aiagent/playlists/flags/br.svg" alt="" width="20"> Português (Brasil)</a> ·
<a href="https://www.youtube.com/playlist?list=PLRA6I9ijdNlk"><img src="https://lmscloud.io/images/aiagent/playlists/flags/jp.svg" alt="" width="20"> 日本語</a> ·
<a href="https://www.youtube.com/playlist?list=PLFxjw3aBF0Vg"><img src="https://lmscloud.io/images/aiagent/playlists/flags/nl.svg" alt="" width="20"> Nederlands</a> ·
<a href="https://www.youtube.com/playlist?list=PLS5FzSpIPDdA"><img src="https://lmscloud.io/images/aiagent/playlists/flags/it.svg" alt="" width="20"> Italiano</a> ·
<a href="https://www.youtube.com/playlist?list=PLcz_84gKVEyA"><img src="https://lmscloud.io/images/aiagent/playlists/flags/fi.svg" alt="" width="20"> Suomi</a> ·
<a href="https://www.youtube.com/playlist?list=PLTwhWp1QObcM"><img src="https://lmscloud.io/images/aiagent/playlists/flags/il.svg" alt="" width="20"> עברית</a> ·
<a href="https://www.youtube.com/playlist?list=PLAyg_fP07Ybs"><img src="https://lmscloud.io/images/aiagent/playlists/flags/gr.svg" alt="" width="20"> Ελληνικά</a>

## Installation

1. Install the plugin to `public/admin/tool/aiagent`.
2. Configure at least one AI provider in *Site administration > AI*. The AI agent uses the configuration for the "Generate text" action.
3. Visit *Site administration > Plugins > AI Agent settings* and enter your license key.
4. Visit *Site administration > AI > AI Agent configuration* and review skills, button placements, and enable functions.
5. Grant the `tool/aiagent:usechat` capability to the desired roles.
6. Set *Site administration > Server > System paths > Path to PHP CLI*. Chats then run in a background process on the server: they keep going when the user moves to another page or closes the tab, function chains run faster, and **Stop** can interrupt a function while it runs. Without it (or on Windows, or with `proc_open` disabled), chats run inside the browser's request, and the AI agent settings page says so. The AI agent's own settings, under *Background chats*, can switch this off or name a different PHP CLI binary for it.
7. Open the chat with the **AI agent** button in the bottom right corner of any page (bottom left in right-to-left languages) and start asking! It comes from the default placement, which you can change in *AI Agent configuration*, for example to show the chat in the user menu instead.

Without the Path to PHP CLI, the agent's longer tasks run for several minutes inside one request. If
a reverse proxy, load balancer or application gateway sits in front of Moodle, allow requests to
`admin/tool/aiagent/ajax.php` to run for at least 10 minutes (600 seconds). The chat survives a
shorter timeout, but the reply then arrives through the page's live updates instead of the request
itself.

The chat does not show the agent searching its own catalogue of functions. To see those calls, for
example while tuning skills, add this line to `config.php`:

```php
$CFG->forced_plugin_settings['tool_aiagent']['show_search_tools_calls'] = 1;
```

## AI providers

Moodle core's AI subsystem is single-shot (no multi-turn conversation, tool calling, or file delivery), so the agent plugin needs a per-provider adapter for each AI provider. New providers won't work with the agent until that adapter is added, even if they already work elsewhere in Moodle.

Currently supported:

- **OpenAI**: `aiprovider_openai`, standard plugin in Moodle 4.5+.
- **Azure AI**: `aiprovider_azureai`, standard plugin in Moodle 4.5+.
- **Google Gemini**: `aiprovider_gemini`, standard plugin in Moodle 5.2+. On earlier versions (Moodle 4.5+), install the third-party [`aiprovider_gemini`](https://moodle.org/plugins/aiprovider_gemini).
- **Claude / Anthropic**: `aiprovider_anthropic`, standard plugin in Moodle 5.3+. On earlier versions, install the third-party [`aiprovider_anthropic`](https://moodle.org/plugins/aiprovider_anthropic) (Moodle 4.5+) or [`aiprovider_claude`](https://moodle.org/plugins/aiprovider_claude) (Moodle 5.0+).
- **OpenAI-compatible** endpoints: Ollama, DeepSeek, Groq, Open WebUI, etc. These haven't been explicitly tested but may work, except the ones listed below.
- **Amazon Bedrock**: OpenAI models through the OpenAI provider, see the table below. The AWS Bedrock provider plugin (`aiprovider_awsbedrock`) is not supported yet.

We recommend using modern models. Older models may not be capable enough to cope with Moodle's complexity and the large number of available tools. The set of available features also depends on the chosen model, for example, file handling, web search, and similar capabilities may or may not be supported. Review the *AI agent settings* before you start working.

AI file reading (for example, summarising a PDF) works on Claude models, OpenAI models via the Responses API, Gemini models (uploaded on demand to the Files API and reused across the conversation), on the Kimi (Moonshot) and Mistral APIs, and on OpenAI models on Amazon Bedrock. With any model, files attached to the chat can be passed through to Moodle web service functions, for example to set a user picture or attach a file to a forum post.

### Tested OpenAI-compatible endpoints

These services have been tested with the agent, including reading files. Use them with the OpenAI provider: in its "Generate text" action, set the endpoint to the URL below and the model to one the service offers.

| Service | Endpoint | Files the AI can read |
|---|---|---|
| **Mistral** | `https://api.mistral.ai/v1/chat/completions` or `https://api.eu.mistral.ai/v1/chat/completions` | PDF, Word (.docx), PowerPoint (.pptx), Excel (.xlsx), PNG, JPEG, GIF, WebP and text files. Images need a model with vision. |
| **Kimi** (Moonshot) | `https://api.moonshot.ai/v1/chat/completions` | Documents such as PDF and Office files (Moonshot extracts the text), images, and text files. |
| **Amazon Bedrock** (OpenAI models) | `https://bedrock-runtime.<region>.amazonaws.com/openai/v1/chat/completions`. The API key is a Bedrock API key, and the model is a Bedrock model id such as `global.openai.gpt-6-luna`. | PDF, Word (.docx), Excel (.xlsx), PNG, JPEG, GIF, WebP and text files. gpt-oss models read text files only. |

Mistral keeps no files: a file the AI has read is sent with every request of the chat. Amazon Bedrock keeps no files either: a file is sent with the request, once on the Responses API and with every request on Chat Completions. On the Responses API, Bedrock stores the chat's responses for 30 days in the Region that served them; the agent deletes them when the chat is deleted. Moonshot keeps no documents either: it extracts their text and the file is deleted straight away. Images read on Kimi stay in Moonshot's file storage until the chat is deleted, by the user or automatically after the chat retention period. Mistral does not commit to where requests to its global endpoint are processed, so sites that need processing in the EU should use the EU endpoint.

## What the plugin sends to LMSCloud

The plugin connects to `https://api.aiagent.lmscloud.io` only for the license and for feedback. Chats,
course content and user data are never sent to LMSCloud: chats go from your Moodle server directly to
the AI provider you configured.

- **Activation**, when an admin enters the license key: the license key, the site URL, the Moodle
  version and the plugin version.
- **License check**, once a day at a random time, when an admin rechecks the license, and when the
  plugin's materials are missing: the site's API key, the site URL, the Moodle version and the plugin
  version. The answer includes a short-lived link from which the plugin downloads its materials
  (skills, instructions and function descriptions).
- **Deactivation**, when an admin deactivates the license: the site's API key.
- **Feedback**, only when a user submits the feedback form: the rating, the selected categories, the
  user's comment and a transcript of the rated exchange. The transcript has the user's question, the
  assistant's replies and the names of the functions it called, without their arguments or results.
  Email addresses are masked, and the user sees the transcript and can edit it before sending. The
  submission also includes the Moodle and plugin versions, the language, the AI provider and model,
  and a random site identifier that is not linked to the site URL or the license. You can turn
  feedback off with the *Allow feedback* setting.

The [Privacy Policy](https://lmscloud.io/products/ai-agent/privacy) says how LMSCloud handles this data.

## For plugin developers

If you are developing a Moodle plugin that exposes web service functions and want them to work well with the AI agent, read [AIAGENT_WS_GUIDE.md](AIAGENT_WS_GUIDE.md), a short guide on function design, parameter descriptions, and metadata conventions that LLMs handle well.

## License

Proprietary and commercial. Copyright (C) LMSCloud Limited. All rights reserved.

This plugin is licensed, not sold, under the LMSCloud Commercial License. See the
[LICENSE](LICENSE) file for the full terms; the current version is published at
https://lmscloud.io/products/ai-agent/license. Your use is also governed by the
[Terms of Service](https://lmscloud.io/products/ai-agent/tos). Unauthorised redistribution or resale is
prohibited.

The word Moodle and associated Moodle logos are trademarks or registered trademarks of Moodle Pty Ltd or its related
affiliates.
