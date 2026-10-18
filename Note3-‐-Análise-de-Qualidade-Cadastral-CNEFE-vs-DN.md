
## 1. Visão Geral da Análise
Esta documentação apresenta o cruzamento entre os dados do CNEFE (IBGE) e o diretório oficial dos Correios (DNE) para mensurar o nível de ambiguidade, pluralidade e divergência nos nomes de logradouros associados a um mesmo CEP.

* **Foco da Análise:** Identificar CEPs com mais de uma variação de logradouro no cadastro do CNEFE e verificar se a versão **canônica** (oficial dos Correios) está presente no conjunto ou se o cadastro diverge totalmente.

---

## 2. Metodologia e Consultas SQL
O processamento foi executado em PostgreSQL utilizando extensões de normalização (`unaccent`, `pg_trgm`, `REGEXP_REPLACE`) para padronizar e comparar as strings, isolando a rua compatível com o DNE das variantes divergentes.

```sql
-- Script de consolidação e cruzamento canônico
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE EXTENSION IF NOT EXISTS unaccent;

-- 1. Criação da tabela consolidada cruzando CNEFE (IBGE) e DNE (Correios)
DROP TABLE IF EXISTS public.note2_cnefe_dne_canonico;
CREATE TABLE IF NOT EXISTS public.note2_cnefe_dne_canonico AS
WITH base_ecd AS (
   SELECT cep, CONCAT_WS(' ', nom_tipo_seglogr, nom_titulo_seglogr, nom_seglogr) as logrfull
   FROM cnefe2022.enderecos_completos_distintos
   WHERE cep NOT LIKE '%000'
),
agregado_ruas AS (
   SELECT 
     cep,
     logrfull,
     COUNT(*) as freq_rua
   FROM base_ecd
   GROUP BY cep, logrfull
)
SELECT 
    ar.cep, 
    COUNT(DISTINCT ar.logrfull) as n_ruas, 
    SUM(ar.freq_rua) AS n_ends,
    MAX(cpu.logradouro) as logradouro_dne,
    
    -- Extrai a rua do CNEFE que corresponde à versão oficial (canônica) do DNE
    (ARRAY_AGG(ar.logrfull ORDER BY ar.freq_rua DESC) FILTER (
        WHERE REGEXP_REPLACE(unaccent(upper(ar.logrfull)), '[^A-Z0-9 ]', '', 'g') = 
              REGEXP_REPLACE(unaccent(upper(COALESCE(cpu.logradouro, ''))), '[^A-Z0-9 ]', '', 'g')
    ))[1] as log_cnefe_compativel_dne,
    
    -- Agrupa em um array todas as variantes do CNEFE que divergem da oficial
    ARRAY_AGG(ar.logrfull ORDER BY ar.freq_rua DESC) FILTER (
        WHERE REGEXP_REPLACE(unaccent(upper(ar.logrfull)), '[^A-Z0-9 ]', '', 'g') <> 
              REGEXP_REPLACE(unaccent(upper(COALESCE(cpu.logradouro, ''))), '[^A-Z0-9 ]', '', 'g')
    ) as log_cnefe_divergentes_dne,
    
    -- Indicador lógico se a versão canônica do DNE está presente no conjunto do CNEFE
    BOOL_OR(
      REGEXP_REPLACE(unaccent(upper(ar.logrfull)), '[^A-Z0-9 ]', '', 'g') = 
      REGEXP_REPLACE(unaccent(upper(COALESCE(cpu.logradouro, ''))), '[^A-Z0-9 ]', '', 'g')
    ) as tem_dne_exato

FROM agregado_ruas ar
LEFT JOIN public.cep_tipologia ct ON ct.cep = ar.cep
LEFT JOIN public.cep_unificado cpu ON cpu.cep = ar.cep
WHERE ct.tipo_cep LIKE 'LOGRADOURO%'
GROUP BY ar.cep
HAVING COUNT(DISTINCT ar.logrfull) > 1;

-- 2. Relatório Executivo Agregado por Quantidade de Variantes de Logradouro
SELECT 
    CASE WHEN n_ruas < 20 THEN n_ruas ELSE 20 END as n_ruas, 
    COUNT(*) as n_casos, 
    SUM(n_ruas) as n_ruas_tot, 
    SUM(n_ends) as n_ends_tot,
    SUM(CASE WHEN tem_dne_exato THEN 1 ELSE 0 END) as com_dne_presente,
    SUM(CASE WHEN NOT tem_dne_exato THEN 1 ELSE 0 END) as totalmente_fora_do_dne
FROM public.note2_cnefe_dne_canonico 
GROUP BY 1 
ORDER BY 1;



SELECT cep, n_ruas, n_ends, logradouro_dne
FROM public.note2_cnefe_dne_canonico TABLESAMPLE BERNOULLI(1)
LIMIT 15;

```

