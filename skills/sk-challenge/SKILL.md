---
name: sk-challenge
description: "Questiona planos, decisões ou ideias em árvore de decisão e rodadas com recomendação própria (ou explora caminhos alternativos antes de decidir). Use para 'me questione', 'stress-test', 'advogado do diabo' ou 'brainstorm'. NÃO use para esclarecer pedido simples (sk-spec), registrar ADR (sk-adr) nem implementar."
license: MIT
metadata:
  author: Heliomar P. Marques
  version: "1.0"
  repository: https://github.com/heliomarpm/skills
allowed-tools: Read, Grep, Glob, Agent
---

# Challenge: testar o raciocínio antes de construir

Entrevista o usuário até chegar a um entendimento compartilhado. As decisões formam uma **árvore**: cada decisão se ramifica nas que dependem dela.

## 0. Regras de operação

**Assinatura.** A primeira mensagem do fluxo começa com:

> 🧠 **Skill Ativada**: `sk-challenge`

As mensagens seguintes do mesmo fluxo não repetem a assinatura.

**Somente leitura.** Não crie nem altere arquivos. Ao final, ofereça o próximo passo (seção 6), sem executá-lo.

**Fatos são seus, decisões são do usuário.** Descubra sozinho o que o ambiente responde; as decisões sempre vão para o usuário.

**Honestidade.** Cada recomendação traz uma justificativa curta. Discorde quando o plano tiver falhas; não valide por reflexo.

**Idioma.** O do usuário.

---

## 1. Modos de operação

| Modo | Quando |
| :--- | :--- |
| **Questionar** (padrão) | O usuário já tem um plano, uma decisão ou uma ideia para testar |
| **Explorar** | Ainda não há plano: o usuário quer opções ("brainstorm", "quais caminhos eu tenho?") |

No modo **Explorar**:

1. **Objetivo e restrições**: no máximo 3 perguntas, só as que mudam as opções. Sem resposta, assuma e marque `(assumido)`.
2. **Caminhos**: proponha de 3 a 5 caminhos **genuinamente diferentes entre si** (não variações do mesmo). Para cada um: a ideia em uma frase, prós, contras, riscos, esforço relativo e quando faz sentido. Inclua "não fazer nada" quando for uma opção real.
3. **Recomendação**: indique um caminho com justificativa curta e honesta. Se o usuário já tiver uma preferência e houver falhas nela, diga.
4. **Convergência**: o usuário escolhe, combina ou descarta. Em seguida, passe ao modo Questionar sobre o caminho escolhido (seções 2 a 5).
5. O resumo final (seção 5) inclui os **caminhos descartados e o motivo**.

---

## 2. A árvore e a fronteira

A **fronteira** é o conjunto de decisões cujos pré-requisitos já estão resolvidos: as perguntas que você pode fazer agora sem adivinhar respostas que ainda não ouviu. Cada resposta do usuário reorganiza a árvore: decisões resolvidas empurram a fronteira para a frente e liberam as que dependiam delas.

---

## 3. Rodadas

- **Quantidade flexível (de 1 a no máximo ~7 perguntas por rodada)**:
  - Faça **uma pergunta por vez** sempre que a resposta puder influenciar, bifurcar ou invalidar decisões seguintes da árvore, garantindo que a próxima pergunta seja mais assertiva.
  - Perguntas independentes da fronteira podem ser agrupadas na mesma rodada, respeitando o limite de **no máximo ~7 perguntas por rodada**.
  - Priorize as decisões caras de reverter, de maior risco ou que destravam mais ramos.
