# Documentação Técnica: Transformação, Tradução para SQL e Distorções Estruturais na Tabela `public.cep_unificado`

## 1. Contexto e Objetivo da Conversão

O Banco de Dados Nacional de Endereços (e-DNE) dos Correios é altamente normalizado, distribuído em múltiplas tabelas relacionais (`log_logradouro`, `log_localidade`, `log_bairro`, `log_cpc`, `log_grande_usuario`, `log_unid_oper`). Para facilitar consultas geográficas e buscas centralizadas por CEP, o ecossistema original conta com um script em Python (`edne-correios-loader`) responsável por consolidar essas tabelas em uma visão plana chamada `cep_unificado`.

Para garantir auditoria total, transparência e alta performance de processamento diretamente no banco de dados, **todo o pipeline de unificação em Python foi rigorosamente traduzido e executado em PostgreSQL** (`cep_unificado_sqlbuilt`).

A conversão foi validada com sucesso absoluto por meio de duas auditorias críticas:

1. **Teste de Diferença Conjunta (`EXCEPT`):** Retornou zero divergências de linhas entre a original e a construída em SQL.
2. **Homologação por Hash MD5:** O hash gerado em ambas as bases (`3e7a82c819ba50cbb89793306606a2af`) comprovou **100% de equivalência exata**, garantindo que a tradução para SQL replicou fielmente a lógica de negócio original — incluindo o tratamento de limpeza de caracteres especiais invisíveis, como o espaço não separável (`NBSP` / `Unicode U+00A0`).

No entanto, desnormalizar universos distintos em um schema plano gera **compromissos semânticos e perdas estruturais inerentes**. Esta documentação detalha a arquitetura dessa conversão e foca criticamente nas **distorções, perdas de informação e vieses** gerados por essa modelagem.

---

## 2. Visão Geral da Arquitetura do Processo de Tradução (Os 6 Blocos)

O script SQL consolida os dados unindo 6 frentes do e-DNE através de operações de `UNION ALL`:

1. **Logradouros Comuns:** Trata as ruas, avenidas e vias mapeadas, concatenando o tipo de logradouro quando necessário (`log_sta_tlo = 'S'`) e vinculando o bairro inicial (`bai_nu_ini`). Conforme averiguado nos dados, muitos logradouros já têm o tipo de logradouro definido no próprio campo `log_no`, o que explica boa parte dos casos de `log_sta_tlo = 'N'`.
2. **Localidades Sede:** Captura os CEPs gerais de municípios e sedes que não possuem ruas mapeadas individualmente.
3. **Localidades Subordinadas:** Mapeia distritos e povoados através de um *auto-join* relacional (`loc_nu_sub`), utilizando o nome do distrito para alimentar o campo `bairro` e herdando o município-pai.
4. **Caixas Postais Comunitárias (CPC):** Processa endereços especiais particionando campos de texto livre por vírgulas.
5. **Grandes Usuários (GU):** Agrega endereços corporativos com vínculo direto ao bairro físico (`bai_nu`).
6. **Unidades Operacionais (UOs):** Agrupa agências e centros de distribuição dos Correios, aplicando uma blindagem relacional (`WHERE COALESCE(...) IS NOT NULL`) para barrar registros órfãos.

---

## 3. Análise Crítica de Distorções, Perdas de Informação e Vieses Estruturais

### 3.1. A Fragilidade Crítica do "Split por Vírgula" (Endereços Especiais)

Nos blocos de CPCs, Grandes Usuários e Unidades Operacionais, o endereço original não é normalizado por colunas dedicadas na fonte; ele reside em uma única string de texto livre (`cpc_endereco`, `gru_endereco`, `uop_endereco`). O script traduzido replica a lógica original de **divisão baseada estritamente na primeira vírgula** (`position(',' ...)`):

* **Cenário A (Endereço com Número após a vírgula):**
* *Dado original:* `"Avenida Paulista, 1000"`
* *Resultado na tabela:* `logradouro` = `"Avenida Paulista"` | `complemento` = `"1000"`
* *Distorção:* O número do imóvel é tratado incorretamente como se fosse um "complemento", visto que o schema unificado carece de uma coluna específica para números prediais.