## 3. Relatório Volumétrico Agregado
A tabela abaixo demonstra a distribuição dos CEPs conforme a quantidade de nomes de ruas distintos associados a eles, contabilizando o impacto em endereços e o cruzamento com a base canônica:

| n_ruas | n_casos | n_ruas_tot | n_ends_tot | com_dne_presente | totalmente_fora_do_dne |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **2** | 94.544 | 189.088 | 4.807.002 | 77.269 | 17.275 |
| **3** | 23.913 | 71.739 | 1.633.019 | 18.246 | 5.667 |
| **4** | 9.909 | 39.636 | 815.090 | 7.030 | 2.879 |
| **5** | 4.777 | 23.885 | 469.940 | 3.485 | 1.292 |
| **6** | 2.864 | 17.184 | 309.223 | 2.033 | 831 |
| **7** | 1.852 | 12.964 | 237.505 | 1.360 | 492 |
| **8** | 1.321 | 10.568 | 176.770 | 955 | 366 |
| **9** | 1.008 | 9.072 | 155.139 | 704 | 304 |
| **10** | 813 | 8.130 | 129.190 | 567 | 246 |
| **11** | 611 | 6.721 | 106.148 | 434 | 177 |
| **12** | 469 | 5.628 | 83.849 | 320 | 149 |
| **13** | 417 | 5.421 | 83.338 | 300 | 117 |
| **14** | 327 | 4.578 | 69.710 | 228 | 99 |
| **15** | 259 | 3.885 | 57.806 | 176 | 83 |
| **16** | 262 | 4.192 | 62.941 | 173 | 89 |
| **17** | 200 | 3.400 | 45.025 | 130 | 70 |
| **18** | 167 | 3.006 | 38.864 | 113 | 54 |
| **19** | 147 | 2.793 | 38.789 | 95 | 52 |
| **20+** | 1.837 | 91.429 | 1.041.032 | 1.004 | 833 |

---

## 4. Amostragem Aleatória (Bernoulli)
Amostras obtidas da base consolidada para inspeção e auditoria:

| CEP | n_ruas | n_ends | Logradouro DNE (Canônico) |
| :---: | :---: | :---: | :--- |
| `01323010` | 2 | 46 | Rua Monsenhor Passaláqua |
| `02074020` | 2 | 82 | Rua Catarina Camacho |
| `02280360` | 2 | 53 | Rua Arariraca |
| `02433020` | 2 | 142 | Rua Helena do Sacramento |
| `02679030` | 2 | 101 | Rua Aparecida de Minas |
| `02724070` | 2 | 79 | Rua Elias da Costa |
| `02837010` | 3 | 138 | Rua Manuel Algante |
| `02871030` | 2 | 73 | Rua Campo Alegre de Minas |
| `02878100` | 6 | 331 | Rua Itatiba do Sul |
| `02913090` | 4 | 147 | Rua José Peres Campelo |
| `03267140` | 2 | 13 | Rua Ilha de Paquetá |
| `03348020` | 2 | 72 | Rua Amélio Koga |
| `03471060` | 2 | 31 | Rua José Esteves |
| `03637050` | 2 | 103 | Rua Santo Antero |
| `03669040` | 2 | 175 | Avenida Antônio Diogo |