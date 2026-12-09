<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img alt="Melara" src="./assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <strong>English</strong> | <a href="https://github.com/melaralabs/.github/blob/main/profile/README.ru.md">Русский</a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.npmjs.com/org/melara">npm</a> &nbsp;
  <a href="https://pypi.org/project/melara/">PyPI</a> &nbsp;
  <a href="https://pkg.go.dev/github.com/melaralabs/melara-go">pkg.go.dev</a>
</p>

<p align="center">
  <a href="https://github.com/melaralabs/melara-code"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-cli-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/card-cli-light.svg"><img alt="Melara CLI and Desktop" src="./assets/card-cli-light.svg" width="57%"></picture></a>&nbsp;<a href="https://github.com/melaralabs?q=melara-"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-sdks-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/card-sdks-light.svg"><img alt="Official SDKs" src="./assets/card-sdks-light.svg" width="41%"></picture></a>
</p>

## Repositories

| Repository | What it is | Install |
| --- | --- | --- |
| [melara-code](https://github.com/melaralabs/melara-code) | Installer for Melara CLI and Melara Desktop | `npx @melara/code` |
| [melara-typescript](https://github.com/melaralabs/melara-typescript) | TypeScript SDK | `npm i @melara/sdk` |
| [melara-python](https://github.com/melaralabs/melara-python) | Python SDK | `pip install melara` |
| [melara-go](https://github.com/melaralabs/melara-go) | Go SDK | `go get github.com/melaralabs/melara-go` |
| [melara-ai-sdk-provider](https://github.com/melaralabs/melara-ai-sdk-provider) | Provider for the AI SDK | `npm i @melara/ai-sdk-provider` |
| [melara-auth](https://github.com/melaralabs/melara-auth) | Sign in with Melara | `npm i @melara/auth` |

<details>
<summary>Quick example (TypeScript &amp; Python)</summary>

```ts
import { Melara } from '@melara/sdk';

const client = new Melara();
const run = client.callModel({ model: 'your-model-id', input: 'Hello' });
console.log(await run.getText());
```

```python
from melara import Melara

with Melara() as client:
    res = client.chat.send(
        model="your-model-id",
        messages=[{"role": "user", "content": "Hello"}],
    )
    print(res.choices[0].message.content)
```

</details>
