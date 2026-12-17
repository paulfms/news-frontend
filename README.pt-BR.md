# Tech News

[English](./README.md) · **Português** · [Demonstração](https://paulfms.github.io/projeto-news-frontend/)

## Sobre

Portal de notícias de tecnologia com manchete principal, destaques secundários e seções por tema. As chamadas e imagens fazem parte da página estática.

## Capturas em diferentes dispositivos

![Tech News · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Celular |
| --- | --- |
| ![Tech News · Tablet](./docs/screenshots/tablet.jpg) | ![Tech News · Celular](./docs/screenshots/mobile.jpg) |

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`index.html`](./index.html) | As seções organizam a hierarquia editorial e associam manchetes a imagens. |
| [`styles/sections.css`](./styles/sections.css) | CSS Grid define a posição e as proporções dos cartões de notícias. |

[Notas e agradecimentos originais do projeto](https://github.com/paulfms/projeto-news-frontend/blob/864c0d372fc204e04f8ef20c2f53a2aeecf07480/README.md)

## Como testar localmente

Na raiz do repositório, sirva os arquivos com Python 3 e abra <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Compare a manchete principal, as notícias secundárias e as seções por tema com as três capturas acima.
