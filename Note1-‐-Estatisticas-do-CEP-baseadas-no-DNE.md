## Perfil 1.1 - Capacidade e taxa de utilização do CEP

Um dígito decimal oferece 10 valores, pois ele pode assumir os valores 0, 1, 2, ... 9. Dois dígitos oferecem 10^2=100 valores, 3 dígitos oferecem 10^3=1000 valores, ... e assim por diante. Como o CEP tem 8 dígitos, são esperados 10^8 valores diferentes de CEP (do "00000000" ao "99999999"). Isso define o "limite de capacidade" do CEP. A base DNE permite contar quantos CEPs existem efeticamente em uso, sendo atribuídos a cidades e logradouros. Como o CEP já está faz décadas em uso, é esperado que esteja próximo do seu limite de capacidade.

Atualmente no DNE só existem 1605136 valores, ou seja, a _taxa de utilização_  é 1605136/10^8 = 1,6%. É uma taxa baixa, e podemos nos fazer algumas perguntas:
1. porque é baixa?
2. será que a taxa é desigual? 
3. será que é baixa apenas nos primeiros dígitos? ou nos últimos 3 dígitos?
<!-- Como o CEP é fundamentado em contadores seriais, e passados mais de 30 anos esses contadores já foram usados,temos a expectativa natural de observar valores próximos desse máximo teórico. Por ser hierárquico, todavia, essa expectativa nem sempre é satisfeita. Aqui os resultados que descrevem esse "perfil de quantidades": 
-->

A primeira pergunta exige um rápido exercício de teste de hipótese: se fosse um _identificador serial_, a capacidade seria consumida na "faixa" inicial, por exemplo o consumo de 50% da capacidade corresponderia ao uso dos valores "00000000", "00000001", "00000002", ... até "00009999". Já  um _identificador randômico_ consumiria uniformemente todo o espectro de valores possíveis, porém com baixa densidade.  A hipótese mais consistente, baseada em fatos conhecidos da própria **arquitetura do CEP**, é que houve uma composição hierárquica de faixas. A cada prefixo pode-se ou  não consumir toda a capacidade, conforme densidade populacional e/ou uso na região que representa.
<pre>
    [ C E P ]  -->  1 2 3 4 5 - 0 0 0
                    │ │ │ │ │   └───┘
                    │ │ │ │ │     │
    ┌───────────────┘ │ │ │ │     └─► Sufixo (Identificador de Distribuição)
    │                 │ │ │ │
 1º Dígito ──► REGIÃO │ │ │ │         (Ex: São Paulo Interior)
                      │ │ │ │
    ┌─────────────────┘ │ │ │
 2º Dígito ──► SUB-REGIÃO │ │         (Ex: Região de Campinas/Vale do Paraíba)
                        │ │ │
    ┌───────────────────┘ │ │
 3º Dígito ──► SETOR      │ │         (Ex: Área de triagem da cidade/polo)
                          │ │
    ┌─────────────────────┘ │
 4º Dígito ──► SUBSETOR     │         (Ex: Divisão interna de transporte)
                            │
    ┌───────────────────────┘
 5º Dígito ──► DIVISOR DE SUBSETOR    (Ex: Bairro ou setor de rota final)
</pre>

Será que a hipótese da baixa taxa de utilização se explica mesmo pela hierarquia?

Podemos tentar responder analisando a listagem da quantidade de CEPs por dígito, com respectivas taxas de utilização:
```SQL
CREATE or replace VIEW vw01digtax_cep_tipologia AS
 SELECT *, round(100*taxa_uso,1)||'%' as uso
 FROM (
  select digits, digitos_pos_prefix, t2.qtmax,
        substring(c.cep,1,digits) as prefix, count(*) n_ceps,
        count(*)/( t2.qtmax ) as taxa_uso, min(c.cep), max(c.cep)
  from cep_tipologia c, (
         select digits, 8-digits as digitos_pos_prefix, 10.0^(8-digits) as qtmax
         from generate_series(1,7) t(digits)
       ) t2
  group by 1,2,3,4
 ) t
 ORDER BY digitos_pos_prefix DESC, taxa_uso DESC, prefix
;
-- relatório r01a:
SELECT '"'||prefix||'" + '||digitos_pos_prefix||' digitos' as cep,
    n_ceps ||' em '||10^digitos_pos_prefix as n_ceps,
    round(100*taxa_uso,1)||'% (do "'||min||'" ao "'||max||'")' as uso_perc
FROM vw01digtax_cep_tipologia;
```

