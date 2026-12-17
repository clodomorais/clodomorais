# Plano: CRM KOLOB na segunda onda da IA

Data: 17/12/2026 · Foco: resultado da KOLOB (vender e aprovar mais). Virar produto para outras imobiliárias fica para depois, quando houver prova de resultado.

Atualizado em 17/12/2026 com os números dos últimos 90 dias e a comparação do Tivoli entre corretores.

**Nomes:** este plano usa **Fase** (Fase P, R, T, 0 a 5) para não confundir com as **Etapas** de publicação do CRM ("publicar Etapa 28"). Cada fase vira uma ou mais Etapas quando for construída.

---

## 1. Por que este plano existe

O CRM hoje é um **sistema de primeira onda com motores de segunda onda dentro**:

- **Casca de primeira onda:** Kanban de 17 colunas, lista de conversas, follow-up em intervalos fixos e envio em massa. Foi pensada para um humano operar.
- **Motor de segunda onda:** IA que atende, Organizador que preenche a ficha e move cards, aprendizado do seu jeito de atender e "O que a IA fez" com desfazer.

A primeira onda faz **mais rápido o que o corretor já fazia**. A segunda onda faz o que **não era possível sem IA**: descobrir o que realmente converte e agir em cima disso, lead a lead.

O teste para qualquer ideia deste plano: *se eu tirar a IA, isso ainda faz sentido?* Se faz, é primeira onda.

## 2. Objetivos, não-objetivos e anti-objetivos

**Objetivos**
1. Toda decisão da IA passa a ser medida pelo **resultado** (contrato assinado e aprovação na Caixa), não pelo volume de mensagens.
2. O corretor gasta o tempo só no que exige julgamento humano.
3. Encurtar o caminho entre o primeiro contato e o dossiê aprovado, que é o gargalo real do MCMV.
4. O sistema fica mais inteligente a cada lead e a cada corretor que entra.

**Não-objetivos (agora)**
- Vender o CRM para outras imobiliárias.
- Trocar a stack (Python, PostgreSQL, React e Claude continuam).
- Criar canais novos (Instagram, site, ligação) antes de terminar as Fases 0 a 4.

**Anti-objetivos: falhou se acontecer, mesmo que "funcione"**
- A IA promete aprovação, inventa número ou omite "sujeito a análise de crédito".
- O número de WhatsApp é banido por volume.
- O corretor perde o controle: a IA publica mudança de roteiro sem o "publicar Etapa X".
- Dados de um cliente aparecem para outro corretor.
- As mensagens sobem e a conversão não sobe (spam com cara de inteligência).

## 3. Restrições que valem para todas as fases

- Regras de negócio atuais continuam intocáveis: MCMV, Caixa, Pacaembu, **nunca inventar número**, **sempre "sujeito a análise de crédito"**.
- Janela de envio das 8h às 20h. Atendimento da IA das 5h às 21h30. Quem pediu para sair nunca mais recebe mensagem.
- Cada corretor só vê os próprios dados.
- Processo atual: Revisor confere toda mudança, nada da IA vai ao ar sem "publicar Etapa X", backup do banco antes de cada publicação e script, e decisões em `memoria/DECISOES.md`.
- LGPD: documentos (RG, CPF, holerite, extrato de FGTS) são dados pessoais sensíveis no contexto financeiro. Acesso restrito, registro de quem acessou e prazo de retenção.
- Toda ação nova da IA aparece em "O que a IA fez" e pode ser desfeita.

## 4. Abordagens consideradas

| Abordagem | Como seria | Troca | Decisão |
|---|---|---|---|
| **A. Dados de resultado primeiro, depois fases em ordem** | Fase 0 registra o desfecho de cada lead. Todo o resto aprende e é medido em cima disso. | 2 a 4 semanas "invisíveis" no começo, mas tudo depois é mensurável. | **Escolhida** |
| B. Começar pelo dossiê de crédito | Ataca direto o maior valor. | Sem desfecho registrado, não há como saber se melhorou nem como aprender quais perfis aprovam. | Vira a Fase 4 |
| C. Começar redesenhando a interface | Muda o que o corretor vê primeiro. | Visual novo sem inteligência nova é primeira onda com roupa nova. | Vira a Fase 1, já com dados |

