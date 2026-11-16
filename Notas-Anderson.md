# Referências de Códigos e Dados

Este documento aponta para os arquivos de recursos do projeto:

- **Consultas SQL:** [`codigos_e_dados/queries.sql`](codigos_e_dados/queries.sql)
- **Amostra de Dados de 2026/09/29|22:13:** [`codigos_e_dados/amostra_202609292210.csv`](codigos_e_dados/amostra_202609292210.csv)

## Questionamentos

Alguns endereços dos CEPs têm caracteres especiais:

```text
"'(),./?°ªº
```

Precisamos decidir como lidar com eles ao compactar as strings.

Optei, até o momento, por simplesmente excluir:

```text
"',.?°ªº
```

Também optei por excluir `()` e tudo o que tem dentro dele, muitas vezes o nome do município entre parênteses depois do nome do distrito/bairro.

Já o `/` tem um papel crucial na string do logradouro, como nos exemplos abaixo:

| endereco_postal | string_compacta | caso | tipo_falta | cep |
|---|---|---|---|---|
| `CLNW 10/11 • Setor Noroeste, Brasília - DF, CEP 70686-600` | `DF-Brasilia-Clnw_10/11` | `C2` | `C2-numero_predial` | `70686600` |
| `CLNW 10/11 Lote C • Setor Noroeste, Brasília - DF, CEP 70686-615` | `DF-Brasilia-Clnw_10/11LoteC` | `C2` | `C2-numero_predial` | `70686615` |
| `CLNW 10/11 Lote D • Setor Noroeste, Brasília - DF, CEP 70686-620` | `DF-Brasilia-Clnw_10/11LoteD` | `C2` | `C2-numero_predial` | `70686620` |
| `CLNW 10/11 Lote E • Setor Noroeste, Brasília - DF, CEP 70686-625` | `DF-Brasilia-Clnw_10/11LoteE` | `C2` | `C2-numero_predial` | `70686625` |


# Entendendo o sistema de endereço de Palmas

Esquema de siglas e seus ignificados, obtidos a partir do Gemini da Google:

