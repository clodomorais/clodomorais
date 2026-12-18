# Plano: CRM KOLOB na segunda onda da IA

Data: 17/12/2026 · Foco: resultado da KOLOB (vender e aprovar mais). Virar produto para outras imobiliárias fica para depois, quando houver prova de resultado.

**Escopo (decidido em 17/12/2026):** este plano trata **só da segunda onda**. Proteção do servidor e do WhatsApp, ajustes de roteiro e o teste do Tivoli ficam com o Clodoaldo, fora deste documento. Onde uma fase depende de algo dessa outra trilha, isso aparece em "Depende de".

**Nomes:** o plano usa **Fase** (0 a 5) para não confundir com as **Etapas** de publicação do CRM ("publicar Etapa 28"). Cada fase vira uma ou mais Etapas quando for construída.

---

## 1. O que é segunda onda (e o que não é)

O CRM hoje é um **sistema de primeira onda com motores de segunda onda dentro**:

- **Casca de primeira onda:** Kanban de 17 colunas, lista de conversas, follow-up em intervalos fixos e envio em massa. Foi pensada para um humano operar.
- **Motor de segunda onda:** IA que atende, Organizador que preenche a ficha e move cards, aprendizado noturno e "O que a IA fez" com desfazer.

A primeira onda faz **mais rápido o que o corretor já fazia**. A segunda onda faz o que **não era possível sem IA**.

**Teste para qualquer ideia:** *se eu tirar a IA, isso ainda faz sentido?* Se faz, é primeira onda.

**O CRM é de segunda onda quando:**
1. **Mede pelo resultado.** Toda decisão da IA é julgada por contrato fechado e aprovação, não por mensagem enviada.
2. **Descobre sozinho o que funciona.** Hoje quem descobre ("número antes de documento converte mais") é uma pessoa lendo conversas. Na segunda onda, o sistema levanta a hipótese, testa numa parte dos leads, mede e adota o que vence.
3. **Decide lead a lead.** Cada cliente recebe a próxima ação certa para ele, não uma régua igual para todos.
4. **Deixa o humano só com o que exige julgamento.** O corretor vê exceções, não o funil inteiro.
5. **Fica mais inteligente a cada corretor que entra.** É o efeito de rede.

| Fase | Critério que atende |
|---|---|
| 0 · Desfecho | base de 1 (sem ela nada aprende) |
| 3 · Laboratório de conversão | 1 e 2 (**o centro do plano**) |
| 2 · Próxima ação por lead | 3 |
| 1 · Tela "Hoje" | 4 |
| 4 · Crédito inteligente | 1, 2 e 3 aplicados ao crédito |
| 5 · Inteligência coletiva | 5 |

## 2. Objetivos, não-objetivos e anti-objetivos

**Objetivos**
1. Toda decisão da IA passa a ser medida pelo **resultado**.
2. O sistema descobre, testa e adota melhorias **sem depender de alguém ler conversas**.
3. O corretor gasta o tempo só no que exige julgamento humano.
4. O sistema fica mais inteligente a cada lead e a cada corretor.

**Não-objetivos (agora)**
- Vender o CRM para outras imobiliárias.
- Trocar a stack (Python, PostgreSQL, React e Claude continuam).
- Canais novos (Instagram, site, ligação).

**Anti-objetivos: falhou se acontecer, mesmo que "funcione"**
- A IA promete aprovação, inventa número ou omite "sujeito a análise de crédito".
- Um teste automático piora a conversão e ninguém percebe.
- O corretor perde o controle: a IA muda o roteiro sem ele ver nem poder desfazer.
- Dados de um cliente aparecem para outro corretor.
- As mensagens sobem e a conversão não sobe (spam com cara de inteligência).

## 3. Restrições que valem para todas as fases

- Regras de negócio intocáveis: MCMV, Caixa, Pacaembu, **nunca inventar número**, **sempre "sujeito a análise de crédito"**.
- Janela de envio das 8h às 20h. Atendimento da IA das 5h às 21h30. Quem pediu para sair nunca mais recebe mensagem.
- Cada corretor só vê os próprios dados.
- Processo atual: Revisor confere toda mudança, nada vai ao ar sem "publicar Etapa X", backup do banco antes de cada publicação e script, decisões em `memoria/DECISOES.md`.
- Toda ação nova da IA aparece em "O que a IA fez" e pode ser desfeita.
- LGPD: documentos são dados pessoais sensíveis. Acesso restrito, registro de acesso e prazo de retenção.

