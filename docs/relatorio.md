# Vigia Cariacica: relatório automático

_Gerado em 11/12/2026 03:30 (UTC). Dados públicos oficiais; como cada dado é obtido em [METODOLOGIA.md](METODOLOGIA.md)._

## Placar de resultados

_O que mudou de verdade em Cariacica depois de uma pergunta do Vigia. Conta só o que tem fonte oficial: dado publicado, resposta completa, licitação aberta, emergência evitada, procedimento aberto em órgão de controle, lei ou emenda aprovada, serviço que melhorou. Meta: 3 até 12/02/2027._

**Nenhum resultado ainda.** As primeiras respostas vencem entre 27/11 e 10/12/2026.

## Para onde vai o dinheiro de Cariacica (R$ milhões, despesa liquidada)

Fonte: Siconfi/Tesouro Nacional, DCA Anexo I-E.

| Área | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | % em 2025 |
|---|---|---|---|---|---|---|---|---|---|---|
| Educação | 193,0 | 211,8 | 230,4 | 248,1 | 331,2 | 414,4 | 456,8 | 570,3 | 598,1 | 36.9% |
| Urbanismo | 77,1 | 99,4 | 154,9 | 184,7 | 157,3 | 188,6 | 295,0 | 368,8 | 307,5 | 19.0% |
| Saúde | 78,0 | 84,8 | 93,6 | 111,9 | 140,4 | 157,4 | 167,6 | 209,2 | 244,1 | 15.1% |
| Administração | 60,4 | 61,5 | 73,9 | 76,4 | 73,6 | 104,7 | 125,2 | 132,5 | 161,2 | 10.0% |
| Previdência Social | 41,4 | 46,3 | 53,1 | 56,8 | 59,7 | 68,8 | 76,9 | 85,0 | 94,0 | 5.8% |
| Encargos Especiais | 15,2 | 15,5 | 15,9 | 15,1 | 40,1 | 52,9 | 71,2 | 78,3 | 90,6 | 5.6% |
| Assistência Social | 12,4 | 18,8 | 20,8 | 25,3 | 23,5 | 29,1 | 32,6 | 38,9 | 45,7 | 2.8% |
| Legislativa | 16,7 | 17,5 | 17,8 | 20,1 | 19,8 | 23,6 | 30,2 | 35,4 | 37,3 | 2.3% |
| Segurança Pública | 0,5 | 0,8 | 0,5 | 0,5 | 1,5 | 5,8 | 10,7 | 11,6 | 13,6 | 0.8% |
| Transporte | 0,6 | 0,4 | 0,6 | 0,8 | 0,5 | 4,0 | 7,3 | 8,0 | 8,0 | 0.5% |
| Cultura | 0,8 | 0,7 | 1,1 | 2,8 | 1,8 | 4,6 | 2,7 | 8,0 | 6,5 | 0.4% |
| Desporto e Lazer | 1,0 | 3,9 | 4,7 | 0,7 | 1,6 | 2,6 | 4,1 | 3,9 | 4,9 | 0.3% |

## O mapa do dinheiro: de onde vem e em que é gasto (R$ milhões pagos sobre os empenhos de cada ano)

Fonte: Portal da Transparência de Cariacica, campo "fonte de recursos" e "natureza da despesa" de cada empenho de todos os órgãos do município (Prefeitura, fundos, Câmara, IPC). Tabelas completas em `data/refinado/`; como cada código vira categoria, em `vigia/refino.py`. O último ano é parcial.

### De onde vem o dinheiro que a prefeitura gasta

| Origem | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | % em 2026 |
|---|---|---|---|---|---|---|---|
| Impostos e transferências livres (IPTU, ISS, ICMS, FPM…) | 467,6 | 610,0 | 666,9 | 772,7 | 902,7 | 962,1 | 53,0% |
| FUNDEB (educação básica) | 250,7 | 312,2 | 354,3 | 432,5 | 445,6 | 484,9 | 26,7% |
| Saúde: SUS (fundo a fundo) e convênios | 55,3 | 54,0 | 57,6 | 84,6 | 93,0 | 74,0 | 4,1% |
| Convênios e outras transferências da União e do Estado | 10,4 | 28,1 | 30,1 | 32,9 | 54,4 | 69,4 | 3,8% |
| Operações de crédito (empréstimos) | 4,6 | 45,3 | 62,4 | 64,9 | 14,7 | 49,2 | 2,7% |
| COSIP (contribuição de iluminação pública) | 41,6 | 31,2 | 41,2 | 38,3 | 37,9 | 41,7 | 2,3% |
| Educação: salário-educação, FNDE (merenda, transporte) e convênios | 24,4 | 38,3 | 31,6 | 52,8 | 53,4 | 40,3 | 2,2% |
| Royalties e compensações financeiras (petróleo, minerais) | 13,4 | 17,8 | 21,3 | 21,5 | 22,3 | 26,8 | 1,5% |
| Previdência dos servidores (RPPS) | 12,0 | 13,0 | 32,7 | 22,0 | 25,0 | 23,4 | 1,3% |
| Assistência social: FNAS e convênios | 10,8 | 11,2 | 12,6 | 18,1 | 20,7 | 20,3 | 1,1% |
| Fundos e outros recursos vinculados | 2,5 | 8,6 | 28,0 | 74,0 | 24,5 | 18,1 | 1,0% |
| Emendas Pix (transferências especiais da União) | 0,8 | 1,9 | 0,5 | 18,2 | 9,3 | 3,2 | 0,2% |
| Alienação de bens | 0,1 | 1,1 | 2,4 | 3,4 | 2,2 | 2,2 | 0,1% |
| Não classificada | 0,0 | 0,0 | 0,0 | 0,0 | 0,0 | 0,0 | 0,0% |

### Em que tipo de gasto

| Tipo de gasto | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | % em 2026 |
|---|---|---|---|---|---|---|---|
| Custeio (serviços, materiais, contratos) | 385,7 | 485,6 | 525,8 | 682,1 | 703,7 | 761,0 | 41,9% |
| Pessoal e encargos | 381,3 | 461,3 | 523,5 | 605,7 | 677,7 | 675,8 | 37,2% |
| Investimentos (obras e equipamentos) | 96,8 | 184,9 | 234,9 | 285,9 | 252,1 | 313,2 | 17,2% |
| Amortização da dívida | 20,7 | 19,3 | 28,7 | 34,3 | 40,4 | 36,4 | 2,0% |
| Juros da dívida | 9,8 | 21,5 | 28,5 | 27,1 | 31,7 | 29,4 | 1,6% |
| Inversões financeiras | 0,0 | 0,0 | 0,0 | 1,1 | 0,0 | 0,0 | 0,0% |

### Quem recebe

