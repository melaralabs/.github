<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-ru-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-ru-light.svg">
    <img alt="Melara" src="./assets/hero-ru-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/melaralabs">English</a> | <strong>Русский</strong>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.npmjs.com/org/melara">npm</a> &nbsp;
  <a href="https://pypi.org/project/melara/">PyPI</a> &nbsp;
  <a href="https://pkg.go.dev/github.com/melaralabs/melara-go">pkg.go.dev</a>
</p>

<p align="center">
  <a href="https://github.com/melaralabs/melara-code"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-cli-ru-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/card-cli-ru-light.svg"><img alt="Melara CLI и Desktop" src="./assets/card-cli-ru-light.svg" width="57%"></picture></a>&nbsp;<a href="https://github.com/melaralabs?q=melara-"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-sdks-ru-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/card-sdks-ru-light.svg"><img alt="Официальные SDK" src="./assets/card-sdks-ru-light.svg" width="41%"></picture></a>
</p>

## Репозитории

| Репозиторий | Что внутри | Установка |
| --- | --- | --- |
| [melara-code](https://github.com/melaralabs/melara-code) | Установщик Melara CLI и Melara Desktop | `npx @melara/code` |
| [melara-typescript](https://github.com/melaralabs/melara-typescript) | TypeScript SDK | `npm i @melara/sdk` |
| [melara-python](https://github.com/melaralabs/melara-python) | Python SDK | `pip install melara` |
| [melara-go](https://github.com/melaralabs/melara-go) | Go SDK | `go get github.com/melaralabs/melara-go` |
| [melara-ai-sdk-provider](https://github.com/melaralabs/melara-ai-sdk-provider) | Провайдер для AI SDK | `npm i @melara/ai-sdk-provider` |
| [melara-auth](https://github.com/melaralabs/melara-auth) | Вход через Melara | `npm i @melara/auth` |

<details>
<summary>Пример кода (TypeScript и Python)</summary>

```ts
import { Melara } from '@melara/sdk';

const client = new Melara();
const run = client.callModel({ model: 'your-model-id', input: 'Привет' });
console.log(await run.getText());
```

```python
from melara import Melara

with Melara() as client:
    res = client.chat.send(
        model="your-model-id",
        messages=[{"role": "user", "content": "Привет"}],
    )
    print(res.choices[0].message.content)
```

</details>
