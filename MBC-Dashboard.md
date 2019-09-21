# MBC Dashboard

## Descrição Básica

A principal responsabilidade deste módulo é apresentar, de forma simples e intuitiva, os resultados do MBC como um todo.

## Comportamento para a F01 e F02

Está persistido em banco de dados o seguinte tipo de dado.
~~~json
{
 "dat_initial" : "2019-10-15 00:30:00",
 "dat_final" : "2019-10-15 07:45:00",
 "duration" : "07:15:00",
 "target_day" : "2019-10-15",
 "status" : "Dormindo"
}
~~~

O Dashboard deve apresentar por data um gráfico de pizza comparando o tempo acordado com o tempo dormindo, para realizar esta conta basta uma consulta pelo target_day e status somando suas durações.

Os dados possui as mesmas regras entre o F01 e F02 nesta etapa do processo, mudando somente seus status, por isso não há necessidade de mais detalhamentos.

## Autenticação

A autenticação para uso da plataforma deve ser feita nesta etapa para evitar o uso de terceiros não autorizados, a tecnologia usada irá definir se a autenticação será via bibliotecas/integração já existentes ou diretamente no código (já que em tese só haverá um usuário e não terá funcionalidades de alguém inicialmente sem usuário solicitar o acesso).

### Arquitetura

Para esta realizada será necessário a seguinte estrutura:

![](https://raw.githubusercontent.com/Metrics-By-Casseb/mbc.plan/master/png/Arquitetura-MBC-Dashboard-01.png)

#### MBC Dashboard Service

Microserviço responsável por fazer pequenos processamentos baseado nos dados do banco e montar um JSON pronto para uso do MBC Dashboard View.

#### MBC Dashboard View

View para apresentação dos dados, na etapa de tecnologias será decidido se será web ou mobile, ele terá contato somente com o MBC Dashboard Service e não deve ter processamentos, se limitando a fazer as requisição e apresentando.