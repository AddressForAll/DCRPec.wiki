A seguir uma primeira rodada de análise, ainda com nomes de schema e  tabela não-definitivos, mas já gerando análises confiáveis.

## Verificação de CEPs vigentes no CNEFE

Respondendo às perguntas "tem algo no CNEFE que nao esta no DNE?" e "tem algo no DNE que não está no CNEFE?". Ver [chatgpt.com//6af08945](https://chatgpt.com/c/6af08945-dccc-83e8-ac6a-897a3300d535) com as consultas.

A análise comparou os CEPs presentes na fonte CNEFE com aqueles da tabela `cep_tipologia`, utilizada como referência do DNE. Foram consideradas três unidades de contagem: **registros de endereço, CEPs distintos e células espaciais ocupadas**. Essas unidades representam aspectos diferentes da cobertura e devem ser interpretadas separadamente.

**Registros de endereço e CEPs distintos na fonte CNEFE**

A tabela `dpvd24.t01filt_ibge_cnefe2022_point` contém **106.814.877 registros**, todos com valores distintos de `cod_unico_endereco`. Não foram encontrados registros com CEP nulo ou igual a zero. O conjunto apresenta **931.499 CEPs distintos**.

A comparação dos CEPs distintos foi realizada diretamente sobre essa tabela, sem depender da agregação espacial:

| Situação dos CEPs | Quantidade |
|---|---:|
| CEPs distintos no DNE | 1.605.136 |
| CEPs distintos no CNEFE | 931.499 |
| CEPs presentes em ambas as bases | 924.256 |
| CEPs presentes no CNEFE e ausentes no DNE | 7.243 |
| CEPs presentes no DNE e ausentes no CNEFE | 680.880 |

Assim, **99,2% dos CEPs distintos do CNEFE foram encontrados no DNE**, enquanto **0,7776% não foram encontrados**. No sentido inverso, aproximadamente **42,42% dos CEPs do DNE não aparecem na fonte CNEFE analisada**.

Ao contar os registros de endereço associados a esses códigos, obtêm-se os seguintes resultados:

| Situação dos endereços | Quantidade | Percentual |
|---|---:|---:|
| CEP encontrado no DNE | 99.832.624 | 93,46% |
| CEP não encontrado no DNE | 6.982.253 | 6,54% |
| **Total de endereços** | **106.814.877** | **100%** |

Os **7.243 CEPs não encontrados no DNE**, embora representem apenas **0,78% dos códigos distintos**, estão associados a **6.982.253 endereços**, ou **6,54% dos registros**. A divergência, portanto, concentra uma proporção de endereços superior à sua participação na quantidade de códigos.

**Células espaciais na visão materializada**

A visão materializada `grid_bronze.dpvd24_cnefe2022_point` agrega os registros da fonte pelo identificador espacial `gid`, calculado por `fwa_br.encode(geom, 40)`. Conforme a definição fornecida, essa codificação corresponde a células de aproximadamente 1 m².

Cada linha da visão representa **uma célula ocupada**, contendo dois arrays: `coduniqs`, com os identificadores distintos dos endereços nela agrupados, e `ceps`, com os CEPs distintos associados a esses endereços.

A visão contém **89.713.517 células ocupadas**. A diferença de **17.101.360 linhas** em relação à fonte resulta do agrupamento de múltiplos registros de endereço em uma mesma célula, considerando que a visão esteja atualizada em relação à fonte.

| Quantidade de CEPs na célula | Células | Percentual |
|---|---:|---:|
| Um único CEP | 89.674.279 | 99,96% |
| Mais de um CEP | 39.238 | 0,044% |
| **Total** | **89.713.517** | **100%** |

As consultas iniciais utilizavam somente `ceps[1]`. Como o array foi construído com `array_agg(DISTINCT cep)`, sem ordenação interna, seu primeiro elemento não representa uma escolha por frequência, prioridade ou outro critério definido.

Ao considerar todos os elementos do array, foram identificadas **838 células** cujo primeiro CEP não constava no DNE, mas que possuíam outro CEP encontrado nessa base. A contagem corrigida é:

| Situação das células | Quantidade |
|---|---:|
| Primeiro CEP encontrado no DNE | 83.156.380 |
| Primeiro CEP ausente, mas outro CEP encontrado | 838 |
| **Pelo menos um CEP encontrado no DNE** | **83.157.218** |
| **Nenhum CEP encontrado no DNE** | **6.556.299** |
| **Total de células ocupadas** | **89.713.517** |

Uma célula classificada como tendo correspondência pode conter também CEPs ausentes no DNE: o critério adotado exige apenas que **pelo menos um** de seus CEPs seja encontrado.

A comparação direta dos conjuntos de CEPs também corrigiu a contagem inicial de códigos exclusivos do DNE: de **681.049**, obtidos considerando somente `ceps[1]`, para **680.880**. Portanto, **169 CEPs distintos** estavam presentes no CNEFE, mas não apareciam na primeira posição de nenhum dos arrays consultados.

**Interpretação dos resultados**

A fonte `dpvd24.t01filt_ibge_cnefe2022_point` permite afirmar que **6.982.253 registros de endereço utilizam CEPs não encontrados no DNE**. Já a visão `grid_bronze.dpvd24_cnefe2022_point` permite afirmar que **6.556.299 células ocupadas não possuem nenhum CEP encontrado no DNE**. Esses números não são intercambiáveis: uma célula pode reunir vários endereços e diferentes CEPs.

As conclusões referem-se às bases efetivamente consultadas. A ausência de correspondência não demonstra, isoladamente, que um CEP seja inválido ou que um endereço esteja incorreto. A interpretação das divergências deve considerar as datas de referência, a cobertura e os tratamentos aplicados a cada base.

Resumo:
| CEPs únicos em `grid_bronze.dpvd24_cnefe2022_point` | Quantidade | Percentual |
|---|---:|---:|
| **Total** | **931.499** | **100,0%** |
| Presentes no DNE | 924.256 | 99,2% |
| Ausentes no DNE | 7.243 | 0,8% 

```sql
-- CEPs únicos presentes no DNE:
SELECT DISTINCT unnest(ceps) AS cep
 FROM grid_bronze.dpvd24_cnefe2022_point
 INTERSECT
 SELECT cep::int FROM cep_tipologia
;
-- CEPs únicos ausentes no DNE:
SELECT DISTINCT unnest(ceps) AS cep
 FROM grid_bronze.dpvd24_cnefe2022_point
 EXCEPT
 SELECT cep::int FROM cep_tipologia
;
```
----

## Contagem de variantes de nome de rua no CNEFE

Obtivemos que, dos 145697 CEPs do CNEFE classificados sem ambiguidade como "CEP de LOGRADOURO", 114622 (78,7%) tem um dos valores de logradouro do CNEFE que batem com o valor do DNE, portanto nada mal; e outros 31075 (21.3%) não casam com o nome fornecido pelo DNE vigente.

A construção da tabela `note2_lista1` e da consulta `report1` são apresentadas no final da seção.

A listagem abaixo (amostragem de `note2_lista1`) nos permite entender melhor o que será contabilizado em *report1*, e fornece diversos casos para amostragem e análise.  Também nos permite analisar o perfil dos **21\%** do CNEFE (com dados de 2020 a 2022) que não batem com o DNE vigente (de 2026).

cep    | n_ruas | n_ends | ruas
----------|--------|----|------ 
39400001 |    698 |   6239 | {... muitas! ...}
 69001009 |    674 |  10792 | {... muitas! ...}
 38300001 |    654 |   1724 | {... muitas! ...}
 75913899 |    649 |   1357 | {... muitas! ...}
...
 71589899 |     17 |    222 | {... muitas! ...}
 72804020 |     17 |    154 | {... muitas! ...}
 72815630 |     17 |     24 | {... muitas! ...}
 72898899 |     17 |     50 | {... muitas! ...}
...
 99700438 |     10 |     68 | {... muitas! ...}
 99708881 |     10 |     93 | {... muitas! ...}
 02167080 |      9 |    113 | {"RUA JULIO ALVES","RUA MANGUARI","RUA PAZ E VIDA","VIELA BELA FLOR","VIELA DA BATATA","VIELA DA GLORIA","VIELA DO GAZ","VIELA SANTA CLARA","VIELA UNIAO"}
 02318020 |      9 |    471 | {"RUA BOA VISTA","RUA DAVI","RUA DOURADO","RUA JOSE VIEIRA LIMA","RUA MANOEL VIEIRA DA LUZ","RUA MANUEL VIEIRA DA LUZ","RUA MENDES","TRAVESSA MANUEL","TRAVESSA OURO FINO"}
 02617100 |      9 |    273 | {"BECO MAZZALI","BECO SANTA RITA","RUA ODASSI MAZALLI","RUA ODASSI NASSALI","RUA OLIVEIRA MARTINS","TRAVESSA BELA VISTA","TRAVESSA ESCADAO SEM DENOMINACAO","TRAVESSA SANTA ANGELA","TRAVESSA SANTA RITA"}
 02855270 |      9 |    392 | {"RUA AURELIO BRASIL","RUA AURELIO BRASIL RIBEIRO","RUA EDUARDO DA SILVA","TRAVESSA AURELIO BRASIL RIBEIRO","TRAVESSA SABIA CASTANHO","VIA SABIA CASTANHO","VIELA 511 B","VIELA 7 DO ESCADAO DA RUA AURELIO B RIBEIRO","VIELA PEDESTRE SABIA CASTANHO"}
 02873011 |      9 |    191 | {"ESCADARIA SEM DENOMINACAO","PASSAGEM SALVADOR","PASSAGEM SAO SEBASTIAO","PASSAGEM SEM DENOMINACAO","PASSAGEM SEM DENOMINACAO 2","RUA CLARA NUNES","RUA SALVADOR","VIELA ELI","VIELA SEM DENOMINACAO"}
 02874060 |      9 |    259 | {"BECO TRAVESSA SEM DENOMINACAO 1","RUA CARLOS SCHUMACKER","TRAVESSA VIELA 91","VIELA 91 ESCADAO","VIELA 91 LADO ESQUERDO","VIELA 93","VIELA DONA ELZA LADO DIREITO","VIELA DONA ELZA LADO ESQUERDO","VIELA JOSE DOS SANTOS"}
 02957110 |      9 |    165 | {"RUA DE TERRA SEM DENOMINACAO","RUA MARILAC","VIELA DOIS","VIELA HUM","VIELA SEM DENOMINACAO","VIELA SEM DENOMINACAO 2","VIELA SEM DENOMINACAO 3","VIELA SEM DENOMINACAO 4","VIELA SEM DENOMINACAO 5"}
 03515020 |      9 |    105 | {"RUA JOAO GALDINO COELHO","RUA SEBASTIAO DE ANDRADE","VIELA SEM DENOMINACAO CINCO","VIELA SEM DENOMINACAO DOIS","VIELA SEM DENOMINACAO QUATRO","VIELA SEM DENOMINACAO SEIS","VIELA SEM DENOMINACAO SETE","VIELA SEM DENOMINACAO TRES","VIELA SEM DENOMINACAO UM"}
...
 25925410 |      5 |     99 | {"RUA DONA ZELITA","RUA NOSSA SENHORA DAS GRACAS","RUA OLAVO MUSSUEL","RUA TIM MAIA OU DA IRMANDADE","RUA WALTER FERREIRA"}
 25926350 |      5 |     76 | {"ESTRADA DA COVANCA","RUA DAS AMENDOEIRAS","RUA LM","RUA PAULO ROBERTO","RUA SEM DENOMINACAO"}
 25926858 |      5 |     27 | {"BECO 2","RUA SANTO ANTONIO","SERVIDAO 2","SERVIDAO 3","SERVIDAO JOVITA"}
 25931742 |      5 |     53 | {"AVENIDA CAIOABA","AVENIDA CAIOBA","AVENIDA NACIONALISTA","RUA CAIOABA","RUA E"}
 25935494 |      5 |    160 | {"PROJETADA F","RUA D","RUA EXPEDICIONARIO OCTACILIO DE SOUZA","RUA EXPEDICIONARIO OTACILIO DE SOUZA","TRAVESSA SEM DENOMINACAO"}
 25936765 |      5 |     72 | {"RUA 3","RUA CONDADO RIO TERESOPOLIS OU PROJETADA B","RUA PROJETADA B","RUA PROJETADA NOVA","RUA SEM DENOMINACAO"}
 25938220 |      5 |     31 | {"RODOVIA BR 116","RUA B","RUA GAGO COUTINHO","RUA GUAPI","TRAVESSA DO SAPE"}
 25938355 |      5 |     22 | {"AVENIDA ALMIRANTE TAMANDARE","AVENIDA CANAL","AVENIDA SANTA FE","RUA ALMIRANTE TAMANDARE","RUA ARTHUR BERNARDES"}
 25940050 |      5 |     45 | {"BECO DA TRAVESSA 3","RUA 18 OU ANTONIO BORRET","RUA DAS PEDREIRAS","RUA QUATRO","TRAVESSA 3"}
 25940059 |      5 |     15 | {"RUA 11","RUA 13","RUA 9","RUA AGUAS DA PREFEITURA","RUA PROFESSORA VERA REGINA"}
...
 95702020 |      4 |     28 | {"RUA PIERINA TONIAL SANDRIN","RUA TIETE","RUA UGOLINO ACCORD","TRAVESSA GUIDO PANIZZI"}
 95702558 |      4 |     49 | {"RUA AGOSTINO CARINI","RUA SEM DENOMINACAO","RUA SEM DENOMINACAO 3","RUA THERESA DE BACCO SIGNOR"}
 95703600 |      4 |     45 | {"RUA ANGELO LUCHESE","RUA SEM DENOMINACAO","RUA SEM DENOMINACAO 1","RUA SEM DENOMINACAO 2"}
 95703640 |      4 |     20 | {"ESTRADA CAMINHOS DE PEDRA IDA","ESTRADA CAMINHOS DE PEDRA I IDA","ESTRADA DO BARRACAO","ESTRADA SANTO ANTONIO"}
 95706174 |      4 |     27 | {"RUA ARLINDO AUGUSTO MENEGOTTO","RUA ARLINDO MENEGOTTO","RUA D","RUA RENATO MENEGOTTO"}
 95707080 |      4 |     38 | {"BECO 4","BECO UM","RUA ANTONIO MENIN","RUA ERNESTO GASPERIN"}
 95707632 |      4 |     47 | {"RUA DOMINGOS DE PARIS","RUA JOAQUIM TONIOLLO","RUA JULIA ISABELLA TONIOLLO GABBARDO","RUA NATHAL CAMILLO GABARDO"}
 95707634 |      4 |     67 | {"RUA GILMAR ANTONIO HAEFLIGER","RUA JOAQUIM TONIOLLO","RUA JULIA ISABELLA TONIOLLO GABBARDO","RUA ORESTES JOAO TREGNAGO"}
 95707664 |      4 |     16 | {"BECO 4","RUA AVELINO SIGNOR","RUA FIORINDA MARGARIDA COMPARIN GABARDO","RUA JOAQUIM TONIOLLO"}
 95708590 |      4 |     30 | {"RUA JOAO CAMERIN","RUA JOAO CAMERINI","RUA RICIERI DALLONDER","RUA SEM DENOMINACAO"}
 95902620 |      4 |     53 | {"RUA HENRIQUE ECKHARDT","RUA SEM DENOMINACAO 10","RUA SEM DENOMINACAO J","RUA SERGIO LOPES CRAIDE"}
 95906130 |      4 |     13 | {"RUA B","RUA C","RUA D","RUA GERMANO EGGERS"}
...

Abaixo o perfil por `n_ruas`, com a contagem de casos (linhas) e sumarização das colunas `n_ruas` e `n_ends`: 

```
report1:
 n_ruas | n_casos | n_ruas_tot | n_ends_tot 
--------+---------+--------+---------
      2 |   94544 | 189088 | 4807002
      3 |   23913 |  71739 | 1633019
      4 |    9909 |  39636 |  815090
      5 |    4777 |  23885 |  469940
      6 |    2864 |  17184 |  309223
      7 |    1852 |  12964 |  237505
      8 |    1321 |  10568 |  176770
      9 |    1008 |   9072 |  155139
     10 |     813 |   8130 |  129190
     11 |     611 |   6721 |  106148
     12 |     469 |   5628 |   83849
     13 |     417 |   5421 |   83338
     14 |     327 |   4578 |   69710
     15 |     259 |   3885 |   57806
     16 |     262 |   4192 |   62941
     17 |     200 |   3400 |   45025
     18 |     167 |   3006 |   38864
     19 |     147 |   2793 |   38789
 20 ou +|    1837 |  91429 | 1041032
```
Fontes SQL:
```sql
CREATE TABLE note2_lista1 AS
SELECT cep, n_ruas, n_ends, CASE WHEN n_ruas > 3 THEN '{... muitas! ...}' ELSE ruas::text END as ruas
FROM (
 SELECT ecd.cep, COUNT(DISTINCT ecd.logrfull) as n_ruas, count(*) AS n_ends,
        ARRAY_AGG(DISTINCT ecd.logrfull) as ruas
 FROM  (
   SELECT *, CONCAT_WS(' ', nom_tipo_seglogr, nom_titulo_seglogr, nom_seglogr) as logrfull
   FROM cnefe2022.enderecos_completos_distintos
 ) ecd
 LEFT JOIN public.cep_tipologia ct ON ct.cep = ecd.cep
 WHERE True
   AND ecd.cep NOT LIKE '%000'
   AND ct.tipo_cep LIKE 'LOGRADOURO%'
 GROUP BY ecd.cep
 HAVING COUNT(DISTINCT ecd.logrfull) > 1
) t    -- 145697 rows
ORDER BY 2 DESC,1; 

-- report1
SELECT CASE WHEN n_ruas<20 THEN n_Ruas ELSE 20 END as n_ruas, 
      count(*) n_casos, sum(n_ruas) as n_ruas_tot, sum(n_ends) n_ends_tot
FROM note2_lista1 GROUP BY 1 ORDER BY 1;
```

## Parecer da IA sobre amostras

Foi solicitado que a IA (ChatGPT e Google) efetuasse a correção de CEPs inconsistentes das seguintes amostras de divergência entre CNEFE e CEP vigente:

cep    | n_ruas | n_ends | ruas
----------|--------|----|------ 
 01046020 |      4 |     76 | {"RUA BASILIO DA GAMA","RUA DAS TAQUARAS","RUA WILSON RIBEIRO BONFIM","VIELA WILSOM RIBEIRO BONFUM"}
 04849511 |      3 |     48 | {"RUA BEM TE VI","RUA NATAL","RUA SABIA"}
 95217018 |      4 |     71 | {"RUA BENJAMIN CONSTANT","RUA MARECHAL RONDON","RUA SEM DENOMINACAO","RUA SEM DENOMINACAO 2"}

**1. São Paulo (SP) - Centro**

* **CEP Consultado:** 01046-020
* **Vínculo Correios:** Rua Basílio da Gama (Bairro: República)

Divisão Correta das Vias Citadas:

| Logradouro | Bairro | CEP Oficial | Região |
| :--- | :--- | :--- | :--- |
| **Rua Basílio da Gama** | República | 01046-020 | Centro |
| Rua das Taquaras | Vila Santa Catarina | 04370-060 | Zona Sul |
| Rua Wilson Ribeiro Bonfim | Vila Inglesa / Cidade Ademar | 04653-230 | Zona Sul |
| Viela Wilson Ribeiro Bonfim | Vila Inglesa / Cidade Ademar | 04653-230 | Zona Sul |

Por que ocorreu essa confusão?
* **Erros de sistemas ou cadastros privados:** Alguns aplicativos de entrega ou bancos de dados desatualizados apresentam falhas de cruzamento de dados, vinculando incorretamente um CEP do Centro a endereços distantes na Zona Sul.
* **Busca truncada:** Se a pesquisa dessas ruas foi feita junto a algum código ou número de ID interno que terminava em "01046020", o buscador misturou os resultados.

**2. São Paulo (SP) - Zona Sul (Grajaú)**

* **CEP Consultado:** 04849-511
* **Vínculo Correios:** Rua Natal (Bairro: Cantinho do Céu)

Divisão Correta das Vias Citadas:

| Logradouro | Bairro | CEP Oficial |
| :--- | :--- | :--- |
| **Rua Natal** | Cantinho do Céu | 04849-511 |
| Rua Sabiá | Cantinho do Céu | 04849-509 |
| Rua Bem-te-vi | Cantinho do Céu | 04849-508 |

Por que ocorreu essa confusão?
* **Geolocalização por proximidade:** Como essas ruas são travessas paralelas muito curtas e coladas uma na outra, muitas plataformas digitais privadas (de mapas, e-commerce ou cadastros antigos) acabam agrupando quadras inteiras sob um único CEP por aproximação.

**3. Vacaria (RS)**

* **CEP Consultado:** 95217-018
* **Vínculo Correios:** Rua Marechal Rondon (Bairro: Vitória)

Divisão Correta das Vias Citadas:

| Logradouro | Bairro | CEP Oficial |
| :--- | :--- | :--- |
| **Rua Marechal Rondon** | Vitória | 95217-018 |
| Rua Benjamin Constant | Vitória | 95217-039 |
| Ruas sem Denominação (1 e 2) | Vitória | Adotam a faixa `95217-xxx` do loteamento |

Por que ocorreu essa confusão?

* **Loteamentos novos ou informais:** Bancos de dados informais ou plataformas de GPS costumam "amarrar" ruas recém-asfaltadas, vielas ou ruas sem nome oficial ao CEP da via principal mais próxima (neste caso, a Marechal Rondon) para evitar deixar a localização vazia no mapa até que os Correios oficializem os códigos individuais.

**Resumo dos Motivos dos Erros em Sistemas:**
1. **Geolocalização por aproximação:** Plataformas privadas agrupam travessas ou ruas paralelas muito próximas sob o CEP da via principal.
2. **Defasagem de Dados:** Bairros com novos loteamentos ou ruas sem nome oficial costumam ser vinculados temporariamente a uma rua vizinha até que os Correios oficializem os códigos individuais.

## Contagem controlada

No final da seção temos o fonte SQL da VIEW `note2_cnefe_dne_canonico`. Nela incluímos `logradouro_dne`, o nome de logradouro canônico do DNE, e a contagem  `n_ends_dne` de endereços com nome de logradouro que bate com o DNE, que eventualmente pode ser nula.
```sql
SELECT count(distinct cep) n_ceps FROM note2_cnefe_dne_canonico WHERE n_ends_dne IS NULL; -- 31075
SELECT count(distinct cep) n_ceps FROM note2_cnefe_dne_canonico WHERE n_ends_dne IS NOT NULL; -- 114622
```
A contagem de nulos (31075) representa **21\%** do total (114622+31075), conforme havíamos estimado na primeira seção desse Notebook.

Abaixo uma versão renderiza para listar uma pequena amostragem, ver `sample_final`:

A cada linha `n_ruas-1` é a quantidade de nomes de rua diferentes do canônico, ditos "variantes"; e `n_ends-n_ends_dne` nos fornece a quantidade de ocorrências de variantes, por exemplo 297-180=117 na linha que tem 8-1=7 variantes, significa que uma ou mais delas ocorreram muitas vezes, somando 117-7=110 duplicações (de um ou mais) desses nomes variantes.

cep    | n_ends | n_ends_dne | n_ruas | Logradouros canônico e {variantes}         
-------|--------|------------|--------|--------------------------------------------------------------
02129040 |     51 |         49 |      2 | Praça Rio Brilhante {"TRAVESSA PADRE JOSE DA SILVA OLIVEIRA ROLIM"}
02228030 |     61 |         57 |      2 | Rua Rafael D. Santoro {"VIELA SEM DENOMIACAO"}
02359050 |     12 |          2 |      2 | Travessa Manuel Antônio Ferreira {"RUA ARTUR SIEVERS"}
02558060 |     27 |          9 |      2 | Rua Filipe Fragoso {"RUA FELIPE FRAGOSO"}
02566020 |    297 |        180 |      8 | Avenida João dos Santos Abreu {"RUA 2 CARAMUJO","TRAVESSA DAS FLORES","VIELA 31","VIELA 30","R...
02722010 |     37 |         20 |      2 | Rua Gastão Thomaz de Almeida {"RUA ESTELA BORGES MORATO"}
02812030 |     45 |          0 |      2 | Rua Daysi Bárbara da Silva {"RUA DAISY BARBARA DA SILVA","RUA DAYSE BARBARA DA SILVA"}
02812290 |     69 |         65 |      3 | Rua Cristal de Rocha {"RUA CRISTAL","RUA CRISTAL DA ROCHA"}
02846080 |    152 |         11 |      5 | Rua Lino Teixeira Cabral {"VIELA 1","VIELA 2","RUA VIRAJUBA","RUA ALFREDO RUIZ"}
02846140 |    189 |         81 |      7 | Rua Pérsio de Souza Queiroz Filho {"VIELA 6 TRAV","VIELA TRAVESSA DA PERSIO DE SOUZA FILHO V30","R...
02863130 |     33 |         31 |      2 | Rua Antônio Feliciano de Castilho {"VIELA C"}
02879190 |     28 |         27 |      2 | Rua Elias Galvão {"ESCADAO SEM DENOMINACAO"}
...|...|        ... |    ... | ...
96400120 |     97 |         93 |      2 | Avenida Barão do Triunfo {"RUA ANELISE ABBOTT BARCELOS"}
97313004 |     49 |         42 |      2 | Travessa Sodré {"RUA URUGUAIANA"}
97504846 |     48 |          0 |      3 | Quadra Quinze {"RUA D SETOR 05000102","RUA E SETOR 05000102","RUA K"}
97571020 |     15 |          0 |      3 | Rua Justiniano P. Chuy {"RUA ADMINISTRADOR JUSTINIANO P CHUY","RODOVIA BR 293","ESTRADA...
97571030 |      5 |          0 |      3 | Rua Federico Dias Tabernier {"RODOVIA BR 293","RUA ADMINISTRADOR FREDERICO DIAS TABERNIER","...
97576360 |    164 |        163 |      2 | Rua Rivarol dos Santos Padilha {"TRAVESSA RONDA ALTA"}
97578590 |     52 |         42 |      3 | Rua Floriano da Luz {"RUA JOAO F DA LUZ","ESTRADA PORTEIRINHA"}
97716336 |     38 |         31 |      3 | Rua Antonio José de Moura {"RUA ANGELO DAMIAN","RUA ALVARO BRASIL PEREIRA"}
97716342 |     40 |         25 |      2 | Rua João Brandão {"RUA ANTONIO ANDRADES"}
98803210 |    123 |        119 |      2 | Rua Rudolfo Rogowski {"RUA RODOLFO ROGOWSKI"}
99025080 |     77 |         24 |      2 | Rua Castanho da Rocha {"RUA CASTANHA DA ROCHA"}
99036050 |    205 |        114 |      3 | Avenida Miguelzinho Lima {"RUA MIGUELZINHO LIMA","RUA OSCAR VIEIRA"}
99064100 |     44 |         21 |      2 | Rua Doutor Celso Ribeiro {"RUA DOUTOR GELSO RIBEIRO"}
99072640 |     49 |          0 |      3 | Rua Senador Lúcio Bitencourt {"RUA LUCIO BITENCOURT","RUA SAO TIAGO","TRAVESSA LUCIO BITENCOU...

Uma vez compreendidas as contagens, podemos listar as sumarizações:

```sql
-- report2:
SELECT *, n_ends_tot-n_ends_dne_tot AS n_ends_var_tot
FROM (
  SELECT CASE WHEN n_ruas<20 THEN n_Ruas ELSE 20 END as n_ruas, 
      count(*) n_casos, sum(n_ruas) as n_ruas_tot, sum(n_ends) n_ends_tot,
      sum(n_ends_dne) n_ends_dne_tot
  FROM note2_cnefe_dne_canonico
  -- report3: WHERE n_ends_dne IS NOT NULL
  -- report4: 
  GROUP BY 1
) t ORDER BY 1;
```

Abaixo, conforme esperado, as colunas <`n_ruas | n_casos | n_ruas_tot | n_ends_tot`> retornam exatamente os mesmos valores que *report1*. A contagem `n_ends_dne_tot` indica o total de endereços com nome de rua que bate com DNE, e `n_ends_var_tot` o seu complemento (`n_ends_tot-n_ends_dne_tot`), que não batem com o DNE.

```
report2:
 n_ruas | n_casos | n_ruas_tot | n_ends_tot | n_ends_dne_tot | n_ends_var_tot 
--------+---------+------------+------------+----------------+----------------
      2 |   94544 |     189088 |    4807002 |        3295667 |        1511335
      3 |   23913 |      71739 |    1633019 |         956237 |         676782
      4 |    9909 |      39636 |     815090 |         424340 |         390750
      5 |    4777 |      23885 |     469940 |         219282 |         250658
      6 |    2864 |      17184 |     309223 |         136996 |         172227
      7 |    1852 |      12964 |     237505 |          99209 |         138296
      8 |    1321 |      10568 |     176770 |          67971 |         108799
      9 |    1008 |       9072 |     155139 |          50619 |         104520
     10 |     813 |       8130 |     129190 |          41401 |          87789
     11 |     611 |       6721 |     106148 |          30665 |          75483
     12 |     469 |       5628 |      83849 |          22312 |          61537
     13 |     417 |       5421 |      83338 |          23234 |          60104
     14 |     327 |       4578 |      69710 |          16763 |          52947
     15 |     259 |       3885 |      57806 |          14540 |          43266
     16 |     262 |       4192 |      62941 |          15426 |          47515
     17 |     200 |       3400 |      45025 |           9665 |          35360
     18 |     167 |       3006 |      38864 |           6876 |          31988
     19 |     147 |       2793 |      38789 |           7179 |          31610
 20 ou +|    1837 |      91429 |    1041032 |          77753 |         963279

report3: removendo os 21% sem nome batendo com o DNE.
 n_ruas | n_casos | n_ruas_tot | n_ends_tot | n_ends_dne_tot | n_ends_var_tot 
--------+---------+------------+------------+----------------+----------------
      2 |   77269 |     154538 |    4220412 |        3295667 |         924745
      3 |   18246 |      54738 |    1384882 |         956237 |         428645
      4 |    7030 |      28120 |     672143 |         424340 |         247803
      5 |    3485 |      17425 |     387085 |         219282 |         167803
      6 |    2033 |      12198 |     252388 |         136996 |         115392
      7 |    1360 |       9520 |     194532 |          99209 |          95323
      8 |     955 |       7640 |     143571 |          67971 |          75600
      9 |     704 |       6336 |     121552 |          50619 |          70933
     10 |     567 |       5670 |     101205 |          41401 |          59804
     11 |     434 |       4774 |      83624 |          30665 |          52959
     12 |     320 |       3840 |      64223 |          22312 |          41911
     13 |     300 |       3900 |      66380 |          23234 |          43146
     14 |     228 |       3192 |      54102 |          16763 |          37339
     15 |     176 |       2640 |      44865 |          14540 |          30325
     16 |     173 |       2768 |      48704 |          15426 |          33278
     17 |     130 |       2210 |      33545 |           9665 |          23880
     18 |     113 |       2034 |      28325 |           6876 |          21449
     19 |      95 |       1805 |      28322 |           7179 |          21143
 20 ou +|    1004 |      41450 |     549575 |          77753 |         471822

report4: apenas os 21% sem nome batendo com o DNE.
 n_ruas | n_casos | n_ruas_tot | n_ends_tot | n_ends_dne_tot | n_ends_var_tot 
--------+---------+------------+------------+----------------+----------------
      2 |   17275 |      34550 |     586590 |                |               
      3 |    5667 |      17001 |     248137 |                |               
      4 |    2879 |      11516 |     142947 |                |               
      5 |    1292 |       6460 |      82855 |                |               
      6 |     831 |       4986 |      56835 |                |               
      7 |     492 |       3444 |      42973 |                |               
      8 |     366 |       2928 |      33199 |                |               
      9 |     304 |       2736 |      33587 |                |               
     10 |     246 |       2460 |      27985 |                |               
     11 |     177 |       1947 |      22524 |                |               
     12 |     149 |       1788 |      19626 |                |               
     13 |     117 |       1521 |      16958 |                |               
     14 |      99 |       1386 |      15608 |                |               
     15 |      83 |       1245 |      12941 |                |               
     16 |      89 |       1424 |      14237 |                |               
     17 |      70 |       1190 |      11480 |                |               
     18 |      54 |        972 |      10539 |                |               
     19 |      52 |        988 |      10467 |                |               
 20 ou +|     833 |      49979 |     491457 |                |               
```
Fontes SQL:
```sql
CREATE VIEW note2_cnefe_dne_canonico AS
 WITH base_ecd AS (
         SELECT enderecos_completos_distintos.cep,
            concat_ws(' ', enderecos_completos_distintos.nom_tipo_seglogr, enderecos_completos_distintos.nom_titulo_seglogr, enderecos_completos_distintos.nom_seglogr) AS logrfull
           FROM cnefe2022.enderecos_completos_distintos
          WHERE enderecos_completos_distintos.cep !~~ '%000'
        ), agregado_ruas AS (
         SELECT base_ecd.cep,
            base_ecd.logrfull,
            count(*) AS freq_rua
           FROM base_ecd
          GROUP BY base_ecd.cep, base_ecd.logrfull
        )
 SELECT ar.cep,
    count(DISTINCT ar.logrfull) AS n_ruas,
    sum(ar.freq_rua) AS n_ends,
    sum(ar.freq_rua) FILTER (WHERE regexp_replace(unaccent(upper(ar.logrfull)), '[^A-Z0-9 ]', '', 'g') = regexp_replace(unaccent(upper(COALESCE(cpu.logradouro, ''::text))), '[^A-Z0-9 ]', '', 'g')) AS n_ends_dne,
    max(cpu.logradouro::text) AS logradouro_dne,
    array_agg(ar.logrfull ORDER BY ar.freq_rua DESC) FILTER (WHERE regexp_replace(unaccent(upper(ar.logrfull)), '[^A-Z0-9 ]', '', 'g') <> regexp_replace(unaccent(upper(COALESCE(cpu.logradouro, ''::text))), '[^A-Z0-9 ]', '', 'g')) AS log_cnefe_divergentes_dne,
    bool_or(regexp_replace(unaccent(upper(ar.logrfull)), '[^A-Z0-9 ]', '', 'g') = regexp_replace(unaccent(upper(COALESCE(cpu.logradouro, ''::text))), '[^A-Z0-9 ]', '', 'g')) AS tem_dne_exato
   FROM agregado_ruas ar
     LEFT JOIN cep_tipologia ct ON ct.cep::text = ar.cep
     LEFT JOIN cep_unificado cpu ON cpu.cep::text = ar.cep
  WHERE ct.tipo_cep ~~ 'LOGRADOURO%'
  GROUP BY ar.cep
 HAVING count(DISTINCT ar.logrfull) > 1;
-----
SELECT * FROM note2_cnefe_dne_canonico where n_ends_dne is not null and not(tem_dne_exato); -- VAZIO
 -- o vazio prova que o flag tem_dne_exato é redundante com COALESCE(n_ends_dne,0)=0.
-----
CREATE TABLE sample_final AS
SELECT
   cep, n_ends, COALESCE(n_ends_dne,0) AS n_ends_dne,
   n_Ruas,
   CASE WHEN length(logradouro_dne)>37 
     THEN substring(logradouro_dne,1,36)||'...' 
     ELSE logradouro_dne 
   END || ' '||substring(log_cnefe_divergentes_dne::text,1,64)||'...' AS logs,
   tem_dne_exato
FROM note2_cnefe_dne_canonico; -- 145697 rows
-----
SELECT * FROM sample_final TABLESAMPLE BERNOULLI (1) ORDER BY 1;
```

## Contagem de semelhantes

Podemos forçar o nome DNE quando temos o mesmo CEP e alta semelhança entre o nome canônico e o nome variante praticado. Exemplos:

CEP|Nome canônico | Variantes praticados semelhantes
---|---------|-------------------
02558060 | Rua Filipe Fragoso | {"RUA FELIPE FRAGOSO"}
02812030 | Rua Daysi Bárbara da Silva | {"RUA DAISY BARBARA DA SILVA","RUA DAYSE BARBARA DA SILVA"}
02812290 | Rua Cristal de Rocha | {"RUA CRISTAL","RUA CRISTAL DA ROCHA"}
97571020 | Rua Justiniano P. Chuy | RUA ADMINISTRADOR JUSTINIANO P CHUY
...

De modo que todos eles entrariam numa nova contagem de `n_ends_dne`... A análise de semelhança será feita da seguinte forma, quando for CEP por logradouro:
* nomes curtos por [Metaphone-ptBR](https://github.com/AddressForAll/metaphone-ptbr) completo; 
* demais nomes por [Levenshtein](https://www.postgresql.org/docs/current/fuzzystrmatch.html);
* casos que ainda não passam nos anteriores: eliminar tipo e título, obrigando bater o nome restante.

## Contagem de variantes-delta

Nos pacotes de dados DNE mais novos (últimos 5 anos?) temos um conjunto conhecido como DNE-Delta. Mostram quais foram as mudanças a cada mês: a partir de uma certa data um CEP nasceu, mudou ou deixou de existir.  Nomes de rua que mudaram ou deixaram de existir, ficam registrados no DNE-Delta, de modo que podemos tratar esses nomes, "variantes delta", como variantes válidos, ainda praticados pelos usuários.

Como de fato, o CNEFE pode ter uma defasagem de 5 ou mais anos com relação ao DNE, de modo que dentro de um certo período seria até obrigatório usar o nome antigo como canônico.  

...