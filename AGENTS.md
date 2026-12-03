# AGENTS.md - Painel de Renovações BS Seguros

## Visão Geral do Projeto
Este é um projeto simples de visualização de dados para acompanhar as renovações da **BS Seguros**. O objetivo é transformar os dados da planilha privada do Google Sheets em um painel visual claro, direto e em tons de azul claro, sem emojis.

## Fonte de Dados (SOMENTE LEITURA)
- **URL da Planilha:** `https://docs.google.com/spreadsheets/d/1crr8ICLTO61COV0tJbR66BSxWBSeOVKaE3-t9KaHLcI/edit?gid=809008268#gid=809008268`
- **ID da Planilha:** `1crr8ICLTO61COV0tJbR66BSxWBSeOVKaE3-t9KaHLcI`
- **Conta de Acesso:** `bslabs@bslabs.dev.br` (conectada no navegador Chrome)
- **Frequência de Atualização:** Diária
- **REGRA CRÍTICA:** **NUNCA** editar, escrever, formatar ou alterar nada na planilha. O acesso é estritamente **SOMENTE LEITURA**.

### Estrutura da Planilha
- **Abas mensais:** `<Mês> <Ano>` (ex: `Janeiro 2022` até `Dezembro 2026`). Algumas abas antigas/futuras estão marcadas como `(Protegida)`.
- **Outras abas:** `NÃO RENOVADOS NOVEMBRO/25`, `Consolidado_Looker`.
- **Colunas (A até M):**
  - `A`: `DATA` (DD/MM/YYYY)
  - `B`: `DIA` (Dia da semana)
  - `C`: `PRODUTOR`
  - `D`: `VENDEDOR`
  - `E`: `STATUS` (`RENOVADO`, `AUTOMATICO`, `ENVIADO`, `CANCELADA`, `NÃO`, `S`, ou vazio)
  - `F`: `SEGURADO`
  - `G`: `VIDA`
  - `H`: `UP SELL`
  - `I`: `RESIDENCIAL`
  - `J`: `OBSERVAÇÕES`
  - `K`: `SEGURADORA`
  - `L`: `Ramo`
  - `M`: `Prêmio Pago` (formato numérico brasileiro, ex: `1.692,60`)

## Indicadores Principais do Painel
O painel deve responder de forma visual e imediata às seguintes perguntas:
1. **Taxa de Cancelados:** Percentual de registros com `STATUS = CANCELADA` sobre o total.
2. **Renovação Automática e Taxa de Renovação:** Quantidade e percentual de `AUTOMATICO` e taxa geral de renovação (`RENOVADO` + `AUTOMATICO` + `S`).
3. **Prêmio Líquido (PL):** Soma da coluna `Prêmio Pago` dos itens renovados/ativos.
4. **Comissão Trabalhada:** Cálculo estimado sobre o Prêmio Líquido (com percentual configurável na interface, padrão 15%).
5. **PL por Seguradora:** Distribuição do Prêmio Líquido agrupado por `SEGURADORA`.
6. **Ranking de Vendedores:** Lista ordenada de `VENDEDOR` (com fallback para `PRODUTOR` quando `VENDEDOR` estiver vazio) pela quantidade de renovações e Prêmio Líquido.

## Frase Chave de Atualização
Sempre que o usuário enviar a frase chave:
> **`ATUALIZAR PAINEL RENOVACOES`**

O agente deve seguir exatamente o fluxo definido em `.agents/skill/atualizar-dashboard/SKILL.md`, sem fazer perguntas desnecessárias.
