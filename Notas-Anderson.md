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