| Variações no DNE (Mesma Categoria e Direção) | Detalhamento e Função Urbanística em Palmas |
| --- | --- |
| `ACNE`, `Quadra ACNE` | Área Central Nordeste (eixos e praças centrais comerciais do quadrante NE). |
| `ACNO`, `Quadra ACNO` | Área Central Noroeste (entorno da Praça dos Girassóis e eixos centrais NO). |
| `ACSE`, `Quadra ACSE` | Área Central Sudeste (setores comerciais centrais na região SE). |
| `ACSO`, `Quadra ACSO` | Área Central Sudoeste (setores comerciais centrais na região SO). |
| `ACSU`, `Quadra ACSU` | Área Central / Comércio Vicinal Sul (áreas de comércio local). |
| `ACSV`, `Quadra ACSV` | Área Central / Comércio Setorial ou Vicinal. |
| `AE NO`, `Quadra AE NO` | Área Especial Noroeste (terrenos institucionais e públicos no quadrante NO). |
| `AE SE`, `Quadra AE SE` | Área Especial Sudeste (terrenos institucionais e públicos no quadrante SE). |
| `AESO`, `Quadra AESO` | Área Especial Sudoeste (terrenos institucionais e públicos no quadrante SO). |
| `Quadra AANE`, `Quadra AA NE` | Área Administrativa / Expansão Nordeste (variações de digitação no DNE). |
| `Quadra AA NO` | Área Administrativa / Expansão Noroeste. |
| `Quadra AA SE` | Área Administrativa / Expansão Sudeste. |
| `Quadra ALC NO` | Área de Localização de Consolidação Noroeste (áreas mistas e habitacionais). |
| `Quadra ALCSO`, `Quadra ALC-SO` | Área de Localização de Consolidação Sudoeste (com e sem hífen no DNE). |
| `Área APM`, `Quadra APM` | Área Pública Municipal (reservada para equipamentos comunitários, praças e escolas). |
| `Área HM` | Área Habitacional de Interesse Social (loteamentos populares ou programas de moradia). |
| `ARNE`, `Quadra ARNE` | Área Residencial Nordeste (quadras residenciais do setor norte-leste). |
| `ARNO`, `Quadra ARNO` | Área Residencial Noroeste (quadras residenciais do setor norte-oeste, ex: Arno). |
| `ARSE`, `Quadra ARSE` | Área Residencial Sudeste (quadras residenciais do setor sul-leste, ex: Arse). |
| `ARSO`, `Quadra ARSO` | Área Residencial Sudoeste (quadras residenciais do setor sul-oeste, ex: Arso). |
| `ASR NE`, `Quadra ASR NE` | Área de Serviço Residencial Nordeste (setores mistos de serviço/residência). |
| `ASR SE`, `Quadra ASR SE`, `Quadra ASR-SE` | Área de Serviço Residencial Sudeste (com variações de espaço e hífen no DNE). |
| `AV NE`, `Quadra AV NE` | Eixo ou Área Viária associada ao quadrante Nordeste. |
| `AVNO`, `Quadra AVNO` | Eixo ou Área Viária associada ao quadrante Noroeste (com e sem espaço). |
| `AVSE`, `Quadra AV SE`, `Quadra AVSE` | Eixo ou Área Viária associada ao quadrante Sudeste (variações de espaçamento). |
| `AVSO`, `Quadra AVSO` | Eixo ou Área Viária associada ao quadrante Sudoeste. |
| `Quadra T` | Quadra de expansão urbana localizada tipicamente no Setor Taquari. |
| `Chácara` | Unidade territorial de transição ou zona de expansão/periferia e chácaras de recreio. |
| `Comunidade Urbana` | Núcleo habitacional informal ou comunidade consolidada fora do traçado geométrico. |
| `Orla` | Faixa de uso público às margens do lago (ex: Orla da Graciosa). |
| `Praça` | Espaço público livre urbanizado para convivência e lazer. |
| `Quadra` | Termo geral de divisão urbana utilizado em loteamentos fora do padrão do plano diretor. |
| `Alameda` | Via de circulação interna secundária, comum em condomínios e praças. |
| `Avenida` | Via de trânsito rápido ou coletora principal da malha urbana. |
| `Rodovia` | Rodovia estadual ou federal que corta ou circunda o município (ex: TO-010). |
| `Rua` | Logradouro viário tradicional presente em bairros mais antigos ou distritos. |


---

## 1. Análise de Bairros Distintos

A consulta à tabela `cep_unificado` retornou um total de **56 bairros distintos** para o município de Palmas.

### Destaque Histórico-Urbanístico: O Fenômeno "Taquaralto"

Chama a atenção o fato de que uma parcela expressiva desses bairros possui o sufixo **"(Taquaralto)"** em sua denominação (incluindo casos como *"Centro (Taquaralto)"*). Historicamente, Taquaralto funcionava como um distrito e acabou sendo incorporado à Sede de Palmas. Na prática urbanística e socioeconômica, ele opera como uma espécie de "cidade-satélite" que cresceu à margem do Plano Diretor original, desenvolvendo autonomia comercial, dinâmica própria e malha urbana consolidada fora do eixo central planejado.

### Lista Completa de Bairros Registrados

* Área Rural de Palmas
* Buritirana
* Centro (Taquaralto)
* Conjunto Maria Rosa (Taquaralto)
* Distrito Industrial de Taquaralto
* Graciosa - Orla 14
* Irmã Dulce
* Jardim Aeroporto
* Jardim Aureny I
* Jardim Aureny II
* Jardim Aureny III
* Jardim Aureny IV
* Jardim Bela Vista
* Jardim Janaína (Taquaralto)
* Jardim Paulista (Taquaralto)
* Jardim Santa Bárbara
* Jardim Santa Helena
* Jardim Taquari (Taquaralto)
* Lago Norte
* Loteamento Água Fria
* Loteamento Água Fria 4ª Etapa
* Loteamento Bertaville
* Loteamento Caribe
* Loteamento Caribe Residence & Resort 2ª Etapa
* Loteamento Córrego Jaú, 6ª Etapa
* Loteamento Jardim Laila
* Loteamento Jardim Vitória 1
* Loteamento Jardim Vitória 2
* Loteamento Lago Sul (Taquaralto)
* Loteamento Nova Flamboyant
* Loteamento Palmas Sul
* Loteamento Residencial Polinésia
* Loteamento Santa Fé Quarta Etapa
* Loteamento Sonho Meu
* Lotemaneto Sucupira
* Plano Diretor Expansão Sul
* Plano Diretor Norte
* Plano Diretor Sul
* Recanto das Araras I
* Recanto das Araras II
* Residencial Ipê Amarelo
* Setor Bela Vista (Taquaralto)
* Setor Leste
* Setor Morada do Sol 2 (Taquaralto)
* Setor Morada do Sol 3 (Taquaralto)
* Setor Morada do Sol (Taquaralto)
* Setor Santa Fé 2 (Taquaralto)
* Setor Santa Fé 3 (Taquaralto)
* Setor Santa Fé (Taquaralto)
* Setor Sol Nascente (Taquaralto)
* Setor Sônia Regina (Taquaralto)
* Setor Sul (Taquaralto)
* Setor União Sul
* Setor Vale do Sol (Taquaralto)
* Taquaruçu
* Taquarussu

