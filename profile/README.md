# NovaStackAI

> **One API Key. 50+ Models. OpenAI Compatible.**

[NovaPAI](https://novapai.ai) is an OpenAI-compatible API gateway that gives developers access to **DeepSeek V4 Pro**, GPT-4, Claude, Gemini, and 50+ top-tier LLMs through the standard OpenAI SDK. Change one line of code — switch to any model.

---

### SDK Examples — 10 Languages

Get started with NovaPAI in your favorite language in under 3 lines of code:

| Language | Repo | Install |
|----------|------|---------|
| Python | [novapai-python](https://github.com/NovaStackAI/novapai-python) | `pip install openai` |
| JavaScript | [novapai-javascript](https://github.com/NovaStackAI/novapai-javascript) | `npm install openai` |
| TypeScript | [novapai-typescript](https://github.com/NovaStackAI/novapai-typescript) | `npm install openai` |
| Go | [novapai-go](https://github.com/NovaStackAI/novapai-go) | `go get github.com/sashabaranov/go-openai` |
| Rust | [novapai-rust](https://github.com/NovaStackAI/novapai-rust) | `cargo add async-openai` |
| Java | [novapai-java](https://github.com/NovaStackAI/novapai-java) | Maven `openai-java` |
| C# | [novapai-csharp](https://github.com/NovaStackAI/novapai-csharp) | `dotnet add package OpenAI` |
| PHP | [novapai-php](https://github.com/NovaStackAI/novapai-php) | `composer require openai-php/client` |
| Ruby | [novapai-ruby](https://github.com/NovaStackAI/novapai-ruby) | `gem install ruby-openai` |
| cURL | [novapai-curl](https://github.com/NovaStackAI/novapai-curl) | No dependencies! |

### Why NovaPAI?

- **OpenAI-Compatible** — Use any OpenAI SDK. Just change `base_url`
- **50+ Models** — DeepSeek V4 Pro, GPT-4, Claude, Gemini and more
- **One API Key** — Access all models with a single account
- **No Vendor Lock-in** — Switch models with one line change
- **Free Tier** — Start building with free credits

### Quick Start

```python
# That's it — standard OpenAI SDK, different base_url
from openai import OpenAI

client = OpenAI(
    api_key="your-novapai-key",
    base_url="https://api.novapai.ai/router/v1"
)

response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

---

**[Get Started at novapai.ai](https://novapai.ai)** · [API Docs](https://novapai.ai/docs) · [All Repos](https://github.com/orgs/NovaStackAI/repositories)