## 4. Abordagens consideradas

| Abordagem | Como seria | Troca | Decisão |
|---|---|---|---|
| **A. Resultado registrado primeiro, depois o laboratório** | Fase 0 registra desfecho e motivo. A Fase 3 transforma o aprendizado noturno em testes medidos por esse desfecho. | 2 a 4 semanas "invisíveis" no começo, mas tudo depois é mensurável e se melhora sozinho. | **Escolhida** |
| B. Começar pelo crédito inteligente | Ataca a parte mais visível do MCMV. | Os dados mostram que 54% de quem envia documento já fecha. O ganho está antes do documento, e sem desfecho não dá para medir. | Vira a Fase 4 |
| C. Começar pela interface nova | Muda o que o corretor vê primeiro. | Visual novo sem inteligência nova é primeira onda com roupa nova. | Vira a Fase 1, já com dados |

## 5. Base de comparação: KOLOB, 90 dias até 17/12/2026

| Ponto do funil | Leads | % dos 1.270 |
|---|---|---|
| Clientes novos | 1.270 | 100% |
| Responderam depois do primeiro contato | 849 | 67% |
| Chegaram a "Em conversa" | 705 | 56% |
| Chegaram a "Simulação enviada" | 260 | 20% |
| Chegaram a "Visita marcada" | 179 | 14% |
| Enviaram documentação (terreno + construção / Pacaembu) | 166 + 101 = 267 | 21% |
| Aprovados (terreno e construção / Pacaembu) | 101 + 97 = 198 | 16% |
| Reprovado / pendência | 97 | 8% |
| **Fechados** (terreno e construção / Pacaembu) | 75 + 69 = **144** | **11%** |
| Pararam de responder | 848 | 67% |
| Primeira resposta (mediana) | 13 min | |

As somas supõem que os dois caminhos não se sobrepõem. Confirmar no banco.

**O que isso diz para a segunda onda**
- Depois do documento o funil funciona: 54% de quem envia documento fecha.
- A perda está antes: dos 705 que conversaram, só 38% enviaram documento.
- Portanto, os primeiros testes da Fase 3 e as primeiras decisões da Fase 2 miram **conversa → documento**. Levar essa passagem de 38% para 50% vale cerca de **46 fechamentos a mais por trimestre**.

**Custo da IA não é restrição:** o atendente (Sonnet 5.5) custa cerca de R$ 0,43 por conversa. A KOLOB gasta uns R$ 229 no mês, menos de R$ 5 por negócio fechado. Nenhuma fase deve economizar modelo à custa de conversão.

---

## 6. As fases

Ordem:

```
Fase 0 (desfecho) ──► Fase 3 (laboratório de conversão) ──► Fase 2 (próxima ação por lead)
         │                         │
         └──► Fase 1 (tela Hoje)   └──► Fase 4 (crédito inteligente) ──► Fase 5 (inteligência coletiva)
```

- A **Fase 0** começa já e é pequena, porque boa parte já existe.
- A **Fase 1** pode correr junto com a 3, porque não depende de aprendizado.
- A **Fase 3** vem antes da 2 porque é o motor: a Fase 2 usa o mesmo mecanismo de teste para provar que a decisão por lead vence a régua fixa.

### Fase 0 · Desfecho de cada lead

**Objetivo:** todo lead termina com um resultado e um motivo, registrados sem trabalho manual.

**O que já existe (levantado no banco em 17/12/2026)**
- Histórico de colunas na tabela `movimentos`: de onde, para onde, quem moveu e quando. São 2.556 registros desde 14/11.
- O desfecho sai das colunas: **Aprovado** (9 e 10), **Fechado** (13 e 14), **perdido** (16 Sem interesse e 17 Cliente perdido) e **Reprovado / pendência** (11, que ainda não é perda).
- O campo `motivo_perda` existe, mas só 3 clientes o têm preenchido. `valor_negocio` e `comissao` existem e estão vazios.

**O que falta fazer**
1. **Motivo ao entrar nas colunas 11, 15, 16 e 17 e em "Não responde".** O Organizador preenche `motivo_perda` com uma lista fechada e o corretor confirma com um toque.
   - Reprovado: renda insuficiente, restrição no nome, FGTS, idade e prazo, documentação, outro.
   - Desistiu ou perdido: parcela, entrada, localização, tamanho da casa, comprou com outro, parou de responder, sem perfil, outro.
