# MBC Input

## Descrição Básica

A principal responsabilidade deste módulo é captar as informações dos dispositivos definidos na arquitetura e salvar no MBC Input DB mantendo todos seus dados relacionados com a captação, adicionando, caso necessário, informações extras.

## Comportamentos para a F01

Os dados do F01 serão captados do diretório "samsung_health" presente online na minha conta do google drive, portanto há necessidade do MBC Input se integrar com o Google Drive, adquirir os csvs e persisti-los no MBC Input DB.

MBC Input deverá salvar os seguintes dados no banco de dados:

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

Repare que há mais dados do que o necessário, na teoria somente os dois últimos campos serão necessário para que o MBC Service possa realizar sua análise, mas será mais seguro manter salvo para futuras métricas diferentes, analises de inconsistências ou mesmo para fins didáticos.

### Mudança de Rumo

Com atualizações na arquitetura do SmartWatch, a entrada de dados será feita de forma diferente.

O próprio SmartWatch irá realizar um post para o MBC Input informando somente a palavra "dormindo" ou "acordado", será responsabilidade do MBC Input inserir a informação informando a hora que recebeu gravando da seguinte forma.

~~~json
{
 "status" : "dormindo",
 "time" : "2019-10-15 01:05:27"
}
~~~

~~~json
{
 "status" : "acordado",
 "time" : "2019-10-15 07:05:27"
}
~~~

## Comportamentos para a F02

Os dados serão adquiridos via get, sendo que o próprio AMDC irá deixa-lo disponível.

MBC Input deverá salvar os seguintes dados no banco de dados:

~~~json
{
 "r" : 50,
 "g" : 20,
 "b" : 10,
 "time" : "2019-10-15 15:05:27"
}
~~~

O AMDC irá obter somente o rgb em si, o campo time deverá ser inserido pelo MBC Input assim que for salvar a informação no banco, exemplo prático do momento onde o MBC Input insere informações extras.

## Arquitetura baseado nas features F01 e F02

![](https://raw.githubusercontent.com/Metrics-By-Casseb/mbc.plan/master/png/Arquitetura-MBC-Input-01.png)

### Google Drive Connector

Microserviço (ou algo semelhante) que irá ter acesso ao Google Drive podendo responder, via rest, a lista de arquivos presentes e, solicitado um arquivo em si, devolver ele na íntegra para download.

### Google Drive Job

Microserviço que será disparado todos os dias ao 12:00 procurando por novos arquivos para importar, localizando ele irá realizar o download e salvar em formato json no MDB Input DB.

### AMDC

Arduino presente em documentos anteriores, está presente também no MBC Input pois ele deixará uma rota rest disponível para consulta de suas captações.

### AMDC Job

Irá executar a cada 1 minuto, realizará um get no AMDC e salvará a captação no banco junto com a hora atual.

### MBC Input DB

Será um banco de dados não relacional que manterá todos os dados brutos salvos.
