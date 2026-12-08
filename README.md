# Análise Exploratória de Dados — NovaMart

**Aluno:** Gregório Agostinetto Santos  
**Turma:** ____________________  
**Data:** 08/12/2026

## Objetivo
Analisar a base fictícia de pedidos da NovaMart para compreender valores de compra, perfil etário dos pedidos, tempo de sessão, frete, satisfação e quantidade de itens. O trabalho utiliza estatística descritiva e gráficos para identificar padrões, dados ausentes e possíveis valores atípicos.

## Arquivos
- `analise_novamart.ipynb`: notebook com códigos, saídas, gráficos, interpretações e conclusão.
- `pedidos_novamart.csv`: base de dados utilizada.

## Bibliotecas
- pandas
- seaborn

## Como executar
1. Clone ou baixe este repositório.
2. Mantenha o notebook e o CSV na mesma pasta.
3. Instale as dependências:
   ```bash
   pip install pandas seaborn jupyter
   ```
4. Abra o notebook:
   ```bash
   jupyter notebook analise_novamart.ipynb
   ```
5. Execute todas as células na ordem.

O notebook carrega o arquivo por caminho relativo: `pd.read_csv("pedidos_novamart.csv")`.

## Observação
A base é fictícia. Cada linha representa um pedido concluído e entregue, não necessariamente um cliente único. Campos ausentes são tratados como ausentes, e valores atípicos são apontados para investigação, não classificados automaticamente como erros.