2. **`valor_negocio` e `comissao` preenchidos ao Fechar.** Sem isso não dá para medir em dinheiro.
3. **Rótulo próprio para o follow-up automático.** Hoje ele entra junto com a IA atendente.
4. **Visita feita.** São 179 marcadas e nenhuma registrada como feita. Criar "visita feita / não compareceu", que a IA pergunta ao corretor no dia seguinte.
5. **Campos novos na ficha**, preenchidos pelo Organizador:
   - tipo de renda (CLT, autônomo com IR, autônomo sem IR, informal, aposentado);
   - FGTS (sim / não / não sabe);
   - estado civil;
   - dependentes;
   - empreendimento de interesse.

   Hoje a renda é texto livre. A Fase 3 precisa desses campos para comparar por perfil.
6. **Retroativo:** rodar o Organizador sobre os leads já nas colunas 11 e 15 a 17 para preencher o motivo, marcado como "inferido".

**Métrica de sucesso:** 90% dos leads que entraram nas colunas 11, 15, 16 e 17 nos últimos 30 dias com motivo, e 100% dos Fechados com valor.

**Critério para seguir:** 4 semanas de dados com desfecho e motivo.

### Fase 3 · Laboratório de conversão (o centro do plano)

**Objetivo:** o sistema descobre o que converte, **testa** antes de adotar e **mede** pelo resultado real. É o salto de "a IA imita o corretor" para "a IA descobre o que funciona, inclusive o que o corretor não sabe".

**O que já existe (desde 16/12/2026, na KOLOB)**
- Toda noite às 22h, o Opus 5.5 compara até 75 conversas que avançaram com até 75 que esfriaram e reescreve a seção "O que mais converte" da memória do agente.
- Às 13h roda uma rodada só com as respostas que o corretor deu à mão.
- A versão anterior fica guardada. Entra no ar sozinha, sem "publicar".

**Os limites de hoje:**
- "Avançou" é só mudança de coluna, não resultado.
- A mudança vale para 100% dos leads de uma vez, sem grupo de comparação. Não dá para saber se melhorou ou piorou.
- Não há proteção automática contra uma reescrita que contradiga as regras de negócio.

**O que muda**

1. **Aprender pelo desfecho real** (aprovado, fechado, com valor) da Fase 0, e **por perfil** (tipo de renda, empreendimento).
2. **Hipótese em vez de reescrita direta.** O aprendizado noturno deixa de reescrever o roteiro e passa a propor **hipóteses**. Exemplo: "dar uma estimativa com número antes de pedir documento aumenta a passagem conversa → documento".
3. **Teste com grupo de comparação.** Cada hipótese roda numa parte dos leads novos (por exemplo 30%), sorteada. O resto segue o roteiro atual. O sistema mede a passagem conversa → documento e, quando houver volume, documento → fechado.
4. **Adoção automática com regra clara.** A hipótese vira roteiro para todos só quando vence com margem e volume mínimos, definidos em `DECISOES.md`. Se perder, é descartada e registrada ("testado e não funcionou"), para não ser testada de novo.
5. **O teste é medido por fatos, não por classificação da IA (aprendido em 18/12/2026).** A releitura de 28 cards mostrou que a IA pode classificar o mesmo card de formas diferentes em duas leituras. Por isso:
   - o resultado de um teste usa só eventos registrados: mudança de coluna, documento recebido, aprovado, fechado com valor;
   - motivo e "Parou depois de" inferidos servem para **gerar hipóteses e segmentar**, nunca para decidir se uma hipótese venceu;
   - classificação com temperatura zero e lista fechada, para reduzir a variação;
   - releitura em massa de motivos só com conferência card a card.
6. **No máximo 2 testes ao mesmo tempo**, para um não contaminar o outro com 400 a 500 leads por mês.
7. **Proteções:**
   - uma checagem automática bloqueia qualquer hipótese ou reescrita que contradiga as regras de negócio;
   - o briefing diário mostra os testes em andamento, os resultados e o que foi adotado, com botão de desfazer;
   - mudança de regra de negócio (por exemplo visita antes do crédito) **nunca** vira teste automático. Só entra com o "publicar" do corretor.
