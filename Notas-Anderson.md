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