CEP         |       Núm. de CEPs       |            Taxa de utilização          |   
--------------------|--------------------|---------------------------------
"1" + 7 digitos       | 353742 em 10000000 | 3.5% (do "11010000" ao "19999899")
"7" + 7 digitos       | 216195 em 10000000 | 2.2% (do "70002900" ao "79995970")
"8" + 7 digitos       | 159244 em 10000000 | 1.6% (do "80002900" ao "89998972")
"3" + 7 digitos       | 154916 em 10000000 | 1.5% (do "30001959" ao "39995971")
"2" + 7 digitos       | 154641 em 10000000 | 1.5% (do "20005001" ao "29985981")
"6" + 7 digitos       | 147142 em 10000000 | 1.5% (do "60010000" ao "69990970")
"0" + 7 digitos       | 125487 em 10000000 | 1.3% (do "01001000" ao "09999899")
"5" + 7 digitos       | 122285 em 10000000 | 1.2% (do "50010000" ao "59995970")
"4" + 7 digitos       | 99506 em 10000000  | 1.0% (do "40010000" ao "49995970")
"9" + 7 digitos       | 71978 em 10000000  | 0.7% (do "90001959" ao "99990971")
"13" + 6 digitos      | 98126 em 1000000   | 9.8% (do "13010000" ao "13998899")
"18" + 6 digitos      | 49824 em 1000000   | 5.0% (do "18010000" ao "18994899")
"14" + 6 digitos      | 46097 em 1000000   | 4.6% (do "14001970" ao "14993899")
"15" + 6 digitos      | 41428 em 1000000   | 4.1% (do "15010010" ao "15999970")
"75" + 6 digitos      | 40071 em 1000000   | 4.0% (do "75020000" ao "75990970")
"29" + 6 digitos      | 36084 em 1000000   | 3.6% (do "29010001" ao "29985981")
...
"90" + 6 digitos      | 2946 em 1000000    | 0.3% (do "90001959" ao "90880990")
"43" + 6 digitos      | 2191 em 1000000    | 0.2% (do "43700050" ao "43980970")
"80" + 6 digitos      | 1875 em 1000000    | 0.2% (do "80002900" ao "80820700")
"291" + 5 digitos     | 18518 em 100000    | 18.5% (do "29100010" ao "29199995")
"690" + 5 digitos     | 15293 em 100000    | 15.3% (do "69001009" ao "69099899")
"134" + 5 digitos     | 14845 em 100000    | 14.8% (do "13400005" ao "13499899")
"132" + 5 digitos     | 14606 em 100000    | 14.6% (do "13201000" ao "13299899")
"289" + 5 digitos     | 11944 em 100000    | 11.9% (do "28905000" ao "28999971")
...
"254" + 5 digitos     | 1 em 100000        | 0.0% (do "25499899" ao "25499899")
"300" + 5 digitos     | 1 em 100000        | 0.0% (do "30001959" ao "30001959")
"529" + 5 digitos     | 1 em 100000        | 0.0% (do "52999899" ao "52999899")
"3940" + 4 digitos    | 4521 em 10000      | 45.2% (do "39400001" ao "39409899")
"7855" + 4 digitos    | 3542 em 10000      | 35.4% (do "78550001" ao "78559972")
"1305" + 4 digitos    | 3523 em 10000      | 35.2% (do "13050000" ao "13059869")
"1348" + 4 digitos    | 3415 em 10000      | 34.2% (do "13480001" ao "13489899")
...

