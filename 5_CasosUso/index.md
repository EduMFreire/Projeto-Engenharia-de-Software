# Diagrama de Casos de Uso

![diagrama_casos_uso](diagrama_casos_uso.jpeg)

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

**Alternativa 5:** Caso alguma função obrigatória fique sem voluntário.

| Nº  | Ação                                                                              |
| :-- | :-------------------------------------------------------------------------------- |
| 5   | Sistema exibe as funções não preenchidas como "a definir" e segue para o passo 5. |

**Alternativa 7**: Caso o líder do ministério informe que quer editar a escala manualmente.

| Nº  | Ação                      |
| :-- | :------------------------ |
| 7   | Executar *Editar escala*. |

# Caso de Uso: Editar Escala

**Eduardo**

## Fluxo Típico

| Nº  | Ação                                                                                                                                                                    |
| :-- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 3   | Sistema exibe os dias do período, as funções a preencher em cada dia e os voluntários que se declararam disponíveis para cada data.                                     |
| 4   | Líder do ministério atribui voluntários às funções de cada dia.                                                                                                         |
| 5   | Sistema valida as atribuições: verifica se cada voluntário está disponível na data, se não há conflito de horário e se todas as funções obrigatórias foram preenchidas. |

## Fluxos Alternativos

**Alternativa 3:** Caso o líder atribua um voluntário que não marcou disponibilidade para aquela data. 

| Nº  | Ação                                                                                                                       |
| :-- | :------------------------------------------------------------------------------------------------------------------------- |
| 5   | Sistema alerta que o voluntário não está disponível na data e solicita confirmação ou nova atribuição. Retorna ao passo 4. |

**Alternativa 4:** Caso o mesmo voluntário seja atribuído a mais de uma função no mesmo horário. 

| Nº  | Ação                                                        |
| :-- | :---------------------------------------------------------- |
| 5   | Sistema destaca o conflito de horário e retorna ao passo 4. |
