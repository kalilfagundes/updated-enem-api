<p align="center">
  <a href="https://enem.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./docs/assets/light.svg">
      <img alt="API ENEM" src="./docs/assets/dark.svg" height="84">
    </picture>
  </a>
  <h3 align="center">API ENEM</h3>
  <p align="center">API pública para consulta de provas e questões do ENEM</p>
  <p align="center">
    <a href="https://api.enem.dev/v1" target="_blank"><img src="https://img.shields.io/website?label=API%20Status&style=flat-square&up_color=07c983&colorA=000000&url=https%3A%2F%2Fapi.enem.dev%2Fv1" /></a>
    <img src="https://img.shields.io/github/languages/code-size/yunger7/enem-api?colorA=000000&colorB=07c983&label=Code%20size&logo=github&logoColor=ffffff&style=flat-square" />
    <img src="https://img.shields.io/github/languages/top/yunger7/enem-api?colorA=000000&colorB=07c983&label=TypeScript&logo=typescript&logoColor=ffffff&style=flat-square" />
    <img src="https://img.shields.io/github/license/yunger7/enem-api?colorA=000000&colorB=07c983&label=License&logo=github&logoColor=ffffff&style=flat-square" />
  </p>
</p>

## Sobre
Este projeto é uma API pública e open-source, criado para facilitar o acesso aos dados de provas e questões do Exame Nacional do Ensino Médio (ENEM) de forma programática. Acesse [enem.dev](https://enem.dev) para mais informações.

Caso tenha interesse em saber mais sobre a origem e processo de criação desse projeto, confira [esse artigo no TabNews](https://www.tabnews.com.br/yunger/criando-uma-api-open-source-para-questoes-do-enem).

## O que esta versão tem de diferente

Esta é a versão mais atualizada do dataset. A `main` deste repositório reúne tudo o que foi feito nas cópias abaixo, inclusive correções que ainda não entraram nelas:

```
yunger7/enem-api               projeto original (Luís Galete)
└── migueldsants/updated-enem-api   provas novas e correções (Miguel dos Santos Miranda)
    └── kalilfagundes/updated-enem-api   este repositório: tudo acima + o que está pendente
```

| | Original (yunger7) | Esta versão |
|---|---|---|
| Provas | 15 (ENEM 2009 a 2023) | 50 (ENEM 1998 a 2025, reaplicações/PPL, aplicações digitais, 2ª e 3ª aplicações e Belém 2025) |
| Questões (`details.json`) | 2.757 | 7.791 |
| Gabarito | extraído do PDF, com erros | conferido com os gabaritos e microdados oficiais do INEP |

### Quem fez o quê

**Luís Galete ([yunger7](https://github.com/yunger7)):** criou a API, o site [enem.dev](https://enem.dev), a documentação e o dataset do ENEM de 2009 a 2023.

**Miguel dos Santos Miranda ([migueldsants](https://github.com/migueldsants)):**
- [PR 1](https://github.com/migueldsants/updated-enem-api/pull/1): ENEM 2024 e 2025 e as reaplicações de 2017 a 2025, com o parâmetro `application` (`regular` ou `reaplicacao`) nas rotas de provas e questões.
- [PR 2](https://github.com/migueldsants/updated-enem-api/pull/2): refez a partir do caderno oficial as questões que a extração do PDF quebrou (cerca de 700 com alternativas vazias, enunciados ilegíveis, fórmulas soltas, gabaritos de espanhol copiados do inglês e 9 questões que faltavam).
- [PR 3](https://github.com/migueldsants/updated-enem-api/pull/3): 11 provas que não existiam (reaplicações/PPL de 2012 a 2016, 3ª aplicação 2014, 2ª aplicação 2016, ENEM Digital 2020 a 2022 e aplicação de Belém 2025), com 2.007 questões.
- [PR 4](https://github.com/migueldsants/updated-enem-api/pull/4): ENEM de 1998 a 2008 e PPL de 2010 e 2011, com o gabarito oficial tirado dos microdados do INEP (983 questões).
- Commit `9b72a7b` (correção de gabaritos de espanhol e das retificações do INEP): **só está aqui.** Ele ficou fora do PR 1 e não chegou ao repositório de Miguel.

**Kalil Fagundes ([kalilfagundes](https://github.com/kalilfagundes)):**
- [PR 5](https://github.com/migueldsants/updated-enem-api/pull/5) (aberto no repositório de Miguel, **já incluído aqui**): 47 questões da aplicação regular de 2024 conferidas com o caderno azul do INEP. Alternativas em imagem trocadas ou cortadas (127, 121, 148, 159, 166, 175, 180), tabelas que vinham como texto solto, frações e fórmulas quebradas e expoentes e índices achatados (`Mg²⁺`, `Ca(OH)₂`).
- Junção das correções pendentes na `main` deste repositório.

### O que só existe aqui

Comparado com [migueldsants/updated-enem-api](https://github.com/migueldsants/updated-enem-api):

1. **As 47 questões de 2024 corrigidas** (PR 5). Nenhum gabarito muda; mudam imagens, tabelas e texto.
2. **11 gabaritos corrigidos e 1 marcação corrigida** que lá continuam errados:
   - reaplicação 2017, questões 1 a 5 de espanhol: estavam com o gabarito do inglês. Agora são E, B, B, D e C.
   - reaplicação 2018, questões 1 a 5 de espanhol: mesmo problema. Agora são C, A, E, C e E.
   - reaplicação 2018, questão 80: gabarito retificado pelo INEP (`*C`), que a extração não lia. Estava A.
   - reaplicação 2018, questão 49: a letra (A) já estava certa, mas nenhuma alternativa vinha com `isCorrect: true`.

### Como usar

Os dados ficam em `public/<prova>/details.json` (a prova) e `public/<prova>/questions/<número>/details.json` (cada questão). A língua estrangeira usa `<número>-ingles` e `<número>-espanhol`. A API em `api.enem.dev` é do projeto original e **não** tem estas atualizações. Para usar esta versão, clone o repositório e rode a API localmente ou leia os arquivos de `public/` direto.

## Documentação
Para mais detalhes de como utilizar a API, limites, erros e endpoints disponíveis, consulte a [documentação](https://docs.enem.dev).

## Tech stack
- [Next.js](https://nextjs.org)
- [Mintlify](https://mintlify.com)
- [Tailwind](https://tailwindcss.com)
- [Neon](https://neon.tech)

## Licença
Licenciado sob a licença GNU GPL-2.0. Veja o arquivo `LICENSE` para mais detalhes.

<hr /><br />

<p align="center">Criado com 💚 por <a href="https://github.com/yunger7">yunger</a></p>