## 5. Medição de base: KOLOB, 90 dias até 17/12/2026

Sem essa base, nenhuma fase consegue provar que funcionou. Anotar em `DECISOES.md`.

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
| Retornar depois | 69 | 5% |
| Primeira resposta (mediana) | 13 min | |

As somas supõem que os dois caminhos (terreno + construção e Pacaembu) não se sobrepõem. Confirmar no banco.

### O que os números dizem

**Depois que o cliente manda documento, o funil funciona.** Dos 267 que enviaram documentação, 144 fecharam (54%). Dos 198 aprovados, 73% fecharam.

**A perda está antes do documento.** Dos 705 que conversaram, só 37% receberam simulação e 38% enviaram documentos. Dos 1.270, 848 pararam de responder.

**Isso corrige o que eu disse antes.** Eu tinha apontado crédito e dossiê como o gargalo. Os dados mostram que o gargalo é **levar a conversa até o documento**. O dossiê (Fase 4) continua valendo, mas desce de prioridade. Sobe o que faz o cliente chegar ao documento.

**Ordem de grandeza do ganho:**
- Levar a passagem de "conversa" para "enviou documento" de 38% para 50% dá cerca de 352 documentos em vez de 267. Mantendo os 54% que fecham, são cerca de **46 fechamentos a mais por trimestre**.
- Recuperar 5% dos 848 que pararam (≈42) com a mesma taxa de conversa para fechamento (20%) dá cerca de **8 fechamentos a mais por trimestre**.

O primeiro número é a alavanca principal. O segundo é complemento.

### Buracos de registro

- **179 visitas marcadas e 0 visitas feitas.** Ou ninguém registra a visita feita, ou a coluna não existe. Isso é trabalho da Fase 0.
- **Motivo de desistência não existe como dado.** O diagnóstico de "onde esfriam" foi feito lendo conversas, e precisa virar campo.

---

## 6. As fases

Ordem e paralelismo:

```
Fase P (WhatsApp) ───────────────────────────────────────────────►  já, em paralelo
Fase R (roteiro com evidência) ──►  já: correções que os dados mostraram
Fase T (teste Tivoli) ───────────►  já: 4 semanas, medido
Fase 0 (desfecho) ──► Fase 1 (tela Hoje)
                   ├─► Fase 2 (follow-up por sinais)     ── ataca os 848 que pararam
                   ├─► Fase 3 (aprendizado por resultado) ── precisa de ~4–6 semanas de desfechos
                   └─► Fase 4 (dossiê de crédito)         ── depois da 3: o gargalo está antes do documento
                                                  └─► Fase 5 (aprendizado coletivo)
```

R e T não esperam a Fase 0: a análise das conversas já mostrou o que mudar. Mas os resultados delas só são medidos de verdade quando a Fase 0 registrar desfecho e motivo. Por isso a Fase 0 começa junto.

### Fase R · Roteiro com evidência (começa já)

**Objetivo:** levar mais conversas até o documento. A meta é a passagem de "Em conversa" para "Enviou documentação" sair de 38% e chegar a 50%.

Cada item abaixo vem do que a leitura das conversas mostrou.