8. **Primeiras hipóteses para testar** (vieram da análise manual das conversas):
   - estimativa com número antes de pedir documento;
   - no máximo duas tentativas da mesma pergunta;
   - resposta com número para "como funciona o financiamento";
   - caminho concreto para perfil difícil, em vez de "vou ver";
   - alternativa concreta quando há objeção de entrada ou tamanho;
   - dois horários ou dois caminhos sempre.

   Se o Clodoaldo já tiver aplicado alguma delas à mão, a Fase 3 mede o efeito antes e depois, em vez de testar.

**Primeiro teste (desenhado em 18/12/2026): número antes de documento**

- **Evidência (contas no banco, 18/12):** depois de um pedido de documento, 43% somem em 3 dias. Depois de um valor ou simulação, 12%. Só 8% dos que entram em follow-up tinham recebido um valor. Isso é comparação, não prova: quem recebe simulação costuma estar mais adiantado na conversa. Por isso o teste.
- **Quem entra:** leads novos que chegam a "Em conversa" a partir da publicação. O sorteio é fixo por cliente (pelo número do card) e separado por produto (Pacaembu e terreno + construção), para os dois grupos terem a mesma mistura.
- **Grupo teste:** antes do primeiro pedido de documento, a IA dá uma estimativa (valor financiável e parcela) calculada pelo sistema, com "sujeito a análise de crédito", e pergunta "faz sentido pra você?". Só depois pede documento.
- **Grupo controle:** o roteiro atual.
- **Medida principal (fato):** % que chega a "Enviou documentação" (ou "Enviou documentação Pacaembu") em até 14 dias depois de entrar em "Em conversa".
- **Medida rápida:** % que fica 3 dias sem responder logo depois do pedido de documento. Mostra a direção do teste em semanas.
- **Medidas de segurança:** pedidos de "sair", denúncias e bloqueios por grupo; auditoria de amostra para confirmar que nenhum valor foi inventado.
- **Tamanho:** dividir meio a meio. Com cerca de 235 leads por mês chegando a "Em conversa", detectar uma subida de 38% para 50% exige uns 260 leads por grupo, o que dá **cerca de 2 meses**. Com 30% no teste levaria o dobro. A medida rápida dá a direção antes disso.
- **Pré-requisito:** o sistema precisa ter um cálculo de estimativa por renda e produto, com regras escritas pelo Clodoaldo. A IA não pode criar o número. Se o cálculo não existir, ele é a primeira Etapa do teste.
- **Parada antecipada:** se a medida rápida do grupo teste piorar de forma clara depois de 4 semanas, o teste para e volta ao controle.

**Métrica de sucesso:**
- ao menos uma hipótese testada por mês com resultado claro (adotada ou descartada);
- a passagem conversa → documento subindo de forma sustentada em relação aos 38% da base.

**Depende de:** Fase 0.

### Fase 2 · Próxima ação por lead

**Objetivo:** trocar a régua fixa (6 h, 24 h, 3, 5, 10 e 20 dias) pela **próxima ação certa para cada lead**: quando enviar, o que dizer ou não enviar nada. Ataca os 848 que pararam de responder.

**Sinais que a IA usa**
- Coluna em que o lead parou e o que aconteceu antes (sumiu depois da simulação costuma indicar objeção de parcela; depois do pedido de documento, atrito).
- Datas que o próprio lead citou ("recebo dia 5", "volto de viagem dia 20").
- Horário em que ele costuma responder.
- Objeção dita na conversa.
- O motivo registrado na Fase 0.

**Proteções**
- Janela das 8h às 20h e bloqueio de quem pediu para sair continuam iguais.
- Teto de mensagens sem resposta por lead por semana (valor em `DECISOES.md`).
- Respeita o teto diário de envios por número que o Clodoaldo definir.
- Nunca inventar número, sempre "sujeito a análise de crédito".
- "Não enviar nada" é uma decisão válida e registrada.

**Como provar:** pelo mecanismo da Fase 3. Metade dos leads parados segue a régua fixa e metade segue a decisão por lead, por 4 semanas. Comparar a % que responde, a % que avança em 14 dias e o número de mensagens enviadas.

**Critério para adotar:** converte igual ou melhor **com menos mensagens**.

**Depende de:** Fases 0 e 3, e do teto de envios definido pelo Clodoaldo.

### Fase 1 · Tela "Hoje"

**Objetivo:** a tela principal deixa de ser o funil e passa a ser a fila do que só o corretor pode decidir. A IA cuida do resto.

