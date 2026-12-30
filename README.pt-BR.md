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
- **Embaralhamento anti-decoro, trava `> 80%` e `Ranking & Níveis`:** embaralha ordem das questões e alternativas seguras (preservando a chave canônica), exige estritamente **`> 80%`** (mín. `8` questões distintas) para avançar de nível e traz ranking pessoal honesto (zero alunos fictícios);
- **Revisão espaçada (`24h / 7d / 30d`)** pronta para `FSRS`, com **teto diário de `15` itens** contra acúmulo;
- **Simulado cronometrado (`SIMULAÇÃO`)** com dicas/gabarito bloqueados durante o relógio, salvamento incremental a cada clique e debrief obrigatório;
- **Citações oficiais com recusa honesta** quando um assunto não consta na base verificada.

---

## Arquitetura, método e segurança

- **Infraestrutura:** Cloudflare Pages (`public/` estático + Pages Functions + `sw.js v4` sem precache de HTML) + binding nativo **Workers AI** (provedor principal validado ao vivo em `~11 Neurons`/resposta, ZDR / sem treino no plano gratuito) + backup **Groq Free** + fallback local `base_only` + sincronização opcional **Supabase Free** via `fetch` puro (zero CDN, **RLS estrita**, progresso semanal salvo em `profiles.resume_checkpoint` JSONB sem quebrar o schema). **Voz em turnos** ativa no navegador (`SpeechSynthesis` + `Web Speech` com prévia editável obrigatória; backup Whisper no servidor segue travado por `VOICE_ENABLED`).
- **Governança Tríade (`IN DEVELOPMENT`, nota textual apenas):** **Ptah** (execução) · **Ma'at** (auditoria com veto) · **Thoth** (explicação em PT-BR e memória).
- **Validação real:** **`53`** testes automatizados + gate Ma'at com `0` erros no repositório privado (`47` fontes oficiais, **`7` guardas de revogação isolados por trilha**) + benchmark cego ao vivo de `20` perguntas em PT-BR + correção verificada ao vivo de `HTTP 308` *Pretty URLs* no Service Worker.

Veja mais detalhes (em inglês): [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) · [`docs/METHODOLOGY.md`](./docs/METHODOLOGY.md) · [`docs/SECURITY-OVERVIEW.md`](./docs/SECURITY-OVERVIEW.md) · [`docs/BUILD-STORY.md`](./docs/BUILD-STORY.md).

---

## O que foi intencionalmente mantido privado

Por razões comerciais, de segurança e de privacidade (LGPD), **não** estão neste repositório público: banco de questões, comentários, guias PDF pré-prova, prompts de sistema, código-fonte de produção/API/pipeline, definições SQL do banco, parâmetros internos de prova, arquivos de ambiente ou dados de alunos. As atualizações desta vitrine passam por **allowlist explícita (*default deny*)**, varredura automática *fail-closed* de segredos/e-mails e revisão humana do diff antes de qualquer push público.

---

## Licença

Repositório público exclusivo para **visualização e avaliação técnica**. Nenhuma licença open-source é concedida; qualquer reutilização de conteúdo, documentação ou marca exige autorização prévia por escrito do autor ([`LICENSE`](./LICENSE)).