1. **Número antes de documento.** A IA dá uma estimativa (valor financiável e parcela, calculados pelo sistema e sempre "sujeito a análise de crédito") antes de pedir holerite. Depois pergunta: "faz sentido pra você?". Hoje ela pede renda e documentos antes de o cliente entender, e muitos somem aí.
2. **Nada de repetir a mesma pergunta.** No máximo duas tentativas da mesma pergunta. Depois a IA muda de estratégia e manda a mensagem de "pra não te incomodar, vou resumir…" com o próximo passo e a saída fácil.
3. **"Como funciona o financiamento" ganha resposta com número**, não explicação genérica.
4. **Perfil difícil não encerra a conversa.** Para autônomo sem IR, renda baixa, nome com pendência ou dois financiamentos ativos, a IA diz o caminho ("com IR declarado dá; quando tiver, a gente refaz a conta") e registra o motivo. Nunca "vou ver e te falo" sem prazo. Se não souber, escala para a tela Hoje.
5. **Objeção vira alternativa.** Entrada alta ou casa pequena: oferecer outro terreno, outro projeto ou o sinal de R$ 1.500 do Tivoli.
6. **Sempre dois caminhos.** Dois horários (não só sábado) ou "manda os documentos por foto ou PDF aqui". Pergunta sobre o endereço do escritório nunca fica sem resposta.
7. **Documentos sem atrito.** Lista curta com o mês ("holerite de outubro, extrato do FGTS da empresa atual"), cobrança com o nome e com prazo ("consegue me mandar até amanhã?") e um vídeo curto de como tirar a carteira digital e o extrato do FGTS no celular.

**Como medir:** comparar 4 semanas depois da publicação com a base da seção 5 (conversa para simulação, conversa para documento, e quantos pararam de responder).

**Proteção:** a estimativa do item 1 só usa valores calculados pelo sistema com a regra atual. Nunca número inventado.

### Fase T · Teste do Tivoli (começa já)

**Por quê:** nas conversas que citam Tivoli, o André leva 54% até documento ou aprovação, a Márcia 32% e a KOLOB 18%. A comparação não é exata (André e Márcia só trabalham com o Pacaembu e a KOLOB trabalha com dois produtos), mas a diferença é grande demais para ignorar.

**O que muda, só para leads do Tivoli:**
1. **Pacote do Tivoli** na Biblioteca, enviado pela IA logo depois da abertura: localização (minutos até os pontos de referência, como o André faz com o Atacadão), casa modelo, planta e obra. **Você precisa subir as fotos.**
2. **Sinal de R$ 1.500** e restante parcelado ditos logo no começo.
3. **Casa modelo como convite.** Hoje a regra é visita só depois do crédito aprovado. No Tivoli a casa modelo existe e é o argumento mais forte do André. **Recomendação:** abrir a exceção só para o Tivoli, por 4 semanas, e medir. Depende do seu ok, porque muda uma regra sua.

**Como medir:** % de leads do Tivoli que chegam a documento, antes e depois, e visitas à casa modelo que viram documento.

**Critério:** se em 4 semanas a KOLOB não passar de 18% para pelo menos 30% no Tivoli, volta a regra antiga e o motivo vai para `DECISOES.md`.

### Fase 0 · Desfecho de cada lead

**Objetivo:** todo lead termina com um resultado e um motivo, registrados sem trabalho manual.

**O que muda**
- Novo dado no lead, o **desfecho**:
  - `em_andamento`
  - `contrato_assinado`
  - `aprovado` (aguardando assinatura)
  - `reprovado`, com motivo: renda insuficiente, restrição no nome, FGTS, idade e prazo, documentação, outro
  - `desistiu`, com etapa e motivo: valor da parcela, entrada, localização, comprou com outro, parou de responder, outro
  - `descartado` (fora do perfil)
- **Histórico de etapas com data e hora**: cada mudança de coluna gera um evento (de, para, quando, quem: IA ou corretor). Se já existir, só garantir que está completo.
- **Origem de cada mensagem enviada**: IA atendente, follow-up automático, envio em massa, corretor pelo CRM ou corretor pelo celular. É isso que permite saber *o que* gerou a resposta.
- O **Organizador sugere o desfecho** a partir da conversa e o corretor confirma com um toque. A sugestão aparece em "O que a IA fez".
- **Retroativo**: rodar o Organizador sobre os leads antigos para criar a base histórica, marcando esses registros como "inferido".

**Métrica de sucesso:** 90% dos leads encerrados nos últimos 30 dias com desfecho e motivo.

**Critério para seguir:** 4 semanas de dados e o relatório de funil de base (seção 5) calculado a partir deles.

