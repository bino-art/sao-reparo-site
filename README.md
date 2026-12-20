# Reparo: site + painel

Protótipo do site de vendas e do painel interno da Reparo (@assistenciareparorg, Praça Shopping, Rio Grande-RS): toda linha Apple à pronta entrega, iPhone em até 21x no cartão, assistência técnica com o aparelho pronto no mesmo dia, mais de uma loja.

- `index.html`: tudo em um arquivo (site público + painel). Sem build.
- Site: `/` (início, aparelhos, página de cada aparelho, simulador do parcelamento no cartão, troca, assistência, lojas).
- Painel: `/painel` (não tem link no site). Visão geral, assistência (ordens de serviço), aparelhos por loja, financeiro, previsão, metas, vendedores, contatos, relatório e assistente.
- Crediário no boleto existe no painel, mas vem desligado. Liga em Painel > Lojas e dados.
- Dados de exemplo salvos só no navegador (localStorage). A versão real precisa de banco de dados e login (ex.: Supabase).
- Parcelamento (máximo de parcelas, acréscimo, taxa da maquininha), frase da marca e números da loja ficam em Painel > Lojas e dados. Valores de exemplo.
- A segunda loja e os aparelhos, preços e vendas são fictícios.
