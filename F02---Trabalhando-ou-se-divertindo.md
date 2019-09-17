# F02

## Descrição

Feature responsável por salvar e apresentar, de forma organizada, a duração dos momentos de trabalho e momentos de lazer diários do usuário.

## Detalhes

* A feature em questão deve salvar em banco de dados a hora inicial e hora final por dia contendo a hora que o usuário iniciou seu trabalho até a hora que o usuário encerrou o trabalho.

| dat_initial         | dat_final           | duration | target_day |
| ------------------- | ------------------- | -------- | ---------- |
| 2019-10-02 09:30:00 | 2019-10-02 12:00:00 | 02:30:00 | 2019-10-02 |
| 2019-10-02 13:30:00 | 2019-10-02 18:00:00 | 04:30:00 | 2019-10-02 |

* O modo de inserção do registro deve ser automatizado, não havendo necessidade do usuário inserir manualmente a hora inicial e final do trabalho.

* A duração do usuário em momentos de lazer devem ser persistidos levando em conta a diferença do tempo de trabalho presentes.

| dat_initial         | dat_final           | duration | target_day |
| ------------------- | ------------------- | -------- | ---------- |
| 2019-10-02 00:00:00 | 2019-10-03 09:30:00 | 09:30:00 | 2019-10-02 |
| 2019-10-02 12:00:00 | 2019-10-03 13:30:00 | 01:30:00 | 2019-10-02 |
| 2019-10-02 18:00:00 | 2019-10-03 00:00:00 | 06:00:00 | 2019-10-02 |

* A apresentação deve ser feita via dashboard com um gráfico de pizza apresentando um gráfico por dia, comparando o tempo trabalhnado com o de lazer, sendo possível acessar online necessitando autenticação.

![](https://raw.githubusercontent.com/Metrics-By-Casseb/mbc.plan/master/png/F02-Example-01.png)