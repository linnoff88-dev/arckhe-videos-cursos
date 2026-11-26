ï»¿# ê°Å¸Å½Â¬ videos-cursos-inema

Skill + motor que transforma um **curso INEMA** (site estêÂ¡tico, ex.: [FEP](https://inematds.github.io/FEP)) numa **sêÂ©rie de vêÂ­deos narrados e animados** ê¢â¬â HTML ê¢â â MP4 via [HyperFrames](https://hyperframes.heygen.com), no padrêÂ£o visual **dark premium êÂ¢mbar** do INEMA, com narraêÂ§êÂ£o por voz clonada local e CTA pra **[INEMA.CLUB](https://inema.club)**.

> **PêÂ¡gina / guia de uso:** https://inematds.github.io/videos-cursos-inema/

---

## O que ele faz

VocêÂª aponta pra um curso INEMA e ele gera vêÂ­deos em **3 nêÂ­veis selecionêÂ¡veis**:

| Parte | O que êÂ© | DuraêÂ§êÂ£o | Voz |
|-------|---------|---------|-----|
| **1 êÂ· Landing** | 1 vêÂ­deo de visêÂ£o geral (a landing + as trilhas: o que êÂ©, nêÂºmeros, as N trilhas) | ~45ê¢â¬â60s | `rachel` |
| **2 êÂ· Trilhas** | 1 vêÂ­deo por trilha (mêÂ³dulos + têÂ³picos de cada um); opcional 1 intro por mêÂ³dulo | ~30ê¢â¬â90s | `rachel` |
| **3 êÂ· ConteêÂºdo completo** | **1 vêÂ­deo profundo por MêâDULO** ê¢â¬â aula completa que percorre os ~6 têÂ³picos, bem ilustrada com SVG | ~3ê¢â¬â4 min | `bella` |

> ê¢Å¡Â ê¯Â¸Â A aula profunda êÂ© **por mêÂ³dulo, nêÂ£o por têÂ³pico**. Um curso com 6 trilhas êâ 6 mêÂ³dulos = **36 vêÂ­deos** profundos (nêÂ£o 216).

## Por que assim

- **Timing êÂ© fonte êÂºnica.** O `build.mjs` lêÂª a duraêÂ§êÂ£o **real** de cada WAV de narraêÂ§êÂ£o ê¢â â êÂ¡udio, animaêÂ§êÂ£o e legenda saem sempre sincronizados.
- **Trocar a voz = trocar sêÂ³ o TTS.** Build, render, captions e CTA ficam idêÂªnticos.
- **DeterminêÂ­stico e local.** Fontes locais (`@font-face`, sem CDN), narraêÂ§êÂ£o local (inemavox), sem `Date.now()`/`Math.random()`/rede no render.

---

## Estrutura do repo

Este repo guarda **a skill completa** e a **pêÂ¡gina-guia** ê¢â¬â nada mais:

```
README.md                       # este arquivo
docs/index.html                 # landing + guia de uso (GitHub Pages)
skills/videos-cursos-inema/     # A SKILL COMPLETA (instalêÂ¡vel) + projeto rodêÂ¡vel
  ê¢âÅê¢ââ¬ SKILL.md                   # instruêÂ§êÂµes da skill (Claude Code)
  ê¢âÅê¢ââ¬ engine.mjs                 # motor: tipos de cena + renderHTML()
  ê¢âÅê¢ââ¬ build.mjs êÂ· write-txt.mjs êÂ· tts-inemavox.mjs êÂ· fetch-fonts.mjs êÂ· voice-sample.mjs
  ê¢âÅê¢ââ¬ specs.mjs êÂ· specs-deep.mjs êÂ· render-all.sh   # specs de exemplo (curso FEP)
  ê¢âÅê¢ââ¬ package.json êÂ· hyperframes.json êÂ· meta.json êÂ· index.html   # config HyperFrames
  ê¢âÅê¢ââ¬ assets/   (spec-template.mjs, fonts/, deep-t*.mjs, txt/, audio/)
  ê¢ââê¢ââ¬ references/   (extraêÂ§êÂ£o de conteêÂºdo, ilustraêÂ§êÂµes SVG, vozes, formato)
```

---

## Instalar a skill (Claude Code)

```bash
cp -r skills/videos-cursos-inema ~/.claude/skills/
# reinicie a sessêÂ£o do agente; depois invoque com /videos-cursos-inema
```

A skill ensina o agente a extrair o conteêÂºdo do curso, escrever os specs e rodar o pipeline. Detalhes em
[`skills/videos-cursos-inema/SKILL.md`](skills/videos-cursos-inema/SKILL.md).

---

## Como usar (pipeline por vêÂ­deo)

Tudo roda **dentro de `skills/videos-cursos-inema/`**. Cada vêÂ­deo êÂ© uma entrada no objeto `VIDEOS`
(em `specs.mjs` para as Partes 1ê¢â¬â2, `specs-deep.mjs` para a Parte 3). O id comeêÂ§a sempre pelo slug do
curso (ex.: `fep-00-overview`, `fep-deep-t1-m1`).

```bash
cd skills/videos-cursos-inema

# uma vez por projeto: fontes locais
node fetch-fonts.mjs

# por vêÂ­deo, na ordem:
node write-txt.mjs <id>            # narraêÂ§êÂµes do spec -> assets/txt/<id>-sN.txt
node tts-inemavox.mjs <id> bella   # gera os WAVs (voz bella; use rachel p/ Partes 1-2)
node build.mjs <id>                # lêÂª duraêÂ§êÂµes reais e escreve index.html (16:9)
#   9:16 (Shorts/Reels):  node build.mjs <id> --vertical
npx hyperframes lint               # tem que dar 0 erros
npx hyperframes render --quality high --output renders/<id>.mp4
```

> **Onde tudo mora ê¢â¬â default `~/projetos/output/<curso>-videos/`.** O projeto inteiro do curso (specs,
> `assets/`, `frames/`, `index.html` e os MP4 em `renders/`) fica nessa pasta êÂºnica dentro de `output/`,
> salvo vocêÂª definir outro lugar ê¢â¬â cada curso todo num lugar sêÂ³, fêÂ¡cil de achar.

### PrêÂ©-requisitos

- **Node.js 18+** (fetch nativo, ESM) e **FFmpeg** (`ffmpeg` + `ffprobe`) no PATH.
- **HyperFrames CLI** via `npx hyperframes@0.6.91 ê¢â¬Â¦` (fixado no `package.json`).
- **Daemon de voz inemavox / Chatterbox-VC** em `http://127.0.0.1:7860` (vozes `bella` / `rachel`).
  Override com `INEMAVOX_TTS_URL`. Alternativas (Kokoro grêÂ¡tis, ElevenLabs) em `references/vozes.md`.

### Tipos de cena (em `engine.mjs`)

`title` êÂ· `topic` êÂ· `lead` êÂ· `bullets` êÂ· `cards` êÂ· `steps` êÂ· `term` êÂ· `compare` êÂ· `illus` (SVG) êÂ· `cta`

A **êÂºltima cena êÂ© sempre `cta`** (INEMA.CLUB). Na Parte 3, invista nas cenas `illus` (SVG) ê¢â¬â êÂ© a alma da
aula profunda (ver `references/ilustracoes-svg.md`). Copie `assets/spec-template.mjs` como base.

---

## Estilo (house style INEMA)

Dark premium: fundo `#0D1321`, painel `#1D2D44`, borda `#3E5C76`, texto `#F0EBD8`, secundêÂ¡rio `#748CAB`, **accent êÂ¢mbar `#FFC300`**, cêÂ³digo `#2EC4B6`. Fontes locais **Sora** (têÂ­tulos), **Inter** (corpo), **JetBrains Mono** (cêÂ³digo). **CTA** (sempre a êÂºltima cena): `CONTINUA EM` + **INEMA.CLUB** + `ê°Å¸ÅÂ inema.club`.

---

Feito para o ecossistema **[INEMA.CLUB](https://inema.club)**.

---

Projeto  - ARCKHÉe