# 🧬 Receita para recriar: Maikon Caldeira — Aplicativos

_Gerada sem IA, lendo 68 arquivo(s). Serve para remontar este app como HTML modular — com qualquer IA, um arquivo por vez._

## 1. O que é

- **Nome:** Maikon Caldeira — Aplicativos
- **Partes de código:** 41 (40 tela, 0 logica, 1 servidor, 0 dados, 0 estilo)
- **Tem servidor (rotas /api):** sim — veja o passo do servidor
- **Peças de fora (bibliotecas):**  + JSON.stringify(principal) + ,  + q + u + q + , ${comp.file}, ${m[1]}, )
  );
  const comDep = lista.filter(a =>
    a.conteudo.includes(, @vitejs/plugin-react, child_process, cors, crypto, electron, fs, http, msedge-tts, net, os, path, react, react-dom, url, vite, ws

## 2. Estrutura modular proposta

```
index.html            ← a página; chama os módulos NA ORDEM
css/app.css           ← o visual
js/00-core.js         ← a "locomotiva": cria window.APP (registrar, guardar, avisar)
js/10-36.js           ← Mini SK — 🧹 Organizador do Celular (era 36.html)
js/15-1.js            ← Calculadora de Sentença — Modelo Geral (v25/11-A) — Auditoria Financei (era 1.html)
js/20-10.js           ← SK Um por Um (era 10.html)
js/25-11.js           ← Teste do Porteiro — 🚪 Teste do Porteiro — SK Jurídico sem servidor (era 11.html)
js/30-12.js           ← Teste do Porteiro — 🚪 Teste do Porteiro — SK Jurídico sem servidor (era 12.html)
js/35-13.js           ← Juntar MDs — 📚 Juntar MDs num só (era 13.html)
js/40-14.js           ← Juntar MDs — 📚 Juntar MDs num só (era 14.html)
js/45-15.js           ← Guia dos Apps do Maikon — Guia dos seus apps (era 15.html)
js/50-16.js           ← Laboratório do Modular — Laboratório do Modular (era 16.html)
js/55-17.js           ← Guia do Terminal — 🖥️ Guia do Terminal & Python (era 17.html)
js/60-18.js           ← Netlify Build + Testador API — 🚀 Netlify Build + Testador de API (era 18.html)
js/65-19.js           ← Diagnóstico + Correção de Executáveis — 🔧 Diagnóstico + Correção de E (era 19.html)
js/70-2.js            ← Conversor de Índices — Conversor de índices (era 2.html)
js/75-20.js           ← Conversor NPM → CDN — 📦 Conversor NPM → CDN (era 20.html)
js/80-21.js           ← 📦 Banco de Comandos Termux — 📦 Banco de Comandos Termux (era 21.html)
js/85-22.js           ← SK Editor Jurídico v2 - Combinador — 🔧 SK Editor Jurídico v2 (era 22.html)
js/90-23.js           ← Maikon Caldeira - Reconhecimentos Pretéritos (era 23.html)
js/91-24.js           ← Extrator de Texto Pro — 📄 Extrator de Texto Pro (era 24.html)
js/92-25.js           ← Playground IA — Saulo — Playground IA — Saulo (era 25.html)
js/93-26.js           ← Validador de Código + Testador de API — 🧪 Validador de Código + Testa (era 26.html)
js/94-27.js           ← Gerador de Documentação Automática — 📚 Gerador de Documentação Automá (era 27.html)
js/95-28.js           ← Gerador de Relatório + Extrator de Arquivos — 📋 Gerador de Relatório  (era 28.html)
js/96-29.js           ← Instalador · Guia: a receita para juntar ferramentas (montar) — 📦 Gui (era 29.html)
js/97-3.js            ← Processos e Jurisprudência (CNJ) — Processos e jurisprudência (era 3.html)
js/98-30.js           ← Preparar Prints para IA — 🖼️ Preparar Prints para IA (era 30.html)
js/98-31.js           ← Detector de Modelos e Chaves — 🔍 Detector de Modelos e Chaves (era 31.html)
js/98-32.js           ← Cirurgião de Código 3.0 — 🔬 CIRURGIÃO DE CÓDIGO 3.0 (era 32.html)
js/98-33.js           ← Analisador Local de Projetos — V2 — Analisador Local de Projetos — V2 (era 33.html)
js/98-34.js           ← 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos (era 34.html)
js/98-37.js           ← AI Studio PC — Título (era 37.html)
js/98-38.js           ← Corretor de Tela — Anti-Esticamento — 🔧 Corretor Anti-Esticamento (era 38.html)
js/98-39.js           ← 🧪 Testador de JS Modulado — 🧪 Testador de JS Modulado (era 39.html)
js/98-4.js            ← Extrator de Regras — 🧩 Extrator de Regras (era 4.html)
js/98-40.js           ← Maikon Caldeira — Aplicativos — MAIKON CALDEIRA (era 40.html)
js/98-5.js            ← Limpador de Processos — Limpador de Processos (era 5.html)
js/98-6.js            ← Montador de Padrões — 🧩 Montador de Padrões (era 6.html)
js/98-7.js            ← Perito de Metadados — Perito de Metadados (era 7.html)
js/98-8.js            ← Consulta PDPJ — chave PEM e token — 🔐 Consulta PDPJ — chave PEM (era 8.html)
js/98-9.js            ← Transcrever Áudio — 🎙 Transcrever Áudio (era 9.html)
js/98-hub.js          ← codigos-numerados-2026-12-28 — codigos-numerados-2026-12-28 (era hub.html)
js/98-inicio.js       ← Maikon Caldeira — Aplicativos — MAIKON CALDEIRA (era index.html)
js/99-app.js          ← o último: monta a tela com o que embarcou
```

## 3. As partes, uma por uma

| # | Era | Vira | Tipo | O que faz | Usa |
|---|---|---|---|---|---|
| 1 | `36.html` | `js/10-36.js` | servidor | Mini SK — 🧹 Organizador do Celular | manifest.json, favicon.ico, ferr-embutidas.js, package.json |
| 2 | `1.html` | `js/15-1.js` | tela | Calculadora de Sentença — Modelo Geral (v25/11-A) — Auditoria Financeira — Calculadora de  | — |
| 3 | `10.html` | `js/20-10.js` | tela | SK Um por Um | , main.jsx |
| 4 | `11.html` | `js/25-11.js` | tela | Teste do Porteiro — 🚪 Teste do Porteiro — SK Jurídico sem servidor | — |
| 5 | `12.html` | `js/30-12.js` | tela | Teste do Porteiro — 🚪 Teste do Porteiro — SK Jurídico sem servidor | — |
| 6 | `13.html` | `js/35-13.js` | tela | Juntar MDs — 📚 Juntar MDs num só | — |
| 7 | `14.html` | `js/40-14.js` | tela | Juntar MDs — 📚 Juntar MDs num só | — |
| 8 | `15.html` | `js/45-15.js` | tela | Guia dos Apps do Maikon — Guia dos seus apps | — |
| 9 | `16.html` | `js/50-16.js` | tela | Laboratório do Modular — Laboratório do Modular | — |
| 10 | `17.html` | `js/55-17.js` | tela | Guia do Terminal — 🖥️ Guia do Terminal & Python | — |
| 11 | `18.html` | `js/60-18.js` | tela | Netlify Build + Testador API — 🚀 Netlify Build + Testador de API | — |
| 12 | `19.html` | `js/65-19.js` | tela | Diagnóstico + Correção de Executáveis — 🔧 Diagnóstico + Correção de Executáveis | — |
| 13 | `2.html` | `js/70-2.js` | tela | Conversor de Índices — Conversor de índices | — |
| 14 | `20.html` | `js/75-20.js` | tela | Conversor NPM → CDN — 📦 Conversor NPM → CDN | ${info.cdn_css}, ${info.cdn} |
| 15 | `21.html` | `js/80-21.js` | tela | 📦 Banco de Comandos Termux — 📦 Banco de Comandos Termux | — |
| 16 | `22.html` | `js/85-22.js` | tela | SK Editor Jurídico v2 - Combinador — 🔧 SK Editor Jurídico v2 | — |
| 17 | `23.html` | `js/90-23.js` | tela | Maikon Caldeira - Reconhecimentos Pretéritos | — |
| 18 | `24.html` | `js/91-24.js` | tela | Extrator de Texto Pro — 📄 Extrator de Texto Pro | — |
| 19 | `25.html` | `js/92-25.js` | tela | Playground IA — Saulo — Playground IA — Saulo | — |
| 20 | `26.html` | `js/93-26.js` | tela | Validador de Código + Testador de API — 🧪 Validador de Código + Testador de API | — |
| 21 | `27.html` | `js/94-27.js` | tela | Gerador de Documentação Automática — 📚 Gerador de Documentação Automática | — |
| 22 | `28.html` | `js/95-28.js` | tela | Gerador de Relatório + Extrator de Arquivos — 📋 Gerador de Relatório + Extrator de Arquiv | — |
| 23 | `29.html` | `js/96-29.js` | tela | Instalador · Guia: a receita para juntar ferramentas (montar) — 📦 Guia: a receita para ju | — |
| 24 | `3.html` | `js/97-3.js` | tela | Processos e Jurisprudência (CNJ) — Processos e jurisprudência | — |
| 25 | `30.html` | `js/98-30.js` | tela | Preparar Prints para IA — 🖼️ Preparar Prints para IA | — |
| 26 | `31.html` | `js/98-31.js` | tela | Detector de Modelos e Chaves — 🔍 Detector de Modelos e Chaves | — |
| 27 | `32.html` | `js/98-32.js` | tela | Cirurgião de Código 3.0 — 🔬 CIRURGIÃO DE CÓDIGO 3.0 | — |
| 28 | `33.html` | `js/98-33.js` | tela | Analisador Local de Projetos — V2 — Analisador Local de Projetos — V2 | — |
| 29 | `34.html` | `js/98-34.js` | tela | 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos | — |
| 30 | `37.html` | `js/98-37.js` | tela | AI Studio PC — Título | — |
| 31 | `38.html` | `js/98-38.js` | tela | Corretor de Tela — Anti-Esticamento — 🔧 Corretor Anti-Esticamento | — |
| 32 | `39.html` | `js/98-39.js` | tela | 🧪 Testador de JS Modulado — 🧪 Testador de JS Modulado | ${a.nome}, estilo.css |
| 33 | `4.html` | `js/98-4.js` | tela | Extrator de Regras — 🧩 Extrator de Regras | jszip.min.js |
| 34 | `40.html` | `js/98-40.js` | tela | Maikon Caldeira — Aplicativos — MAIKON CALDEIRA | manifest.json, icon-192.png |
| 35 | `5.html` | `js/98-5.js` | tela | Limpador de Processos — Limpador de Processos | — |
| 36 | `6.html` | `js/98-6.js` | tela | Montador de Padrões — 🧩 Montador de Padrões | — |
| 37 | `7.html` | `js/98-7.js` | tela | Perito de Metadados — Perito de Metadados | — |
| 38 | `8.html` | `js/98-8.js` | tela | Consulta PDPJ — chave PEM e token — 🔐 Consulta PDPJ — chave PEM | — |
| 39 | `9.html` | `js/98-9.js` | tela | Transcrever Áudio — 🎙 Transcrever Áudio | — |
| 40 | `hub.html` | `js/98-hub.js` | tela | codigos-numerados-2026-12-28 — codigos-numerados-2026-12-28 | hub.webmanifest, favicon.ico, icon.svg, apple-touch-icon.png |
| 41 | `index.html` | `js/98-inicio.js` | tela | Maikon Caldeira — Aplicativos — MAIKON CALDEIRA | manifest.json, favicon.ico, icon.svg, apple-touch-icon.png |

## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)

### Passo 0 — combinar as regras com a IA

```text
Vamos recriar o app "Maikon Caldeira — Aplicativos" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.
Regras: (1) index.html chama os arquivos js/ na ordem, antes do </body>; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.
Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.
```

### Passo 1 — `js/10-36.js` (era `36.html`, 17673 linhas)

```text
Crie js/10-36.js. Ele faz: Mini SK — 🧹 Organizador do Celular.
No app original ele tinha estas funções/partes: desligar, rol, baixar, tenta, trocar, olhar, modal, done, openDB, reqP, nada, extOf, baseName, dirName, norm, typeOf, decodeBytes, looksBinary.
O original usava as bibliotecas  + q + u + q + , react, react-dom,  + JSON.stringify(principal) + , http, fs, path, os, electron, child_process, net, crypto, ws, msedge-tts, url: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /y, GET /x. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: dados.json, https://api.anthropic.com/v1/models?limit=100, http://127.0.0.1:11434/api/version, https://registry.npmjs.org, https://api.npms.io/v2/search?size=15&q=, https://registry.npmjs.org/-/v1/search?size=15&text=, sw.js, http://127.0.0.1:, https://api.github.com, ./, https://api.github.com/repos/, https://api.expo.dev/graphql, https://openrouter.ai/api/v1/models, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 2 — `js/15-1.js` (era `1.html`, 1410 linhas)

```text
Crie js/15-1.js. Ele faz: Calculadora de Sentença — Modelo Geral (v25/11-A) — Auditoria Financeira — Calculadora de Sentença · Geral v25/11-A.
No app original ele tinha estas funções/partes: desligar, rol, setClock, log, avisar, fmtBRL, fmtPct, fmtFator, toNum, parseDateBR, dateToYM, listMonths, ymToLabel, mesNome, numU, anoU, lerTabelaMeses, lerColunasPorMes.
Ele chamava estes endereços: https://api.bcb.gov.br/dados/serie/bcdata.sgs., /api/tjmg/fatores?startYear=. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 3 — `js/20-10.js` (era `10.html`, 923 linhas)

```text
Crie js/20-10.js. Ele faz: SK Um por Um.
No app original ele tinha estas funções/partes: desligar, rol, abrir, lerZip, importar, ghTok, b64txt, importarRepo, pega, ligarGH, grupo, desenhar, dir, juntarCaminho, achar, resolver, aliasesDe, calcular.
O original usava as bibliotecas react, react-dom: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://raw.githubusercontent.com/, /api/..., /proxy/ia, dados/x.json, /pc/verificar, http://127.0.0.1:, /pc/preparar-exe. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 4 — `js/25-11.js` (era `11.html`, 364 linhas)

```text
Crie js/25-11.js. Ele faz: Teste do Porteiro — 🚪 Teste do Porteiro — SK Jurídico sem servidor.
No app original ele tinha estas funções/partes: anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json, erro, chaves, provedorDaChave, chave, mascarar, montarPedido, escolherIA, falarComIA, respostaSSE, mandar.
Ele chamava estes endereços: /api/settings/keys, /api/ai/process, /api/ementas, /api/export/docx. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 5 — `js/30-12.js` (era `12.html`, 343 linhas)

```text
Crie js/30-12.js. Ele faz: Teste do Porteiro — 🚪 Teste do Porteiro — SK Jurídico sem servidor.
No app original ele tinha estas funções/partes: anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json, erro, chaves, chave, mascarar, montarPedido, escolherIA, falarComIA, respostaSSE, mandar, crud.
Ele chamava estes endereços: /api/settings/keys, /api/ai/process, /api/ementas, /api/export/docx. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 6 — `js/35-13.js` (era `13.html`, 200 linhas)

```text
Crie js/35-13.js. Ele faz: Juntar MDs — 📚 Juntar MDs num só.
No app original ele tinha estas funções/partes: aviso, ler, gravar, tema, ehMd, natural, carregarJSZip, receber, desenhar, ancora, juntar, nomeArq, copiarTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 7 — `js/40-14.js` (era `14.html`, 216 linhas)

```text
Crie js/40-14.js. Ele faz: Juntar MDs — 📚 Juntar MDs num só.
No app original ele tinha estas funções/partes: aviso, ler, gravar, tema, ehMd, natural, carregarJSZip, receber, desenhar, ancora, juntar, nomeArq, copiarTexto, montarP.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 8 — `js/45-15.js` (era `15.html`, 252 linhas)

```text
Crie js/45-15.js. Ele faz: Guia dos Apps do Maikon — Guia dos seus apps.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 9 — `js/50-16.js` (era `16.html`, 394 linhas)

```text
Crie js/50-16.js. Ele faz: Laboratório do Modular — Laboratório do Modular.
No app original ele tinha estas funções/partes: esc, PADRAO, avisarPai, montarHTML, traduzir, pintarRelato, pintarTrem, pintarLista, pintarArquivos, rodar, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 10 — `js/55-17.js` (era `17.html`, 777 linhas)

```text
Crie js/55-17.js. Ele faz: Guia do Terminal — 🖥️ Guia do Terminal & Python.
No app original ele tinha estas funções/partes: trocarPagina, copiarCmd, mostrarResposta, verificar1, verificar2, verificar3, verificar4.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 11 — `js/60-18.js` (era `18.html`, 1121 linhas)

```text
Crie js/60-18.js. Ele faz: Netlify Build + Testador API — 🚀 Netlify Build + Testador de API.
No app original ele tinha estas funções/partes: cp2, baixarEl, baixarTexto, selMetodo, carregarUrl, testarApi, mostrarResposta, statusTexto, gerarDiagnostico, adicionarHistorico, renderHistorico, carregarHistorico, limparTeste, limparHistorico, analisarErro, gerarTudo.
O original usava as bibliotecas vite, @vitejs/plugin-react, cors: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 12 — `js/65-19.js` (era `19.html`, 584 linhas)

```text
Crie js/65-19.js. Ele faz: Diagnóstico + Correção de Executáveis — 🔧 Diagnóstico + Correção de Executáveis.
No app original ele tinha estas funções/partes: mudarAba, copiarScript, notificacao.
O original usava as bibliotecas electron, path: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 13 — `js/70-2.js` (era `2.html`, 295 linhas)

```text
Crie js/70-2.js. Ele faz: Conversor de Índices — Conversor de índices.
No app original ele tinha estas funções/partes: desligar, rol, num, ano, mesDe, chave, fmtMes, ler, pos, lerColunasPorMes, proxMes, tipoAuto, converter, saida, grafico, calcular, render, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 14 — `js/75-20.js` (era `20.html`, 1026 linhas)

```text
Crie js/75-20.js. Ele faz: Conversor NPM → CDN — 📦 Conversor NPM → CDN.
No app original ele tinha estas funções/partes: evOver, evLeave, evDrop, lerZip, analisarPkg, renderAnalise, renderPacote, renderPopulares, buscarPacote, buscarPacoteNome, gerarHTML, App, copiarHTML, baixarHTML, renderTabela.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 15 — `js/80-21.js` (era `21.html`, 304 linhas)

```text
Crie js/80-21.js. Ele faz: 📦 Banco de Comandos Termux — 📦 Banco de Comandos Termux.
No app original ele tinha estas funções/partes: copiar, filtrar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 16 — `js/85-22.js` (era `22.html`, 418 linhas)

```text
Crie js/85-22.js. Ele faz: SK Editor Jurídico v2 - Combinador — 🔧 SK Editor Jurídico v2.
No app original ele tinha estas funções/partes: showSection, processZip, renderFileList, openFile, filterFiles, copyCode, loadFromGitHub, createEmptyApp, saveCombinerState, loadCombinerState, renderAppCards, addAppCard, removeAppCard, updateAppField, clearAllCombiner, generateSuperPrompt, copyGeneratedPrompt.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 17 — `js/90-23.js` (era `23.html`, 597 linhas)

```text
Crie js/90-23.js. Ele faz: Maikon Caldeira - Reconhecimentos Pretéritos.
No app original ele tinha estas funções/partes: autoSave, salvarNoStorage, coletarDados, carregarDados, adicionarReconhecimento, removerReconhecimento, importarCnisPdf, interpretarCnis, converterData, inferirTipo, exportarJSON, importarJSON, limparTudo, formatarData, gerarDocumento, enviarGmail.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 18 — `js/91-24.js` (era `24.html`, 739 linhas)

```text
Crie js/91-24.js. Ele faz: Extrator de Texto Pro — 📄 Extrator de Texto Pro.
No app original ele tinha estas funções/partes: toggleTheme, showNotification, updateStats, preventDefaults, handleFileSelect, formatFileSize, showProgress, cleanFooter, extractText, extractFromPDF, extractFromImage, extractFromDOCX, downloadText, downloadPDF, downloadDOCX, downloadMarkdown, downloadFile, copyText.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 19 — `js/92-25.js` (era `25.html`, 1173 linhas)

```text
Crie js/92-25.js. Ele faz: Playground IA — Saulo — Playground IA — Saulo.
No app original ele tinha estas funções/partes: App, updateLineNumbers, saveCurrentTab, loadEditorContent, switchTab, updateTabs, switchMode, startQuickEdit, applyQuickEdit, cancelQuickEdit, togglePreviewSize, buildDocument, run, updatePreview, toggleAuto, autoSave, getSnippets, setSnippets.
Ele chamava estes endereços: https://api.openai.com/v1/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 20 — `js/93-26.js` (era `26.html`, 933 linhas)

```text
Crie js/93-26.js. Ele faz: Validador de Código + Testador de API — 🧪 Validador de Código + Testador de API.
No app original ele tinha estas funções/partes: handleFile, validateCode, detectAPIs, displayResults, switchTab, openApiTest, testAPI, analyzeResponse, closeApiModal, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 21 — `js/94-27.js` (era `27.html`, 1139 linhas)

```text
Crie js/94-27.js. Ele faz: Gerador de Documentação Automática — 📚 Gerador de Documentação Automática.
No app original ele tinha estas funções/partes: handleFile, generateDocumentation, analyzeJSFile, analyzeFileStructure, generateGettingStarted, generateFileTree, buildTree, generateArchitecture, displayDocumentation, App, switchTab, exportDocs, exportMarkdown, exportHTML, exportJSON, exportPDF, downloadFile, escapeHtml.
O original usava as bibliotecas ${comp.file}: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 22 — `js/95-28.js` (era `28.html`, 858 linhas)

```text
Crie js/95-28.js. Ele faz: Gerador de Relatório + Extrator de Arquivos — 📋 Gerador de Relatório + Extrator de Arquivos.
No app original ele tinha estas funções/partes: handleFile, getFileType, displayReport, filterFiles, viewFile, analyzeFile, downloadFile, downloadCurrentFile, copyCurrentFile, closeModal, exportReport, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 23 — `js/96-29.js` (era `29.html`, 62 linhas)

```text
Crie js/96-29.js. Ele faz: Instalador · Guia: a receita para juntar ferramentas (montar) — 📦 Guia: a receita para juntar ferramentas (montar).
No app original ele tinha estas funções/partes: arquivo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 24 — `js/97-3.js` (era `3.html`, 168 linhas)

```text
Crie js/97-3.js. Ele faz: Processos e Jurisprudência (CNJ) — Processos e jurisprudência.
No app original ele tinha estas funções/partes: desligar, rol, esc, ler, gravar, mascara, tribunal, chamar, dataBR, render, ultimaMov, paraBanco, consultar, lista.
Ele chamava estes endereços: https://api-publica.datajud.cnj.jus.br/api_publica_. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 25 — `js/98-30.js` (era `30.html`, 779 linhas)

```text
Crie js/98-30.js. Ele faz: Preparar Prints para IA — 🖼️ Preparar Prints para IA.
No app original ele tinha estas funções/partes: trocarAba, adicionarImagens, soltarArquivos, atualizarGrade, removerImagem, limparImagens, gerarMosaico, baixarMosaico, copiarMosaicoBase64, reduzirTodas, converterBase64, copiarBase64, reduzirImagem, baixarImagem.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 26 — `js/98-31.js` (era `31.html`, 599 linhas)

```text
Crie js/98-31.js. Ele faz: Detector de Modelos e Chaves — 🔍 Detector de Modelos e Chaves.
No app original ele tinha estas funções/partes: toast, limparCodigo, analisar, renderizarResultados, prepararSubstituicoes, renderizarSubstituicoes, toggleSub, atualizarSub, removerSub, adicionarSubManual, aplicarSubstituicoes, baixarCodigo, copiarResultado, voltarParaEditar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 27 — `js/98-32.js` (era `32.html`, 1335 linhas)

```text
Crie js/98-32.js. Ele faz: Cirurgião de Código 3.0 — 🔬 CIRURGIÃO DE CÓDIGO 3.0.
No app original ele tinha estas funções/partes: nome, salvarMemoria, detectarProvedor, toggleVerChave, abrirModal, fecharModal, confirmarColagem, carregarArquivo, carregarZIP, renderizarListaArquivos, filtrarArquivos, abrirArquivoDoZip, processarCodigo, buscarNoCodigo, buscarReplit, buscarBugsRapido, irParaLinha, detectarReplit.
Ele chamava estes endereços: )) tags += , ) || limpada.includes(, ,, ${provedor.url}/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 28 — `js/98-33.js` (era `33.html`, 1479 linhas)

```text
Crie js/98-33.js. Ele faz: Analisador Local de Projetos — V2 — Analisador Local de Projetos — V2.
No app original ele tinha estas funções/partes: extension, normalize, setStatus, formatBytes, importFiles, renderFileList, openFile, updateEditorInfo, scheduleSave, saveProject, restoreProject, pasteCode, newFile, downloadCurrent, downloadBlob, createElement, heading, card.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 29 — `js/98-34.js` (era `34.html`, 1262 linhas)

```text
Crie js/98-34.js. Ele faz: 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos.
No app original ele tinha estas funções/partes: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS, fmtDate, formatBytes, infoBox.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 30 — `js/98-37.js` (era `37.html`, 4045 linhas)

```text
Crie js/98-37.js. Ele faz: AI Studio PC — Título.
No app original ele tinha estas funções/partes: desligar, rol.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search, http://127.0.0.1:7790/falar, kits/, kits/servir.py, https://openrouter.ai/api/v1/models, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 31 — `js/98-38.js` (era `38.html`, 427 linhas)

```text
Crie js/98-38.js. Ele faz: Corretor de Tela — Anti-Esticamento — 🔧 Corretor Anti-Esticamento.
No app original ele tinha estas funções/partes: carregarArquivo, analisarECorrigir, injetarNoStyle, log, limparLog, copiarCorrigido, baixarCorrigido, setStatus, formatarTamanho.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 32 — `js/98-39.js` (era `39.html`, 538 linhas)

```text
Crie js/98-39.js. Ele faz: 🧪 Testador de JS Modulado — 🧪 Testador de JS Modulado.
No app original ele tinha estas funções/partes: setStatus, mostrar, esconder, iniciar, carregarArquivos, carregarZip, mostrarLista, analisar, gerarIndex, ordenarPorDependencia.
O original usava as bibliotecas ${m[1]}, )
  );
  const comDep = lista.filter(a =>
    a.conteudo.includes(: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 33 — `js/98-4.js` (era `4.html`, 207 linhas)

```text
Crie js/98-4.js. Ele faz: Extrator de Regras — 🧩 Extrator de Regras.
No app original ele tinha estas funções/partes: desligar, rol, nota, tipoSugerido, deCodigo, deJSON, anda, deTexto, ehTitulo, deDocx, lerUm, processar, visiveis, pintar, pega, resumir, levar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 34 — `js/98-40.js` (era `40.html`, 136 linhas)

```text
Crie js/98-40.js. Ele faz: Maikon Caldeira — Aplicativos — MAIKON CALDEIRA.
No app original ele tinha estas funções/partes: lerInfo, procurar, pintar, abrir, fechar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 35 — `js/98-5.js` (era `5.html`, 978 linhas)

```text
Crie js/98-5.js. Ele faz: Limpador de Processos — Limpador de Processos.
No app original ele tinha estas funções/partes: desligar, rol, esc, fmt, linhasDaPagina, lerPdf, lerTxt, progresso, adicionar, regrasAtivas, minhasRegras, normLinha, acharRepetidas, nivelLinha, nucleo, desembolar, limparPagina, indexarPecas.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 36 — `js/98-6.js` (era `6.html`, 238 linhas)

```text
Crie js/98-6.js. Ele faz: Montador de Padrões — 🧩 Montador de Padrões.
No app original ele tinha estas funções/partes: desligar, rol, esc, tipo, pedacos, forma, semTexto, analisar, sugerir, escolher, pintarCols, normal, linhasDoPadrao, montar, fmt, num, saida, modelos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 37 — `js/98-7.js` (era `7.html`, 1144 linhas)

```text
Crie js/98-7.js. Ele faz: Perito de Metadados — Perito de Metadados.
No app original ele tinha estas funções/partes: desligar, rol, EMBUTIDO, esc, latin1, deLatin1, juntar, utf8, decTexto, tamanhoTxt, sha256js, sha256, inflar, inflarZlib, mkData, dataPdf, dataExif, dataIso.
Ele chamava estes endereços: https://nominatim.openstreetmap.org/search?format=json&limit=1&countrycodes=br&q=. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 38 — `js/98-8.js` (era `8.html`, 206 linhas)

```text
Crie js/98-8.js. Ele faz: Consulta PDPJ — chave PEM e token — 🔐 Consulta PDPJ — chave PEM.
No app original ele tinha estas funções/partes: desligar, rol, ler, gravar, noPC, formatarPem, derLen, der, pkcs1para8, bytesDaChave, hasAlgOid, b64u, txt64, chave, gerarToken, copiar, pintarAba, endereco.
Ele chamava estes endereços: /proxy/pdpj. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 39 — `js/98-9.js` (era `9.html`, 197 linhas)

```text
Crie js/98-9.js. Ele faz: Transcrever Áudio — 🎙 Transcrever Áudio.
No app original ele tinha estas funções/partes: desligar, rol, chavesDoApp, lerLocal, gravarLocal, chave, pintarChave, tamanho, relogio, sha256, duracao, tipoDe, pintar, transcrever, groq, gemini, texto, baixar.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 40 — `js/98-hub.js` (era `hub.html`, 81 linhas)

```text
Crie js/98-hub.js. Ele faz: codigos-numerados-2026-12-28 — codigos-numerados-2026-12-28.
No app original ele tinha estas funções/partes: rec, esc, card, show.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 41 — `js/98-inicio.js` (era `index.html`, 148 linhas)

```text
Crie js/98-inicio.js. Ele faz: Maikon Caldeira — Aplicativos — MAIKON CALDEIRA.
No app original ele tinha estas funções/partes: lerInfo, procurar, pintar, abrir, fechar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 42 — `js/99-app.js` e conferir

```text
Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os <script src="js/…"> na ordem certa: js/00-core.js, js/10-36.js, js/15-1.js, js/20-10.js, js/25-11.js, js/30-12.js, js/35-13.js, js/40-14.js, js/45-15.js, js/50-16.js, js/55-17.js, js/60-18.js, js/65-19.js, js/70-2.js, js/75-20.js, js/80-21.js, js/85-22.js, js/90-23.js, js/91-24.js, js/92-25.js, js/93-26.js, js/94-27.js, js/95-28.js, js/96-29.js, js/97-3.js, js/98-30.js, js/98-31.js, js/98-32.js, js/98-33.js, js/98-34.js, js/98-37.js, js/98-38.js, js/98-39.js, js/98-4.js, js/98-40.js, js/98-5.js, js/98-6.js, js/98-7.js, js/98-8.js, js/98-9.js, js/98-hub.js, js/98-inicio.js, js/99-app.js.
```

## 5. Conferir no final

- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?
- [ ] Cada botão abre a sua parte?
- [ ] Fechar e abrir de novo: os dados continuam?
- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).
- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.