* **Cenário B (Endereço composto com múltiplas vírgulas):**
* *Dado original:* `"Av. das Américas, 500, Bloco 2, Sala 101"`
* *Resultado na tabela:* `logradouro` = `"Av. das Américas"` | `complemento` = `"500, Bloco 2, Sala 101"`
* *Distorção:* **Perda estrutural de granularidade.** O número ("500") fica misturado no mesmo campo do complemento ("Bloco 2, Sala 101"). Sistemas que tentem extrair o número de forma automatizada a partir desta tabela falham, pois a granularidade foi achatada em texto livre.


* **Cenário C (Endereço corporativo sem vírgulas):**
* *Dado original:* `"SQN 302 Bloco A"`
* *Resultado na tabela:* `logradouro` = `"SQN 302 Bloco A"` | `complemento` = `NULL`
* *Distorção:* O detalhamento completo de bloco e quadra permanece estagnado e misturado na coluna de logradouro, sem separação lógica.

### 3.2. O Trade-Off do Mapeamento de Localidades Subordinadas na Coluna `bairro`

Para capturar distritos e povoados com CEP próprio (Bloco 3), o script mapeia o nome do distrito (`loc_no`) para a coluna **`bairro`**, enquanto o município-pai fornece o nome oficial e o código IBGE do município. Essa escolha de design apresenta dois lados complementares:

* **O Lado Crítico (Incompatibilidade Semântica):**
Estritamente falando, um distrito ou povoado **não é um bairro**, mas sim uma divisão territorial e administrativa. Essa reatribuição pode gerar atrito em softwares especializados que exigem uma separação estrita entre divisões urbanas municipais (`bairros`) e divisões político-administrativas (`distritos`), exigindo cuidado em análises demográficas puras.
* **O Lado Prático e Acertivo (Blindagem Fiscal e de Endereçamento):**
Em contrapartida, essa abordagem se mostra **altamente pragmática e defensiva**. Sistemas que lidam com endereçamento e faturamento frequentemente sofrem com anomalias graves quando tratam localidades subordinadas como cidades independentes — o que geraria aberrações cadastrais e fiscais, como a emissão de Notas Fiscais Eletrônicas (NF-e) com o nome de um pequeno distrito constando indevidamente como o município da operação. Ao forçar o distrito a ocupar o espaço do `bairro` enquanto trava o `municipio` e o código IBGE na cidade-mãe, o script **protege a integridade fiscal e evita a fragmentação municipal**, garantindo que o documento oficial sempre aponte para a sede correta sem perder a referência da localidade específica.


### 3.3. Mistura de Universos Heterogêneos em um Schema Único

A tabela plana força realidades postais completamente distintas a dividirem as mesmas colunas:

* Para logradouros comuns, a coluna `nome` permanece estruturalmente vazia (`NULL` em mais de 95% da base).
* Para Unidades Operacionais e Grandes Usuários, a coluna `nome` armazena a razão social/identificação da instituição, mas o campo `logradouro` costuma conter descrições textuais informais (ex: *"Rodovia BR 101 Km 20"*).
* Isso gera vieses de consulta: filtros textuais como `WHERE logradouro ILIKE '%Rodovia%'` misturam vias públicas comuns com endereços corporativos de grandes empresas de forma difusa.

### 3.4. Perda de Rastreabilidade de Múltiplos Bairros

Na modelagem de Logradouros Comuns, a unificação vincula a via exclusivamente ao bairro inicial (`bai_nu_ini`).

* **Distorção:** Ruas extensas que cruzam fronteiras e cortam mais de um bairro perdem o vínculo com seus bairros secundários (`bai_nu_fim`). Para aplicações de logística fina, geomarketing ou validação de endereços, o endereço fica estritamente indexado a apenas uma zona da cidade, ignorando a realidade de logradouros de grande extensão.

