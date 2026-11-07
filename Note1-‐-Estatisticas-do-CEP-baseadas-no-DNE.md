## Perfil 1.1 - Capacidade e taxa de utilização do CEP

Um dígito decimal oferece 10 valores, pois ele pode assumir os valores 0, 1, 2, ... 9. Dois dígitos oferecem 10^2=100 valores, 3 dígitos oferecem 10^3=1000 valores, ... e assim por diante. Como o CEP tem 8 dígitos, são esperados 10^8 valores diferentes de CEP (do "00000000" ao "99999999"). Isso define o "limite de capacidade" do CEP. A base DNE permite contar quantos CEPs existem efeticamente em uso, sendo atribuídos a cidades e logradouros. Como o CEP já está faz décadas em uso, é esperado que esteja próximo do seu limite de capacidade.

Atualmente no DNE só existem 1605136 valores, ou seja, a _taxa de utilização_  é 1605136/10^8 = 1,6%. É uma taxa baixa, e podemos nos fazer algumas perguntas:
* porque é baixa?
* será que a taxa é desigual? 
* será que é baixa apenas nos primeiros dígitos? ou nos últimos 3 dígitos?
<!-- Como o CEP é fundamentado em contadores seriais, e passados mais de 30 anos esses contadores já foram usados,temos a expectativa natural de observar valores próximos desse máximo teórico. Por ser hierárquico, todavia, essa expectativa nem sempre é satisfeita. Aqui os resultados que descrevem esse "perfil de quantidades": 
-->
Podemos tentar responder analisando a listagem da quantidade de CEPs por dígito, com respectivas taxas de utilização:
```SQL
create view vw01digtax_cep_tipologia AS
 select *, round(100*taxa_uso,1)||'%' as uso
 from (
  select digits, digitos_pos_prefix, t2.qtmax,
        substring(c.cep,1,digits) as prefix, count(*) n_ceps,
        count(*)/( t2.qtmax ) as taxa_uso, min(c.cep), max(c.cep)
  from cep_tipologia c, (
         select digits, 8-digits as digitos_pos_prefix, 10.0^(8-digits) as qtmax
         from generate_series(1,7) t(digits)
       ) t2
  group by 1,2,3,4
 ) t order by digitos_pos_prefix desc, prefix
;
-- relatório r01a:
select '"'||prefix||'" + '||digitos_pos_prefix||' digitos' as cep,
    n_ceps ||' em '||10^digitos_pos_prefix as n_ceps,
    round(100*taxa_uso,1)||'% (do "'||min||'" ao "'||max||'")' as uso_perc
from vw01digtax_cep_tipologia;
```

CEP         |       Núm. de CEPs       |            Taxa de utilização             
--------------------|--------------------|---------------------------------
 "0" + 7 digitos    | 125487 em 10000000 | 1.3% (do "01001000" ao "09999899")
 "1" + 7 digitos    | 353742 em 10000000 | 3.5% (do "11010000" ao "19999899")
 "2" + 7 digitos    | 154641 em 10000000 | 1.5% (do "20005001" ao "29985981")
 "3" + 7 digitos    | 154916 em 10000000 | 1.5% (do "30001959" ao "39995971")
 "4" + 7 digitos    | 99506 em 10000000  | 1.0% (do "40010000" ao "49995970")
 "5" + 7 digitos    | 122285 em 10000000 | 1.2% (do "50010000" ao "59995970")
 "6" + 7 digitos    | 147142 em 10000000 | 1.5% (do "60010000" ao "69990970")
 "7" + 7 digitos    | 216195 em 10000000 | 2.2% (do "70002900" ao "79995970")
 "8" + 7 digitos    | 159244 em 10000000 | 1.6% (do "80002900" ao "89998972")
 "9" + 7 digitos    | &nbsp;71978 em 10000000  | 0.7% (do "90001959" ao "99990971")
 "01" + 6 digitos   | &nbsp;&nbsp;3143 em 1000000    | 0.3% (do "01001000" ao "01553130")
 "02" + 6 digitos   | &nbsp;10728 em 1000000   | 1.1% (do "02001000" ao "02998970")
 "03" + 6 digitos   | &nbsp;10473 em 1000000   | 1.0% (do "03001000" ao "03989989")
...
 "997" + 5 digitos  | 1809 em 100000     | 1.8% (do "99700010" ao "99795970")
 "998" + 5 digitos  | 62 em 100000       | 0.1% (do "99800000" ao "99895971")
 "999" + 5 digitos  | 54 em 100000       | 0.1% (do "99900000" ao "99990971")
 "0100" + 4 digitos | 79 em 10000        | 0.8% (do "01001000" ao "01009908")
 "0101" + 4 digitos | 122 em 10000       | 1.2% (do "01010000" ao "01019900")
 "0102" + 4 digitos | 82 em 10000        | 0.8% (do "01020000" ao "01029970")
 "0103" + 4 digitos | 106 em 10000       | 1.1% (do "01030000" ao "01039908")
