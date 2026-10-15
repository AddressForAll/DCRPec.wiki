A seguir uma primeira rodada de análise, ainda com nomes de schema e  tabela não-definitivos, mas já gerando análises confiáveis. 
## Contagem de variantes de nome de rua no CNEFE
 
```sql
SELECT ecd.cep, COUNT(DISTINCT ecd.logrfull) as n_distintos, count(*) AS tot_ocorrencias,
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
ORDER BY 2 DESC,1;
```