# Agente de Estudo HUCF/Unimontes — Vitrine Técnica para Recrutadores

> **Piloto ao vivo:** https://hucf-unimontes-study-agent.pages.dev *(piloto em desenvolvimento — pré-edital)*  
> **Versão principal em inglês:** [`README.md`](./README.md) · **Histórico:** [`SHOWCASE-CHANGELOG.md`](./SHOWCASE-CHANGELOG.md) · **Licença:** Somente visualização e avaliação ([`LICENSE`](./LICENSE))

**Autor:** [Gabriel Gomes da Silva (`GOMESAI`)](https://github.com/GOMESAI) · [LinkedIn](https://www.linkedin.com/in/gabriel-gomes-599030142) — Técnico em Enfermagem (`CTI` e `Bloco Cirúrgico`, `UNIMONTES`, Montes Claros — MG), em transição para Engenharia e Ciência de Dados em Saúde (`ADS`, `Unigranrio | Afya`).

---

## Avisos honestos (permanentes)

- **Piloto pré-edital (`IN DEVELOPMENT`):** voltado à preparação para o concurso público autorizado para o **Hospital Universitário Clemente de Faria, Montes Claros, Unimontes (HUCF/Unimontes)**. O edital oficial ainda não foi publicado; banca, conteúdo programático, pesos e datas são desconhecidos — **`2027` é apenas *possível previsão***.
- **Apenas duas trilhas:** **Técnico em Enfermagem** e **Enfermeiro** (sem 3ª trilha artificial de tronco comum).
- **Sem vínculo e sem garantia:** projeto independente, não oficial do HUCF/Unimontes, sem afiliação a bancas ou cursinhos e **sem garantia de aprovação**.

---

## Resumo para recrutadores

Em vez de um chatbot genérico, este sistema adota abordagem ***base-first*** para profissionais de enfermagem em rotina de plantão (`12×36`):

- **Isolamento estrito entre trilhas** (`Técnico` vs `Enfermeiro`) impedindo confusão entre atos supervisionados e privativos;
- **Modos renomeáveis** (**Mentor** e **Colega de Estudos**), com validação contra personificação — mudar o nome altera apenas o rótulo, nunca as regras de precisão;
- **Retomada exata & piloto semanal de 4 semanas (`Seg → Sex`):** check-in obrigatório em todo módulo (*"Você está no plantão?"* — `~40 min` compacto vs `2–3 h` estendido, mantendo o mesmo método), avanço livre sem bloqueios rígidos, `3º exercício longo` na quinta e avaliação semanal de sexta aberta de sexta a domingo;
- **Caderno de erros com estudo continuado:** registra exatamente a alternativa marcada (no treino e no simulado), exibe o enunciado completo e o erro, abre estudo guiado nas fontes oficiais (com dica pessoal, áudio e IA opcional) e oferece atalhos diretos para tentar de novo, voltar na trilha ou escolher o nível;
- **Embaralhamento anti-decoro, trava `> 80%` e `Ranking & Níveis`:** embaralha ordem das questões e alternativas seguras (preservando a chave canônica), exige estritamente **`> 80%`** (mín. `8` questões distintas) para avançar de nível e traz ranking pessoal completo (ranking coletivo bloqueado até o lançamento pós-piloto; zero alunos fictícios);
- **Dicionário oficial de siglas da saúde (`123` entradas):** vinculado a repositórios públicos oficiais (**BVSMS/MS**, **COFEN**, **ISMP Brasil**, **EBSERH**), com expansão segura no BM25 (siglas de `2` letras exigem maiúsculas contra colisão com stopwords), `7` alertas **ISMP "NÃO UTILIZAR"** e envio de dicas oficiais no prompt da IA;
- **Dia dedicado AHA 2025 (`Fase 1 SBV` + `Fases 2–3 SAV intra-hospitalar`):** integrado à Quarta da Semana 3 com fronteira legal estrita Técnico vs Enfermeiro;
- **Metodologia imutável (`PR-16`), Revisão Integral (`PR-17`) e expansão travada pós-lançamento (`v0.6.9`):** a última semana do piloto (`S4`) e o futuro `Mês 6` funcionam como revisão integral do todo (`Blocos A/B/C + Zerar Erros + Avaliação Final`), com áreas fora do perfil hospitalar mantidas superficiais/travadas; novos pacotes temáticos ficam isolados e validados fora do bundle ativo até o lançamento principal;
- **Painel protegido por login, JWT no servidor e janela de `4` semanas (`v0.6.4`):** visitantes deslogados veem apenas a capa pública e botões claros **`Entrar`** (`#login`) / **`Começar`** (`#cadastro`, `18+`, senha mín. `10`, recuperação e reenvio de confirmação). O proxy de IA valida o JWT do **Supabase Auth** (`401`) e a janela do piloto gratuito (**`28` dias ou conclusão antecipada**, `403`) com gatilho anti-adulteração, avisos **`7d`/`1d`** e tela amigável preservando todos os dados com exportação/exclusão LGPD (administradores permanecem isentos);
- **Sincronização offline com fila + limpeza no logout:** progresso salvo em fila com *debounce* (`2,5s`), *backoff* exponencial (`5s / 15s / 45s`), mescla *last-write-wins* por `updated_at` e selo no cabeçalho (`Salvo` / `Salvando…` / `Pendente` / `Offline`). Ao clicar em **`Sair`**, o cache da conta e a fila offline são removidos do aparelho;
- **Sessão única ativa por conta (`v0.6.8`, sem depender de IP):** `1` aparelho/navegador por vez (inclusive para admin, que segue isento da expiração do piloto). O login mais recente vence atomicamente (`session_epoch` monotônico + trava transacional), armazenando apenas hash SHA-256 de tokens imprevisíveis e ID aleatório do navegador (sem fingerprinting invasivo). Sessões antigas recebem `401` nas rotas de IA e aviso amigável em PT-BR no login, preservando progresso salvo e permitindo exportar backup JSON caso haja rascunho local pendente;
- **Selo vivo arrastável, Hub Rápido, TTS iOS/WebKit, PWA `v22` & Tema *Dual Adaptive* (`v0.6.7–v0.6.13`):** `Entrar`/`Começar` só no topo *obsidian-glass* (`Início`, `360px`), botão permanente **`PD` / `PN`** (*Plantão Diurno* / *Plantão Noturno* com ícones SVG sol/lua + cruz da saúde, script CSP-safe de `1,2 KB` gzip), redirects HTTPS limpos (`/#login`, nunca `localhost`), **selo flutuante arrastável** abrindo **Hub Rápido** (pergunta/voz/busca + atalhos + trava `PR-09`), tour *spotlight* com áudio e retomada, **`speechSynthesis` endurecido para iOS/WebKit** (fala síncrona pós-cancel, frase longa única, cross-stop áudio↔mic, detecção de `silent_playback` com retry sem voz explícita e destaque `"Ouvir (pt-BR)"` pós-IA), **`STT` contínuo** (`resultIndex`, finalização por silêncio, reinício em pausa e reset garantido do botão) e **`sw.js v24` *network-first*** com `?v=22`–`?v=24`, `SKIP_WAITING`, `no-cache` e trava anti-loop em `controllerchange`;
- **Cadastro `18+`, apelido seguro (FNV-1a) e LGPD `pilot-v1.0`:** trava de e-mail pronto para o lançamento oficial (reenvio incluído), ranking coletivo bloqueado no piloto (só ranking pessoal + gráfico SVG nativo `80%`) e telemetria mínima sem IP bruto nem texto livre;
- **Observabilidade server-gated (Modo Desenvolvedor):** painel oculto liberado apenas por verificação no servidor (**zero e-mail hardcoded**), com gráficos diário/semanal/mensal em SVG, vigília de pausa `7d` e gatilho sanitizado de alertas de falhas com resolução em 1 clique.
- **Revisão espaçada (`24h / 7d / 30d`)** pronta para `FSRS`, com **teto diário de `15` itens** contra acúmulo;
- **Simulado cronometrado (`SIMULAÇÃO`)** com dicas/gabarito bloqueados durante o relógio, salvamento incremental a cada clique e debrief obrigatório;
- **Citações oficiais com recusa honesta** quando um assunto não consta na base verificada.

---

## Arquitetura, método e segurança

- **Infraestrutura:** Cloudflare Pages (`public/` estático + Pages Functions + `sw.js v24` *network-first* para código/dados e `?v=22`–`?v=24` sem precache de HTML, zero CDN) + binding nativo **Workers AI** (provedor principal validado ao vivo em `~11 Neurons`/resposta, ZDR / sem treino no plano gratuito) + backup **Groq Free** + fallback local `base_only` + sincronização **Supabase Free** obrigatória para o painel via `fetch` puro (zero CDN, **RLS estrita + `GRANT`s mínimos + sessão única atômica com hashes SHA-256** e scripts transacionais de isolamento/anti-adulteração). **Voz em turnos** ativa no navegador (`SpeechSynthesis` endurecido para iOS/WebKit + `Web Speech` com prévia editável obrigatória; backup Whisper no servidor segue travado por `VOICE_ENABLED`).
- **Governança Tríade (`IN DEVELOPMENT`, selo oficial integrado em `2026-12-30`):** **Ptah** (execução) · **Ma'at** (auditoria com veto) · **Thoth** (explicação em PT-BR e memória).
- **Validação real:** **`109`** testes automatizados + gate Ma'at com `0` erros no repositório privado (`69` fontes oficiais, **`7` guardas de revogação isolados por trilha**, `123` siglas oficiais, capa única + redirect HTTPS `/#login`, painel trancado + `401` JWT + trava `4` semanas `403` + **sessão única confirmada ao vivo em Chrome/Safari mobile e Desktop**, TTS iOS/WebKit endurecido, **tema *Dual Adaptive* (`PD` / `PN`) revisado em `1280px` e `360px`**, `GRANT`s mínimos + RLS, **selo arrastável + Hub Rápido da Tríade + `sw.js v24` *network-first* com `?v=24`**, sync offline LWW + logout limpo, zero e-mails pessoais no código) + benchmark cego ao vivo de `20` perguntas em PT-BR + correção verificada ao vivo de `HTTP 308` *Pretty URLs* no Service Worker.

Veja mais detalhes (em inglês): [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) · [`docs/METHODOLOGY.md`](./docs/METHODOLOGY.md) · [`docs/SECURITY-OVERVIEW.md`](./docs/SECURITY-OVERVIEW.md) · [`docs/BUILD-STORY.md`](./docs/BUILD-STORY.md).

---

## O que foi intencionalmente mantido privado

Por razões comerciais, de segurança e de privacidade (LGPD), **não** estão neste repositório público: banco de questões, comentários, guias PDF pré-prova, prompts de sistema, código-fonte de produção/API/pipeline, definições SQL do banco, parâmetros internos de prova, arquivos de ambiente ou dados de alunos. As atualizações desta vitrine passam por **allowlist explícita (*default deny*)**, varredura automática *fail-closed* de segredos/e-mails e revisão humana do diff antes de qualquer push público.

---

## Licença

Repositório público exclusivo para **visualização e avaliação técnica**. Nenhuma licença open-source é concedida; qualquer reutilização de conteúdo, documentação ou marca exige autorização prévia por escrito do autor ([`LICENSE`](./LICENSE)).
