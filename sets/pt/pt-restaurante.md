# Restaurante e café

## /reserva

```text
Olá, {input:nome}! Sua reserva está confirmada:
Data: {input:data}
Horário: {input:horário}
Pessoas: {input:número de pessoas}
Te esperamos!
```

## /lembrete

```text
Olá, {input:nome}! Lembrando da sua reserva amanhã, {date+1:dd/MM}, às {input:horário}.
Se não puder vir, avise para liberarmos a mesa.
```

## /horario

```text
Nosso horário de funcionamento:
De segunda a sexta: {input:horário durante a semana}
Sábados, domingos e feriados: {input:horário no fim de semana}
```

## /lotado

```text
Que pena, {input:nome}: nesse horário já estamos lotados.
Podemos oferecer uma mesa às {input:outro horário} ou colocar seu nome na lista de espera. O que você prefere?
```

## /alergia

```text
Claro! Conte para a gente quais alergias ou restrições alimentares tem na mesa que avisamos a cozinha.
Nossa equipe vai indicar os pratos que você pode comer com tranquilidade.
```

## /grupo

```text
Para grupos com mais de {input:número} pessoas, trabalhamos com cardápio fechado.
Vou te enviar as opções e valores. A reserva precisa ser feita com {menu:antecedência=48 horas;uma semana} de antecedência.
```

## /delivery

```text
Olá, {input:nome}! Recebemos seu pedido e ele fica pronto em cerca de {menu:tempo=20;30;45} minutos.
Obrigado por pedir na [Empresa]!
```

## /avaliacao

```text
Muito obrigado pela avaliação, {input:nome}! Ficamos felizes que você gostou. Volte sempre!
```

## /fechado

```text
No dia {input:data} estaremos fechados por motivo de {menu:motivo=férias coletivas;reforma;evento fechado}.
Desculpe o transtorno e obrigado pela compreensão.
```

---
https://pineshortcut.com/pt/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
