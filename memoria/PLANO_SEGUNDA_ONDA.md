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
Fase P (proteção: backup, documentos, memória, WhatsApp) ──►  já, antes de tudo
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
7. **Documentos sem atrito.** Lista curta com o mês ("holerite de outubro, extrato do FGTS da empresa atual"). **Depende de você confirmar com a CCA quais meses ela aceita para cada documento**; hoje a regra só diz "recentes", e a IA não pode dizer mês sem essa regra. Cobrança com o nome e com prazo ("consegue me mandar até amanhã?") e um vídeo curto de como tirar a carteira digital e o extrato do FGTS no celular.

**Como medir:** comparar 4 semanas depois da publicação com a base da seção 5 (conversa para simulação, conversa para documento, e quantos pararam de responder).

**Proteção:** a estimativa do item 1 só usa valores calculados pelo sistema com a regra atual. Nunca número inventado.

### Fase T · Teste do Tivoli (começa já)

**Por quê:** nas conversas que citam Tivoli, o André leva 54% até documento ou aprovação, a Márcia 32% e a KOLOB 18%. A comparação não é exata (André e Márcia só trabalham com o Pacaembu e a KOLOB trabalha com dois produtos), mas a diferença é grande demais para ignorar.

**O que muda, só para leads do Tivoli:**
1. **Pacote do Tivoli** na Biblioteca, enviado pela IA logo depois da abertura. **No ar desde a Etapa 29**, com mapa, foto aérea, lista de documentos e apresentação em PDF. Ainda vale acrescentar foto da casa modelo, da planta e da obra.
2. **Sinal de R$ 1.500** e restante parcelado ditos logo no começo. **No ar desde a Etapa 29.**
3. **Casa modelo como convite (falta decidir).** Hoje a regra é visita só depois do crédito aprovado. No Tivoli a casa modelo existe e é o argumento mais forte do André. **Recomendação:** abrir a exceção só para o Tivoli, por 4 semanas, e medir. Depende do seu ok, porque muda uma regra sua.

**Como medir:** % de leads do Tivoli que chegam a documento, antes e depois, e visitas à casa modelo que viram documento.

**Critério:** se em 4 semanas a KOLOB não passar de 18% para pelo menos 30% no Tivoli, volta a regra antiga e o motivo vai para `DECISOES.md`. As 4 semanas dos itens 1 e 2 contam a partir da publicação da Etapa 29. Se a casa modelo for aprovada depois, o efeito dela é medido separado, a partir da data em que entrar.

### Fase 0 · Desfecho de cada lead

**Objetivo:** todo lead termina com um resultado e um motivo, registrados sem trabalho manual.

**O que já existe (levantado no banco em 17/12/2026), e por isso a fase ficou menor:**
- O histórico de colunas existe: a tabela `movimentos` guarda de onde, para onde, quem moveu e quando. São 2.556 registros desde 14/11.
- O desfecho já sai das colunas: **Aprovado** (9 e 10), **Fechado** (13 e 14), **perdido** (16 Sem interesse e 17 Cliente perdido) e **Reprovado / pendência** (11, que ainda não é perda).
- O campo `motivo_perda` existe, mas só 3 clientes o têm preenchido. `valor_negocio` e `comissao` existem e estão vazios.

**O que falta fazer**
1. **Motivo obrigatório ao entrar nas colunas 11, 15, 16 e 17 e em "Não responde".** O Organizador preenche `motivo_perda` com uma lista fechada e o corretor confirma com um toque.
   - Reprovado: renda insuficiente, restrição no nome, FGTS, idade e prazo, documentação, outro.
   - Desistiu ou perdido: parcela, entrada, localização, tamanho da casa, comprou com outro, parou de responder, sem perfil, outro.
   - Também grava a coluna em que o lead estava antes de esfriar. Isso já sai de `movimentos`.
2. **`valor_negocio` e `comissao` preenchidos ao Fechar.** Sem isso não há como medir o retorno em dinheiro de nenhuma fase.
3. **Rótulo próprio para o follow-up automático.** Hoje ele entra junto com a IA atendente, e a Fase 2 precisa separar os dois.
4. **Visita feita.** São 179 marcadas e nenhuma registrada como feita. Criar o registro "visita feita / não compareceu", que a IA pergunta ao corretor no dia seguinte pela tela Hoje.
5. **Campos novos na ficha**, preenchidos pelo Organizador: tipo de renda (CLT, autônomo com IR, autônomo sem IR, informal, aposentado), FGTS (sim / não / não sabe), estado civil, dependentes e empreendimento de interesse. A estimativa com número da Fase R e a análise por perfil da Fase 3 dependem deles. Hoje a renda é texto livre.
6. **Retroativo:** rodar o Organizador sobre os leads já nas colunas 11 e 15 a 17 para preencher o motivo, marcado como "inferido".