**O que entra na fila**
1. Clientes que a IA passou para o corretor (hoje de 3 a 14 por dia, cerca de 7). Ficam no topo. O aviso fica só no CRM, como o Clodoaldo decidiu.
2. Documentos recebidos aguardando conferência.
3. Leads com sinal forte de compra ("quero visitar", "quanto fica a entrada", enviou todos os documentos).
4. Tarefas vencidas.
5. Desfechos, motivos e visitas para confirmar (Fase 0).
6. Resultados de testes da Fase 3 e ações da IA de maior risco que pedem aprovação.

**Ordem:** primeiro urgência (cliente passado pela IA), depois proximidade da assinatura. Quando a Fase 3 tiver dados, a ordem passa a usar a probabilidade real de fechamento.

```
HOJE · 7 itens                                         Kanban ›
─────────────────────────────────────────────────────────────
🔴 Ana Souza · IA passou para você
   "Posso usar FGTS do meu marido se não somos casados?"
   [Responder]  [Ver conversa]

🟠 Pedro Lima · enviou holerite + RG + comprovante
   Falta: extrato FGTS                      [Conferir docs]

🟢 Julia R. · pediu visita sábado
   Sugestão: confirmar sábado 10h           [Confirmar]  [Outro horário]

⚪ 3 motivos e 2 visitas para confirmar      [Revisar em 30 s]
```

O Kanban continua existindo como visão secundária e relatório.

**Métrica de sucesso:** o tempo de resposta aos clientes passados pela IA cai pela metade e a fila zera na maioria dos dias.

**Critério:** o corretor usa a tela Hoje como tela inicial por 2 semanas sem voltar ao Kanban para trabalhar.

**Depende de:** Fase 0 (itens 5 e 6). O resto pode começar antes.

### Fase 4 · Crédito inteligente

**Objetivo:** depois do documento, o sistema **aprende quais perfis aprovam** e prepara o cliente para isso: menos "Reprovado / pendência" (97 em 90 dias) e aprovação mais rápida.

**O que muda**
1. **Lista de documentos por perfil**, a partir dos campos da Fase 0 (CLT, autônomo, informal, FGTS, casado ou união estável, dependentes). A IA pede só o que aquele perfil precisa, na ordem certa.
2. **Conferência automática de cada documento:**
   - está legível e é o documento certo;
   - o nome bate com o do cliente;
   - a data está dentro do prazo que a CCA aceita;
   - a renda foi extraída.

   Hoje o Haiku já escreve uma linha por documento ("holerite de outubro, R$ 3.200"). O passo é transformar essa linha em dado estruturado.
3. **Previsão de aprovação**, que é a parte de segunda onda:
   - com o histórico de aprovados e reprovados por perfil, o sistema estima a chance e aponta o que costuma derrubar aquele perfil;
   - para o corretor: a estimativa completa;
   - para o cliente: só orientação ("para seguir falta o extrato do FGTS"), **nunca promessa de aprovação**, sempre "sujeito a análise de crédito".
4. **Dossiê pronto para a CCA**, enviado pelo e-mail da KOLOB (decisão registrada), com o WhatsApp como alternativa. Status rastreado: enviado, em análise, pendência, aprovado, reprovado.
5. **O retorno da CCA alimenta o desfecho.** O contato da CCA é marcado como parceiro. O Organizador lê o retorno no e-mail e no WhatsApp e atualiza o lead. É isso que faz a previsão do item 3 melhorar sozinha.

**Métricas de sucesso**
- % de dossiês devolvidos por pendência.
- Taxa de aprovação.
- Tempo do primeiro documento até o dossiê completo.

**Depende de:**
- Fases 0 e 3;
- **documentos guardados no servidor** (trilha do Clodoaldo), porque hoje o CRM só guarda a referência e o WhatsApp pode deixar de servir o arquivo;
- **quais meses a CCA aceita para cada documento** (o Clodoaldo confirma com a CCA).

### Fase 5 · Inteligência coletiva

**Objetivo:** cada corretor que entra deixa o sistema mais inteligente para todos. É o efeito de rede.

