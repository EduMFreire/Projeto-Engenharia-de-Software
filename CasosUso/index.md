# Diagrama de Casos de Uso

![diagrama_casos_uso](./Diagrama/diagrama_casos_uso.jpeg)

# Caso de Uso: Publicar Enquete de Disponibilidade

**João Pedro**

Descrição Geral: Permite que o líder do ministério configure e publique uma enquete para coletar a disponibilidade dos voluntários em dias específicos, definindo o período abrangido e o prazo para resposta. 

Atores: Líder do ministério. 

Início: Líder do ministério solicita a criação de uma nova enquete de disponibilidade. 

## Fluxo Típico

| Nº  | Ação                                                                                                                          |
| :-- | :---------------------------------------------------------------------------------------------------------------------------- |
| 1   | Sistema solicita os dados da enquete: período abrangido (dias/aulas), período de resposta (prazo) e voluntários/funções alvo. |
| 2   | Líder do ministério informa o período abrangido, o prazo de resposta e os parâmetros da enquete.                              |
| 3   | Sistema valida as datas e os campos obrigatórios.                                                                             |
| 4   | Sistema registra e publica a enquete para o período designado.                                                                |
| 5   | Executar *Notificar voluntário*.                                                                                              |
| 6   | Sistema informa que a enquete foi publicada com sucesso.                                                                      |

## Fluxos Alternativos

**Alternativa 1:** Caso o período de resposta seja inválido ou a data final seja anterior à inicial. 

| Nº  | Ação                                                                                                                          |
| :-- | :---------------------------------------------------------------------------------- |
| 3   | Sistema exibe mensagem indicando o erro no período informado e retorna ao passo 2. |

**Alternativa 2:** Caso faltem dados obrigatórios para a publicação. 

| Nº  | Ação                                                                                                                          |
| :-- | :-------------------------------------------------------------------------------- |
| 3   | Sistema destaca os campos pendentes e solicita o preenchimento antes de publicar. |

# Caso de Uso:  Montar Escala

**Carlos Augusto**

Descrição Geral: Permite que o líder do ministério monte a escala de um período automaticamente, com base nas respostas da enquete de disponibilidade e em critérios que ele definir. Depois de montada, a escala fica aguardando aprovação.

Atores: Líder do ministério.

Início: Líder do ministério solicita a montagem de uma nova escala.

## Fluxo Típico

| Nº  | Ação                                                                                                                                               |
| :-- | :------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Sistema solicita a seleção da enquete de disponibilidade que servirá de base para a escala.                                                        |
| 2   | Líder do ministério seleciona a enquete do período desejado.                                                                                       |
| 3   | Sistema solicita os critérios para a montagem da escala: ranking de prioridade entre os voluntários e limite de atuações por mês de um voluntário. |
| 4   | Líder do ministério informa o ranking de prioridade e o limite de atuações por mês.                                                                |
| 5   | Sistema informa a escala, e pergunta se o líder do ministério quer editar manualmente ou salvar.                                                   |
| 6   | Líder do ministério informa que quer salvar.                                                                                                       |
| 7   | Sistema registra a escala com status "aguardando aprovação".                                                                                       |
| 8   | Sistema informa que a escala foi montada com sucesso.                                                                                              |

## Fluxos Alternativos

**Alternativa 1:** Caso não exista enquete encerrada para o período.

| Nº  | Ação                                                                             |
| :-- | :------------------------------------------------------------------------------- |
| 1   | Sistema informa que não há enquete encerrada disponível e encerra o caso de uso. |

**Alternativa 2:** Caso a enquete selecionada ainda esteja dentro do prazo de resposta. 

| Nº  | Ação                                                                                                                                                                            |
| :-- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 3   | Sistema alerta que as respostas podem estar incompletas e pergunta se o líder deseja continuar. Se o líder confirmar, segue para o passo 3. Caso contrário, retorna ao passo 1. |

**Alternativa 3:** Caso alguma função obrigatória fique sem voluntário.

| Nº  | Ação                                                                              |
| :-- | :-------------------------------------------------------------------------------- |
| 5   | Sistema exibe as funções não preenchidas como "a definir" e segue para o passo 5. |

**Alternativa 4**: Caso o líder do ministério informe que quer editar a escala manualmente.

| Nº  | Ação                      |
| :-- | :------------------------ |
| 7   | Executar *Editar escala*. |

# Caso de Uso: Editar Escala

**Eduardo**

## Fluxo Típico

| Nº  | Ação                                                                                                                                         |
| :-- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Sistema exibe os dias do período, e um botão "Salvar".                                                                                       |
| 2   | Líder do ministério clica em um dia.                                                                                                         |
| 3   | Sistema exibe as funções preenchidas e a preencher naquele dia.                                                                              |
| 4   | Líder do ministério clica em uma função.                                                                                                     |
| 5   | Sistema exibe todos os voluntários, destacando os que estão aptos para aquela função e declararam disponibilidade para aquele dia.           |
| 6   | Líder do ministério seleciona um voluntário.                                                                                                 |
| 7   | Sistema atribui o voluntário escolhido à função escolhida no dia escolhido, removendo o voluntário anterior (se houver), e volta ao passo 1. |

