# PT-BR

## Parte A - Problema do Negócio

**1. Qual problema empresarial o FinCore pretende resolver?**

- O FinDash tem como finalidade, corroborar para que empresas tenham controle comercial e financeiro, facilitando processamento de faturamentos, por exemplo, a fim de garantir rastreabilidade e visualização para que sejam tomadas decisões estratégicas a respeito dos produtos e, consequentemente, da empresa.

**2. Quem seriam os usuários desse sistema? Pense nos diferentes departamentos de uma empresa.**

Os usuários desse sistema seriam os times a seguir: financeiro, armazém/expedição (especificamente para realizar o faturamento dos pedidos conforme demanda) e a diretoria.

**3. Quais dificuldades esses usuários enfrentariam sem o sistema?**

- Sem este sistema, o final do mês ficaria "no escuro". Uma visualização rápida e eficaz de painéis finaceiros e painéis de faturamento podem trazer em tempo real aos gestores, principalmente, informações que irão corroborar para uma tomada de decisão rápida, assertiva e eficaz. 

**4. Qual seria o benefício financeiro ou operacional de utilizar essa aplicação?**

- Com o FinDash, como já mencionado, é possível realizar controles financeiros e de faturamento antes mesmo de chegar o fim do mês, ou vencimento das faturas a serem cobradas e/ou pagas. Um bom controle financeiro de uma empresa poderá levá-la a decisões estratégicas para que possa crescer e/ou se estabilizar, caso venha a enfrentar quaisquer dificuldades advindas da oscilação do mercado.

## Parte B - Requisitos Funcionais

**5. O que um funcionário precisa conseguir fazer para registrar uma venda?**

- É necessário que ele consiga acessar ao sistema, cadastrar um produto, dar entrada neste produto para contibilização de saldo, realizar o faturamento do produto e então gerar uma fatura, que irá ser enviada diretamente ao time do financeiro para as devidas tratativas.

**6. Quais informações precisam existir para que um pedido possa ser faturado?**

- É necessário que haja um produto cadastrado, saldo em estoque para este produto e nenhuma insconsistência entre produtos dentro da regra de negócio para que o pedido possa ser faturado corretamente.

**7. Como você diferenciaria um pedido, um faturamento e um recebimento?**

- Em pesquisa, econtrei que um pedido seria um primeiro documento, que acorda entre as duas partes (empresa-cliente) o produto, então é faturado o pedido, que "transforma" esse primeiro documentoe em uma NF-e/registro financeiro, para eventuais cobranças; e um recebimento é quando um fornecedor dá entrada de um ou uma série de produtos, ou quando um cliente realiza a devolução de um produto, o que aumenta o saldo em estoque daquele produto em questão.

**8. O que aconteceria se um pedido fosse cancelado depois de faturado?**

- Não deveria ser permitido realizar o canelamento de um pedido após faturamento, pois, antes de cancelar, seria necessário cancelar a fatura gerada para então realizar a baixa do pedido, com as devidas justificativas para evitar quaisquer erros operacionais/inconsistências nos próximos pedidos do mesmo produto deste que foi cancelado.

**9. Como o departamento financeiro acompanharia os valores que ainda não foram recebidos?**

- Primeiramente, por meio de um Dashboard, contendo dados como: o nome do cliente e o valor da fatura e seu vencimento, talvez a forma de pagamento que será utilizada, se há algum acordo ou fatura atrasada para aquele cliente. Neste caso, seria necessário que fosse um gráfico como um "Contas a Receber", onde também seria possível realizar o download de um relatório em XLSX/CSV, caso desejado pelo time.

**10. Quais informações um gestor precisaria visualizar em um dashboard financeiro?**

- Faturamento mensal, trimestral, semestral e anual, comparando com os mesmo períodos anteriores. Qual tem sido a receita bruta e líquida gerada pela empresa. Quais os clientes que têm pagado em dia e quais não (dentro desses, penso que seria interessante um "subpainel" demonstrando qual o perfil do cliente para tomadas de decisões futuras). Quais áreas têm demandado mais e o que e onde tem sido gasto, pedaço por pedaço, a fim de que seja possível reavaliar "mordomias" ou adpatar para que seja possível manter tudo conforme esperado.