**Risco:** o corretor não confirmar. Mitigação: a confirmação aparece na tela Hoje (Fase 1) como item rápido.

### Fase 1 · Tela "Hoje"

**Objetivo:** a tela principal deixa de ser o funil e passa a ser a fila do que só você pode decidir.

**O que entra na fila**
1. Escalações da IA ("não sei responder").
2. Documentos recebidos aguardando conferência.
3. Leads com sinal forte de compra ("quero visitar", "quanto fica a entrada", enviou todos os documentos).
4. Tarefas vencidas.
5. Desfechos para confirmar (Fase 0).
6. Ações da IA de maior risco que pedem sua aprovação.

**Ordem:** primeiro por urgência (escalação antes de tudo), depois por proximidade da assinatura. Começa com regras simples. Na Fase 3 a ordem passa a usar a probabilidade real de conversão.

Cada item mostra uma linha de contexto, a ação sugerida e o botão para fazer:

```
HOJE · 7 itens                                         Kanban ›
─────────────────────────────────────────────────────────────
🔴 Ana Souza · IA não soube responder
   "Posso usar FGTS do meu marido se não somos casados?"
   [Responder]  [Ver conversa]

🟠 Pedro Lima · enviou holerite + RG + comprovante
   Falta: extrato FGTS                      [Conferir docs]

🟢 Julia R. · pediu visita ao Residencial X sábado
   Sugestão: confirmar sábado 10h           [Confirmar]  [Outro horário]

⚪ 3 desfechos para confirmar                [Revisar em 30 s]
```

O Kanban continua existindo como visão secundária e relatório.

**Métrica de sucesso:** tempo de resposta às escalações cai pela metade e a fila zera na maioria dos dias.

**Critério para seguir:** você usa a tela Hoje como tela inicial por 2 semanas sem voltar ao Kanban para trabalhar.

### Fase 2 · Follow-up por sinais

**Objetivo:** trocar a régua fixa (6 h, 24 h, 3, 5, 10 e 20 dias) pela **próxima ação certa para cada lead**: quando enviar, o que dizer ou não enviar nada.

**Sinais que a IA usa**
- Fase em que o lead parou e o que aconteceu antes (sumiu depois da simulação costuma indicar objeção de parcela; depois do pedido de documento, atrito).
- Datas que o próprio lead citou ("recebo dia 5", "volto de viagem dia 20").
- Horário em que ele costuma responder.
- Objeção dita na conversa.

**Proteções (não negociáveis)**
- Janela das 8h às 20h e bloqueio de quem pediu para sair continuam iguais.
- Teto de mensagens sem resposta por lead por semana, a definir em `DECISOES.md`.
- Limites diários por número de WhatsApp (Fase P).
- A mesma regra da IA atendente: nunca inventar número, sempre "sujeito a análise de crédito".

**Como provar:** sortear os leads parados em dois grupos por 4 semanas. Metade segue a régua fixa, metade segue a decisão por sinais. Comparar a % que responde e a % que avança de etapa em até 14 dias, e também o número de mensagens enviadas.

**Critério para seguir:** o método por sinais converte igual ou melhor **com menos mensagens**. Se perder, a régua fixa continua e o aprendizado vai para `DECISOES.md`.

### Fase 3 · Aprendizado por resultado

**Objetivo:** hoje a IA aprende o seu **estilo**. Esta fase a faz aprender **o que converte**, inclusive coisas que você não sabe.

**O que muda**
- **Relatório semanal** no briefing:
  - onde os leads mais morrem e por quê;
  - objeções mais comuns por faixa de renda e por empreendimento;
  - quais respostas da IA vêm antes de um avanço e quais vêm antes de um abandono;
  - comparação entre atendimento da IA e humano na mesma etapa.
- **Propostas de mudança de roteiro com evidência.** Exemplo: "leads que recebem uma estimativa com número antes do pedido de documento avançam X% mais. Proposta: sempre dar o número primeiro." (A leitura manual das conversas já aponta isso; a Fase 3 transforma essa leitura em rotina semanal com números.) Só entram com "publicar Etapa X".
- O aprendizado de estilo atual (13h e 22h) continua. Ele cuida de *como* falar; esta fase cuida de *o que* fazer.