**Métrica de sucesso:** 90% dos leads que entraram nas colunas 11, 15, 16 e 17 nos últimos 30 dias com motivo, e 100% dos Fechados com valor.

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
- **O que já existe (desde 16/12/2026, na KOLOB):** toda noite às 22h o Opus 5.5 compara até 75 conversas que avançaram com até 75 que esfriaram e reescreve a seção "O que mais converte" da memória do agente. Às 13h roda uma rodada só com as respostas que você deu à mão. A versão anterior fica guardada. **Entra no ar sozinha, sem "publicar".** É a semente desta fase. O que muda:
  1. "Avançou" passa a ser **desfecho real** (aprovado, fechado, com valor), não só mudança de coluna.
  2. Comparar **por perfil** (tipo de renda, empreendimento), usando os campos da Fase 0.
  3. Cada mudança tem o efeito medido nos dias seguintes. Se a conversão cair, volta sozinha para a versão anterior.
  4. **Proteções para a reescrita automática.** Passar todo dia pelo "publicar" daria trabalho demais. Em troca:
     - a seção aprendida nunca pode contradizer as regras de negócio (nunca inventar número, "sujeito a análise de crédito", MCMV/Caixa/Pacaembu). Uma checagem automática compara antes de entrar no ar e bloqueia se contradisser;
     - o briefing diário mostra **o que mudou** (antes e depois), com um botão de desfazer;
     - mudança grande (mais de um terço da seção reescrita) fica esperando o seu "publicar".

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

### Fase P (paralela, começa já) · Proteção

O levantamento de 17/12/2026 mostrou quatro riscos que podem parar o funil inteiro. Eles vêm antes de qualquer inteligência nova. É o mesmo tipo de problema que fez você sair do computador do escritório.

**P1 · Backup fora do servidor (o mais urgente).** O backup diário das 3h30 fica no próprio servidor. Se o VPS morrer, for invadido ou o disco corromper, perdem-se o banco e o backup juntos: 65 mil mensagens, histórico e memória da IA dos 7 corretores.
- Copiar o backup diário, criptografado, para fora do VPS (armazenamento de outro provedor).
- Testar uma restauração completa uma vez por mês.

**Onde guardar (recomendação):** um armazenamento de objetos de um provedor diferente do VPS (por exemplo Backblaze B2 ou Cloudflare R2), com três cuidados:
- **criptografado antes de sair do servidor**, com uma ferramenta de backup como o restic, para que o provedor nunca veja dados de cliente;
- **imutável por um prazo** (bloqueio de objeto ou versão protegida de 30 dias), para que nem quem invadir o servidor consiga apagar os backups. É isso que protege contra sequestro de dados;
- **a senha de criptografia guardada fora do servidor** (gerenciador de senhas e uma cópia em papel). Sem ela, o backup não serve para nada.

Com 6,8 GB, o custo fica na faixa de poucos reais por mês. Não recomendo o Google Drive pessoal: não tem imutabilidade, e a conta pessoal mistura acesso e dados da empresa.

**P2 · Documentos guardados no servidor.** Hoje o CRM guarda só a referência da mídia, e o WhatsApp pode deixar de servir o arquivo depois de um tempo. O holerite que chegou hoje pode não abrir no mês que vem, justo quando o correspondente pedir.
- Baixar e guardar cada documento no recebimento, criptografado.
- Acesso só para o corretor dono do lead, com registro de acesso.
- Prazo de retenção definido (LGPD). Isso puxa para agora a parte de armazenamento da Fase 4.

**P3 · Memória do servidor.** A transcrição de áudio usa 1,03 GB dos 1,17 GB que tem de limite, num servidor de 1 processador e 3,8 GB. Quando estourar, a transcrição cai, e com 7 corretores mandando áudio isso deve acontecer.
- Subir o limite ou usar um modelo de transcrição menor.
- Avaliar dobrar a memória do VPS, que é barato perto do risco.
- Os robôs (follow-up, organizador, campanhas) rodam num laço dentro do próprio sistema. Se o processo travar, todos param em silêncio. Criar um alerta: se o laço não rodar por 5 minutos, chega um aviso no seu WhatsApp.

**P4 · WhatsApp.** A WuzAPI usa conexão não oficial. Volume alto de envios automáticos aumenta o risco de restrição, e um número restrito para o funil inteiro.

O número da KOLOB envia em média 595 mensagens por dia, com pico de 1.073. Desse total, 299 por dia (pico de 533) são dos robôs. Houve um envio em massa de 1.816 mensagens numa semana. A Meta não publica um limite para conexão não oficial, então não existe número seguro garantido. O que reduz o risco é volume proativo menor, espaçado e para quem já conversou.

