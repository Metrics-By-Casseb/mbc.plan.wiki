# F01

## Descrição
Feature responsável por salvar e apresentar, de forma organizada, a duração do sono e acordado diário do usuário.

## Detalhes
* A feature em questão deve salvar em banco de dados a hora inicial e hora final por dia contendo a hora que o usuário dormiu até a hora que o usuário acordou.

| dat_initial         | dat_final           | duration | target_day |
| ------------------- | ------------------- | -------- | ---------- |
| 2019-10-02 00:30:00 | 2019-10-02 07:45:00 | 07:15:00 | 2019-10-02 |
| 2019-10-03 00:30:00 | 2019-10-03 07:45:00 | 07:15:00 | 2019-10-03 |

* O modo de inserção do registro deve ser automatizado, não havendo necessidade do usuário inserir manualmente a hora inicial e final do sono.

* A duração do usuário acordado deve ser persistido levando em conta a diferença do tempo de sono presentes.

| dat_initial         | dat_final           | duration | target_day |
| ------------------- | ------------------- | -------- | ---------- |
| 2019-10-02 00:00:00 | 2019-10-02 00:30:00 | 00:30:00 | 2019-10-02 |
| 2019-10-02 07:45:00 | 2019-10-02 23:59:59 | 16:14:59 | 2019-10-02 |
| 2019-10-03 00:00:00 | 2019-10-03 00:30:00 | 00:30:00 | 2019-10-03 |

* A apresentação deve ser feita via dashboard com um gráfico de pizza apresentando um gráfico por dia, comparando o tempo acordado com o dormindo, sendo possível acessar online necessitando autenticação.

![](https://raw.githubusercontent.com/Metrics-By-Casseb/mbc.plan/master/png/F01-Example-01.png)