**O que muda**
- Os testes e aprendizados das Fases 3 e 4 passam a usar dados **agregados e anonimizados** de todos os corretores. Com cerca de 7 corretores, os testes chegam a resultado mais rápido do que com a KOLOB sozinha.
- Hipótese que venceu num corretor vira candidata a teste nos outros. Exemplo real: o "pacote" do André no Tivoli teria sido descoberto e proposto pelo sistema.
- Cada corretor vê o próprio desempenho comparado com a média do grupo, sem ver o de ninguém em particular.
- **Nunca** cruza dado de cliente entre corretores. Os corretores concordam antes de entrar no agregado.

**Retroativo nas bases dos outros corretores (decidido em 17/12/2026):** depois que o retroativo da KOLOB (Etapa 31) estiver conferido e completo, o mesmo processo roda nas bases dos outros corretores, para o Laboratório já nascer comparando todos. Condições:
1. **Cada corretor concorda antes**, sabendo que só padrões agregados (taxas e contagens) são comparados, nunca conversas ou dados de cliente.
2. **Uma empresa por vez**, com cópia do banco antes, o mesmo teste de 50 conversas sem gravar e os mesmos critérios: nenhum campo inventado, no máximo 1 ou 2 erros em 20 e a distribuição do "Parou depois de".
3. **Conferir se a lista de opções serve para o Pacaembu.** André, Márcia e a Construtora trabalham quase só com Pacaembu. Se muitos caírem em "outro", a lista ganha opções antes de rodar o resto.
4. **Ordem sugerida:** Márcia e André primeiro (maior volume e mais Pacaembu), depois Giseli, Bruna, Construtora Pacaembu e Carlos.

**Base técnica já existe:** cada corretor é uma "empresa", toda consulta é filtrada por ela, e há testes para isso. O agregado é feito por um processo separado que só lê contagens e taxas, nunca conversas de outra empresa.

**Métrica de sucesso:** um corretor novo chega à conversão média do grupo mais rápido do que chegaria sozinho.

**Depende de:** Fases 3 e 4 funcionando na KOLOB.

---

## 7. O que fica para quem for construir

- Nomes de tabelas, campos e endpoints.
- Como sortear os grupos de teste e calcular se uma hipótese venceu.
- Modelo e prompts de cada fase. O custo não é critério; a conversão é.
- Formato exato do dossiê, que depende do padrão da CCA.

## 8. Decisões a registrar em `DECISOES.md`

- Foco na KOLOB antes de virar produto (17/12/2026).
- Este plano cobre só a segunda onda. Proteção, roteiro manual e Tivoli ficam com o Clodoaldo (17/12/2026).
- Ordem: 0 → 3 → 2, com a 1 em paralelo à 3; depois 4 e 5.
- Lista fechada de motivos de perda e reprovação (Fase 0).
- Regra de adoção de hipótese: margem e volume mínimos, % de leads em teste, máximo de 2 testes ao mesmo tempo (Fase 3).
- O que nunca vira teste automático: regras de negócio e regras do corretor (Fase 3).
- Teto de mensagens sem resposta por lead por semana (Fase 2).
- Retroativo (motivo, "Parou depois de" e perfil) roda nas bases dos outros corretores depois que o da KOLOB estiver conferido, com o acordo de cada um (17/12/2026, Fase 5).

## 9. Dependências na trilha do Clodoaldo

Essas tarefas não fazem parte deste plano, mas destravam fases dele:

| Tarefa | Destrava |
|---|---|
| Guardar documentos no servidor no recebimento | Fase 4 |
| Confirmar com a CCA quais meses ela aceita para cada documento | Fase 4 |
| Definir o teto diário de envios por número de WhatsApp | Fase 2 |

## 10. Fatos levantados no servidor (17/12/2026)

- Colunas: 17, com o significado de cada uma na Fase 0. O CLAUDE.md ainda cita "Interesse Casa" e "Responderam / Follow-up", que não existem mais.
- Organizador: roda a cada minuto e pega conversas paradas há 10 minutos, até 15 por vez. Usa Haiku e Sonnet, lê as últimas 25 mensagens, registra o motivo e o estado anterior, e nunca move sozinho para Fechado ou Aprovado.
- Origem das mensagens: corretor pelo celular, corretor pelo CRM, IA, envio em massa e saudação já são separados. O follow-up automático, não.
- Ficha: nome, número, renda (texto livre), terreno, região, cidade, idade, modalidade, documentos do cônjuge, origem, campanha, anúncio e resumo da IA.
- Base: 1.973 contatos (1.750 clientes) e 65.624 mensagens.
- Testes: 701.
