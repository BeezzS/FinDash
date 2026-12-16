# PT-BR

## A. Processo fiscal
**1. Como você diferencia as regras de cancelamento de NF-e e NFS-e? Compare as orientações dos dois portais oficiais: Portal NF-e e Perguntas frequentes NFS-e.**

- Eu diferenciaria ambos os cancelamos por sua "dificuldade". Enquanto a NF-e ainda existe um prazo determinado para poder seguir cancelamento (20 dias, em São Paulo, por exemplo), além disso, também pode ser feito o cancelamento desde que a mercadoria não esteja em rota de entrega. Enquanto o NFS-e não possui um período fixo de cancelamento, sendo necessário apenas apresentar justificativa e aguardar o órgão regulamentador/a prefeitura cancelar o NFSe para que possa ser emitido outro.

**2. Quais estados você imagina para um pedido que ainda não conseguiu ser faturado?**

- Talvez o estado de incosistência no cadastro dos produtos, como erro em saldos. Penso que talvez aguardando liberação da prefeitura, incosistência no sistema da SEFAZ ou da prefeitura, não-liberação por parte do SEFAZ por conta de alguma inconsistência.

**3. Como você representaria uma emissão fiscal que foi solicitada, mas ainda não recebeu confirmação?**

- "Não emitido", escrito em vermelho, indicando que ainda há um processo pendente.

## B. Integrações~

**4. Qual API você escolheria para integrar primeiro ao FinDash?**

- Quero integrar a dos impostos.

**5. Como você classificaria as quatro APIs entre negócio, apoio e experimental?**

- Negócio: DummyJSON; Apoio: a dos feriados do Brasil e dos impostos; experimental: http.dog

**6. Como identificaria uma informação externa desatualizada?**

- Creio que nessa parte, seria necessária pesquisa e/ou expertise por parte do time que irá analisar as informações para que possam informar e corrigir o quanto antes as informações.

**7. Qual seria o comportamento do sistema se a API tributária ficasse indisponível durante uma operação?**

- Penso que seria interessante criarmos constantes e variáveis que atualizam sempre que a API atualizar. Como seria isso: suponha que o IBS esteja em 1% hoje e daqui 3 dias foi pra 1.2% por conta de uma reforma. Nesse caso, teríamos uma constante de contingência, que guardaria o último valor apresentado/atualizado para que, em enventuais disponibilidades, os cálculos e dashboards estariam corretos. Também demonstraria uma mensagem abaixo dos gráficos dizendo que é com base nos valores informados na data XX/XX/XXXX

## C. MVP
**8. Qual é a menor jornada de negócio que comprovaria que o FinDash realmente funciona?**

- Cadastrar um produto, dar entrada desses produtos, realizar um pedido, faturar o pedido, emitir uma nota fiscal, visualizar os dados no dashboard, extrair o relatório.

**9. Quais funcionalidades são necessárias para essa jornada?**

- Apresentei na 8.

**10. O que você retiraria da primeira versão para evitar complexidade desnecessária?**

- Extrair o relatório, por ora. Como já é possível visualizar pelo FinDash, o relatório seria apenas para controle extra por parte da gestão/time financeiro.

## D. Decisão arquitetural

**11. Você manteria o FinDash como um único sistema ou dividiria suas funcionalidades em aplicações independentes? Qual problema justificaria essa decisão?**

- Penso que separar em duas aplicações independentes seria uma ótima forma, porém consideram que este seria um projeto para uma empresa pequena, por exemplo, manter em monolito é uma boa ideia. Seria necessário dividir em duas ou mais aplicações caso houvesse um fluxo de acesso muito grande, por exemplo, o que traria gargalo e travamento. E como irei disponibilizar certas telas/funcionalidades com base em níveis de acesso dentro do sistema, eu posso manter tudo sobre controle.

**12. Como pretende organizar as decisões técnicas para que outro desenvolvedor consiga entender suas escolhas?**

- Realizar diagramação, documentar cada nova feature disponibilizada e manter os PRs e Cards no Project atualizados e comentados.