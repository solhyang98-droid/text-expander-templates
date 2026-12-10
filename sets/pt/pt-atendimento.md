# Atendimento ao cliente

## /ola

```text
Olá, {input:nome do cliente}! Obrigado por entrar em contato com a [Empresa].
Já estou verificando sua solicitação e retorno em breve.
```

## /enviado

```text
Olá, {input:nome do cliente}! Seu pedido foi enviado hoje.
Transportadora: {input:transportadora}
Código de rastreio: {input:código de rastreio}
```

## /atraso

```text
Olá, {input:nome do cliente}. Pedimos desculpas: seu pedido está atrasado.
Motivo: {menu:motivo=atraso do fornecedor;alto volume de pedidos;prazo de produção maior}
A previsão de envio é {date+3:EEEE, dd/MM/yyyy}. Assim que sair, envio o código de rastreio.
```

## /reembolso

```text
Seu reembolso foi aprovado.
Número do pedido: {input:número do pedido}
O valor volta para a mesma forma de pagamento em até {menu:prazo=2;5;10} dias úteis.
```

## /maisinfo

```text
Para verificar o seu caso, preciso de mais algumas informações:
1) Número do pedido ou e-mail da conta
2) O que você esperava e o que aconteceu
3) Um print da tela, se tiver
```

## /troca

```text
Recebemos sua solicitação de troca.
Número do pedido: {input:número do pedido}
Motivo: {menu:motivo=tamanho errado;cor errada;produto com defeito;produto trocado}
Responda com uma foto do produto que eu envio as instruções de devolução.
```

## /esgotado

```text
O produto que você procurou ({input:produto}) está esgotado no momento. Sentimos muito.
Avisaremos assim que ele voltar ao estoque.
```

## /obrigado

```text
Olá, {input:nome do cliente}! Muito obrigado pela avaliação. Isso ajuda demais a nossa equipe.
```

## /fechado

```text
Nosso atendimento já encerrou por hoje.
Respondemos as mensagens por ordem de chegada e retornaremos {menu:quando=amanhã de manhã;no próximo dia útil}.
```

---
https://pineshortcut.com/pt/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