**Métrica de sucesso:** ao menos uma mudança aprovada por mês com efeito medido, e a conversão de pelo menos uma etapa do funil subindo de forma sustentada em relação à base.

### Fase 4 · Dossiê de crédito MCMV

**Objetivo:** depois que o cliente manda documento, transformar o processo de crédito em **aprovação mais rápida e com menos devolução**.

**Prioridade revista em 17/12/2026:** os dados mostram que 54% de quem envia documento já fecha. O gargalo está antes do documento (Fase R). Por isso esta fase vem depois da Fase 3, e a parte de "pedir documento sem atrito" foi para a Fase R. A métrica a vigiar aqui é o grupo "Reprovado / pendência" (97 em 90 dias).

**O que muda**
1. **Lista de documentos por perfil**: CLT, autônomo, informal, uso de FGTS, casado ou em união estável, dependentes. A IA pede só o que aquele perfil precisa, na ordem certa. A versão simples, com lista curta e o mês, já entra na Fase R.
2. **Conferência automática de cada documento**: está legível, é o documento certo, o nome bate com o do cliente, a data está dentro do prazo exigido pelo correspondente e a renda foi extraída do holerite ou extrato.
3. **Pré-qualificação**: faixa MCMV estimada, renda familiar bruta, possibilidade de FGTS e pendências.
   - Para o corretor: a estimativa completa.
   - Para o cliente: só orientação ("para seguir falta o extrato do FGTS"), **nunca promessa de aprovação**, sempre "sujeito a análise de crédito".
4. **Dossiê pronto**: pasta organizada e nomeada no padrão que o correspondente Caixa usa, com status rastreado (enviado, em análise, pendência, aprovado, reprovado).
5. **O retorno do correspondente alimenta o desfecho** (Fase 0). Com isso a IA aprende quais perfis aprovam e onde os dossiês são devolvidos.

**LGPD:** documentos com acesso restrito ao corretor dono do lead, registro de acesso, prazo de retenção definido e exclusão quando o cliente pedir.

**Métricas de sucesso**
- Tempo do primeiro documento recebido até o dossiê completo.
- % de dossiês devolvidos por pendência.
- Taxa de aprovação.

### Fase 5 · Aprendizado coletivo entre corretores

**Objetivo:** cada corretor novo deixa o sistema mais inteligente para todos. É o efeito de rede.

**O que muda**
- Os aprendizados das Fases 3 e 4 passam a usar dados **agregados e anonimizados** de todos os corretores (o que converte, objeções e perfis que aprovam).
- Cada corretor vê o próprio desempenho comparado com a média do grupo, sem ver o de ninguém em particular.
- **Nunca** cruza dado de cliente entre corretores. Os corretores concordam antes de entrar no agregado.

**Métrica de sucesso:** um corretor novo chega à conversão média do grupo mais rápido do que chegaria sozinho.

### Fase P (paralela, começa já) · Proteção do WhatsApp

**Por quê:** a WuzAPI usa conexão não oficial. Volume alto de envios em massa e follow-ups aumenta o risco de banimento, e um número banido para o funil inteiro.

**Agora**
- Limite diário de envios proativos por número, com espaçamento variável entre mensagens.
- Envio em massa só para quem já conversou com você, nunca para lista fria.
- Monitorar sinais de alerta (mensagens não entregues, bloqueios e denúncias) e pausar disparos automaticamente quando subirem.
- Backup das conversas fora do WhatsApp (já ocorre no banco; confirmar que está completo).

**Médio prazo**
- Isolar o envio numa "camada de canal" no código, para trocar WuzAPI por API oficial sem reescrever o resto.
- Avaliar a API oficial do WhatsApp (Cloud API da Meta) para disparos e follow-ups: modelos de mensagem aprovados e custo por conversa. A conversa 1:1 pode continuar na WuzAPI enquanto for seguro.

