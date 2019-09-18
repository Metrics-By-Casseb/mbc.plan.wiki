# SmartWatch

## Descrição Básica

O intuito de utilizar um smartwatch está em seu poder de realizar uma seria de medições e métricas de forma automática, podendo, inclusive, detectar de forma automática quando o usuário dorme (sem necessidade de input manual) e quando acorda, salvando, de forma nativa, esta informação.

## Software

Será necessário um estudo apurado sobre como captar o máximo de informações do smartwatch via sistema, (rest ou alguma outra forma de captação) para que o MBC Input possa fazer o trabalho de persistir no banco de dar andamento as métricas.

## Hardware

O disposivo em questão é o [Samsung Galaxy Watch Active](https://www.youtube.com/watch?v=rr4DzXTgco0). Conferi que é possível extrair estes dados pelo aplicativo "Samsung Health" pelo próprio app salvando, localmente, vários cvs e jsons com os dados desejados, sendo necessário extrai-los do celular para realizar o processamento.

Abaixo mostro um desenho representando o fluxo completo para a disponibilidade dos dados.

![](https://raw.githubusercontent.com/Metrics-By-Casseb/mbc.plan/master/png/Arquitetura_Smartwatch_01.png)

### Item 1 - Comunicação SmartWatch X Samsung Health

Esta comunicação é realizada automaticamente ao abrir o aplicativo.

### Item 2 - Comunicação Samsung Health X Smartphone

Esta comunicação é realizada de forma manual, abrindo o aplicativo e solicitando download dos dados pessoais, aparentemente não é possível automatizar pois esta ação exige autenticação (Impressão digital ou senha).

### Item 3 - Comunicação Smartphone X Google Drive

Esta comunicação é realizada de forma manual, utilizando o aplicativo DriveSync para pegar a pasta gerada pelo Samsung Health e transferir para uma pasta do Google drive na íntegra.

## Continuidade

Parece estranho uma atividade que só salva os arquivos, mas este fluxo faz sentido levando em conta que o MBC Input terá como responsabilidade a captação dos arquivos do google drive e salvar no banco de dados, por isso manter salvo no drive já basta para iniciar o processamento.


