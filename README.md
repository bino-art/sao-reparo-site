# São Reparo: site + painel

Protótipo do site de vendas e do painel interno da São Reparo (celular no boleto em até 24x, iPhone em até 21x a pronta entrega, várias lojas, assistência técnica).

- `index.html`: tudo em um arquivo (site público + painel). Sem build.
- Site: `/` (início, aparelhos, página de cada aparelho, simulador do boleto, troca, assistência, lojas).
- Painel: `/painel` (não tem link no site). Visão geral, crediário (parcelas a receber e atrasos), assistência (ordens de serviço), aparelhos por loja, financeiro, previsão, metas, vendedores, contatos, relatório e assistente.
- Dados de exemplo salvos só no navegador (localStorage). A versão real precisa de banco de dados e login (ex.: Supabase).
- Taxas do crediário (juros, entrada mínima, parcelas) são de exemplo e ficam em Painel > Lojas e dados.
