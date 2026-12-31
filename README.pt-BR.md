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
- **Painel real, aba mobile persistente, zoom acessível, trilhas simples (`v38` / `v37`), esfera única móvel da IA, Lâmpada de Florence, cabeçalho full-width, menu recolhível, notificação Top 10, analytics RLS e vitrine da Tríade (`v0.6.7–v0.6.19 / v38`):** **`"Seu painel de estudo"` real** dentro de `Início` e no topo de `Erros & Memória` (zero número fictício, estado vazio honesto, Top 3 pontos fracos com `%` real, próximo bloco e revisões do dia) + **redesign Thoth de `Erros & Memória`** em `4` seções calmas, **barra persistente de abas no mobile** (`grid-template-rows: auto 1fr` `123px`, aba ativa travada e centralizada mesmo em `320px`/`150%` sem sumir), **mitigação acessível de pinch/text zoom** (`ResizeObserver` + `visualViewport`, sem bloquear zoom), **capa enxuta** (`Escolha sua trilha` + condições reais do piloto na caixa amarela, Tríade só na seção dedicada), **mapa resumido da trilha** (`4` matérias comuns uma vez, competências específicas sem prefixo técnico, explicação leiga `S1–S4`/`T1–T6`/`N1–N7`, semanas recolhíveis com atual destacada, `4` tags simples `Obrigatório`/`Revisão`/`Reforço`/`Complementar`, progresso por semana/módulo e códigos internos em `<details>` opcional, zero alteração nos dados), zero poluição visual — **somente a esfera móvel flutuante** (`Falando`/`Pensando`) anima e ativa o Hub Rápido da IA enquanto todos os selos fixos ficam estáticos (menor uso de GPU/bateria no mobile) — cabeçalho full-width em linha única (`1024px+`, `Início · Tríade Oficial`, `Entrar`/`Começar` só no topo, `viewport-fit=cover`, `safe-area`, `dvh`, `overflow-wrap: anywhere`, `>= 44px`, inputs `16px`), **menu lateral recolhível** (`252px ↔ 72px` desktop / dobrável mobile, quadro mais amplo `1220px/1380px`), **Lâmpada de Florence Nightingale (`PD` apagada / `PN` acesa + chip `AUTO` `07:00`/`19:00` pelo relógio local)**, **marca d'água holográfica no Hero + painel obsidian `A Tríade de Juízes` na capa**, **primeiro nome na saudação/topo** (apelido exclusivo no Ranking com selo `Você`), **notificação diária do Top 10** (`1×/dia UTC`, só se mudou, sem expor terceiros), **inteligência comportamental leve no Supabase RLS** para o Modo Dev (retenção `24h/7d/2+ dias`, trilhas, barras CSS por aba, Top 25 ordenável, CSV), **humanização gratuita de voz `pt-BR`** (preservando `v26a` no iOS/WebKit), **roteamento gratuito de IA** (modelo leve padrão, avançado só em difíceis com teto diário, cache exato SHA-256 **sem cache semântico**, `3/min` e `20/dia`, circuit breaker `70/90/100%`, fallback estático citado e `pgvector` `HNSW` + FTS `pt-BR` sem Vectorize), além de **suporte `SLA 48h`, notificações, mensagens formais e apelido travado em `3` trocas** (`sw.js v38` *network-first*, zero CDNs).
- **Cadastro `18+`, apelido seguro (FNV-1a) e LGPD `pilot-v1.0`:** trava de e-mail pronto para o lançamento oficial (reenvio incluído), ranking coletivo bloqueado no piloto (só ranking pessoal + gráfico SVG nativo `80%`) e telemetria mínima sem IP bruto nem texto livre;
- **Observabilidade server-gated (Modo Desenvolvedor):** painel oculto liberado apenas por verificação no servidor (**zero e-mail hardcoded**), com gráficos diário/semanal/mensal em SVG, vigília de pausa `7d` e gatilho sanitizado de alertas de falhas com resolução em 1 clique.
- **Revisão espaçada (`24h / 7d / 30d`)** pronta para `FSRS`, com **teto diário de `15` itens** contra acúmulo;
- **Simulado cronometrado (`SIMULAÇÃO`)** com dicas/gabarito bloqueados durante o relógio, salvamento incremental a cada clique e debrief obrigatório;
- **Citações oficiais com recusa honesta** quando um assunto não consta na base verificada.

---

## Arquitetura, método e segurança

- **Infraestrutura:** Cloudflare Pages (`public/` estático + Pages Functions + `sw.js v38` *network-first* sem precache de HTML, zero CDN) + binding nativo **Workers AI** (modelo leve padrão + avançado sob demanda com cotas `3/min`, `20/dia` e circuit breaker `70/90/100%`, ZDR / sem treino no plano gratuito) + backup **Groq Free** + fallback estático `base_only` + **Supabase Free** (**RLS estrita + `GRANT`s mínimos + sessão única atômica + cache exato + analytics agregado + notificação Top 10 + arquitetura `pgvector` `HNSW` + FTS `pt-BR`**). **Voz local** ativa no navegador (backup Whisper no servidor segue travado por `VOICE_ENABLED`).
- **Governança Tríade (`IN DEVELOPMENT`, regras permanentes `PR-01..PR-22` + `5` portões bloqueantes):** **Ptah** (execução) · **Ma'at** (auditoria com veto) · **Thoth** (explicação em PT-BR e memória) · **Autoaprendizagem governada em 3 loops**.
- **Validação real:** gate Ma'at com **`0` erros** + **`148/148` testes `unittest` verdes** + **CI automatizado (GitHub Actions)** + SSOT determinístico cobrindo `69` fontes oficiais (`43` com `needs_full_pdf_check`), `7` guardas de revogação, `123` siglas (`7` alertas ISMP, `2` ambíguas), `97` chunks, `114` questões únicas (`66`/trilha), `29` PDFs, **`102`** questões isoladas pós-lançamento, **aba mobile persistente (`320px`/`150%`/`5,5s`) + painel real + redesign Thoth (`v38`)**, **Parte D (trilhas simples, `19/19` sem overflow `320–1366px`)**, **esfera única móvel da IA**, **matriz `320–1366px`**, **Lâmpada de Florence `PD`/`PN` + `AUTO`**, **menu recolhível/dobrável**, **vitrine da Tríade**, **roteamento/cache exato/circuit breaker**, trava `4` semanas, suporte `SLA 48h`, sessão única ativa, voz `v26a` e varredura *fail-closed* de segredos.

Veja mais detalhes (em inglês): [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) · [`docs/METHODOLOGY.md`](./docs/METHODOLOGY.md) · [`docs/SECURITY-OVERVIEW.md`](./docs/SECURITY-OVERVIEW.md) · [`docs/BUILD-STORY.md`](./docs/BUILD-STORY.md).

---

## O que foi intencionalmente mantido privado

Por razões comerciais, de segurança e de privacidade (LGPD), **não** estão neste repositório público: banco de questões, comentários, guias PDF pré-prova, prompts de sistema, código-fonte de produção/API/pipeline, definições SQL do banco, parâmetros internos de prova, arquivos de ambiente ou dados de alunos. As atualizações desta vitrine passam por **allowlist explícita (*default deny*)**, varredura automática *fail-closed* de segredos/e-mails e revisão humana do diff antes de qualquer push público.

---

## Licença

Repositório público exclusivo para **visualização e avaliação técnica**. Nenhuma licença open-source é concedida; qualquer reutilização de conteúdo, documentação ou marca exige autorização prévia por escrito do autor ([`LICENSE`](./LICENSE)).