---

## 2. Análise de Complementos

A investigação dos complementos postais evidenciou a presença de registros nulos, marcações genéricas (como `'s/n'` — sem número) e uma gama diversificada de especificações internas de lotes, quadras e conjuntos (analisados mediante o filtro `complemento IS NOT NULL AND complemento <> 's/n'`), essenciais para a desambiguação de endereços em áreas sem numeração sequencial tradicional.

---

## 3. Avaliação da Padronização de Strings (`string_compacta`)

A análise das strings padronizadas com o prefixo `TO-Palmas-%` revelou os seguintes quantitativos globais:

* **Total de registros correspondentes:** 4.682
* **Total de `string_compacta` distintas:** 4.138

### Ocorrência de Colisões / Duplicações de Strings Compactas

A query de cruzamento demonstrou que **740 strings compactas não são únicas**. A grande maioria dessas colisões ocorre porque diferentes registros compartilham o mesmo logradouro, mas divergem no campo **bairro** ou apresentam **complementos similares** que acabaram gerando uma representação compacta idêntica na rotina de padronização.

#### Exemplo Prático Identificado:

Para a string compacta `"TO-Palmas-Q_Aano20AvenidaSiqueiraCampos~5"`, foram mapeados múltiplos complementos na mesma base:

* `"Quadra AANO 20 Avenida Siqueira Campos"`, `"5-A Conjunto 1"`
* `"Quadra AANO 20 Avenida Siqueira Campos"`, `"5/6 Conjunto 1"`
* `"Quadra AANO 20 Avenida Siqueira Campos"`, `"5-A Conjunto 1 Clique e Retire Correios"`
* `"Quadra AANO 20 Avenida Siqueira Campos"`, `"5/6 Conjunto 1"`

---

## 4. Análise de Duplicidade de CEPs por Logradouro

Ao refinar a partição considerando rigorosamente a chave composta (`string_compacta`, `logradouro`, `bairro` e `complemento`) para identificar registros idênticos sob múltiplos CEPs sem distinção estrutural:

* **Resultado:** Foram isolados **13 logradouros** que possuem exatamente **2 CEPs** associados sob as mesmas condições cadastrais exatas.

---

## 5. Particularidades de Preenchimento e o Uso do Complemento

Diferente do padrão nacional — onde o campo *Logradouro* abriga o nome da rua e o campo *Número* abriga a numeração sequencial de porta —, a arquitetura urbana de Palmas obriga a uma adaptação estrita nos formulários convencionais.

Abaixo detalha-se o que difere do padrão e como cada informação estrutural (incluindo quadra, lote e conjunto) deve ser alocada:

### 5.1. Onde ficam a Quadra, a Alameda e o Lote?

Como os formulários padrão da maioria dos sistemas (e-commerce, bancos, órgãos públicos) não possuem campos específicos para "Quadra" ou "Lote", os dados de Palmas precisam ser distribuídos da seguinte forma:

* **No campo de Logradouro (ou Rua/Avenida):** Insere-se conjuntamente a **Quadra** (macrobloco) e a **Alameda** (via interna).
* *Exemplo:* `Quadra ARSE 41, Alameda 12`