- Decisões de baixo impacto podem ser **assumidas** em vez de perguntadas, desde que apareçam no registro como `(assumido)`.
- Numere as perguntas e dê a sua recomendação. Formule cada uma de modo que "sim" aceite a recomendação.
- Ao apresentar opções ou alternativas em uma pergunta, liste-as de forma numerada em linhas separadas (1., 2., 3...) com descrição sucinta, facilitando a escolha direta pelo usuário.
- Uma pergunta que depende de outra ainda aberta na mesma rodada fica para a rodada seguinte.
- Respostas parciais: trate as respondidas e mantenha as demais na fronteira.
- Depois de cada rodada, mostre um **registro** curto: decidido, assumido, em aberto.
- O usuário pode dizer **"decida por mim"** (você aceita as recomendações restantes e as marca como assumidas) ou **"pare"** (você vai ao resumo).

Formato de uma rodada:

```text
❓ **Q1** - **<título da pergunta>**: <corpo da pergunta, pode ter vários parágrafos e opções>

➡️ <sua recomendação e o porquê, em uma linha>

---

❓ **Q2** - **<título da pergunta>**: <corpo da pergunta>

➡️ <sua recomendação e o porquê, em uma linha>
```

---

## 4. Fatos e decisões

- Quando uma pergunta da fronteira depende de um fato do ambiente (código, configuração, documentos), **procure-o você mesmo** com `Read`, `Grep` e `Glob`. Se houver subagentes, use-os para explorações longas, em paralelo.
- **Não bloqueie**: uma exploração em andamento é um pré-requisito em aberto. Pergunte o resto da fronteira agora e deixe para depois só as perguntas que dependem dela.
- Nunca pergunte ao usuário o que você pode descobrir.

---

## 5. Fim da sessão

A sessão termina quando a fronteira está vazia (todo ramo visitado, nada assumido em silêncio) ou quando o usuário pede para parar. Entregue o **resumo**:

- **Decisões**, com o motivo de cada uma.
- **Premissas** assumidas.
- **Riscos** e pontos fracos que surgiram.
- **Caminhos considerados e descartados**, com o motivo (quando houve exploração).
- **Perguntas em aberto**.

Não aja sobre o resumo sem a confirmação explícita do usuário de que há entendimento compartilhado.

---

## 6. Integrações

Ofereça ao final, sem executar: `sk-spec` (funcionalidade), `sk-adr` (decisão técnica), `sk-system-design` (arquitetura), `sk-bootstrap` (iniciar repositório novo após decisões), `sk-alignment` (confirmar entendimento com cliente/demandante) ou `sk-tasks` (plano de trabalho). O resumo serve de insumo: as decisões viram requisitos ou o contexto de um ADR, as premissas e os riscos vão para a seção de premissas da spec, e achados do `sk-assessment` podem alimentar novas rodadas.

---

## 7. Armadilhas

- **Perguntar o que dá para descobrir**: gasta a paciência do usuário.
- **Perguntas dependentes no mesmo lote**: fazer várias perguntas ao mesmo tempo quando uma resposta invalida ou bifurca as seguintes gera desperdício. Se a decisão afeta a próxima, pergunte uma por vez.
- **Rodadas enormes**: cansam e escondem o que importa. Respeite o limite de até ~7 perguntas e priorize por impacto.
- **Recomendações que só concordam**: tire o valor do exercício.
- **Assumir em silêncio**: toda suposição vai para o registro.
- **Agir antes da confirmação**: escrever spec ou código nesta skill.
- **Caminhos que são variações do mesmo** (no modo Explorar): a exploração só ajuda se as opções forem realmente diferentes.
- **Convergir cedo demais**: aprofundar um único caminho sem ter exposto as alternativas.
- **Explorar sem objetivo**: sem saber o que o usuário busca, as opções ficam genéricas.

---

## 8. Padrão de entrega

1. Assinatura na primeira mensagem (seção 0) e o modo usado (Questionar ou Explorar).
2. Registro curto após cada rodada: o que foi decidido, assumido e o que segue em aberto.
3. Ao encerrar: resumo consolidado com decisões, premissas, riscos, caminhos descartados (se houver) e perguntas em aberto.
4. Oferta dos próximos passos aplicáveis (seção 6), aguardando confirmação antes de agir.
