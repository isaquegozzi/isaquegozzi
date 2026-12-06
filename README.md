<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="Isaque Duarte — Systems, Audio DSP & Full-Stack Engineer" src="./assets/hero-dark.svg" width="100%">
</picture>

<br/>

[![Portfólio](https://img.shields.io/badge/Portfólio-161b22?style=for-the-badge&logo=cloudflare&logoColor=F38020)](https://site.isaquegozzi.workers.dev)
&nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-161b22?style=for-the-badge&logo=linkedin&logoColor=0A66C2)](https://linkedin.com/in/isaque-gozzi-duarte)
&nbsp;
[![Email](https://img.shields.io/badge/Email-161b22?style=for-the-badge&logo=gmail&logoColor=EA4335)](mailto:isaque.gozzi@gmail.com)

</div>

<br/>

Desenvolvo **ferramentas nativas em Rust no Linux/Wayland**, **motores de áudio DSP**, **infraestrutura para devs & IA** e **aplicações web em produção**. Foco em software rápido, enxuto, local-first e com ótima ergonomia.

---

### Em Destaque

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/isaquegozzi/pipeflow"><strong>PipeFlow</strong></a>
      <sub>&nbsp;·&nbsp;Linux / Áudio</sub>
      <br/><br/>
      Mixer nativo, gerenciador de perfis TOML e roteador de áudio para <strong>PipeWire</strong> no Wayland — com medidores VU em tempo real, buses virtuais, CLI e daemon.
      <br/><br/>
      <code>Rust</code> <code>PipeWire</code> <code>egui</code> <code>Wayland</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/isaquegozzi/nord-vst"><strong>Nord VST</strong></a>
      <sub>&nbsp;·&nbsp;Audio DSP</sub>
      <br/><br/>
      Motor DSP de piano e plugin <strong>VST3 / CLAP + standalone</strong> construído em Rust com arquitetura Dual Rack e controle MIDI expressivo.
      <br/><br/>
      <code>Rust</code> <code>nih-plug</code> <code>egui</code> <code>DSP</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/isaquegozzi/chordpad"><strong>ChordPad</strong></a>
      <sub>&nbsp;·&nbsp;<a href="https://isaquegozzi.github.io/chordpad/">Demo ao vivo ↗</a></sub>
      <br/><br/>
      Editor open-source <strong>100% offline-first</strong> de cifras ChordPro, organização de repertórios, exportação PDF limpa e Modo Palco para músicos.
      <br/><br/>
      <code>React</code> <code>TypeScript</code> <code>PWA</code> <code>Web Audio</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/isaquegozzi/pypasso"><strong>PyPasso</strong></a>
      <sub>&nbsp;·&nbsp;<a href="https://isaquegozzi.github.io/pypasso/">Demo ao vivo ↗</a></sub>
      <br/><br/>
      Caderno interativo de Python em PT-BR com <strong>24 aulas</strong> e sandbox executando 100% no navegador via WebAssembly, com correção automática.
      <br/><br/>
      <code>TypeScript</code> <code>React</code> <code>Pyodide</code> <code>WASM</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/isaquegozzi/mcp-lens"><strong>mcp-lens</strong></a>
      <sub>&nbsp;·&nbsp;AI DevTools</sub>
      <br/><br/>
      Proxy CLI local e dashboard em tempo real para inspecionar, depurar e perfilar servidores <strong>MCP</strong> (stdio, Streamable HTTP/SSE), replay e detecção de <em>context bloat</em>.
      <br/><br/>
      <code>TypeScript</code> <code>Fastify</code> <code>React</code> <code>WebSocket</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/isaquegozzi/hookbox"><strong>Hookbox</strong></a>
      <sub>&nbsp;·&nbsp;Back-End Infra</sub>
      <br/><br/>
      Servidor self-hosted para envio, ingestão e inspeção confiável de <strong>webhooks</strong> — com assinatura HMAC, idempotência, outbox, circuit breaker e DLQ.
      <br/><br/>
      <code>TypeScript</code> <code>Fastify</code> <code>PostgreSQL</code> <code>Redis</code>
    </td>
  </tr>
</table>

---

### Produção & Open Source

- **[omacom/omarchy](https://github.com/omacom/omarchy/pull/21993)** — Contribuição upstream no harness de testes QML do Omarchy Linux (`PR #21993`).
- **[Ministério da Música](https://github.com/isaquegozzi/ministerio-musica-apresentacao)** — Plataforma web em produção (~80 músicos ativos) para escalas, cifras e repertório (`Next.js` · `TypeScript` · `Supabase`).

---

### Stack Principal

<table width="100%">
  <tr>
    <td width="33%" valign="top">
      <strong>Sistemas &amp; Áudio</strong><br/><br/>
      <img src="https://img.shields.io/badge/Rust-161b22?style=flat-square&logo=rust&logoColor=F97316" alt="Rust" />
      <img src="https://img.shields.io/badge/C++-161b22?style=flat-square&logo=cplusplus&logoColor=38BDF8" alt="C++" />
      <img src="https://img.shields.io/badge/Linux-161b22?style=flat-square&logo=linux&logoColor=EAB308" alt="Linux" />
      <img src="https://img.shields.io/badge/PipeWire-161b22?style=flat-square&logo=linuxaudio&logoColor=818CF8" alt="PipeWire" />
      <img src="https://img.shields.io/badge/Wayland-161b22?style=flat-square&logo=wayland&logoColor=F59E0B" alt="Wayland" />
    </td>
    <td width="33%" valign="top">
      <strong>Web &amp; Back-End</strong><br/><br/>
      <img src="https://img.shields.io/badge/TypeScript-161b22?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
      <img src="https://img.shields.io/badge/Next.js-161b22?style=flat-square&logo=nextdotjs&logoColor=FFFFFF" alt="Next.js" />
      <img src="https://img.shields.io/badge/React-161b22?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
      <img src="https://img.shields.io/badge/Node.js-161b22?style=flat-square&logo=nodedotjs&logoColor=339933" alt="Node.js" />
      <img src="https://img.shields.io/badge/Fastify-161b22?style=flat-square&logo=fastify&logoColor=FFFFFF" alt="Fastify" />
    </td>
    <td width="34%" valign="top">
      <strong>Dados &amp; Infra</strong><br/><br/>
      <img src="https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=DC382D" alt="Redis" />
      <img src="https://img.shields.io/badge/Prisma-161b22?style=flat-square&logo=prisma&logoColor=5A67D8" alt="Prisma" />
      <img src="https://img.shields.io/badge/Supabase-161b22?style=flat-square&logo=supabase&logoColor=3ECF8E" alt="Supabase" />
      <img src="https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
    </td>
  </tr>
</table>

<br/>

<details>
<summary><strong>Mais projetos &amp; experimentos</strong></summary>
<br/>

| Projeto | Descrição | Stack |
| :--- | :--- | :--- |
| [**DeskInk**](https://github.com/isaquegozzi/deskind) | Transforma um tablet Android com caneta em mesa digital de baixa latência para Windows | `Kotlin` `C#` `.NET 10` |
| [**Prompt Arena**](https://github.com/isaquegozzi/prompt-arena) | Comparação lado a lado de modelos de IA com métricas de latência, tokens e custo | `Next.js` `Prisma` `Docker` |
| [**Aulas de Teclado**](https://github.com/isaquegozzi/aulas-de-teclado) | Gestão de agenda, alunos, reposições, finanças e lembretes push (PWA) | `Next.js` `Prisma` `PostgreSQL` |
| [**Remoto IA**](https://github.com/isaquegozzi/remoto-ia) | Interface web mobile para comandar agentes de código (Codex e Claude Code) via host local ou relay | `Node.js` `WebSocket` `SSE` |
| [**Discord Native**](https://github.com/isaquegozzi/discord-native) | Cliente desktop experimental sem Electron, com voz (DAVE/Opus) *(projeto encerrado)* | `Rust` `egui` `C++` |
| [**nvidia-macos**](https://github.com/isaquegozzi/nvidia-macos) | Estudo de baixo nível (somente leitura) sobre a RTX 3060 (GA106) *(pesquisa arquivada)* | `C++20` `CMake` `IOKit` |

</details>