**Agora**
- Teto diário de mensagens **proativas** por número (follow-up, massa e saudação). Proposta inicial: metade do pico atual dos robôs, cerca de 250 por dia na KOLOB, com espaçamento variável. O que passar do teto fica para o dia seguinte, priorizando quem está mais perto do documento.
- A Fase R já corta volume: com no máximo duas tentativas da mesma pergunta, muitos envios inúteis somem.
- Envio em massa só para quem já conversou, em lotes ao longo de vários dias, nunca 1.800 de uma vez.
- Monitorar sinais de alerta (mensagens não entregues, bloqueios e denúncias) e pausar os disparos automaticamente quando subirem.
- Revisar o número da Márcia, que faz 2 a 3 envios em massa por semana.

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
- Limite diário de mensagens proativas por número, proposta inicial de ~250 por dia na KOLOB (Fase P4).
- Backup criptografado fora do VPS e teste mensal de restauração (Fase P1). **Adiado pelo Clodoaldo em 17/12/2026.** Enquanto isso, o banco e o backup ficam no mesmo servidor.
- Lista fechada de motivos de perda e reprovação (Fase 0).
- Prazo de retenção de documentos (Fase P2).

---

## 9. O que o levantamento do servidor mostrou (17/12/2026)

As 18 perguntas foram respondidas lendo o banco e o código, sem alterar nada. Abaixo, só o que muda o plano.

**Encolheu o trabalho**
- O histórico de colunas existe (`movimentos`). A Fase 0 virou preencher motivo, valor e visita feita, rotular o follow-up e criar campos na ficha.
- O isolamento entre corretores é forte: cada um é uma empresa, toda consulta é filtrada e há testes para isso. A Fase 5 pode usar agregados sem risco de vazar dados de cliente.
- O aprendizado semanal já compara conversas que avançaram e que esfriaram. A Fase 3 é uma evolução dele, não algo do zero.
- O Organizador já registra o motivo e o estado anterior, e nunca move sozinho para Fechado ou Aprovado.

**Cresceu a urgência (Fase P)**
- Backup só dentro do próprio servidor.
- Documentos não guardados: o WhatsApp pode deixar de servir o arquivo.
- Transcrição de áudio perto do limite de memória.
- Robôs num laço sem alerta se o laço parar.
- Volume alto no número da KOLOB: 595 mensagens por dia, pico de 1.073.

**O custo da IA não é restrição.** O atendente usa o Sonnet 5.5, o Organizador usa Sonnet e Haiku, e o aprendizado usa Opus. Em dezembro, até agora, o atendente custou R$ 183 para 423 conversas, cerca de R$ 0,43 por conversa. Tudo o que fica registrado por cliente na KOLOB soma uns R$ 229 no mês; o aprendizado não entra nessa conta. Com cerca de 48 fechamentos por mês, dá menos de R$ 5 de IA por negócio fechado, enquanto a comissão de um único negócio paga anos de IA. Consequência prática: se um modelo mais forte no atendente converter melhor, vale testar.

**Fora de data**
- O CLAUDE.md ainda cita as colunas "Interesse Casa" e "Responderam / Follow-up", que não existem mais.
- São 701 testes, não 688.

### Respostas (17/12/2026)

1. **WhatsApp restringido:** sim, um número, o do Carlos, por mensagens que ele mesmo mandou à mão. O Carlos envia em média só 19 mensagens por dia. Ou seja, **a restrição não vem só de volume**: vem de quem recebe e denuncia ou bloqueia (mensagem fria, texto repetido para muita gente). Na Fase P4, o filtro "só para quem já conversou" e o monitoramento de bloqueios valem tanto quanto o teto diário, inclusive para as mensagens manuais dos corretores.
2. **CCA (correspondente Caixa):** o envio pode ser por e-mail ou WhatsApp, e o retorno pode chegar pelos dois. Na Fase 4, o dossiê sai pelo e-mail da KOLOB (decisão já registrada), com o WhatsApp como alternativa. O contato da CCA é marcado como parceiro, e o Organizador lê o retorno nos dois canais e atualiza o status e o desfecho do lead.
3. **Reescrita de "O que mais converte":** hoje entra no ar sozinha, toda noite. Ver as proteções propostas na Fase 3, item 4.
4. **Aviso quando a IA passa um cliente:** fica só no CRM. Na Fase 1 ele vai para o topo da tela Hoje.
5. **Modelo do atendente:** Sonnet 5.5 (ver o custo acima).

### Decisões que continuam com você

- Casa modelo antes do crédito aprovado, no Tivoli (Fase T, item 3). Muda a sua regra de 15/12.
- Quais meses a CCA aceita para cada documento (Fase R, item 7).
- Onde guardar o backup fora do servidor (Fase P1), adiado.
