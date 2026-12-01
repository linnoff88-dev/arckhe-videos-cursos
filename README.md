[![arckhe-videos-cursos-inema — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-videos-cursos-inema/)

# 🎬 videos-cursos-arckhe

Skill + motor que transforma um **curso ARCKHÉ AI** (site estático, ex.: [FEP](https://linnoff88-dev.github.io/arckhe-videos-cursos-arckhe/FEP)) numa **série de vídeos narrados e animados** — HTML → MP4 via [HyperFrames](https://hyperframes.heygen.com), no padrão visual **dark premium âmbar** do ARCKHÉ AI, com narração por voz clonada local e CTA pra **[ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-videos-cursos-inema)**.

> **Página / guia de uso:** https://linnoff88-dev.github.io/arckhe-videos-cursos-arckhe/videos-cursos-arckhe/

---

## O que ele faz

Você aponta pra um curso ARCKHÉ AI e ele gera vídeos em **3 níveis selecionáveis**:

| Parte | O que é | Duração | Voz |
|-------|---------|---------|-----|
| **1 · Landing** | 1 vídeo de visão geral (a landing + as trilhas: o que é, números, as N trilhas) | ~45–60s | `rachel` |
| **2 · Trilhas** | 1 vídeo por trilha (módulos + tópicos de cada um); opcional 1 intro por módulo | ~30–90s | `rachel` |
| **3 · Conteúdo completo** | **1 vídeo profundo por MÓDULO** — aula completa que percorre os ~6 tópicos, bem ilustrada com SVG | ~3–4 min | `bella` |

> ⚠️ A aula profunda é **por módulo, não por tópico**. Um curso com 6 trilhas × 6 módulos = **36 vídeos** profundos (não 216).

## Por que assim

- **Timing é fonte única.** O `build.mjs` lê a duração **real** de cada WAV de narração → áudio, animação e legenda saem sempre sincronizados.
- **Trocar a voz = trocar só o TTS.** Build, render, captions e CTA ficam idênticos.
- **Determinístico e local.** Fontes locais (`@font-face`, sem CDN), narração local (arckhevox), sem `Date.now()`/`Math.random()`/rede no render.

---

## Estrutura do repo

Este repo guarda **a skill completa** e a **página-guia** — nada mais:

```
README.md                       # este arquivo
docs/index.html                 # landing + guia de uso (GitHub Pages)
skills/videos-cursos-arckhe/     # A SKILL COMPLETA (instalável) + projeto rodável
  ├─ SKILL.md                   # instruções da skill (Claude Code)
  ├─ engine.mjs                 # motor: tipos de cena + renderHTML()
  ├─ build.mjs · write-txt.mjs · tts-arckhevox.mjs · fetch-fonts.mjs · voice-sample.mjs
  ├─ specs.mjs · specs-deep.mjs · render-all.sh   # specs de exemplo (curso FEP)
  ├─ package.json · hyperframes.json · meta.json · index.html   # config HyperFrames
  ├─ assets/   (spec-template.mjs, fonts/, deep-t*.mjs, txt/, audio/)
  └─ references/   (extração de conteúdo, ilustrações SVG, vozes, formato)
```

---

## Instalar a skill (Claude Code)

```bash
cp -r skills/videos-cursos-arckhe ~/.claude/skills/
# reinicie a sessão do agente; depois invoque com /videos-cursos-arckhe
```

A skill ensina o agente a extrair o conteúdo do curso, escrever os specs e rodar o pipeline. Detalhes em
[`skills/videos-cursos-arckhe/SKILL.md`](skills/videos-cursos-arckhe/SKILL.md).

---

## Como usar (pipeline por vídeo)

Tudo roda **dentro de `skills/videos-cursos-arckhe/`**. Cada vídeo é uma entrada no objeto `VIDEOS`
(em `specs.mjs` para as Partes 1–2, `specs-deep.mjs` para a Parte 3). O id começa sempre pelo slug do
curso (ex.: `fep-00-overview`, `fep-deep-t1-m1`).

```bash
cd skills/videos-cursos-arckhe

# uma vez por projeto: fontes locais
node fetch-fonts.mjs

# por vídeo, na ordem:
node write-txt.mjs <id>            # narrações do spec -> assets/txt/<id>-sN.txt
node tts-arckhevox.mjs <id> bella   # gera os WAVs (voz bella; use rachel p/ Partes 1-2)
node build.mjs <id>                # lê durações reais e escreve index.html (16:9)
#   9:16 (Shorts/Reels):  node build.mjs <id> --vertical
npx hyperframes lint               # tem que dar 0 erros
npx hyperframes render --quality high --output renders/<id>.mp4
```

> **Onde tudo mora — default `~/projetos/output/<curso>-videos/`.** O projeto inteiro do curso (specs,
> `assets/`, `frames/`, `index.html` e os MP4 em `renders/`) fica nessa pasta única dentro de `output/`,
> salvo você definir outro lugar — cada curso todo num lugar só, fácil de achar.

### Pré-requisitos

- **Node.js 18+** (fetch nativo, ESM) e **FFmpeg** (`ffmpeg` + `ffprobe`) no PATH.
- **HyperFrames CLI** via `npx hyperframes@0.6.91 …` (fixado no `package.json`).
- **Daemon de voz arckhevox / Chatterbox-VC** em `http://127.0.0.1:7860` (vozes `bella` / `rachel`).
  Override com `ARCKHÉ AIVOX_TTS_URL`. Alternativas (Kokoro grátis, ElevenLabs) em `references/vozes.md`.

### Tipos de cena (em `engine.mjs`)

`title` · `topic` · `lead` · `bullets` · `cards` · `steps` · `term` · `compare` · `illus` (SVG) · `cta`

A **última cena é sempre `cta`** (ARCKHÉ AI). Na Parte 3, invista nas cenas `illus` (SVG) — é a alma da
aula profunda (ver `references/ilustracoes-svg.md`). Copie `assets/spec-template.mjs` como base.

---

## Estilo (house style ARCKHÉ AI)

Dark premium: fundo `#0D1321`, painel `#1D2D44`, borda `#3E5C76`, texto `#F0EBD8`, secundário `#748CAB`, **accent âmbar `#FFC300`**, código `#2EC4B6`. Fontes locais **Sora** (títulos), **Inter** (corpo), **JetBrains Mono** (código). **CTA** (sempre a última cena): `CONTINUA EM` + **ARCKHÉ AI** + `🌐 https://linnoff88-dev.github.io/arckhe-videos-cursos-inema`.

---

Feito para o ecossistema **[ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-videos-cursos-inema)**.