## Parte C — Requisitos não funcionais
**11. Como o sistema deveria se comportar se dois funcionários tentassem alterar o mesmo pedido simultaneamente?**

- Enxergo algumas possibilidades: o segundo funcionário, ao tentar alterar o mesmo pedido, receberia uma mensagem como "este pedido já está em alteração por outro funcionário, aguarde e tente novamente mais tarde" e então a tela fecharia e voltaria para a tela de pesquisa com o pedido pesquisado; o segundo funcionário, ao clicar em salvar após realizar as alterações, receberia a mesma mensagem anterior e o sistema teria o mesmo comportamento; um mecanismo de edição em tempo real, onde dois funcionários iniciariam uma sessão dentro do sistema para editar o pedido, que seria válido apenas para pedidos com mais de 10 produtos (distintos), como uma colaboração dos produtos Microsoft.

**12. Como você garantiria que informações financeiras não fossem perdidas?**

- Primeiramente garantiria que fossem salvas na sessão por meio de cookies durante um certo período, o que garante que mesmo que haja uma instabilidade, ainda estariam salvos, desde que não fosse fechado o navegador. Segundo, salvaria/atualizaria o registro no banco de dados para que o dado não se perdesse, e deixaria uma ressalva indicando que aquela informação foi editada, indicando qual foi o departamento que realizou a alteração. Terceiro, adicionaria uma opção de envio por e-mail, permitindo que o usuário indique qual o e-mail que deseja que seja enviado o relatório das edições ou inclusões realizadas.

**13. Como o sistema deveria responder caso uma API externa ficasse indisponível?**

- Indicaria por meio de uma mensagem logo ao entrar na aplicação. Por exemplo, se a API 'X' estivesse fora do ar, então colocaria uma mensagem de que as informações de endereço, por exemplo, não estão sendo atualizadas/inseridas automaticamente ao informar o CEP ou outro indicador, sendo necessário realizar manualmente. Dessa forma, garanto que meu sistema irá continuar operando, apenas irá se tornar manual; e eu também avisaria que isso é por conta de uma instabilidade em um dos fornecedores de informações/API e que nosso time de T.I já estaria observando o caso para resolver o problema.

**14. Quais informações deveriam ser protegidas e quem poderia acessá-las?**

- As informações de valores de fatura, receita líquida/bruta, gastos, salários a serem pagos, faturas em atraso e correlatas, devem ser protegidas e somente o CEO, gestor do time financeiro, T.I e time financeiro deveriam ter acesso a essas informações.

**15. Como você identificaria um erro ocorrido durante o faturamento?**

- Primeiramente verificaria se o produto está cadastrado corretamente, se há saldo para o produto, se o pedido de venda possui alguma incosistência de acordo com as regras do sistema, se o SEFAZ está disponível para realizar a emissão da NF-e e se há quaisquer instabilidades em alguma API relevante para o processo em questão.

## Parte D — Delimitação do projeto
**16. O que é indispensável na primeira versão do FinDash?**

- Cadastro de Produtos, Entrada/Recebimentos, Pedidos de Venda, Faturamento, Painéis em tempo real para verificar o andamento, níveis de acesso/visualização dos usuários

**17. O que poderia ser desenvolvido posteriormente?**

- Sessão para mais de um usuário (máximo de 2 permitidos) para alteração em lote pedidos, entrada ou faturamento com mais de 10 produtos; realizar download de relatório em XLSX/CSV; importar dados, caso o sistema tenha ficado insdisponível, para gravação no banco de dados e atualização dos dashboards; realizar envio de e-mails em determinados processos.

**18. Quais funcionalidades você considera desnecessárias para uma primeira versão?**

- Sessão para mais de um usuário para alteração em lote.