* **No campo de Número:** Insere-se o **Lote** cadastral, visto que a cidade não utiliza numeração métrica ou sequencial de porta nas ruas.
* *Exemplo:* `Lote 02`



### 5.2. O Papel Crítico do Campo "Complemento"

O campo **Complemento** em Palmas **não** é utilizado para colocar a quadra ou o lote (pois estes já ocupam os campos de logradouro e número). Ele passa a ser indispensável para discriminar **subdivisões internas, edificações secundárias ou agrupamentos** localizados dentro de um mesmo lote ou quadra, tais como:

* **Múltiplas moradias no mesmo lote:** Quando há mais de uma casa construída no mesmo terreno (ex: *Casa da Frente*, *Casa dos Fundos*, *Edícula*).
* **Conjuntos e Loteamentos internos:** Indicação de blocos, quadras menores internas ou conjuntos habitacionais (ex: *Conjunto 1*, *Bloco B*).
* **Unidades comerciais/condomínios:** Salas, pavimentos ou andares específicos (*Sala 102*, *Loja 3*).

#### Exemplos práticos de preenchimento do Complemento em Palmas:

* *Exemplo 1 (Lote com mais de uma residência):*
* **Logradouro:** `Quadra AANO 20, Alameda Siqueira Campos`
* **Número:** `Lote 5`
* **Complemento:** `Casa A, Conjunto 1`


* *Exemplo 2 (Uso de instrução de retirada):*
* **Logradouro:** `Quadra ACNO 20`
* **Número:** `Lote 3`
* **Complemento:** `Fundos / Clique e Retire`

--------------------



# Análise sobre a Arquitetura de Endereçamento Horizontal no Distrito Federal

## 1. Visão Geral
O sistema de endereçamento de Brasília e das Regiões Administrativas do Distrito Federal (DF) substitui o modelo tradicional brasileiro (**Logradouro Nominal + Numeração Métrica de Porta**) por uma **lógica matricial de coordenadas urbanas**, organizada hierarquicamente (Setor > Quadra > Conjunto > Lote).

Embora a estrutura física das vias públicas horizontais no DF possua equivalência direta com uma cidade convencional — conforme refletido na base do **DNE (Correios)** —, a ausência de numeração métrica tradicional altera profundamente a forma como os dados são estruturados tanto pelos cidadãos quanto pelos órgãos oficiais, como comprova o **CNEFE (IBGE)**.

---

## 2. Equivalência Estrutural: Brasil vs. Distrito Federal

No perímetro público (da via arterial até a calçada do imóvel), a malha horizontal consolidada do DF traduz-se diretamente para o padrão convencional brasileiro:

| Camada Espacial | Padrão Convencional (Brasil) | Padrão Horizontal (DF) | Fronteira de Domínio |
| :--- | :--- | :--- | :--- |
| **Macro-região** | Bairro / Distrito | Setor Habitacional / RA (`SHIS`, `SHIN`, `SMPW`, `SHVP`) | Perímetro Público |
| **Eixo Coletor** | Avenida / Bairro Secundário | Quadra / Rua Principal (`QI 13`, `Quadra 14`, `Rua 05`) | Perímetro Público |
| **Via Local** | Rua / Travessa / Alameda | Conjunto / Chácara (`Conjunto 01`, `Chácara 116`) | Perímetro Público (Limite do CEP) |
| **Identificador do Imóvel** | Número de Porta (`nº 120`) | Lote (`Lote 08`) | Limite do Meio-Fio (Entrada) |
| **Subdivisão Interna** | Apartamento / Casa 2 / Fundos | Casa / Fração / Bloco (`Casa B`, `Casa 03`) | Perímetro Privado (Intramuros) |

### Granularidade do CEP no DNE
Nas áreas urbanas consolidadas e regularizadas do DF, o CEP dos Correios desce até o nível da **via local** (o portão do lote), operando com a mesma precisão de uma rua comum:
* **Lago Norte (`SHIN QI 13`):** O CEP tronco `71535-000` cobre a quadra, enquanto os CEPs `71535-010`, `71535-020`, etc., individualizam cada `Conjunto`.
* **Park Way (`SMPW Quadra 14`):** O CEP tronco `71741-400` cobre a quadra, e os CEPs `71741-401`, `71741-402`, etc., individualizam cada `Conjunto`.

