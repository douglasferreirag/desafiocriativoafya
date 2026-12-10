Gere casos de teste para a funcionalidade descrita abaixo.

Funcionalidade: Aplicação de cupom de desconto e cálculo de frete no checkout
Produto: Plataforma de e-commerce web de eletrônicos, onde clientes cadastrados finalizam compras online
Quem executa essa ação: Cliente logado no site com pelo menos 1 item ativo no carrinho, na tela de resumo do pedido (checkout)

O caminho principal, passo a passo:
1. O cliente acessa a tela de checkout visualizando o subtotal dos produtos e o campo "Cupom de desconto".
2. O cliente digita um código de cupom válido no campo e clica no botão "Aplicar".
3. O sistema valida o cupom, recalcula o valor total subtraindo o desconto e exibe a mensagem "Cupom aplicado com sucesso" em verde abaixo do campo.
4. O cliente seleciona uma opção de entrega e clica em "Ir para pagamento" para avançar.

Regras de negócio que valem para essa funcionalidade:
- O cupom "PRIMEIRA15" concede 15% de desconto apenas para clientes que nunca tiveram nenhum pedido com status "Pago" ou "Entregue".
- O cupom "FRETEZERO" zera o valor do frete apenas para compras com subtotal de produtos igual ou superior a R$ 200,00.
- Cada pedido aceita no máximo 1 cupom aplicado por vez; ao inserir um novo cupom válido, o anterior é substituído.
- Cupons expirados ou inexistentes devem bloquear o desconto e exibir a mensagem exata: "Cupom inválido ou expirado".
- O desconto do cupom incide apenas sobre o valor dos produtos, nunca sobre o valor do frete (exceto no caso do cupom "FRETEZERO").

Cubra obrigatoriamente estes tipos de caso:
- Caminho feliz: a execução completa, sem erro, aplicando um cupom válido e avançando para o pagamento.
- Caminho alternativo: cliente substitui um cupom já aplicado por outro cupom válido antes de avançar; cliente remove o cupom aplicado clicando no ícone "X" ao lado do código.
- Erro e validação: uma tentativa que viola cada regra de negócio listada acima (cliente recorrente tentando usar "PRIMEIRA15", cupom expirado, cupom inexistente, tentativa de acumular dois cupons).
- Borda: subtotal exatamente R$ 200,00 com o cupom "FRETEZERO"; subtotal de R$ 199,99 com o cupom "FRETEZERO"; aplicação de cupom faltando 1 minuto para o horário de expiração.

Quero receber 12 casos de teste, em tabela Markdown com as colunas ID, Título, Tipo, Pré-condição, Passos, Resultado esperado.

O que evitar:
- Não invente campo, botão, tela ou mensagem que não aparece na descrição acima.
- Não repita o mesmo caso com outro título.
- Não escreva resultado esperado vago como "o sistema calcula corretamente". Diga exatamente o que aparece na tela e o comportamento dos valores.

Antes da tabela, liste em tópicos qualquer ponto da descrição que esteja ambíguo para você.