...

Percebemos que oscila para mais ou para menos de 1.6%. Não parece ser uma média puxada por valores extremos, é consistente. 

A **capacidade ociosa**, da ordem de 98% sem utilização, **é a conta paga pela hierarquia dos 5 primeiros dígitos** do CEP.

Na listagem, todavia, fica difícil de perceber uma tendência.  Vejamos uma sumarização estatística disso:
```SQL
SELECT digitos_pos_prefix,
         round( (PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY taxperc))::numeric, 1)||'%' AS tax_mdn,
         round( avg(taxperc), 1)|| '% ±'||round( stddev_pop(taxperc), 1) ||'%' as tax_med,
         round( min(taxperc), 1)||'%' as min, round( max(taxperc), 1)||'%' as max
  FROM (
   SELECT *, 100*taxa_uso as taxperc
   FROM vw01digtax_cep_tipologia
  ) t
  GROUP BY 1 ORDER BY 1 desc;
```
Dígitos pós-prefixo | Mediana | Média |  Min  |  Max   
--------------------|---------|---------|------|-------
7 | 1.5%    | 1.6% ±0.7%   | 0.7%  | 3.5%
6 | 1.3%    | 1.6% ±1.3%   | 0.2%  | 9.8%
5 | 1.2%    | 1.8% ±2.1%   | 0.0%  | 18.5%
4 | 0.8%    | 2.3% ±3.8%   | 0.0%  | 45.2%
3 | 2.1%    | 5.6% ±7.6%   | 0.1%  | 83.7%
2 | 10.0%   | 13.8% ±13.9% | 1.0%  | 100%
1 | 10.0%   | 23.4% ±19.9% | 10.0% | 100%

A média de 1,6% continuou a mesma (que a relativa ao total) em 6 e 7 dígitos pós-prefixo. É esperada a manutenção da média para grandes volumes (e seus desvios justamente ficam abaixo das respectivas médias). A mediana, todavia, teve uma queda consistente até 4 dígitos, saltando nos 3 dígitos pós-prefixo (de 0.8% para 2.1%). A explicação está nos extremos, com máximo próximo de 100% em 3 dígitos. Faz sentido, o CEP deixa de ser hierárquico nestes 3 últimos dígitos. 

Além disso, por ter havido distribuição de "faixas de CEP" pelos municípios, em quantidades proporcionais à população da época (na década de 1970 quando o CEP tinha apenas 5 dígitos), surgiram distorções conforme a população prevista se distanciou da real, anos depois. Abaixo alguns casos descritos na seção de [distorções históricas do CEP](https://pt.wikipedia.org/wiki/C%C3%B3digo_de_Endere%C3%A7amento_Postal#Distor%C3%A7%C3%B5es) na Wikipedia. A taxa de utilização também pode ser utilizada demonstrar as distorções. Abaixo os casos subestimados são aqueles onde faltam CEPs, e os superestimados onde sobram:

Tipo / descrição | Taxa de utilização 
---------------|---------
Superestimado / Uberaba, faixa "38000" - "38099" | 5.0% (4936 de 99000)
Superestimado / Taubaté, faixa "12000" - "12119" | 2.5% (2998 de 119000)
Subestimado / Uberlândia, faixa "38400" - "38415" | 31.6% (4735 de 15000)
Subestimado / São José dos Campos, faixa "12200" - "12249" | 11.2% (5495 de 49000)
Subestimado / São Carlos, faixa "13560" - "13577" |15.2% (2580 de 17000)

Como as faixas são de 5 dígitos, faltam 3 para dar 8: devemos comparar com a linha do relatório anterior onde constam 3 dígitos pós-prefixo, cuja média é ~5% (mediana ~2%). Os casos subestimados são da ordem de 2 a 6 vezes mais que os ~5%.
```SQL
CREATE FUNCTION digtax_cep_tipologia (p_ini int default null, p_fim int default 0) 
RETURNS SETOF RECORD AS $f$
  select round(100*count(*)/((p_fim-p_ini)*10^3),1)||'%' as taxa_uso  ,
         count(*) n_ceps, (p_fim-p_ini)*10^3 as n_ideal
  from cep_tipologia
  where cep5 between p_ini and p_fim
$f$ language SQL;

select digtax_cep_tipologia(38000,38099);
select digtax_cep_tipologia(38400,38415);
select digtax_cep_tipologia(12000,12119);
select digtax_cep_tipologia(12200,12249);
select digtax_cep_tipologia(13560,13577);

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

Ou seja, a contagem bate com a estatística, não há indício de equivoco na contagem. Podemos hoje afirmar que são ~3800 municípios sem "CEP por logradouro". 97% dos dados do DNE são dedicados a apenas 28% dos municípios. Em termos de cobertura territorial a cobertura do CEP é baixa. Ela é boa para a cobetura populacional, pois a população se concentra em ~20% dos municípios.