## Fluxos Alternativos

**Alternativa 1:** Caso o líder clique em "Salvar". 

| Nº  | Ação                                                                                                                                                                    |
| :-- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2   | Sistema valida as atribuições: verifica se cada voluntário está disponível na data, se não há conflito de horário e se todas as funções obrigatórias foram preenchidas. |
| 3   | Não havendo problema, sistema registra a escala com status "aguardando aprovação".                                                                                      |
| 4   | Sistema informa que a escala foi editada com sucesso.                                                                                                                   |

**Alternativa 2:** Caso o líder clique em "Salvar", e haja algum problema na escala (voluntário atribuído a uma data em que está indisponível, conflito de horário, etc.).

| Nº  | Ação                                                                                                                      |
| :-- | :------------------------------------------------------------------------------------------------------------------------ |
| 2   | Sistema informa os problemas na escala, e pergunta se o líder do ministério deseja salvar a escala mesmo assim ou voltar. |
| 3   | Líder do ministério seleciona que deseja salvar a escala mesmo assim.                                                     |
| 4   | Sistema registra a escala com status "aguardando aprovação".                                                              |
| 5   | Sistema informa que a escala foi editada com sucesso.                                                                     |

# Caso de Uso: Aprovar e Divulgar Escala

**Marco Antonio**

Descrição Geral: Permite que o líder do ministério revise uma escala que está aguardando aprovação, seja ela gerada automaticamente pelo sistema ou editada manualmente, e a aprove para divulgação aos voluntários. Ao divulgar, o líder pode anexar links do Google Drive com o material das aulas e escolher os canais de envio. O sistema também agenda os lembretes que serão enviados uma semana antes de cada atuação.

Atores: Líder do ministério (principal); Voluntário (recebe a escala e os lembretes).

Início: Líder do ministério solicita a revisão de uma escala aguardando aprovação.

## Fluxo Típico

| Nº | Ação |
| --- | --- |
| 1 | Sistema exibe as escalas com status “aguardando aprovação”. |
| 2 | Líder do ministério seleciona a escala que deseja revisar. |
| 3 | Sistema exibe a escala completa (dia, ocasião, classe, função e voluntário) e as opções “Aprovar”, “Editar” e “Rejeitar”. |
| 4 | Líder do ministério informa que deseja aprovar a escala. |
| 5 | Sistema solicita, opcionalmente, os links do Google Drive por aula e os canais de envio (app, e-mail, WhatsApp). |
| 6 | Líder do ministério informa os links (se houver) e os canais de envio. |
| 7 | Sistema valida os links informados, registra a escala com status “aprovada” e a torna visível aos voluntários no app. |
| 8 | Executar *Notificar voluntário* (envio da escala aos escalados pelos canais escolhidos). |
| 9 | Sistema agenda os lembretes para uma semana antes da data de cada atuação da escala. |
| 10 | Sistema informa que a escala foi aprovada e divulgada com sucesso. |

## Fluxos Alternativos

**Alternativa 1:** Caso não exista escala aguardando aprovação.

| Nº | Ação |
| --- | --- |
| 1 | Sistema informa que não há escalas pendentes de aprovação e encerra o caso de uso. |

**Alternativa 2:** Caso a escala tenha funções “a definir”.

| Nº | Ação |
| --- | --- |
| 4 | Sistema lista as funções “a definir” e pergunta se o líder autoriza a divulgação assim mesmo ou prefere voltar. |
| 5 | Se o líder autorizar, segue para o passo 5 do fluxo típico, mantendo o texto “a definir” no lugar do nome do voluntário. Caso contrário, retorna ao passo 3. |

**Alternativa 3:** Caso o líder deseje ajustar a escala antes de aprovar.

| Nº | Ação |
| --- | --- |
| 4 | Líder do ministério informa que deseja editar a escala. |
| 5 | Executar *Editar escala*. Ao concluir, retorna ao passo 3. |

**Alternativa 4:** Caso o líder rejeite a escala.

| Nº | Ação |
| --- | --- |
| 4 | Líder do ministério informa que deseja rejeitar a escala. |
| 5 | Sistema pede confirmação. |
| 6 | Se o líder confirmar, o sistema registra a escala com status “rejeitada”, informa que uma nova escala poderá ser gerada por meio de *Montar escala* e encerra o caso de uso. Caso contrário, retorna ao passo 3. |

**Alternativa 5:** Caso algum link do Google Drive informado seja inválido.

| Nº | Ação |
| --- | --- |
| 7 | Sistema destaca o link inválido, solicita a correção e retorna ao passo 6. |

**Alternativa 6:** Caso o envio falhe para algum voluntário ou canal.

| Nº | Ação |
| --- | --- |
| 8 | Sistema registra a falha, mantém a escala como “aprovada”, informa ao líder quais voluntários ou canais não foram notificados e oferece a opção de reenviar. |
