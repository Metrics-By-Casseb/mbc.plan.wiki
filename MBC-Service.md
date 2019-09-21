# MBC Service

## Descrição Básica

A principal responsabilidade deste módulo é processar os dados crus presentes no MBC Input DB, agrupando e/ou resumindo seus dados, persistindo no MBC DB.

## Comportamentos para a F01

Como informação inicial, o módulo terá o seguinte tipo de dado:

~~~json
{
 "com.samsung.health.sleep.datauuid" : "1738d429-5cbf-a214-7db0-3e0a89d3e9de",
 "efficiency" : 87.0,
 "com.samsung.health.sleep.pkg_name" : "com.sec.android.app.shealth",
 "com.samsung.health.sleep.create_time" : "1568371355474",
 "com.samsung.health.sleep.time_offset" : "UTC-0300",
 "com.samsung.health.sleep.end_time" : "1568371080000",
 "com.samsung.health.sleep.deviceuuid" : "qOHQR0Eu7D",
 "extra_data" : "1738d429-5cbf-a214-7db0-3e0a89d3e9de.extra_data.json",
 "com.samsung.health.sleep.start_time" : "1568346540000",
 "com.samsung.health.sleep.update_time" : "1568371355474"
}
~~~

Para este módulo, o que vai importar são os campos "com.samsung.health.sleep.start_time" e "com.samsung.health.sleep.update_time".

### Registro de duração de sono

Seu resultado final deve ser o seguinte:
~~~json
{
 "dat_initial" : "2019-10-15 00:30:00",
 "dat_final" : "2019-10-15 07:45:00",
 "duration" : "07:15:00",
 "target_day" : "2019-10-15",
 "status" : "Dormindo"
}
~~~

#### Data Inicial

Caso a hora de início do sono for antes da meia-noite, o sistema deve criar dois registros:
* Registro com data inicial real, data final no horário 23:59:59 e data alvo levando em conta data inicial real.
* Registro com data inicial +1 no horário 00:00, data final real e data alvo levando em conta data final real.

#### Data Final

Nenhuma regra em especial.

#### Duração

Cálculo em horas, minutos e segundos da diferença da data inicial com data final.

#### Data Alvo

Campo Data levando em conta a regra presente no Data Inicial.

### Registro de duração do tempo acordado

Já com as durações e horários de sono, o horário acordado deverá ser exatamente o oposto:
~~~json
{
 "dat_initial" : "2019-10-15 07:45:00",
 "dat_final" : "2019-10-15 00:00:00",
 "duration" : "07:15:00",
 "target_day" : "2019-10-15",
 "status" : "Acordado"
}
~~~

O sistema criará um registro de diferença para cada registro de sono, caso a data inicial for com horário acima da 00:00, dois registros deverão ser adicionados:
* Registro com data inicial com horário 00:00 e data final com horário da data inicial do sono.
* Registro com data inicial com horário da data final do sono e data final até a pŕoxima data inicial do sono, caso não exista a data final fica com horário sendo 23:59.

## Comportamentos para a F02

Os dados que o MDB Service receberá serão os seguintes:
~~~json
{
 "r" : 50,
 "g" : 20,
 "b" : 10,
 "time" : "2019-10-15 15:05:27"
}
~~~

### Detecção de cores

O Service fica responsável por definir um range dos parâmetros para definir inicialmente se a lâmpada está acesa ou apagada, em features futuras serão usados os mesmos parametros para classificar qual cor foi captada exatamente.

### Resultado proposto

O MBC Service deverá receber estes dados e persistir em banco a data/hora inicial e final até a troca de apagado para acesso.

Exemplo: Caso em um dia há 1440 registros de leituras (um por minuto) e do registro 1 do dia ele está apagado e o registro 450 possui status de lâmpada acessa então, do mesmo formato da saída do F01, deve ser salvo data/hora inicial e data/hora final levando em conta o "time" do registro 449.
~~~json
{
 "dat_initial" : "2019-10-15 07:45:00",
 "dat_final" : "2019-10-15 00:00:00",
 "duration" : "07:15:00",
 "target_day" : "2019-10-15",
 "status" : "Lazer"
}
~~~

## Arquitetura baseado nas features F01 e F02

Será somente um microserviço que se conecta aos bancos e faz o processamento, não há necessidade de ter mais subdivisões pois ele vai somente processar.