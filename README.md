# Token Visualizer: See what every token costs you.

English | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

**A prompt is a recurring bill. *Edit it like one.*** Prompts grow one helpful sentence at a time, and every one is billed on every call. Token Visualizer counts with OpenAI's real tokenizers, shows which lines cost the most, applies fixes and measures what they saved, and fails CI when a prompt goes over budget.

| **14 → 8** | **70 → 61** | **Real** | **11** |
|---|---|---|---|
| [tokens on the demo sentence, measured, not estimated](https://github.com/Mattbusel/Token-Visualizer) | [tokens on a real support prompt](https://github.com/Mattbusel/Token-Visualizer) | [OpenAI tokenizers, not a character estimate](https://github.com/Mattbusel/Token-Visualizer) | [GitHub stars](https://github.com/Mattbusel/Token-Visualizer/stargazers) |

```sh
pipx install git+https://github.com/Mattbusel/Token-Visualizer.git
```

[Browser version](https://gpt-token-counter.vercel.app) · [Windows .exe](https://gitlab.com/mattbusel/Token-Visualizer/-/releases/permalink/latest/downloads/token-visualizer-windows-x86_64.exe)

**Already done.**

- **Cut a support prompt from 70 to 61 tokens.** With measured savings for each fix.
- **Real tokenizers.** Counts come from OpenAI's tokenizers, not a rule of thumb.
- **Prompt budgets in CI.** A prompt that grows past its budget fails the build.

**Where this goes.**

- **Prompt cost as a code-review signal.** Built so a pull request shows what a prompt change will cost at scale.

Project site: https://mattbusel.github.io/Token-Visualizer/

## Install

```sh
pipx install git+https://gitlab.com/mattbusel/Token-Visualizer.git
```

## Use

```console
$ echo "In order to help you, due to the fact that you asked." | token-visualizer
  Total tokens: 14
  ...
  Applying the phrase and whitespace fixes: 14 → 8 tokens (-6, 43%)
```

[Windows .exe](https://gitlab.com/mattbusel/Token-Visualizer/-/releases/permalink/latest/downloads/token-visualizer-windows-x86_64.exe) · [Browser version](https://gpt-token-counter.vercel.app) · [Project site](https://token-visualizer-app.vercel.app/) · [Reference](docs/REFERENCE.md)

More: [docs/DETAILS.md](docs/DETAILS.md)

License: MIT