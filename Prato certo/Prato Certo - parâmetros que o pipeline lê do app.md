---
tags:
  - software
  - PratoCerto
  - breno
data: 2026-12-22
---

# **Informações gerais**

| Campo                                              | Descrição                                                                                                                                                                                                                                                                                                                                                |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Para quê**                                       | Especificação das tabelas de parâmetros que o Robert cria no banco do app. O app é o dono delas; o pipeline do SOMA só lê. Traz os valores que o pipeline usa hoje e o tipo exato de cada coluna, para a leitura não dar erro de tipo. Posição em 22/12/2026.                                                                                            |
| **Como o pipeline lê**                             | Com um usuário somente leitura, restrito a estas tabelas. Lê a tabela inteira a cada rodada (são pequenas) e guarda uma cópia por carga do nosso lado; se o dado vier vazio ou inválido, o pipeline mantém os últimos parâmetros bons e avisa. Os nomes de tabela e de coluna desta planilha são um contrato: avisar antes de renomear ou mudar um tipo. |
| **Fonte dos valores**                              | SQL da v0.3 e migrações da v0.4 em `~/soma/pratocerto` (lido em 22/12/2026). Não foi conferido contra o banco da VPS: confirmar antes de usar como definitivo.                                                                                                                                                                                           |
| **Abas**                                           | 1_Parametros: cada valor atual, com tipo e regra. 2_Estrutura_tabelas: coluna a coluna de cada tabela (o que o app grava e o que o banco preenche). 3_Criar_fixos_no_codigo: regras que hoje estão dentro do SQL e precisam virar parâmetro.                                                                                                             |
| **Cores da coluna 'No banco do Prato Certo hoje'** | Verde = a regra já existe no nosso banco com este valor (o Robert cria igual no app). Amarelo = regra nova, ainda não existe em lugar nenhum. Cinza = fica para depois. Os nomes de tabela com prefixo `ref_` são os que usamos; no app ele pode usar outro esquema, desde que avise os nomes.                                                           |
| **Para o Robert preencher**                        | As colunas em amarelo forte. Exemplo de preenchimento: Já existe no app? = SIM \| Ajuste de tipo ou observação = 'no app o valor é string; envio como string com ponto decimal'.                                                                                                                                                                         |

## **Regras de formato (valem para toda a planilha)**

| Campo                         | Regra                                                                                                                                                                                                                                  |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Número decimal**            | Ponto como separador (30.5), sem separador de milhar, sem unidade e sem símbolo de moeda. Nunca `30,5` nem `R$ 25,00`. O app hoje manda parâmetros como texto; o banco converte, e vírgula quebra a conversão.                         |
| **Dinheiro (R$)**             | `numeric(10,2)`: até 8 dígitos antes do ponto e 2 casas. Ex.: `160.00`.                                                                                                                                                                |
| **Inteiro**                   | Sem casa decimal. Ex.: `120`. Para coluna `integer`, `120.0` dá erro.                                                                                                                                                                  |
| **Data**                      | `AAAA-MM-DD` (ISO). Ex.: `2026-12-12`. Nunca `12/12/2026`.                                                                                                                                                                             |
| **Hora (time)**               | `HH:MM` (24 h), sem fuso. Ex.: `10:30`.                                                                                                                                                                                                |
| **Data e hora (timestamptz)** | ISO 8601 com fuso. Ex.: `2026-11-29T15:57:00-03:00`. Sem fuso, o banco assume UTC e a hora muda.                                                                                                                                       |
| **Texto de lista fechada**    | Exatamente como está na coluna Regra: regional em MAIÚSCULAS (NORDESTE, CENTRO, OESTE); benefício, refeição e faixa em minúsculas e sem acento (almoco, jantar, hospedagem; verde, amarelo, vermelho). Sem espaço no início ou no fim. |
| **Vazio**                     | Campo opcional sem valor vai como `NULL`, nunca como texto vazio (`""`).                                                                                                                                                               |
| **Booleano**                  | `true` ou `false` (minúsculo, sem aspas no JSON).                                                                                                                                                                                      |
| **Chave duplicada**           | Chave primária ou única repetida dá erro. Para mudar um valor com vigência, feche a linha antiga (`vigente_ate`) e insira uma nova (`vigente_desde`).                                                                                  |

Se quiser, também posso converter esse conteúdo para um arquivo `.md` pronto para adicionar ao seu projeto ou repositório.