**Métrica de sucesso:** zero restrição de número e taxa de entrega estável.

---

## 7. O que fica para quem for construir

- Nomes de tabelas, campos e endpoints.
- Como guardar o histórico de etapas (tabela de eventos ou equivalente).
- Modelo e prompts para cada fase, incluindo custo por lead.
- Formato exato do dossiê, que depende do padrão do correspondente Caixa.
- Como sortear os grupos do teste da Fase 2.

## 8. Decisões a registrar em `DECISOES.md`

- Foco na KOLOB antes de virar produto (17/12/2026).
- Ordem das fases: P, R, T e 0 já; depois 1, 2 e 3; a 4 depois da 3 (17/12/2026, a partir dos números de 90 dias).
- Exceção da casa modelo no Tivoli por 4 semanas (Fase T), se você aprovar.
- Faixa permitida para a estimativa com número antes do documento (Fase R).
- Teto de mensagens sem resposta por lead por semana (Fase 2).
- Limite diário de envios por número (Fase P).
- Prazo de retenção de documentos (Fase 4).

---

## 9. Perguntas para o chat com acesso ao VPS

As respostas ajustam a Fase 0 (o que já existe) e o tamanho de cada fase.

**Já respondido em parte (17/12/2026):** o painel mostra 13 das 17 colunas (Não responde, Em conversa, Simulação enviada, Visita marcada, Enviou documentação, Enviou documentação Pacaembu, Aprovado Terreno e construção, Aprovado Pacaembu, Reprovado / pendência, Terreno e projeto, Fechado, Fechado Pacaembu, Retornar depois). O "chegaram em" indica que já existe algum histórico de passagem por coluna.

**Dados e funil**
1. Quais são as 4 colunas que faltam na lista acima, e a ordem completa? "Terreno e projeto" vem antes ou depois de aprovado?
2. O histórico de passagem por coluna guarda data, hora e quem moveu (IA ou corretor)? Os caminhos terreno + construção e Pacaembu podem se sobrepor no mesmo lead?
2b. Por que existem 179 visitas marcadas e 0 feitas? Existe forma de registrar visita feita?
3. Existe hoje algum campo de motivo de perda ou de resultado final?
4. Quais campos tem a ficha do cliente hoje (renda, tipo de renda, FGTS, estado civil, dependentes, cidade, empreendimento de interesse)?
5. Quantos leads existem no banco, quantos têm conversa e desde quando, contando os importados do LeadFluxo?
6. Cada mensagem enviada registra a origem: IA atendente, follow-up automático, envio em massa, corretor pelo CRM ou corretor pelo celular?

**IA**
7. Como o Organizador decide mover um card: quando roda, qual modelo, como é o prompt? Ele registra justificativa?
8. Como o Aprendizado guarda o que aprendeu: texto no prompt, exemplos, outro formato?
9. Quantas escalações ("passa para você") acontecem por dia e como chegam ao corretor?
10. Qual o custo mensal atual da API da Claude, total e por corretor?

**WhatsApp**
11. Quantos números estão conectados na WuzAPI? Qual o volume diário de mensagens enviadas por número (média e pico) e quantos envios em massa por semana?
12. Algum número já sofreu restrição ou banimento?

**Documentos e crédito**
13. Onde ficam os documentos (disco do VPS, armazenamento externo)? Estão criptografados? Quem acessa? Existe prazo de retenção?
14. Já existe alguma extração de texto dos documentos (OCR)?
15. Como é hoje o fluxo com o correspondente Caixa: como o dossiê é enviado (e-mail, WhatsApp, sistema) e por onde chega o retorno?

**Multi-corretor e infraestrutura**
16. Como é feito o isolamento entre corretores no banco? Roteiros e configurações são separados por corretor?
17. Quais os recursos do VPS (CPU, RAM, disco) e o uso atual? Como são agendadas as rotinas (13h, 22h, follow-ups)?
18. Como o Revisor roda hoje e onde ficam os 688 testes, para o plano de testes de cada fase seguir o mesmo padrão?