| Quem recebeu | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | % em 2026 |
|---|---|---|---|---|---|---|---|
| Empresa | 348,3 | 471,8 | 567,8 | 742,0 | 699,5 | 818,3 | 45,1% |
| Servidores ativos e aposentados (folha, encargos, previdência) | 381,3 | 461,3 | 525,8 | 616,1 | 684,3 | 683,2 | 37,6% |
| Órgão público, consórcio público ou previdência | 57,4 | 76,8 | 53,5 | 49,1 | 107,0 | 116,9 | 6,4% |
| Entidade sem fins lucrativos | 52,6 | 63,5 | 64,3 | 80,8 | 84,8 | 87,1 | 4,8% |
| Dívida (bancos e credores) | 30,5 | 40,8 | 57,2 | 61,4 | 72,2 | 65,8 | 3,6% |
| Consórcio de empresas | 0,0 | 30,2 | 52,4 | 63,7 | 33,3 | 22,4 | 1,2% |
| Concessionária (energia, água, telefonia, correios) | 19,2 | 19,4 | 13,9 | 16,9 | 19,2 | 17,7 | 1,0% |
| Pessoa física | 5,0 | 8,8 | 6,6 | 6,2 | 5,4 | 4,5 | 0,2% |

### Gasto por morador

População: a declarada ao Tesouro em cada ano (IBGE). Preços de 2025 pelo IPCA médio de cada ano (IBGE, `data/ibge/ipca.csv`).

| Ano | Pago (R$ mi) | Moradores | Por morador (R$) | Por morador, a preços de 2025 (R$) |
|---|---|---|---|---|
| 2021 | 894,2 | 383.917 | 2.329 | 2.918 |
| 2022 | 1.172,6 | 386.495 | 3.034 | 3.478 |
| 2023 | 1.341,4 | 386.495 | 3.471 | 3.804 |
| 2024 | 1.636,1 | 375.500 | 4.357 | 4.576 |
| 2025 | 1.705,7 | 375.500 | 4.542 | 4.542 |
| 2026 | 1.815,7 | 376.200 | 4.826 | 4.634 |

## Arrecadação de 2026 x previsão do orçamento (R$ milhões)

Fonte: TCE-ES, receita e despesa mensal dos municípios (dados enviados pela prefeitura), até outubro. "Todas as fontes" sem as receitas intraorçamentárias. Projeção = arrecadado até o mês × (total do ano anterior ÷ arrecadado no mesmo período do ano anterior). É uma estimativa, não um dado oficial.

| | Impostos e transferências (fonte livre) | Todas as fontes |
|---|---|---|
| Arrecadado jan–out/2026 | 867,1 | 1.807,8 |
| Mesmo período de 2025 | 716,2 | 1.471,1 |
| Variação | +21,1% | +22,9% |
| Previsão da LOA 2026 | 936,6 | 2.089,0 |
| Projeção do ano no ritmo do anterior | 1.058,3 | 2.221,1 |
| Distância projetada da previsão | 121,6 | 132,1 |
| Aumento líquido da dotação (créditos adicionais menos cancelamentos) | 57,2 | 294,6 |

_Receita conferida com o RREO do Tesouro até o 5º bimestre: TCE-ES R$ 1.807,8 mi, RREO R$ 1.807,8 mi._

_Aumento da dotação conferido com o RREO (Anexo 01) do Tesouro no mesmo bimestre._

**Pergunta:** se a arrecadação passa da previsão, quais prioridades a prefeitura deu ao dinheiro extra nos créditos adicionais?

## Complementação da União ao Fundeb (VAAT e VAAR)

