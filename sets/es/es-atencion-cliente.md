# Atención al cliente

## /saludo

```text
Hola, {input:nombre del cliente}. Gracias por escribir a [Empresa].
Ya estoy revisando su consulta y le respondo en breve.
```

## /enviado

```text
Hola, {input:nombre del cliente}. Su pedido ha salido hoy.
Transportista: {input:transportista}
Número de seguimiento: {input:número de seguimiento}
```

## /retraso

```text
Hola, {input:nombre del cliente}. Lamentamos que su pedido se esté retrasando.
Motivo: {menu:motivo=retraso del proveedor;alto volumen de pedidos;más tiempo de fabricación}
Calculamos enviarlo el {date+3:EEEE dd/MM/yyyy}. En cuanto salga, le mando el número de seguimiento.
```

## /reembolso

```text
Su reembolso ha sido aprobado.
Número de pedido: {input:número de pedido}
Recibirá el importe en el mismo método de pago en un plazo de {menu:plazo=1 a 2;3 a 5;5 a 10} días hábiles.
```

## /masdatos

```text
Para revisar su caso necesito algunos datos más:
1) Número de pedido o correo electrónico de la cuenta
2) Qué esperaba que pasara y qué pasó en realidad
3) Una captura de pantalla, si la tiene
```

## /devolucion

```text
Hemos recibido su solicitud de devolución.
Número de pedido: {input:número de pedido}
Motivo: {menu:motivo=talla incorrecta;color incorrecto;producto dañado;producto equivocado}
Responda a este mensaje con una foto del artículo y le enviaré las instrucciones para devolverlo.
```

## /agotado

```text
El artículo que nos consulta ({input:artículo}) está agotado en este momento. Disculpe las molestias.
Le avisaremos en cuanto vuelva a estar disponible.
```

## /gracias

```text
Hola, {input:nombre del cliente}. Muchas gracias por dejarnos su opinión. Nos ayuda mucho a mejorar.
```

## /cerrado

```text
Nuestro servicio de atención al cliente ya ha cerrado por hoy.
Respondemos los mensajes por orden de llegada y le contestaremos {menu:cuándo=mañana por la mañana;el próximo día hábil}.
```

---
https://pineshortcut.com/es/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
