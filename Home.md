O *Diretório CRP de Endereços Canônicos* (**DCRPec**) foi inspirado no [banco de dados oficial de endereços dos Países Baixos](https://www.kadaster.nl/-/gratis-download-bag-extract), conhecido como BAG. Nesse sistema, cada endereço é representado por uma identificação curta, chamada Nummeraanduiding, formada pelo código postal da rua e a numeração predial. No DCRPec, similarmente, adotamos o código postal brasileiro (CEP) e a numeração predial.

No DCRPec, os **CEPs** são convertidos em **CRPs**, nos quais os dois primeiros dígitos do CEP são substituídos pelo código da unidade federativa (UF), tornando a identificação mais fácil de interpretar. E, mais importante, os CRPs foram definidos no projeto [`git.AddressForAll.org/CRP`](https://git.AddressForAll.org/CRP) como uma forma de contornar a [insegurança jurídica criada pelos Correios para a publicação direta dos CEPs](https://pt.stackoverflow.com/questions/54539/cep-da-minha-cidade-onde-posso-encontrar-fonte-aberta-atualizada-e-confi%c3%a1vel/56664#56664) em plataformas abertas, como o GitHub. Dessa forma, o DCRPec pode ser publicado e distribuído de maneira totalmente aberta.

## Curiosidades sobre o CEP

Historicamente o CEP evoluiu do CEP5 (CEP de 5 dígitos) para o CEP8, grafado com o hífen seguido de mais 3 dígitos.  Essa distinção histórica deixou sua marca estatística da quantidade de CEPs disponíveis. 

Se o CEP fosse um identificador serial, ou seja, se usasse cada um dos seus dígitos, diríamos que o aproveitamento é 100%. Por exemplo se existissem 99999 variações do CEP5, 100% deles estariam sendo usados.

Como o CEP é estruturado hierarquicamente, esse percentual é muito menor, pois em algumas partes da hierarquia há mais uso e em outras menos. 