O VAAT ajuda redes com pouco dinheiro por aluno. O VAAR é pago só a quem cumpre condições de gestão e resultado. Fonte: [Tesouro Nacional, transferências mensais](https://www.tesourotransparente.gov.br/ckan/dataset/af4e7c47-2132-4d9a-bd7c-34e28a210b03) (`data/tesouro/transferencias.csv`).

| Ano (até o mês) | VAAT (R$ mi) | VAAR (R$ mi) | Meses com VAAR |
|---|---|---|---|
| 2021 (até 12) | 14,8 | 0,0 | 0 |
| 2022 (até 12) | 31,2 | 0,0 | 0 |
| 2023 (até 12) | 37,0 | 0,0 | 0 |
| 2024 (até 12) | 22,3 | 7,6 | 8 |
| 2025 (até 12) | 33,2 | 1,6 | 2 |
| 2026 (até 09) | 62,0 | 0,0 | 0 |

O arquivo do Tesouro destes meses veio sem nenhuma linha de complementação, então o total do ano fica abaixo do real: 01/2024, 02/2024, 08/2024, 09/2024, 10/2024. Para o ano fechado, vale também a receita registrada pela prefeitura (`data/transparencia/receitas_AAAA.csv`).

**Pergunta:** Cariacica não recebeu VAAR em 2026 até o mês 09, e já recebeu em anos anteriores. Qual condição da Lei 14.113/2020, art. 14, não foi cumprida, e o que a prefeitura está fazendo para voltar a receber?

## Emendas parlamentares "Pix" para Cariacica

Fonte: Transferegov (transferências especiais, que caem direto no caixa da prefeitura). Plano "impedido" (com impedimento técnico registrado) não entra no valor. Lista completa, com parlamentar, área, situação, executores, metas e relatórios de gestão, em `data/transferegov/`.

| Ano | Planos de ação | Valor (R$ mi, sem os impedidos) | Impedidos |
|---|---|---|---|
| 2021 | 2 | 2,2 | 0 |
| 2022 | 5 | 3,4 | 0 |
| 2023 | 2 | 1,5 | 0 |
| 2024 | 5 | 24,0 | 0 |
| 2025 | 2 | 0,7 | 0 |
| 2026 | 3 | 2,2 | 1 |

## Dívida: empréstimos e quanto custam

Fontes: SADIPEM (Tesouro Nacional, pedidos de empréstimo), RGF Anexo 2 (Siconfi) e pagamentos do portal (elementos 329021 juros e 469071 principal).

### Empréstimos contratados desde 2017: R$ 371,1 mi

| Pedido | Protocolo | Credor | Valor (R$ mi) | Finalidade registrada | Situação |
|---|---|---|---:|---|---|
| PVL02.000845/2018-12 | 2018-05-24 | Caixa Econômica Federal | 70,0 | Infraestrutura | Deferido |
| PVL02.001214/2018-11 | 2018-06-19 | Caixa Econômica Federal | 15,6 | PMAT | Deferido |
| PVL02.001200/2019-88 | 2019-09-20 | Caixa Econômica Federal | 40,0 | Infraestrutura | Encaminhado à PGFN com manifestação técnica favorável |
| PVL02.001213/2021-71 | 2021-12-06 | Caixa Econômica Federal | 80,0 | Infraestrutura | Encaminhado à PGFN com manifestação técnica favorável |
| PVL02.000511/2023-14 | 2023-04-27 | Caixa Econômica Federal | 100,0 | Infraestrutura | Encaminhado à PGFN com manifestação técnica favorável |
| PVL02.000060/2025-79 | 2025-04-25 | Caixa Econômica Federal | 44,3 | Novo PAC | Encaminhado à PGFN com manifestação técnica favorável |
| PVL02.000080/2025-40 | 2025-04-25 | Caixa Econômica Federal | 21,2 | Novo PAC | Encaminhado à PGFN com manifestação técnica favorável |

### Juros e amortização pagos (portal da prefeitura)

| Ano | Juros | Principal | Total (R$ mi) |
|---|---:|---:|---:|
| 2019 | 5,6 | 3,1 | 8,7 |
| 2020 | 4,5 | 2,4 | 6,9 |
| 2021 | 9,8 | 20,7 | 30,5 |
| 2022 | 21,5 | 19,3 | 40,8 |
| 2023 | 28,5 | 28,7 | 57,2 |
| 2024 | 27,1 | 34,3 | 61,4 |
| 2025 | 31,7 | 40,4 | 72,2 |
| 2026 | 29,4 | 36,4 | 65,8 |

### Dívida no fim de cada ano (RGF, 3º quadrimestre)

Dívida líquida negativa quer dizer que o caixa é maior que a dívida. O limite legal é 120% da RCL (Resolução do Senado 40/2001).

| Ano | Dívida consolidada (R$ mi) | % da RCL | Dívida líquida (R$ mi) | Precatórios fora da dívida (R$ mi) |
|---|---:|---:|---:|---:|
| 2017 | 55,5 | - | - | 24,5 |
| 2018 | 80,8 | - | -35,1 | 31,4 |
| 2019 | 118,1 | - | 2,7 | 27,3 |
| 2020 | 166,4 | 21,6% | -2,5 | 15,2 |
| 2021 | 175,8 | 19,9% | -13,2 | 13,5 |
| 2022 | 197,4 | 18,3% | -24,6 | 3,2 |
| 2023 | 223,7 | 18,6% | -8,7 | 6,2 |
| 2024 | 234,3 | 16,2% | -15,1 | 3,8 |
| 2025 | 195,6 | 12,3% | -75,5 | 6,7 |

## Quem trabalha na prefeitura (folha, só números)

Fonte: Portal da Transparência de Cariacica, consultas de pessoal. Nenhum nome é guardado: a folha nominal é somada por vínculo na hora da coleta (valor_v = vencimentos e vantagens, valor_d = descontos, como a prefeitura marca o tipo da rubrica). **Em conferência:** o número de contratos temporários varia muito de um mês para outro e a soma das matrículas fica 2% a 5% abaixo da consulta por cargo; não publicar antes de entender o porquê.

### Por vínculo (11/2026): 8.860 matrículas

| Vínculo | Matrículas | % | Admitidos há mais de 2 anos |
|---|---:|---:|---:|
| Estatutário | 4.441 | 50,1% | 3.572 |
| Contrato Temporário | 2.944 | 33,2% | 349 |
| Comissionado | 1.027 | 11,6% | 600 |
| CLT | 386 | 4,4% | 337 |
| Estagiario | 31 | 0,3% | 4 |
| Agente Honorifico | 23 | 0,3% | 19 |
| Residente | 7 | 0,1% | 1 |
| Bolsista | 1 | 0,0% | 1 |

### Total da folha por ano (soma dos meses publicados)

| Ano | Folha (R$ mi) | Meses |
|---|---:|---:|
| 2019 | 174,3 | 12 |
| 2020 | 181,2 | 12 |
| 2021 | 209,5 | 12 |
| 2022 | 295,0 | 12 |
| 2023 | 303,1 | 12 |
| 2024 | 327,0 | 12 |
| 2025 | 357,8 | 12 |
| 2026 | 363,9 | 11 |

## Previdência dos servidores: nota no ISP 2025

Fonte: Ministério da Previdência, Indicador de Situação Previdenciária (A é a melhor nota, C a pior).

| Cidade | Nota geral | Gestão e transparência | Finanças e liquidez | Atuária |
|---|---|---|---|---|
| Cariacica | B | A | C | A |
| Fundão | B | B | A | B |
| Guarapari | C | B | C | B |
| Serra | C | B | C | A |
| Viana | C | B | B | B |
| Vila Velha | B | A | A | B |
| Vitória | B | A | B | A |

## Pendências no CAUC (2026-12-10)

Fonte: Tesouro Nacional, CAUC (situação para receber transferências voluntárias da União). "!" no relatório do Tesouro = sem comprovação válida naquele dia; o nome de cada código está nos metadados do Tesouro.

| Cidade | Exigências sem comprovação válida |
|---|---|
| Cariacica | nenhuma |
| Fundão | 3.2.3 |
| Guarapari | 3.2.3 |
| Serra | 3.2.3 |
| Viana | nenhuma |
| Vila Velha | nenhuma |
| Vitória | 3.2.3 |

## O que o Estado repassa a Cariacica

Fonte: Portal da Transparência do Governo do ES (dados.es.gov.br): transferências constitucionais e pagamentos de convênios. O ano corrente é parcial.

| Ano | ICMS (R$ mi) | IPVA (R$ mi) | Convênios pagos à prefeitura (R$ mi) |
|---|---:|---:|---:|
| 2019 | 166,1 | 21,0 | 0,0 |
| 2020 | 177,6 | 22,5 | 0,4 |
| 2021 | 247,5 | 23,6 | 35,7 |
| 2022 | 328,1 | 36,1 | 17,1 |
| 2023 | 322,1 | 42,1 | 0,7 |
| 2024 | 369,6 | 47,1 | 69,3 |
| 2025 | 468,6 | 53,9 | 64,0 |
| 2026 | 503,2 | 57,4 | 57,6 |

## Licitações da prefeitura (portal, desde 2019)

Fonte: Portal da Transparência de Cariacica, `licitacoes/csv` (dispensas e inexigibilidades contam só as que aparecem nesse arquivo). Deserta e fracassada mostram onde ninguém quis ou ninguém serviu. O desconto do homologado sobre o estimado (coluna desconto_homologado de `resumo()`) ainda não confere com os processos e fica fora da tabela até ser validado.

| Ano | Processos | Dispensas e inexigibilidades | Adesões a ata | Desertas | Fracassadas | Revogadas ou anuladas |
|---|---:|---:|---:|---:|---:|---:|
| 2019 | 341 | 0 | 84 | 1 | 3 | 3 |
| 2020 | 310 | 0 | 91 | 3 | 3 | 15 |
| 2021 | 394 | 0 | 174 | 7 | 14 | 14 |
| 2022 | 301 | 0 | 115 | 3 | 13 | 7 |
| 2023 | 255 | 3 | 56 | 1 | 2 | 8 |
| 2024 | 90 | 0 | 29 | 1 | 0 | 5 |
| 2025 | 215 | 1 | 73 | 0 | 5 | 4 |
| 2026 | 144 | 1 | 49 | 1 | 6 | 0 |

## Fila de espera de consultas e exames especializados

_Somas do Vigia sobre a planilha mensal da Secretaria de Saúde ([página oficial](https://cariacica.es.gov.br/pagina/ler/951/semus-fila-de-espera-para-agendamento-de-consultas-e-exames)). Espera = há quanto tempo espera quem ainda está na fila, no último dia do mês. Um pedido não é uma pessoa: a mesma pessoa pode esperar mais de um procedimento. Idade calculada pela data de nascimento (a coluna de idade da planilha não confere). A planilha oficial traz nome e data de nascimento dos pacientes; o Vigia não guarda nada disso e pediu à prefeitura que publique sem esses dados. O agendamento das especialidades é feito pela Secretaria de Estado da Saúde._

| Mês | Pedidos | Pessoas | Metade espera mais de | Mais de 1 ano | Crianças (até 12) | Idosos (60+) | Neurologia pediátrica (pedidos / mediana) |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-05 | 30.329 | 25.471 | 272 dias | 11.862 | 6.676 | 10.975 | 4.769 / 445 dias |
| 2026-06 | 33.669 | 27.753 | 267 dias | 12.553 | 7.152 | 12.265 | 4.915 / 463 dias |
| 2026-07 | 37.964 | 30.533 | 248 dias | 13.890 | 7.899 | 13.790 | 5.046 / 485 dias |
| 2026-08 | 36.591 | 30.221 | 285 dias | 15.102 | 7.316 | 13.524 | 4.849 / 509 dias |
| 2026-09 | 40.829 | — | 236 dias | 15.349 | — | — | 5.063 / 497 dias |
| 2026-10 | 42.679 | 33.759 | 238 dias | 16.218 | 8.156 | 16.117 | 5.173 / 512 dias |

**Crescimento de 2026-05 a 2026-10:** 30.329 → 42.679 pedidos (+40,7%). Parte disso é procedimento novo na lista; contando só os 78 procedimentos que aparecem em todos os meses: 29.693 → 39.912 (+34,4%).

_Qualidade do dado oficial: em 2026-10, a coluna "Idade do paciente" bate com a data de nascimento em 100% das linhas._

**As 10 maiores filas em 2026-10**

| Procedimento | Pedidos | Metade espera mais de | Mais de 1 ano |
|---|---:|---:|---:|
| CONSULTA EM NEUROLOGIA PEDIATRIA | 5.173 | 512 dias | 3.396 |
| ENDOSCOPIA DIGESTIVA ALTA ADULTO | 2.222 | 85 dias | 0 |
| CONSULTA EM NEUROLOGIA ADULTO | 2.004 | 1.336 dias | 1.917 |
| CONSULTA EM OTORRINOLARINGOLOGIA ADULTO | 1.689 | 209 dias | 605 |
| CONSULTA EM CARDIOLOGIA ADULTO | 1.665 | 246 dias | 476 |
| CONSULTA EM OFTALMOLOGIA RETINA | 1.423 | 638 dias | 1.021 |
| CONSULTA EM ENDOCRINOLOGIA ADULTO | 1.406 | 449 dias | 888 |
| CONSULTA EM PSIQUIATRIA ADULTO | 1.323 | 239 dias | 388 |
| CONSULTA EM OTORRINOLARINGOLOGIA AUDIOLOGIA | 1.313 | 439 dias | 760 |
| GRUPO RESSONANCIA MAGNETICA | 1.295 | 67 dias | 0 |

## Quem mais recebe dinheiro da prefeitura (R$ milhões pagos, 2021–2026)

Fonte: Portal da Transparência de Cariacica (pagamentos por empenho). Exclui folha de pagamento, previdência, tributos e outros órgãos públicos. Total pago a empresas e pessoas no período: R$ 4.460,9 mi; os 25 abaixo somam 55%.

| Fornecedor | CNPJ/CPF | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
|---|---|---|---|---|---|---|---|---|
| FORTE AMBIENTAL EIRELI | 27.320.787/0001-25 | 39,8 | 46,0 | 45,7 | 59,8 | 74,5 | 79,8 | 345,6 |
| HIMALAIA CONSTRUTORA LTDA | 00.471.823/0001-03 | 20,0 | 22,7 | 38,8 | 46,9 | 71,1 | 89,1 | 288,5 |
| GLOBO PRESTACAO DE SERVICOS DE LIMPEZA LTDA | 08.583.394/0001-60 | 21,5 | 24,1 | 34,3 | 34,2 | 37,0 | 21,0 | 172,2 |
| IDEAL ENGENHARIA LTDA | 06.021.395/0001-95 | 0,0 | 1,9 | 1,2 | 28,4 | 40,4 | 68,0 | 139,9 |
| INSTITUTO ESPERANCA | 10.779.749/0001-32 | 0,0 | 21,6 | 33,3 | 45,2 | 37,9 | 0,0 | 138,0 |
| LIMPSERVICE SERVIÇOS LTDA - EPP | 05.361.150/0001-44 | 18,3 | 18,6 | 22,1 | 20,3 | 28,2 | 27,2 | 134,6 |
| EDP ESPIRITO SANTO DISTRIBUICAO DE ENERGIA S.A. | 28.152.650/0001-71 | 18,8 | 18,3 | 12,5 | 16,4 | 18,8 | 17,5 | 102,2 |
| CONSORCIO S3 ILUMINACAO | 43.663.727/0001-61 | 0,0 | 16,9 | 18,2 | 19,0 | 20,8 | 19,4 | 94,2 |
| MAPA CONSTRUTORA E SERVICOS EIRELI | 08.362.784/0001-00 | 13,2 | 17,7 | 13,8 | 19,7 | 14,0 | 15,0 | 93,3 |
| COMPROCARD LTDA | 06.175.892/0001-48 | 0,0 | 0,0 | 17,3 | 24,7 | 23,3 | 23,7 | 89,0 |
| URGON CONSTRUTORA LTDA EPP | 14.292.067/0001-51 | 9,9 | 34,0 | 24,5 | 6,3 | 0,0 | 0,0 | 74,8 |
| C. S. COSTA COMERCIO E SERVICOS AMBIENTAIS LTDA | 06.178.268/0001-02 | 9,5 | 13,0 | 14,0 | 16,1 | 13,1 | 8,2 | 73,8 |
| AGENCIA ADVENTISTA DE DESENVOLVIMENTO E RECURSOS ASSISTENCIAIS SUDESTE BRASILEIRA | 16.524.054/0007-81 | 8,3 | 8,8 | 9,3 | 10,9 | 14,1 | 17,1 | 68,4 |
| MARCA CONSTRUTORA E SERVICOS LTDA | 35.971.738/0001-80 | 9,4 | 8,6 | 8,1 | 11,3 | 12,6 | 12,6 | 62,7 |
| ENGEVIL ENGENHARIA LTDA | 05.764.427/0001-80 | 0,3 | 3,2 | 14,0 | 19,9 | 15,3 | 9,6 | 62,4 |
| ANDARES CONSTRUCAO CIVIL EIRELI EPP | 31.500.069/0001-08 | 0,0 | 9,6 | 16,2 | 17,6 | 12,1 | 5,9 | 61,4 |
| CINCO ESTRELAS CONSTRUTORA E INCORPORADORA EIRELI | 30.686.869/0001-00 | 3,8 | 3,3 | 0,1 | 0,0 | 3,0 | 51,1 | 61,3 |
| PLUXEE BENEFICIOS BRASIL S.A. | 69.034.668/0001-56 | 0,0 | 0,0 | 11,6 | 16,4 | 15,6 | 15,5 | 59,1 |
| DUTO ENGENHARIA EIRELI | 27.557.792/0001-56 | 8,2 | 9,6 | 8,2 | 13,3 | 13,6 | 5,0 | 57,8 |
| CONSORCIO CINCO-SERPENGE | 51.199.890/0001-43 | 0,0 | 0,0 | 2,2 | 42,3 | 9,6 | 0,0 | 54,1 |
| IGIS - INSTITUTO DA GESTÃO DE INOVAÇÃO DA SAUDE - FILIAL | 07.156.945/0003-08 | 34,2 | 14,0 | 0,0 | 0,0 | 0,0 | 0,0 | 48,3 |
| SOLUCOES SERVICOS TERCEIRIZADOS LTDA | 09.445.502/0001-09 | 0,0 | 0,0 | 18,0 | 20,6 | 9,2 | 0,2 | 48,0 |
| SUPRISERVICE INFORMATICA LTDA | 03.607.073/0001-34 | 1,5 | 12,3 | 6,7 | 6,9 | 7,2 | 13,4 | 47,9 |
| LE CARD ADMINISTRADORA DE CARTOES LTDA | 19.207.352/0001-40 | 0,0 | 0,0 | 3,8 | 9,5 | 12,6 | 20,9 | 46,8 |
| SERDEL SERVICOS E CONSERVACAO LTDA | 27.436.815/0001-74 | 13,6 | 17,9 | 5,5 | 1,0 | 0,3 | 7,8 | 46,1 |

## Contratos emergenciais (sem licitação)

Fonte: Portal da Transparência de Cariacica. Emergência deve ser exceção e por prazo curto.

| Ano | Contratos emergenciais | Valor (R$ mi) |
|---|---|---|
| 2020 | 2 | 0,7 |
| 2021 | 6 | 4,6 |
| 2022 | 2 | 49,6 |
| 2023 | 7 | 45,4 |
| 2024 | 8 | 51,9 |
| 2025 | 13 | 77,7 |
| 2026 | 15 | 129,0 |

## Gasto por habitante na Grande Vitória (2025)

Fonte: Siconfi/Tesouro Nacional, DCA Anexo I-E.

| Cidade | Despesa liquidada | Habitantes | Por habitante |
|---|---|---|---|
| Vitória | R$ 3.303.986.871,85 | 343.378 | R$ 9.622,01 |
| Fundão | R$ 123.852.032,87 | 18.898 | R$ 6.553,71 |
| Viana | R$ 506.101.050,22 | 79.043 | R$ 6.402,86 |
| Guarapari | R$ 649.985.302,64 | 136.311 | R$ 4.768,40 |
| Serra | R$ 2.645.010.755,49 | 579.720 | R$ 4.562,57 |
| Vila Velha | R$ 2.207.215.624,92 | 506.779 | R$ 4.355,38 |
| Cariacica | R$ 1.619.123.621,02 | 376.200 | R$ 4.303,89 |

## Quem mais recebe contratos (2023-07-12 a 2026-12-08)

Fonte: PNCP. Total no período: R$ 1.523.217.400,74 em 283 contratos.

| Fornecedor | CNPJ/CPF | Contratos | Valor | % do total |
|---|---|---|---|---|
| FORTE AMBIENTAL LTDA | 27320787000125 | 3 | R$ 333.568.209,98 | 21.9% |
| CONSORCIO VALE DO MOXUARA | 69992756000160 | 1 | R$ 161.308.707,84 | 10.6% |
| CONSÓRCIO PÚBLICO DA REGIÃO POLINORTE – CIM POLINORTE | 02618132000107 | 5 | R$ 155.882.880,35 | 10.2% |
| HIMALAIA REFRIGERACAO E CONSERVACAO EIRELI | 00471823000103 | 4 | R$ 68.247.613,30 | 4.5% |
| CINCO ESTRELAS CONTRUTORA E INCORPORADORA EIRELI EPP | 30686869000100 | 1 | R$ 67.342.611,70 | 4.4% |
| HOSPITAL E MATERNIDADE SAO SEBASTIAO - SANTA CASA DE MISERICORDIA DE SALTO GRANDE | 56690662000195 | 1 | R$ 54.334.515,72 | 3.6% |
| ANDARES CONSTRUÇÃO CIVIL LTDA | 31500069000108 | 5 | R$ 51.976.858,65 | 3.4% |
| DUTO ENGENHARIA LTDA | 27557792000156 | 1 | R$ 49.246.988,35 | 3.2% |
| SANTA CASA DE MISERICORDIA DE CHAVANTES | 73027690000146 | 1 | R$ 46.125.296,64 | 3.0% |
| INSTITUTO ESPERANCA | 10779749000132 | 1 | R$ 44.392.131,72 | 2.9% |
| LUMEN SERVICE LTDA | 35440708000148 | 1 | R$ 42.250.488,00 | 2.8% |
| CONECTAR SOLUCOES EDUCACIONAIS LTDA | 24847132000111 | 2 | R$ 31.373.287,10 | 2.1% |
| SUPRISERVICE INFORMATICA LTDA-EPP | 03607073000134 | 9 | R$ 26.073.159,62 | 1.7% |
| ENGEVIL ENGENHARIA LTDA | 05764427000180 | 4 | R$ 25.457.021,08 | 1.7% |
| SINDICATO DAS EMPRESA DE TRANSPORTE METROPOLITANO DA GRANDE VITORIA - GVBUS | 08179496000114 | 2 | R$ 22.500.000,00 | 1.5% |
| MONJARDIM CONSTRUCOES LTDA | 28172476000129 | 4 | R$ 18.207.199,01 | 1.2% |
| CONSORCIO MONJARDIM - EXATA | 69128002000167 | 1 | R$ 17.373.311,50 | 1.1% |
| C. S. COSTA - ME | 06178268000102 | 4 | R$ 17.364.181,91 | 1.1% |
| VIX PRIME PRODUCOES E SERVICOS EIRELI | 13160524000191 | 2 | R$ 17.236.242,86 | 1.1% |
| SERDEL SERVIÇOS E CONSERVAÇÃO LTDA | 27436815000174 | 3 | R$ 16.803.018,48 | 1.1% |

## Perguntas feitas pela Lei de Acesso

Cada pedido protocolado pelo Vigia e o prazo da resposta: 20 dias na Lei de Acesso, prorrogáveis por mais 10, e 30 dias na Ouvidoria. A lista completa, com protocolo e órgão, está em `data/pedidos/pedidos.csv`.

**Respondidas: 5 de 62 (8%).** No prazo: 3. Vencidas sem resposta: 54.

### Vencidas sem resposta (cabe reclamação ou recurso)

| Prazo | Pedido | Protocolo | Assunto | Dias de atraso |
|---|---|---|---|---|
| 27/11/2026 | Pedido 1 | 008832.2026-93 | Servidores, para cruzar com sócios de fornecedores | 14 |
| 27/11/2026 | Pedido 3 | 008835.2026-12 | Caronas em atas de consórcios (R$ 167 mi) | 14 |
| 27/11/2026 | Pedido 6-B | 008836.2026-82 | PA do Trevo: contratos, metas e indicadores | 14 |
| 27/11/2026 | Pedido 7 | 008833.2026-66 | Emergências prorrogadas, Serdel e limpeza | 14 |
| 27/11/2026 | Pedido 7-B | 008837.2026-55 | Limpeza das escolas (Lumen) e licitações regulares | 14 |
| 27/11/2026 | Pedido 8 | 008839.2026-98 | Indicações dos vereadores e o que foi feito | 14 |
| 27/11/2026 | Pedido 9 | 008830.2026-50 | Tapa-buraco: onde foram os R$ 28,6 mi pagos em 2026 | 14 |
| 27/11/2026 | Pedido 10 | 008834.2026-39 | Obras marcadas como paradas | 14 |
| 27/11/2026 | Pedido 11 | 008838.2026-28 | Mapa do asfalto | 14 |
| 27/11/2026 | Pedido 12 | 008831.2026-23 | Merenda comprada pelo CIM Polinorte | 14 |
| 27/11/2026 | Pedido 13 | 008840.2026-71 | Himalaia: contratos, medições e preços | 14 |
| 27/11/2026 | C1 | 008842.2026-17 | Dívida ativa: o que foi cobrado e o que foi perdoado | 14 |
| 27/11/2026 | C2 | 008843.2026-87 | Cadastro de imóveis e IPTU | 14 |
| 27/11/2026 | C4 | 008841.2026-44 | Convênios parados no caixa | 14 |
| 30/11/2026 | Pedido 30 | 008907.2026-08 | Gasto com saúde por morador e espera no PA do Trevo | 11 |
| 30/11/2026 | Pedido 14 | 008919.2026-72 | Créditos extras e excesso de arrecadação (PLE 56 e 57) | 11 |
| 30/11/2026 | Pedido 15 | 008930.2026-66 | Tapa-buraco: medições com endereço e o 4º aditivo | 11 |
| 30/11/2026 | Pedido 16 | 008920.2026-45 | Eventos da Mais Estrutura | 11 |
| 30/11/2026 | Pedido 17 | 008921.2026-18 | Publicidade da Artcom | 11 |
| 30/11/2026 | Pedido 18 | 008923.2026-61 | Encostas e chuva: plano de redução de risco e alerta por SMS | 11 |
| 30/11/2026 | Pedido 19 | 008924.2026-34 | VAAR do Fundeb: condições, habilitação e plano para 2027 | 11 |
| 30/11/2026 | Pedido 20 | 008925.2026-07 | Mortalidade infantil e pré-natal por UBS | 11 |
| 30/11/2026 | Pedido 21 | 008926.2026-77 | Sífilis em gestantes e bebês | 11 |
| 30/11/2026 | Pedido 22 | 008929.2026-93 | Esgoto: cumprimento da sentença federal de 2021 | 11 |
| 30/11/2026 | Pedido 23 | 008932.2026-12 | Plano Municipal de Segurança e atas do Conselho | 11 |
| 30/11/2026 | Pedido 24 | 008933.2026-82 | Aterro sanitário: contrato que vence em 10/12, substituto e pesagens | 11 |
| 30/11/2026 | Pedido 25 | 008934.2026-55 | Material impresso da Educação (Conectar) | 11 |
| 30/11/2026 | Pedido 26 | 008935.2026-28 | Fila da creche e da pré-escola por CMEI | 11 |
| 30/11/2026 | Pedido 27 | 008936.2026-98 | Saúde da Família: equipes, cobertura e expansão | 11 |
| 30/11/2026 | Pedido 28 | 008937.2026-71 | Receita de impostos de 2026: previsão de R$ 348 mi para R$ 599 mi | 11 |
| 30/11/2026 | C3 | 2026111046 | PPP do esgoto: cobertura, obras e imóveis sem ligação por bairro | 11 |
| 30/11/2026 | Pedido 29 | 2026111048 | Homicídios de 2019 a 2025 por bairro, dia e horário, sem nenhum nome | 11 |
| 30/11/2026 | Pedido 31 | 008943.2026-06 | Limpeza das ruas: contrato da Forte Ambiental acaba em 02/12 sem licitação nova | 11 |
| 30/11/2026 | Pedido 32 | 008944.2026-76 | Emergências que o Plano de Contratações 2026 previa licitar | 11 |
| 30/11/2026 | Pedido 33 | 008945.2026-49 | Material da Moderna em 2024: R$ 38,5 mi pagos, contrato publicado de R$ 16,0 mi | 11 |
| 30/11/2026 | Pedido 35 | 008947.2026-92 | Iluminação LED: contrato de R$ 107 mi que vence em 21/03/2027 | 11 |
| 30/11/2026 | Pedido 37 | 008949.2026-38 | Fila de consultas especializadas e exames, por posto | 11 |
| 30/11/2026 | Pedido 38 | 008950.2026-11 | Alfabetização por escola, 2023 a 2025, e metas | 11 |
| 02/12/2026 | Pedido 39 | 009023.2026-77 | Contratos que chegam ao prazo máximo até março de 2027 | 9 |
| 02/12/2026 | Pedido 41 | 009025.2026-23 | Anexos do orçamento de 2027 e origem das transferências de capital | 9 |
| 02/12/2026 | Pedido 43 | 009037.2026-87 | Quatro licitações paradas enquanto as emergências continuam (pregões 5/2026, 21/2026, 39/2025 e 52/2026) | 9 |
| 02/12/2026 | Pedido 44 | 009038.2026-60 | Cronograma e andamento das obras dos convênios com o Estado (Sedurb) | 9 |
| 02/12/2026 | Pedido 42 | 009040.2026-06 | PA do Trevo: como a entidade da emergência 184/2026 foi escolhida e por que os chamamentos 2/2025 e 2/2026 pararam | 9 |
| 02/12/2026 | Pedido 45 | 009044.2026-92 | Cargos comissionados e temporários: leis, atribuições, quantidades e concurso | 9 |
| 02/12/2026 | Pedido 46 | 009045.2026-65 | PA do Trevo 2022-2023: contrato 85/2022 chamado de emergencial, aditivos e indenização de R$ 2,64 mi | 9 |
| 02/12/2026 | Pedido 47 | 009046.2026-38 | Conselho de Transparência sem reunião desde 2019 e relatório anual da Ouvidoria | 9 |
| 02/12/2026 | Pedido 48 | 009048.2026-81 | Seis concorrências presenciais: motivação, atas, gravações, participantes e propostas | 9 |
| 02/12/2026 | Câmara | 2026111226344 | Custo de cada gabinete de vereador | 9 |
| 02/12/2026 | Câmara | 2026111252305 | Obra da sede nova da Câmara (R$ 13,7 mi) | 9 |
| 02/12/2026 | Câmara | 2026111273015 | Presença e voto de cada vereador | 9 |
| 07/12/2026 | Pedido 49 | 009198.2026-08 | Saúde da Família: equipes incompletas, ACS e custo por equipe | 4 |
| 07/12/2026 | Pedido 50 | 009199.2026-78 | Gestante e recém-nascido: captação precoce, teste de sífilis no 1º e 3º trimestre, visita ao RN, metas da PAS 2026 e estoque de penicilina | 4 |
| 07/12/2026 | Pedido 51 | 2026111966 | Penicilina benzatina e testes rápidos de sífilis e HIV entregues a Cariacica, por mês, de 2023 a 2026 | 4 |
| 07/12/2026 | Pedido 52 | 2026111965 | UTI neonatal (infecção, leitos e vagas), plano estadual da sífilis congênita e mortalidade infantil de Cariacica | 4 |

### Vencem nos próximos 7 dias

| Prazo | Pedido | Protocolo | Assunto |
|---|---|---|---|
| 14/12/2026 | Aviso fila | 009043.2026-22 | Planilha da fila de espera expõe nome e data de nascimento de pacientes: publicar sem esses dados |
| 14/12/2026 | Pedido 59 | 009367.2026-04 | Viaduto de Alto Lage (contrato 123/2025): medições, projetos, reajuste, convênio e pagamentos |
| 14/12/2026 | Pedido 60 | 009368.2026-74 | Empréstimos da Caixa: contratos, liberações, cronograma da dívida, leis e obras pagas |

## Alertas (perguntas que merecem resposta)

Um alerta não é acusação: é um padrão que pede explicação. Confira sempre a fonte.

| regra | nome_regra | gravidade | quantidade |
|---|---|---|---|
| R03 | Aditivos de valor acima (ou perto) do limite legal | baixa | 14 |
| R03 | Aditivos de valor acima (ou perto) do limite legal | media | 13 |
| R04 | Possível fracionamento: várias dispensas para o mesmo fornecedor | media | 1 |
| R05 | Possível fracionamento: dispensas com objeto parecido | media | 6 |
| R06 | Emergência que se repete | alta | 2 |
| R07 | Adesão a ata de outro órgão ('carona') com agravantes | baixa | 36 |
| R07 | Adesão a ata de outro órgão ('carona') com agravantes | media | 1 |
| R08 | Licitação com desconto quase zero | baixa | 3 |
| R08 | Licitação com desconto quase zero | media | 10 |
| R09 | Empresa aberta pouco antes de contratar | baixa | 2 |
| R09 | Empresa aberta pouco antes de contratar | media | 7 |
| R10 | Capital social muito pequeno para o tamanho do contrato | media | 11 |
| R12 | CNPJ com situação irregular na Receita | baixa | 3 |
| R15 | Empresas diferentes com sócio em comum | baixa | 7 |
| R16 | Empresas diferentes com mesmo telefone, e-mail ou endereço | baixa | 7 |
| R16 | Empresas diferentes com mesmo telefone, e-mail ou endereço | media | 3 |
| R17 | Fornecedor concentra grande parte dos gastos do órgão | baixa | 1 |
| R18 | Datas inconsistentes | baixa | 24 |
| R19 | Contrato emergencial prorrogado | alta | 1 |
| R19 | Contrato emergencial prorrogado | media | 3 |
| R20 | O mesmo serviço contratado por emergência de novo | alta | 5 |
| R21 | Salto de pagamentos a um fornecedor | alta | 8 |
| R21 | Salto de pagamentos a um fornecedor | media | 26 |
| R22 | Aditivos no portal municipal além do que a prorrogação explica (triagem) | baixa | 122 |
| R22 | Aditivos no portal municipal além do que a prorrogação explica (triagem) | media | 44 |
| R23 | Contrato emergencial (sem licitação) acima de R$ 1 milhão | alta | 7 |
| R23 | Contrato emergencial (sem licitação) acima de R$ 1 milhão | media | 20 |
| R26 | Contrato emergencial perto do fim sem licitação parecida à vista | baixa | 8 |
| R26 | Contrato emergencial perto do fim sem licitação parecida à vista | media | 1 |
| R27 | Contrato de serviço no teto de prazo sem licitação nova à vista | alta | 1 |
| R27 | Contrato de serviço no teto de prazo sem licitação nova à vista | media | 4 |
| R29 | Emergência previsível: contrato emergencial no lugar de um contrato que já tinha data para acabar | alta | 1 |
| R29 | Emergência previsível: contrato emergencial no lugar de um contrato que já tinha data para acabar | media | 2 |
| R30 | Seleção sem conclusão enquanto o mesmo serviço roda por emergência | alta | 2 |
| R30 | Seleção sem conclusão enquanto o mesmo serviço roda por emergência | media | 2 |
| R31 | Contrato sem publicação no PNCP | media | 37 |
| R32 | Licitação na forma presencial | alta | 4 |
| R32 | Licitação na forma presencial | media | 4 |
| R33 | Empenho feito depois do fim do contrato | alta | 10 |
| R33 | Empenho feito depois do fim do contrato | media | 5 |

### Principais

| id | gravidade | regra | titulo | pergunta | fonte |
|---|---|---|---|---|---|
| d9c5364ebc39 | alta | R32 | Concorrência - Presencial 04/2024 de R$ 261.441.980,57 feita na forma presencial | A lei manda fazer licitação de preferência pela internet. Por que esta foi presencial, onde está a motivação e onde estão as gravações da sessão? | [ver](https://pncp.gov.br/app/editais/27150549000119/2024/95) |
| 2d35b8fd025a | alta | R32 | Concorrência - Presencial 22/2026 de R$ 163.267.922,91 feita na forma presencial | A lei manda fazer licitação de preferência pela internet. Por que esta foi presencial, onde está a motivação e onde estão as gravações da sessão? | [ver](https://pncp.gov.br/app/editais/27150549000119/2026/128) |
| 34bdbed1bde0 | alta | R20 | 3 emergências para o mesmo serviço: "Contratação emergencial de entidade de direito privado, sem fins lucra" | Por que esse serviço voltou a ser contratado por emergência e quando sai a licitação definitiva? | [ver](https://pncp.gov.br/app/editais/27150549000119/2024/124) |
| 0b21899fd263 | alta | R27 | Contrato 76/2022 com CONSORCIO S3 ILUMINACAO termina em 21/03/2027, depois de 60 meses, sem licitação parecida no PNCP | O contrato chega ao fim do prazo máximo em breve. Já existe licitação publicada para substituí-lo? | [ver](https://wstransparencia.cariacica.es.gov.br/api/contratos/csv?unidadeGestoraId=6&exercicio=2022) |
| 767f38c7535d | alta | R32 | Concorrência - Presencial 08/2025 de R$ 67.681.016,78 feita na forma presencial | A lei manda fazer licitação de preferência pela internet. Por que esta foi presencial, onde está a motivação e onde estão as gravações da sessão? | [ver](https://pncp.gov.br/app/editais/27150549000119/2025/125) |
| 6854005fa915 | alta | R30 | Seleção sem conclusão há 157 dias, suspensa desde 25/08/2026 enquanto a emergência com HOSPITAL E MATERNIDADE SAO SEBASTIAO - SANTA CASA DE MISERICORDIA DE SALTO GRANDE (184/2026) está valendo | A licitação (ou o chamamento) para este serviço ainda não foi concluída, meses depois de publicada. O que falta para concluí-la, e até quando a emergência vai continuar? | [ver](https://wstransparencia.cariacica.es.gov.br/api/contratos-emergenciais/csv?unidadeGestoraId=6&exercicio=2026) |
| 800798c1b0aa | alta | R23 | Contrato emergencial (sem licitação) 184/2026 com HOSPITAL E MATERNIDADE SAO SEBASTIAO - SANTA CASA DE MISERICORDIA DE SALTO GRANDE: R$ 54.334.515,72 | Qual foi a emergência e quando sai a licitação definitiva? | [ver](https://wstransparencia.cariacica.es.gov.br/api/contratos-emergenciais/csv?unidadeGestoraId=6&exercicio=2026) |
| 6dcfb14e1221 | alta | R21 | CINCO ESTRELAS CONSTRUTORA E INCORPORADORA EIRELI: R$ 51.104.741,59 pagos sobre empenhos de 2026 | Qual contrato explica esse aumento e como ele foi licitado? | [ver](https://wstransparencia.cariacica.es.gov.br/api/despesa/fornecedor?exercicio=2026&nomeCPFCNPJ=30.686.869/0001-00) |
| 1f142f5c28e9 | alta | R23 | Contrato emergencial (sem licitação) 85/2022 com INSTITUTO ESPERANCA: R$ 49.554.441,87 | Qual foi a emergência e quando sai a licitação definitiva? | [ver](https://wstransparencia.cariacica.es.gov.br/api/contratos-emergenciais/csv?unidadeGestoraId=6&exercicio=2022) |
| 91956bd4c054 | alta | R23 | Contrato emergencial (sem licitação) 99/2025 com SANTA CASA DE MISERICORDIA DE CHAVANTES: R$ 46.984.668,36 | Qual foi a emergência e quando sai a licitação definitiva? | [ver](https://wstransparencia.cariacica.es.gov.br/api/contratos-emergenciais/csv?unidadeGestoraId=6&exercicio=2025) |
| ed9a7ee4cec3 | alta | R23 | Contrato emergencial (sem licitação) 116/2024 com INSTITUTO ESPERANCA: R$ 44.392.131,72 | Qual foi a emergência e quando sai a licitação definitiva? | [ver](https://wstransparencia.cariacica.es.gov.br/api/contratos-emergenciais/csv?unidadeGestoraId=6&exercicio=2024) |
| 3956e8c5a97c | alta | R21 | CONSORCIO CINCO-SERPENGE: R$ 42.282.122,11 pagos sobre empenhos de 2024 | Qual contrato explica esse aumento e como ele foi licitado? | [ver](https://wstransparencia.cariacica.es.gov.br/api/despesa/fornecedor?exercicio=2024&nomeCPFCNPJ=51.199.890/0001-43) |
| bfe8db738808 | alta | R23 | Contrato emergencial (sem licitação) 134/2026 com LUMEN SERVICE LTDA: R$ 42.250.488,00 | Qual foi a emergência e quando sai a licitação definitiva? | [ver](https://wstransparencia.cariacica.es.gov.br/api/contratos-emergenciais/csv?unidadeGestoraId=6&exercicio=2026) |
| da2109c73fc5 | alta | R29 | Emergência previsível: LUMEN SERVICE LTDA (134/2026) entrou no lugar do contrato 126/2023, que vencia em 30/08/2026 | O fim do contrato anterior estava marcado desde a assinatura. Por que a licitação nova não saiu a tempo e o serviço passou a ser contratado por emergência? | [ver](https://wstransparencia.cariacica.es.gov.br/api/contratos-emergenciais/csv?unidadeGestoraId=6&exercicio=2026) |
| dd25616baf67 | alta | R23 | Contrato emergencial (sem licitação) 153/2023 com INSTITUTO ESPERANCA: R$ 41.072.241,46 | Qual foi a emergência e quando sai a licitação definitiva? | [ver](https://wstransparencia.cariacica.es.gov.br/api/contratos-emergenciais/csv?unidadeGestoraId=6&exercicio=2023) |
| d66a166f82fd | alta | R21 | SOLUÇÕES MODERNA EDITORA E SERVIÇOS EDUCACIONAIS LTDA: R$ 38.511.040,00 pagos sobre empenhos de 2024 | Qual contrato explica esse aumento e como ele foi licitado? | [ver](https://wstransparencia.cariacica.es.gov.br/api/despesa/fornecedor?exercicio=2024&nomeCPFCNPJ=08.623.848/0001-89) |
| 1ff2d46cf366 | alta | R21 | CONECTAR SOLUCOES EDUCACIONAIS LTDA: R$ 38.436.278,50 pagos sobre empenhos de 2026 | Qual contrato explica esse aumento e como ele foi licitado? | [ver](https://wstransparencia.cariacica.es.gov.br/api/despesa/fornecedor?exercicio=2026&nomeCPFCNPJ=24.847.132/0001-11) |
| 3c3d639dbae0 | alta | R21 | SANTA CASA DE MISERICORDIA DE CHAVANTES: R$ 37.738.865,16 pagos sobre empenhos de 2026 | Qual contrato explica esse aumento e como ele foi licitado? | [ver](https://wstransparencia.cariacica.es.gov.br/api/despesa/fornecedor?exercicio=2026&nomeCPFCNPJ=73.027.690/0001-46) |
| 4f1956e2d548 | alta | R21 | IDEAL ENGENHARIA LTDA: R$ 28.423.814,63 pagos sobre empenhos de 2024 | Qual contrato explica esse aumento e como ele foi licitado? | [ver](https://wstransparencia.cariacica.es.gov.br/api/despesa/fornecedor?exercicio=2024&nomeCPFCNPJ=06.021.395/0001-95) |
| 91c9b19088d0 | alta | R21 | INSTITUTO ESPERANCA: R$ 21.580.895,39 pagos sobre empenhos de 2022 | Qual contrato explica esse aumento e como ele foi licitado? | [ver](https://wstransparencia.cariacica.es.gov.br/api/despesa/fornecedor?exercicio=2022&nomeCPFCNPJ=10.779.749/0001-32) |
| 59af558c7358 | alta | R21 | ARTT ENGENHARIA LTDA.: R$ 20.708.708,04 pagos sobre empenhos de 2024 | Qual contrato explica esse aumento e como ele foi licitado? | [ver](https://wstransparencia.cariacica.es.gov.br/api/despesa/fornecedor?exercicio=2024&nomeCPFCNPJ=29.935.750/0001-37) |
| d1d15c3193c3 | alta | R06 | 3 contratações emergenciais com SERDEL SERVIÇOS E CONSERVAÇÃO LTDA | Qual foi a emergência em cada contratação e por que ela se repetiu com o mesmo fornecedor? | [ver](https://pncp.gov.br/app/contratos/27150549000119/2026/21) |
| 461c0d9da045 | alta | R23 | Contrato emergencial (sem licitação) 62/2026 com SERDEL SERVIÇOS E CONSERVAÇÃO LTDA: R$ 13.547.427,36 | Qual foi a emergência e quando sai a licitação definitiva? | [ver](https://wstransparencia.cariacica.es.gov.br/api/contratos-emergenciais/csv?unidadeGestoraId=6&exercicio=2026) |
| e7c4f5e4fd16 | alta | R30 | Seleção sem conclusão há 260 dias, suspensa enquanto a emergência com SERDEL SERVIÇOS E CONSERVAÇÃO LTDA (62/2026) está valendo | A licitação (ou o chamamento) para este serviço ainda não foi concluída, meses depois de publicada. O que falta para concluí-la, e até quando a emergência vai continuar? | [ver](https://wstransparencia.cariacica.es.gov.br/api/contratos-emergenciais/csv?unidadeGestoraId=6&exercicio=2026) |
| 07255697fd21 | alta | R32 | Concorrência - Presencial 09/2026 de R$ 11.891.718,73 feita na forma presencial | A lei manda fazer licitação de preferência pela internet. Por que esta foi presencial, onde está a motivação e onde estão as gravações da sessão? | [ver](https://pncp.gov.br/app/editais/27150549000119/2026/41) |

## Limitações conhecidas

- PNCP é obrigatório para municípios só desde abr/2023; antes disso a cobertura é parcial.
- Comparação de preços (R01) depende de as descrições dos itens serem parecidas; serviços ficam de fora.
- "Aditivo" no portal municipal soma prorrogações de prazo (legais em serviços contínuos) e acréscimos de objeto (limitados a 25%); o alerta pede que a prefeitura diga qual foi o caso.
- O ano corrente é parcial. Pagamentos de um ano podem incluir restos a pagar de anos anteriores.
- Valores são declarados pela prefeitura; divergências devem ser checadas com o TCE-ES.
