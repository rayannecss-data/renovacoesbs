---
name: atualizar-dashboard
description: Fluxo padrao para atualizar o painel de renovacoes lendo os dados da planilha privada no navegador sem fazer perguntas.
---

# Skill: Atualizar Painel de Renovações

## Gatilho (Frase Chave)
Ativar esta skill imediatamente quando o usuário enviar:
**`ATUALIZAR PAINEL RENOVACOES`** (ou variações diretas como "atualizar painel").

## Regras Obrigatórias
- **NÃO** fazer perguntas ao usuário sobre quais abas ler ou como exibir os dados, a menos que o usuário tenha especificado um mês/ano diferente. Por padrão, atualizar com a aba do mês atual (e manter o histórico já carregado em `data.js`).
- **NÃO** editar nada na planilha do Google Sheets. Apenas leitura.
- **NÃO** usar emojis na resposta ou no código.

## Passo a Passo de Execução
1. **Ler a Planilha (Somente Leitura):**
   - Usar o subagente `browser` para abrir `https://docs.google.com/spreadsheets/d/1crr8ICLTO61COV0tJbR66BSxWBSeOVKaE3-t9KaHLcI/edit?gid=809008268#gid=809008268` na conta `bslabs@bslabs.dev.br`.
   - Ler todas as linhas preenchidas (colunas A até M) da aba solicitada (padrão: aba do mês atual).
2. **Atualizar `data.js`:**
   - Converter os valores de `Prêmio Pago` do formato brasileiro (`1.692,60`) para número (`1692.60`).
   - Atualizar ou adicionar os registros no arquivo `data.js` mantendo o formato esperado pelo `index.html`.
3. **Validar:**
   - Abrir `index.html` no navegador ou verificar se os totais batem com os dados lidos.
4. **Responder:**
   - Informar de forma direta e sem emojis: aba atualizada, quantidade de registros lidos, Taxa de Renovação, Taxa de Cancelados e Prêmio Líquido total.