Com o prefixo de 1 dígito a taxa média esperada de 1.6% é visível, tendo ao centro o prefixo "8". As taxas maiores nos prefixos "1" (São Paulo), "8" (PR e SC), "3" (MG), "2" (RJ)  são reflexo direto da maior população do Sudeste. Já os prefixos "7" e "8" agregam diversas regiões, bem menos populosas, mas exigindo densa divisão territorial, portanto reserva de faixas de CEP, mesmo que atendendo a uma densidade populacional menor.

Em seguida os prefixos maiores mostram valores de *taxa de utilização* mais extremos:  prefixos com 2 dígitos de 0.2% a 9.8%; prefixos com 3 dígitos de 0.02% a 18.5%; prefixos com 4 dígitos de 0% a 45.2%. Novamente a hierarquia, com distribuição setorial e populacional heterogênea, gerando muitos casos com baixa taxa de utilização. Podemos concluir o seguinte, devido à arquitetura dos 5 primeiros dígitos do CEP:

> A **capacidade ociosa**, da ordem de 98% sem utilização, **é a conta paga pela hierarquia e heterogeneidade dos 5 primeiros dígitos** do CEP, fixadas da década de 1970.

Na listagem, todavia, fica difícil de perceber uma tendência de médias, desvios e medianas.  Vejamos uma sumarização estatística disso:
```SQL
SELECT digitos_pos_prefix,
         round( (PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY taxperc))::numeric, 1)||'%' AS tax_mdn,
         round( avg(taxperc), 1)|| '% ±'||round( stddev_pop(taxperc), 1) ||'%' as tax_med,
         round( min(taxperc), 1)||'%' as min,
         round( (PERCENTILE_CONT(0.99) WITHIN GROUP (ORDER BY taxperc))::numeric, 1)||'%' AS p99,
         round( max(taxperc), 1)||'%' as max                             
  FROM (
   SELECT *, 100*taxa_uso as taxperc
   FROM vw01digtax_cep_tipologia
  ) t
  GROUP BY 1 ORDER BY 1 desc;
```
Dígitos pós-prefixo | Mediana | Média |  Min  | p99 | Max   
--------------------|---------|---------|------|---|----
7 | 1.5%    | 1.6% ±0.7%   | 0.7%  | 3.4%   | 3.5%
6 | 1.3%    | 1.6% ±1.3%   | 0.2%  | 5.1%   | 9.8%
5 | 1.2%    | 1.8% ±2.1%   | 0.0%  | 10.6%  | 18.5%
4 | 0.8%    | 2.3% ±3.8%   | 0.0%  | 17.8%  | 45.2%
\*3 | 2.1%    | 5.6% ±7.6%   | 0.1%  | 32.9%  | 83.7%
\*2 | 10.0%   | 13.8% ±13.9% | 1.0%  | 62.0%  | 100.0%
\*1 | 10.0%   | 23.4% ±19.9% | 10.0% | 100.0% | 100.0%

A média de 1,6% continuou a mesma (que a relativa ao total) em 6 e 7 dígitos pós-prefixo. É esperada a manutenção da média para grandes volumes (e seus desvios justamente ficam abaixo das respectivas médias). A mediana, todavia, teve uma queda consistente até 4 dígitos, saltando nos 3 dígitos pós-prefixo (de 0.8% para 2.1%). A explicação está nos extremos, com máximo próximo de 100% em 3 dígitos. Faz sentido, o CEP deixa de ser hierárquico nestes 3 últimos dígitos. 

