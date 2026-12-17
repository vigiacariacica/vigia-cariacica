# Qualidade dos dados

_Última execução: 2026-12-17T20:22:37Z (UTC). Gerado automaticamente; regras em `vigia/qualidade.py`._

**Status:** ❌ há problemas (ver abaixo)

- Checagens feitas: 842 · falharam: 27 (bloqueantes: 14)
- Fontes que não responderam: transparencia
- Fora do ar há pouco tempo (bloqueio ou queda da fonte, sem alarme): nenhuma (histórico em `data/qualidade/fontes_fora.csv`)
- Arquivos crus baixados hoje: 92 (hash SHA-256 em `data/qualidade/manifesto.csv`)

Quando uma checagem bloqueante falha, o arquivo novo **não** é gravado: fica a versão anterior.

## Checagens que falharam

| Arquivo | Regra | Bloqueante | Detalhe |
|---|---|---|---|
| emendas/anos | ano_fora_da_lista | não | a lista de anos da prefeitura não traz 2025, 2026; consultado(s) mesmo assim |
| emendas_2025.csv | erro_na_fonte | não | emendas/csv?exercicio=2025 respondeu HTTP 500 { "Message": "An error has occurred." }; a prefeitura precisa corrigir; nada gravado |
| emendas_2026.csv | erro_na_fonte | não | emendas/csv?exercicio=2026 respondeu HTTP 500 { "Message": "An error has occurred." }; a prefeitura precisa corrigir; nada gravado |
| emendas_2027.csv | ano_no_futuro | não | a prefeitura lista emendas no exercício 2027 (provavelmente data de validade digitada como ano) |
| emendas_2031.csv | ano_no_futuro | não | a prefeitura lista emendas no exercício 2031 (provavelmente data de validade digitada como ano) |
| obras_2013.csv | sem_queda_de_linhas | sim | 12→8 (-33.33%) |
| obras_2013.csv | sem_queda_do_total | sim | R$ 16.218.224,18→13.014.613,46 (-19.75%) |
| obras_2014.csv | sem_queda_de_linhas | sim | 11→6 (-45.45%) |
| obras_2014.csv | sem_queda_do_total | sim | R$ 28.700.554,47→12.449.834,77 (-56.62%) |
| obras_2016.csv | sem_queda_do_total | sim | R$ 9.814.907,07→9.283.880,69 (-5.41%) |
| obras_2021.csv | sem_queda_de_linhas | sim | 20→19 (-5.00%) |
| obras_2022.csv | sem_queda_do_total | sim | R$ 217.486.647,88→184.627.000,46 (-15.11%) |
| obras_2023.csv | sem_queda_do_total | sim | R$ 86.341.476,33→81.494.338,85 (-5.61%) |
| obras_2024.csv | sem_queda_de_linhas | sim | 16→15 (-6.25%) |
| obras_2024.csv | sem_queda_do_total | sim | R$ 108.296.543,51→106.051.242,48 (-2.07%) |
| diarias | pseudonimo_sem_segredo | não | segredo VIGIA_SAL_PSEUDONIMO ausente: a coluna IdBeneficiario fica vazia (nome e CPF nunca são gravados) |
| vinculos.csv | folha_nominal_adiada | não | 2026/8: HTTPError: 524 Server Error: <none> for url: https://wstransparencia.cariacica.es.gov.br/ap; tenta de novo amanhã |
| vinculos.csv | folha_nominal_adiada | não | 2026/7: HTTPError: 524 Server Error: <none> for url: https://wstransparencia.cariacica.es.gov.br/ap; tenta de novo amanhã |
| vinculos.csv | folha_nominal_adiada | não | 2026/4: HTTPError: 524 Server Error: <none> for url: https://wstransparencia.cariacica.es.gov.br/ap; tenta de novo amanhã |
| vinculos.csv | folha_nominal_x_cargos | não | 2026/11: 8860 matrículas na folha nominal x 9245 na consulta por cargo (-4.2%) |
| convenios_pagamentos_2023.csv | ano_fechado_inalterado | não | linhas 14→13, total R$ 690.135,14→690.135,14 |
| convenios_pagamentos_2023.csv | ano_fechado_mudanca_grande | sim | mudança acima de 2% num ano fechado; arquivo novo não gravado até conferência |
| convenios_pagamentos_2024.csv | ano_fechado_inalterado | não | linhas 150→92, total R$ 69.340.943,56→52.575.528,55 |
| convenios_pagamentos_2024.csv | ano_fechado_mudanca_grande | sim | mudança acima de 2% num ano fechado; arquivo novo não gravado até conferência |
| convenios_pagamentos_2025.csv | sem_queda_de_linhas | sim | 154→25 (-83.77%) |
| convenios_pagamentos_2025.csv | sem_queda_do_total | sim | R$ 64.014.132,45→17.813.537,98 (-72.17%) |
| fila_resumo_mensal.csv | links_da_fila | não | página da fila fora para o robô e nenhum link guardado |

## Conciliação: portal da prefeitura x Tesouro (Siconfi)

Total empenhado no ano, em R$ milhões. As duas fontes são da própria prefeitura; diferença acima de 2% indica dado faltando ou erro de leitura.

| Ano | Portal | Siconfi | Diferença | |
|---|---|---|---|---|
| 2019 | 702,0 | 708,9 | -0,97% | ✅ |
| 2020 | 778,2 | 785,6 | -0,94% | ✅ |
| 2021 | 892,4 | 903,5 | -1,22% | ✅ |
| 2022 | 1.177,0 | 1.186,2 | -0,78% | ✅ |
| 2023 | 1.336,1 | 1.349,7 | -1,01% | ✅ |
| 2024 | 1.646,0 | 1.654,3 | -0,50% | ✅ |
| 2025 | 1.695,8 | 1.713,8 | -1,05% | ✅ |

A diferença de cerca de 1% se repete em todos os anos (classificação por área difere entre as duas bases). Uma mudança brusca nesse padrão é o sinal de alerta.

## Dados antigos que mudaram depois de publicados

Anos já encerrados são baixados de novo uma vez por mês. A coluna Origem compara o arquivo cru de agora com o anterior: se a prefeitura não mudou o arquivo, a mudança foi do nosso leitor. O histórico do git guarda as duas versões.

| Detectado em | Arquivo | Linhas | Total (R$) | Origem |
|---|---|---|---|---|
| 2026-11-07 | pagamentos_2023.csv | 24625→24623 | 1.336.095.503,11→1.336.095.503,11 | nosso leitor (correção de 07/11/2026: 2 registros vazios removidos; total igual) |
| 2026-12-01 | licitacoes_2021.csv | 2365→2366 | 1.918.526.164,24→1.923.839.760,04 | prefeitura (arquivo publicado mudou) |
| 2026-12-01 | licitacoes_2024.csv | 2556→2657 | 862.649.226,78→862.767.097,50 | prefeitura (arquivo publicado mudou) |
