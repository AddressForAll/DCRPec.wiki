## Perfil 1

```SQL
with t1 AS (
  select digits, substring(c.cep,1,digits) as prefix, count(*) n_cep, count(distinct cep5) as n_cep5
  from cep_tipologia c, generate_series(1,8) t(digits) group by 1,2 order by 1,2 
), t2 AS (
  SELECT digits, count(distinct prefix) as n_prefixes,
         PERCENTILE_DISC(0.5) WITHIN GROUP (ORDER BY n_cep) AS median,
         round(avg(n_cep)) as avg,
         min(n_cep), max(n_cep), sum(1) as n_cep5 
  FROM t1 group by 1 order by 1
) SELECT  digits,
      n_prefixes::text ||' ('||round(100.0*n_prefixes/(10^digits))||'%)' as n_prefixes,
      median, avg, min, max, n_cep5
  FROM t2;
```
digits | n_prefixes | median |  avg   |  min  |  max   | n_cep5 
--------|------------|--------|--------|-------|--------|--------
1 | 10 (100%)    | 147142 | 160514 | 71978 | 353742 |      10
2 | 98 (98%)     |  13404 |  16379 |  1875 |  98126 |      98
3 | 878 (88%)    |   1232 |   1828 |     1 |  18518 |     878
4 | 6970 (70%)   |     79 |    230 |     1 |   4521 |    6970
5 | 28628 (29%)  |     21 |     56 |     1 |    837 |   28628
6 | 116364 (12%) |     10 |     14 |     1 |    100 |  -
7 | 685570 (7%)  |      1 |      2 |     1 |     10 |  -
8 | 1605136 (2%) |      1 |      1 |     1 |      1 | -

Em todas as linhas podemos supor *cep_tot*=1605136 e *cep5_tot*=28628. Na tabela, o percentual de *n_prefixes* é relativo a `10^digits`, ou seja, o aproveitamento máximo esperado com aquela quantidade de dígitos. Até *digits*=5 temos *n_prefixes*=*n_cep5*, conforme esperado. Com 4 e 5 dígitos a mediana é quase 1/3 da média, refletindo a herança histórica do CEP5.  

O problema da hierarquia, associando logradouros ou regiões a intervalos numéricos (denominados "faixas de CEP"), é o baixo aproveitamento, acentuado a partir do 5 dígito. Nem todas as faixas conseguem fazer pleno uso da sua capacidade, gerando capacidade ociosa.
 