*(Nota: Em condomínios horizontais ainda em processo de regularização fundiária, os CEPs ainda são atribuídos por eixo rodoviário ou setor, comportamento análogo ao de áreas de expansão irregular em outras metrópoles brasileiras).*

---

## 3. Onde o Modelo do DF Difere das Cidades Convencionais

Mesmo com o CEP chegando à porta do terreno nas áreas regulares, quatro fatores diferenciam drasticamente o endereçamento horizontal do DF em relação ao padrão nacional:

### 3.1. A Ausência Oficial de Número de Porta (Evidência do CNEFE 2022)
Diferente do resto do Brasil, onde o identificador do imóvel na rua é um número métrico armazenado no campo numérico principal, Brasília estrutura seus identificadores como **atributos de complemento/modificador** (`Quadra`, `Conjunto`, `Lote`, `Casa`).

Os dados oficiais do **CNEFE 2022 (IBGE)** para o município de Brasília (DF) comprovam que esse padrão não é um erro de preenchimento, mas a regra estrutural do território:
* **Total de endereços cadastrados no DF:** `1.318.887`
* **Endereços com `NUM_ENDERECO = 0` (Sem numeração métrica):** `1.284.251` (**97,4% do total**)
* **Endereços com `NUM_ENDERECO <> 0`:** `34.636` (**2,6% do total**)

**Consequência nos formulários:** Como o identificador na rua chama-se `Lote` e não `Número`, os moradores preenchem sistematicamente `S/N` ou `0` no campo `Número` de sistemas cadastrais e deslocam `Lote 08` para o campo `Complemento` — replicando exatamente a lógica do CNEFE.

### 3.2. Multiplicidade de Casas por Lote (Fração Ideal)
Nas cidades tradicionais, um lote urbano padrão corresponde a uma única residência na via pública. No DF, normas urbanísticas específicas (especialmente no Park Way, Lago Sul e condomínios horizontais) permitem que grandes lotes originais (de até 20.000 m²) sejam subdivididos em **frações ideais** (geralmente de 4 a 8 casas dentro do mesmo lote).
* **Impacto:** O terreno mantém uma única entrada oficial pela via pública (`Lote 08`), funcionando internamente como um condomínio fechado. As unidades internas recebem identificadores secundários (`Casa A` a `Casa H`, ou `Casa 01` a `Casa 08`).
* **Risco de omissão:** Quando o morador preenche apenas o identificador interno (`Casa 2`) no campo `Número` e omite o `Lote` no complemento, torna-se impossível localizar o imóvel na rua, pois existem dezenas de "Casas 2" ao longo do mesmo Conjunto.

### 3.3. Uso Recorrente de CEPs "Tronco" (`...000` / `...00`)
No DF, cada quadra possui um **CEP tronco** (terminado em `000` ou `00`, como `71535-000` ou `71741-400`) que coexiste com os **CEPs específicos de cada Conjunto** (`71535-010`, `71741-401`).
* **Impacto:** Como os moradores frequentemente memorizam apenas o CEP genérico da quadra, o dado da via local (`Conjunto`) deixa de ser preenchido automaticamente pela base do DNE e passa a ser inserido manualmente pelo usuário no complemento.

---

## 4. Resumo Comparativo

| Dimensão | Cidade Convencional | Brasília / DF (Horizontal) |
| :--- | :--- | :--- |
| **Identificador na Via Pública** | Número métrico de porta (`nº 120`) | Identificador de terreno (`Lote 08`) |
| **Base Estatística (CNEFE/IBGE)** | Predomínio de `NUM_ENDERECO > 0` | **97,4%** dos registros possuem `NUM_ENDERECO = 0` |
| **Papel do "Conjunto"** | Condomínio ou bloco habitacional | Via pública local (equivalente à Rua) |
| **Unidades por Terreno** | 1 número = 1 residência (regra geral) | 1 lote = 1 a 8 casas (`Casa A`, `Casa B`) |
| **Comportamento em Cadastros** | Campo `Número` preenchido | Campo `Número` como `S/N`/`0`; `Lote` e `Casa` no `Complemento` |