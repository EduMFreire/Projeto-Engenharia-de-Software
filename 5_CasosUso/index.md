# Diagrama de Casos de Uso

![diagrama_casos_uso](diagrama_casos_uso.jpeg)

# Caso de Uso: Publicar Enquete de Disponibilidade

**João Pedro**

Descrição Geral: Permite que o líder do ministério configure e publique uma enquete para coletar a disponibilidade dos voluntários em dias específicos, definindo o período abrangido e o prazo para resposta. 

Atores: Líder do ministério. 

Início: Líder do Ministério solicita a criação de uma nova enquete de disponibilidade. 

## Fluxo Típico

| Nº  | Ação                                                                                                                          |
| :-- | :---------------------------------------------------------------------------------------------------------------------------- |
| 1   | Sistema solicita os dados da enquete: período abrangido (dias/aulas), período de resposta (prazo) e voluntários/funções alvo. |
| 2   | Líder do Ministério informa o período abrangido, o prazo de resposta e os parâmetros da enquete.                              |
| 3   | Sistema valida as datas e os campos obrigatórios.                                                                             |
| 4   | Sistema registra e publica a enquete para o período designado.                                                                |
| 5   | Executar *Notificar voluntário*.                                                                                              |
| 6   | Sistema informa que a enquete foi publicada com sucesso.                                                                      |

## Fluxos Alternativos

**Alternativa 1:** Caso o período de resposta seja inválido ou a data final seja anterior à inicial. 

| :-- | :---------------------------------------------------------------------------------- |
| 3   | Sistema exibe mensagem indicando o erro no período informado e retorna ao passo 2. |

**Alternativa 2:** Caso faltem dados obrigatórios para a publicação. 

| :-- | :-------------------------------------------------------------------------------- |
| 3   | Sistema destaca os campos pendentes e solicita o preenchimento antes de publicar. |

# Caso de Uso:  Montar Escala

**Carlos Augusto**

Descrição Geral: Permite que o líder do ministério monte a escala de um período, atribuindo voluntários às funções de cada dia com base nas respostas da enquete de disponibilidade. Depois de montada, a escala fica aguardando aprovação.

Atores: Líder do ministério.

Início: Líder do Ministério solicita a montagem de uma nova escala.

## Fluxo Típico

| Nº  | Ação                                                                                                                                                                    |
| :-- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Sistema solicita a seleção da enquete de disponibilidade que servirá de base para a escala.                                                                             |
| 2   | Líder do Ministério seleciona a enquete do período desejado.                                                                                                            |
| 3   | Sistema exibe os dias do período, as funções a preencher em cada dia e os voluntários que se declararam disponíveis para cada data.                                     |
| 4   | Líder do Ministério atribui voluntários às funções de cada dia.                                                                                                         |
| 5   | Sistema valida as atribuições: verifica se cada voluntário está disponível na data, se não há conflito de horário e se todas as funções obrigatórias foram preenchidas. |
| 6   | Sistema registra a escala com status "aguardando aprovação".                                                                                                            |
| 7   | Sistema informa que a escala foi montada com sucesso.                                                                                                                   |

## Fluxos Alternativos

**Alternativa 1:** Caso não exista enquete encerrada para o período.

| :-- | :------------------------------------------------------------------------------- |
| 1   | Sistema informa que não há enquete encerrada disponível e encerra o caso de uso. |

**Alternativa 2:** Caso a enquete selecionada ainda esteja dentro do prazo de resposta. 

| :-- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 3   | Sistema alerta que as respostas podem estar incompletas e pergunta se o líder deseja continuar. Se o líder confirmar, segue para o passo 3. Caso contrário, retorna ao passo 1. |

**Alternativa 3:** Caso o líder atribua um voluntário que não marcou disponibilidade para aquela data. 

| :-- | :-------------------------------------------------------------------------------------------------------------------------- |
| 5   | Sistema alerta que o voluntário não está disponível na data e solicita confirmação ou nova atribuição. Retorna ao passo 4. |

**Alternativa 4:** Caso o mesmo voluntário seja atribuído a mais de uma função no mesmo horário. 

| :-- | :----------------------------------------------------------- |
| 5   | Sistema destaca o conflito de horário e retorna ao passo 4. |

**Alternativa 5:** Caso alguma função obrigatória fique sem voluntário.

| :-- | :---------------------------------------------------------------- |
| 5   | Sistema destaca as funções não preenchidas e retorna ao passo 4. |