Além disso, por ter havido distribuição de "faixas de CEP" pelos municípios, em quantidades proporcionais à população da época (na década de 1970 quando o CEP tinha apenas 5 dígitos), surgiram distorções conforme a população prevista se distanciou da real, anos depois. Abaixo alguns casos descritos na seção de [distorções históricas do CEP](https://pt.wikipedia.org/wiki/C%C3%B3digo_de_Endere%C3%A7amento_Postal#Distor%C3%A7%C3%B5es) na Wikipedia. A taxa de utilização também pode ser utilizada demonstrar as distorções. Abaixo os casos subestimados são aqueles onde faltam CEPs, e os superestimados onde sobram:

Plano / Descrição | Taxa de utilização 
---------------|---------
Superestimado / Uberaba, faixa "38000" - "38099" | 5.0% (4936 de 99000)
Superestimado / Taubaté, faixa "12000" - "12119" | 2.5% (2998 de 119000)
Subestimado / Uberlândia, faixa "38400" - "38415" | 31.6% (4735 de 15000)
Subestimado / São José dos Campos, faixa "12200" - "12249" | 11.2% (5495 de 49000)
Subestimado / São Carlos, faixa "13560" - "13577" |15.2% (2580 de 17000)

Como as faixas são de 5 dígitos, faltam 3 para dar 8: devemos comparar com a linha do relatório anterior onde constam 3 dígitos pós-prefixo, cuja média é ~5% (mediana ~2%). Os casos subestimados são da ordem de 2 a 6 vezes mais que os ~5%.
```SQL
CREATE FUNCTION digtax_faixa_cep(p_ini int default null, p_fim int default 0) 
RETURNS SETOF RECORD AS $f$
  select round(100*count(*)/((p_fim-p_ini)*10^3),1)||'%' as taxa_uso  ,
         count(*) n_ceps, (p_fim-p_ini)*10^3 as n_ideal
  from cep_tipologia -- apenas lista todos os ceps
  where cep5 between p_ini and p_fim
$f$ language SQL;

select digtax_faixa_cep(38000,38099);
select digtax_faixa_cep(38400,38415);
select digtax_faixa_cep(12000,12119);
select digtax_faixa_cep(12200,12249);
select digtax_faixa_cep(13560,13577);
```

## Perfil 1.2 - Tipos e sua distribuição
```sql
 WITH tot AS (
         SELECT count(*) AS t
           FROM cep_tipologia cep_tipologia_1
        )
 SELECT cep_tipologia.tipo_cep,
    count(*) AS n,
    round(100.0 * count(*)::numeric / tot.t::numeric, 1)::text || '%'::text AS percent
   FROM cep_tipologia,
    tot
  GROUP BY cep_tipologia.tipo_cep, tot.t
  ORDER BY cep_tipologia.tipo_cep;
```
Distribuição percentual conforme o total de 1605136 CEPs.

tipo_cep             |    n    | percent 
---------------------|---------|---------
CAIXA_POSTAL                    |    2055 | 0.1%
 GRANDE_USUARIO                  |   21761 | 1.4%
 LOCALIDADE                      |    9726 | 0.6%
 LOGRADOURO-ABRANGENCIA_NUMERICA |   91199 | 5.7%
 LOGRADOURO-SECCIONADO_EXPLICITO |  117174 | 7.3%
 LOGRADOURO-SIMPLES              | 1349724 | 84.1%
 UNIDADE_OPERACIONAL             |   13497 | 0.8%

Somando os 3 tipos de "CEP por LOGRADOURO", concluímos que **97,1%** da base DNE é dedicada a essa categoria. 

## Perfil 1.3 - Municípios contemplados por CEP de logradouro

Estatística de "sem CEP de logradouro", supondo um mínimo de 20 CEPs por município.

```sql
SELECT avg(n_ceps), min(n_ceps) , count(*) nn 
FROM (
  SELECT municipio, count(*) n_ceps
  FROM (select distinct municipio, cep from cep_unificado) t
  GROUP BY 1 ORDER BY 1
) t2
WHERE n_ceps<20; -- nn=3775
```
Contagem exata, pela tipologia.
```sql
select count(distinct municipio) from (
  select u.municipio, t.tipo_cep, count(*)
  from cep_tipologia t inner join cep_unificado u on u.cep=t.cep
  where tipo_cep like 'LOGRADOURO%' group by 1,2 order by 1,2
) tt; -- 1496
select count(distinct municipio) from cep_unificado; -- 5297
select 5297-1496;  --     3801
```

Ou seja, a contagem bate com a estatística, não há indício de equivoco na contagem. Podemos hoje afirmar que são ~3800 municípios sem "CEP por logradouro". Portanto **97% dos dados do DNE são dedicados a apenas 28% dos municípios** (\~1500 municípios). Em termos de cobertura territorial a cobertura do CEP é baixa. Ela é boa para a cobetura populacional, pois a população se concentra em ~20% dos municípios.
