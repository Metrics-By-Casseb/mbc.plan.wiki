Nesta página será descrito detalhes das arquiteturas planejadas para o projeto, expondo seus detalhes.

## Arquitetura complexa demais?

A arquitetura proposta envolve microserviços e uma bateria grande de testes dos mais variados tipos, justificados pelos seguintes fatores:
* Este é um projeto de portfólio, tendo recursos que não são necessários devido a demanda, mas necessários para o aprendizado.
* Não há uma definição final do projeto, pois o mesmo será responsável por englobar uma série de dados pessoais que podem ser mensurados via arduino ou via outras integrações, sendo possível até mesmo tomas decisões via machine learning em implementações futuras.
* Futuramente é possível que parte deste projeto seja desenvolvido por algum aluno ou grupo que queira ter um material para estudo, com uma arquitetura em microserviço fica mais fácil desenvolver somente parte do projeto sem ter acesso a dados sensíveis ou causar bugs em partes já estáveis.

## Arquitetura Macro

Levando em conta os requisitos presentes na [F01](https://github.com/Metrics-By-Casseb/mbc.plan/wiki/F01-Dormindo-ou-Acordado) foi idealizado a seguinte estrutura de microserviços.

![](https://raw.githubusercontent.com/Metrics-By-Casseb/mbc.plan/master/png/Arquitetura-Macro-V1.0.0.png)

### [SmartWatch](https://github.com/Metrics-By-Casseb/mbc.plan/wiki/SmartWatch)

Para atender o requisito de realizar a entrada dos dados de forma automática, foi escolhido o SmartWatch pois o mesmo reconhece e registra automaticamente o horário inicial e final de sono do usuário, mantendo a confiabilidade do dado.

### MBC Input

Módulo responsável pela coleta dos dados presentes nos respectivos hardwares de origem. Carece de qualquer inteligência em seu processamento, se limitando a somente solicitar as informações e salvar no banco de dados MBC Input DB.

### MBC Input DB

Banco de dados não relacional responsável por armazenar todas as entradas do escopo do MBC de forma pura. Será não relacional exatamente para ser flexível e veloz em seu recebimento.

### MBC Service

Módulo responsável pela limpeza e normalização dos dados, periodicamente ele irá realizar uma consulta no banco MBC Input DB a procura de dados relacionados com as regras de negócio estipuladas limpando e unindo os dados para salvar no MBC DB.

### MBC DB

Banco de dados relacional que irá armazenar os dados prontos para serem lidos pelo MBC Client, mesmo sendo relacional há possibilidade de haver redundância entre os dados para facilitar o uso do MBC Client Service.

### MBC Client Service

Módulo responsável por consultar no banco requisições vindas do MBC View se limitando a tratar seu payload para que o módulo seguinte possa apresentar os dados da forma correta, de forma resumida ele somente realiza o parse das informações para atender multiplos clients.

### MBC View

Módulo responsável por apresentar os dados ao usuário final, composto somente por linguagens clients como Angular, React ou Kotlin para mobile.

## Mudanças devido a adição da F02

Para atender a [F02](https://github.com/Metrics-By-Casseb/mbc.plan/wiki/F02---Trabalhando-ou-se-divertindo) há necessidade de adicionar um novo item de inserção de valores no input.

A proposta é usar um arduino que, de forma resumida, irá captar a cor da lâmpada já presente no escritório para saber se o usuário está trabalhando ou não.

Abaixo Diagrama da arquitetura Macro atualizada.

![](https://raw.githubusercontent.com/Metrics-By-Casseb/mbc.plan/master/png/Arquitetura-Macro-V1.1.0.png)

### [AMDC](https://github.com/Metrics-By-Casseb/mbc.plan/wiki/AMDC)

Para atender o requisito de inserção automática será adicionado ao escopo a sigla AMDC (Arduino Magnético para Detecção de Cores) para atender atualmente, de forma simples, se a lâmpada do escritório está acessa ou apagada e, em features futuras, incrementar ações diferentes baseado na cor da lâmpada.