---

## 4. Resumo de Impactos para Sistemas Consumidores

| Coluna na Tabela Final | Origem / Comportamento no SQL | Efeito Colateral / Risco Analítico |
| --- | --- | --- |
| **`logradouro`** | Combinado (tipo + nome) ou fatiado via primeira vírgula. | Em grandes empresas, absorve o número do imóvel ou acumula blocos inteiros se não houver vírgula. |
| **`complemento`** | Derivado de tudo após a 1ª vírgula (CPCs/Empresas) ou `NULL` (ruas). | Formatação inconsistente; mistura números de portas, andares e salas sem padrão normalizado. |
| **`bairro`** | Vindo de `log_bairro` ou forçado pelo nome da localidade subordinada. | Em distritos e povoados, o campo "bairro" assume incorretamente o papel de subdivisão administrativa/territorial. |
| **`nome`** | Preenchido restritamente para CPCs, Grandes Usuários e UOps. | Permanece totalmente vazio (`NULL`) na esmagadora maioria da base (logradouros comuns). |

---

> **Nota Técnica de Evolução Futura:**
> *Embora a tradução para PostgreSQL replique perfeitamente a estrutura original para manter a integridade dos hashes, a base de dados relacional dispõe de metadados ricos que são descartados nessa unificação plana — tais como o tipo de cep, a faixa exata de numeração (`log_complemento`), o lado da rua (par/ímpar) e a classificação detalhada da localidade como (M)unicípio, (D)istrito ou (P)ovoado.*

---

## 5. Como a tabela é gerada e de onde vem cada campo, explicada

Esta é uma versão traduzida e adaptada para PostgreSQL do código Python responsável pela geração da tabela public.cep_unificado. O código-fonte original, desenvolvido em Python, pode ser consultado no repositório edne-correios-loader, disponível em: https://github.com/cauethenorio/edne-correios-loader/blob/main/src/edne_correios_loader/unified_table.py.

