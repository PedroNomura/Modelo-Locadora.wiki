**Pedro Nomura Picchioni - 32229038**

**UC001 - Alterar Pedido**

**Identificador:** UC001

**Nome:** Alterar Pedido

**Atores:** Cliente

**Sumário:** Este caso de uso permite que os clientes alterem os dados dos pedidos.

**Complexidade:** Moderada

**Regras de Negócio:**

**Pré-condições:**
> * O cliente precisa ter feito o aluguel de um ou mais carros.
> * O cliente precisa estar no sistema.
> * Precisa ter disponibilidade para alteração, seja de outro carro ou de uma data diferente, de acordo com a necessidade do cliente.

**Pós-condição:**

**Pontos de Inclusão:**

**Pontos de Extensão:**

**Fluxo Principal:**

1. O cliente solicita a alteração do pedido.
> * O cliente inicia o processo clicando em "Modificar Pedido" e fornece informações de identificação, como número do pedido.
2. O sistema busca o pedido do cliente e mostra as possíveis alterações.
> * O sistema encontra o pedido com base nas informações e apresenta opções de alteração, como datas e veículos.
3. O cliente altera o que desejar do pedido.
> * O cliente edita o pedido selecionando as opções desejadas, como datas ou veículos alternativos.
4. O sistema altera o pedido original.
> * O sistema aplica as alterações ao pedido, atualizando-o na base de dados e confirmando o sucesso da alteração.

**Fluxos alternativos:**

5. No Passo 4 - condição: Se ocorrer um erro ao tentar alterar o pedido, o sistema deve lidar com essa situação. Isso pode ocorrer devido a várias razões, como conflitos de dados ou problemas técnicos.
6. Tratamento do Erro:
> a) Manter o pedido original inalterado: o sistema não realiza nenhuma alteração.
> b) Cancelar o pedido original: o cliente pode optar por cancelar o pedido original.


***

**Victor Vaglieri de Oliveira - 32211521**

**Identificador:** UC002

**Nome:** Alugar carro

**Atores:** Cliente

**Sumário:** Este caso de uso descreve o processo em que um cliente aluga um veículo na locadora. O cliente precisa ter uma CNH válida e pode optar por contratar um seguro adicional.

**Regras de Negócio:** RN1 

**Pré-condições:**
> * O cliente está autenticado no sistema.
> * O cliente possui uma CNH válida.

**Pós-condição: **
> * O sistema registrou os detalhes do aluguel e gerou um comprovante.

**Pontos de Inclusão:**

Apresentar CNH Válida: 
> * O sistema verifica a CNH antes de permitir que o cliente prossiga com o aluguel. Pontos de Extensão: Contratar Seguro: Após a confirmação da reserva, o cliente tem a opção de contratar um seguro adicional.

**Pontos de Extensão:**

Contratar Seguro:
> * Após a confirmação da reserva, o cliente tem a opção de contratar um seguro adicional (Veja caso de uso "Contratar Seguro").

**Fluxo Principal:**
1. O cliente seleciona a opção "Alugar Carro".
> * O cliente inicia o processo clicando em " Alugar Carro" e fornece informações de identificação, como número do pedido.
2.O sistema verifica se o cliente possui uma CNH válida.
> * O sistema encontra a CNH com base nas informações do SENATRAN e confirma o aluguel
3.O cliente confirma a reserva e fornece informações de pagamento.
> * O cliente clica em “confirmar” e coloca no pedido a forma de pagamento.
4.O sistema registra o aluguel e gera um comprovante.
> * O sistema cria um comprovante e registra todas as informações relevantes do aluguel, incluindo os detalhes do veículo selecionado, as datas de retirada e devolução,

**Fluxos Alternativos:**

5. No Passo 3, se a CNH do cliente não for mais válida.
6. o sistema exibe uma mensagem de erro e o caso de uso é encerrado
7. No Passo 6, se o cliente optar por contratar um seguro adicional.
8. o caso de uso é estendido para o caso de uso "Contratar Seguro"


***

**Fellipe Jardanovski - 42129265**

**UC003 - Cancelar Pedido**

**Identificador:** UC003

**Nome: **Cancelar Pedido

**Atores:** Cliente

**Sumário:** Este caso de uso se trata de quando o cliente, por um determinado motivo, opta por cancelar o pedido de aluguel do carro escolhido.

**Complexidade:** Moderada

**Regras de Negócio:**

**Pré-condições:**

> * O cliente precisa ter realizado um pedido de aluguel antes para poder realizar o cancelamento.
> * O cliente também precisa estar registrado no sistema da locadora.

**Pós-condição:**
> * O cliente havia feito um pedido de aluguel anteriormente, por conta disso o pedido de aluguel foi realizado com êxito.

**Pontos de Inclusão:**
> * Já ter feito o aluguel: O sistema verifica se o cliente que está realizando o cancelamento tinha um pedido em aberto na locadora.

**Pontos de Extensão:**

**Fluxo Principal:**

1. Contactar a locadora: 
> * O cliente contacta a locadora, seja por telefone ou aplicativo de mensagem, para realizar o pedido do cancelamento do aluguel do carro.
2.Verificar no sistema: 
> * A locadora verifica no sistema se o cliente já tinha um pedido de aluguel de carro em aberto.
3. Documento:
> *  Cliente apresenta documento e nota referente ao pedido de aluguel
4. Confirmação:
> * Locadora confirma que o cliente havia um pedido de aluguel, e procede com o cancelamento

**Fluxos alternativos:**

No passo 2 Ocorre um erro ao tentar cancelar:
> * Cliente tenta cancelar pedido, mas ocorre um erro na hora da solicitação, pois pode acontecer alguma divergência de dados, como por exemplo, o pedido do aluguel do cliente não ter sido registrado

Procedimento da locadora:
> * Neste caso em específico, a locadora deverá entrar em contato novamente com o cliente para informar o ocorrido, do porque seu pedido de cancelamento não


***

**Regras de Negócio Casos de Uso**

**RN1:**
Política de Preços:
> * A política de preços define as regras e critérios para calcular o custo de aluguel de veículos com base em vários fatores, como tipo de veículo, duração, temporada e serviços adicionais selecionados pelo cliente.