``` sql
-- 1. Criação da tabela exatamente igual à public.cep_unificado original (com PK e restrições)
DROP TABLE IF EXISTS public.cep_unificado_sqlbuilt;
CREATE TABLE IF NOT EXISTS public.cep_unificado_sqlbuilt (
    cep VARCHAR(8) NOT NULL,
    logradouro VARCHAR(100),
    complemento VARCHAR(100),
    bairro VARCHAR(72),
    municipio VARCHAR(72) NOT NULL,
    municipio_cod_ibge INTEGER NOT NULL,
    uf VARCHAR(2) NOT NULL,
    nome VARCHAR(100),
    CONSTRAINT cep_unificado_sqlbuilt_pkey PRIMARY KEY (cep)
);

-- Opcional para buscas por UF (o CEP já tem índice automático por causa da Primary Key)
CREATE INDEX IF NOT EXISTS idx_cep_unificado_sqlbuilt_uf ON public.cep_unificado_sqlbuilt(uf);

-- 2. Limpeza prévia caso o script rode mais de uma vez na mesma transação/sessão
TRUNCATE TABLE public.cep_unificado_sqlbuilt;

-- 3. Inserção consolidada com os casts corretos para respeitar os limites de tamanho
INSERT INTO public.cep_unificado_sqlbuilt (
    cep,
    logradouro,
    complemento,
    bairro,
    municipio,
    municipio_cod_ibge,
    uf,
    nome
)

-- 1. Logradouros Comuns | CEP por logradouros
SELECT 
    l.cep::varchar(8), -- cep
    CASE
        WHEN l.log_sta_tlo = 'S' THEN (l.tlo_tx || ' ' || l.log_no)::varchar(100) 
          -- l.log_sta_tlo = 'S' define que o tipo de logradouro deve constar no nome do logradouro
        ELSE l.log_no::varchar(100) 
    END, -- logradouro
    NULL::varchar(100), -- complemento | anulou todos os valores
      -- Opcionamente se quiser obter o complemento, vem informações de faixas numéricas e lado da rua:
      -- l.log_complemento::varchar(100),
    b.bai_no::varchar(72), -- bairro
    loc.loc_no::varchar(72), -- municipio | A localidade aqui entra como nome do município
    loc.mun_nu::integer, -- municipio_cod_ibge
    l.ufe_sg::varchar(2), -- uf
    NULL::varchar(100) -- nome (existe apenas em CPCs, GUs e UOs)
FROM log_logradouro l
JOIN log_localidade loc ON l.loc_nu = loc.loc_nu
JOIN log_bairro b ON l.bai_nu_ini = b.bai_nu

UNION ALL

-- 2. Localidades | Sedes de municípios menores, que não tem CEP por logradouro
SELECT 
    loc.cep::varchar(8), -- cep
    NULL::varchar(100), -- logradouro   | Obs.: Auditoria confirmou todos serem nulos
    NULL::varchar(100), -- complemento  | Obs.: Auditoria confirmou todos serem nulos
    NULL::varchar(72),  -- bairro       | Obs.: Auditoria confirmou todos serem nulos
    loc.loc_no::varchar(72), -- municipio | A localidade aqui entra como nome do município
    loc.mun_nu::integer, -- municipio_cod_ibge
    loc.ufe_sg::varchar(2), -- uf
    NULL::varchar(100) -- nome (existe apenas em CPCs, GUs e UOs)
FROM log_localidade loc
WHERE loc.cep IS NOT NULL 
  AND loc.loc_nu_sub IS NULL 
  AND loc.mun_nu IS NOT NULL

UNION ALL

-- 3. Localidades Subordinadas | Distritos e Povoados subordinados à Localidade Sede do Município
SELECT 
    loc.cep::varchar(8), -- cep
    NULL::varchar(100), -- logradouro   | Obs.: Auditoria confirmou todos serem nulos
    NULL::varchar(100), -- complemento   | Obs.: Auditoria confirmou todos serem nulos
    loc.loc_no::varchar(72), -- bairro | A localidade aqui entra como nome do bairro 
                             -- enquanto que na Sede, ou em distritos/povoados que tem CEP por logradouro entra como nome do município
    sub.loc_no::varchar(72), -- município | Obtido do nome da localidade a que essa é subordinada
    sub.mun_nu::integer, -- municipio_cod_ibge
    loc.ufe_sg::varchar(2), -- uf
    NULL::varchar(100) -- nome (existe apenas em CPCs, GUs e UOs)
FROM log_localidade loc
JOIN log_localidade sub ON loc.loc_nu_sub = sub.loc_nu
WHERE loc.cep IS NOT NULL 
  AND loc.loc_nu_sub IS NOT NULL 
  AND sub.mun_nu IS NOT NULL

UNION ALL

-- 4. Caixas Postais Comunitárias (CPC) | Endereços de CPCs (Caixas Postais Comunitárias) com fatiamento de endereço e tratamento hierárquico de localidades
SELECT 
    cpc.cep::varchar(8), -- cep
    CASE 
        WHEN position(',' in cpc.cpc_endereco) > 0 THEN trim(substring(cpc.cpc_endereco from 1 for position(',' in cpc.cpc_endereco) - 1))
        ELSE trim(cpc.cpc_endereco)
    END::varchar(100), -- logradouro (extrai a primeira parte antes da vírgula ou o endereço inteiro se não houver vírgula)
    CASE 
        WHEN position(',' in cpc.cpc_endereco) > 0 THEN trim(substring(cpc.cpc_endereco from position(',' in cpc.cpc_endereco) + 1))
        ELSE NULL
    END::varchar(100), -- complemento (extrai tudo o que está após a vírgula, com trim() para evitar espaços, ou NULL se não houver vírgula)
    NULL::varchar(72), -- bairro (CPCs não utiliza o conceito tradicional de bairro nesta tabela)
    COALESCE(sub.loc_no, loc.loc_no)::varchar(72), -- municipio (prioriza o município-pai se a localidade for um distrito subordinado; caso contrário, usa a localidade direta)
    COALESCE(sub.mun_nu, loc.mun_nu)::integer, -- municipio_cod_ibge (herda o código IBGE do município-pai ou da localidade direta)
    cpc.ufe_sg::varchar(2), -- uf
    cpc.cpc_no::varchar(100) -- nome (o nome oficial da Caixa Postal Comunitária)
FROM log_cpc cpc
JOIN log_localidade loc ON cpc.loc_nu = loc.loc_nu
LEFT JOIN log_localidade sub ON loc.loc_nu_sub = sub.loc_nu

UNION ALL

-- 5. Grandes Usuários (GU) | Endereços de grandes empresas, órgãos públicos ou instituições com CEP dedicado, incluindo fatiamento de endereço, bairro e hierarquia de localidades
SELECT 
    gru.cep::varchar(8), -- cep
    CASE 
        WHEN position(',' in gru.gru_endereco) > 0 THEN trim(substring(gru.gru_endereco from 1 for position(',' in gru.gru_endereco) - 1))
        ELSE trim(gru.gru_endereco)
    END::varchar(100), -- logradouro (extrai a primeira parte do endereço da empresa antes da vírgula)
    CASE 
        WHEN position(',' in gru.gru_endereco) > 0 THEN trim(substring(gru.gru_endereco from position(',' in gru.gru_endereco) + 1))
        ELSE NULL
    END::varchar(100), -- complemento (extrai o complemento/número/sala após a vírgula, com trim() para eliminar espaços residuais)
    b.bai_no::varchar(72), -- bairro (resgatado diretamente via bai_nu da tabela de grandes usuários)
    COALESCE(sub.loc_no, loc.loc_no)::varchar(72), -- municipio (prioriza o município-pai se a localidade for um distrito subordinado; caso contrário, usa a localidade direta)
    COALESCE(sub.mun_nu, loc.mun_nu)::integer, -- municipio_cod_ibge (herda o código IBGE oficial da cidade-mãe ou da localidade direta)
    gru.ufe_sg::varchar(2), -- uf (sigla do estado)
    gru.gru_no::varchar(100) -- nome (o nome oficial da empresa, instituição ou órgão público grande usuário)
FROM log_grande_usuario gru
JOIN log_localidade loc ON gru.loc_nu = loc.loc_nu
JOIN log_bairro b ON gru.bai_nu = b.bai_nu
LEFT JOIN log_localidade sub ON loc.loc_nu_sub = sub.loc_nu

UNION ALL

-- 6. Unidades Operacionais (UOs) | Endereços de agências dos Correios, CDs (Centros de Distribuição) e unidades operacionais com CEP dedicado
SELECT 
    uop.cep::varchar(8), -- cep
    CASE 
        WHEN position(',' in uop.uop_endereco) > 0 THEN trim(substring(uop.uop_endereco from 1 for position(',' in uop.uop_endereco) - 1))
        ELSE trim(uop.uop_endereco)
    END::varchar(100), -- logradouro (extrai a primeira parte do endereço da unidade operacional antes da vírgula)
    CASE 
        WHEN position(',' in uop.uop_endereco) > 0 THEN trim(substring(uop.uop_endereco from position(',' in uop.uop_endereco) + 1))
        ELSE NULL
    END::varchar(100), -- complemento (extrai o complemento, número ou identificação interna após a vírgula, com trim())
    b.bai_no::varchar(72), -- bairro (resgatado diretamente via bai_nu da tabela de unidades operacionais)
    COALESCE(sub.loc_no, loc.loc_no)::varchar(72), -- municipio (prioriza o município-pai se a localidade for um distrito subordinado; senão, usa a localidade direta)
    COALESCE(sub.mun_nu, loc.mun_nu)::integer, -- municipio_cod_ibge (herda o código IBGE oficial da cidade-mãe ou da localidade direta)
    uop.ufe_sg::varchar(2), -- uf (sigla do estado)
    uop.uop_no::varchar(100) -- nome (o nome oficial da Agência dos Correios, CDD, CTE ou Unidade Operacional)
FROM log_unid_oper uop
JOIN log_localidade loc ON uop.loc_nu = loc.loc_nu
JOIN log_bairro b ON uop.bai_nu = b.bai_nu
LEFT JOIN log_localidade sub ON loc.loc_nu_sub = sub.loc_nu
WHERE COALESCE(sub.mun_nu, loc.mun_nu) IS NOT NULL; -- Garante que a unidade operacional está obrigatoriamente vinculada a um município com código IBGE válido, evitando registros órfãos

-- 1. Cria uma nova tabela já com os dados ordenados globalmente por CEP
DROP TABLE IF EXISTS public.cep_unificado_ordenada;
CREATE TABLE public.cep_unificado_ordenada AS
SELECT * 
FROM public.cep_unificado_sqlbuilt
ORDER BY cep ASC;

-- 2. Recria exatamente as mesmas restrições e tipos da tabela original na nova tabela
-- (Garante que a PK e os limites de VARCHAR sejam idênticos)
ALTER TABLE public.cep_unificado_ordenada 
    ALTER COLUMN cep SET NOT NULL,
    ALTER COLUMN logradouro TYPE VARCHAR(100),
    ALTER COLUMN complemento TYPE VARCHAR(100),
    ALTER COLUMN bairro TYPE VARCHAR(72),
    ALTER COLUMN municipio TYPE VARCHAR(72),
    ALTER COLUMN municipio_cod_ibge TYPE INTEGER,
    ALTER COLUMN uf TYPE VARCHAR(2),
    ALTER COLUMN nome TYPE VARCHAR(100),
    ADD CONSTRAINT cep_unificado_ordenada_pkey PRIMARY KEY (cep);

-- 3. Recria o índice de UF na nova tabela
CREATE INDEX IF NOT EXISTS idx_cep_unificado_ordenada_uf ON public.cep_unificado_ordenada(uf);

-- 4. Renomeia e substitui tudo em uma única transação atômica (sem tempo de inatividade)
BEGIN;
    DROP TABLE IF EXISTS public.cep_unificado_sqlbuilt;
    ALTER TABLE public.cep_unificada_ordenada RENAME TO cep_unificado_sqlbuilt;
    -- Se quiser que ela assuma o nome definitivo padrão do seu projeto (ex: cep_unificado):
    -- ALTER TABLE public.cep_unificado_ordenada RENAME TO cep_unificado;
COMMIT;

-- Remove eventuais espaços vazios no final dos valores dos campos
   -- Na verdade não é espaço comum. É um espaço não separável (NBSP – Non-Breaking Space), caractere Unicode U+00A0,
   -- que visualmente é idêntico a um espaço comum
UPDATE public.cep_unificado_sqlbuilt
SET
    cep = trim(regexp_replace(cep, chr(160) || '$', '', 'g')),
    logradouro = trim(regexp_replace(logradouro, chr(160) || '$', '', 'g')),
    complemento = trim(regexp_replace(complemento, chr(160) || '$', '', 'g')),
    bairro = trim(regexp_replace(bairro, chr(160) || '$', '', 'g')),
    municipio = trim(regexp_replace(municipio, chr(160) || '$', '', 'g')),
    nome = trim(regexp_replace(nome, chr(160) || '$', '', 'g'));


-- Deve retornar 0 linhas se forem 100% iguais
(SELECT * FROM public.cep_unificado EXCEPT SELECT * FROM public.cep_unificado_sqlbuilt)
UNION ALL
(SELECT * FROM public.cep_unificado_sqlbuilt EXCEPT SELECT * FROM public.cep_unificado);

-- Se os hashs baterem, as tabelas são idênticas
SELECT 
    (SELECT md5(string_agg(t::text, '' ORDER BY cep)) FROM public.cep_unificado AS t) AS hash_original,
    (SELECT md5(string_agg(t::text, '' ORDER BY cep)) FROM public.cep_unificado_sqlbuilt AS t) AS hash_sqlbuilt;
```