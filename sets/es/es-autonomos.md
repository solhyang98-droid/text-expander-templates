# Autónomos y agencias

## /propuesta

```text
Hola, {input:nombre}. Gracias por contar conmigo.
Te adjunto la propuesta para {input:proyecto}: alcance, plazos y presupuesto.
Si te encaja, puedo empezar el {date+7:dd/MM/yyyy}.
```

## /factura

```text
Hola, {input:nombre}. Te envío la factura n.º {input:número de factura} por un importe de {input:importe}.
Vencimiento: {date+30:dd/MM/yyyy}. Los datos para la transferencia están en la factura.
```

## /recordatoriopago

```text
Hola, {input:nombre}. Te escribo porque la factura n.º {input:número de factura}, que vencía el {input:fecha de vencimiento}, sigue pendiente.
¿Me confirmas cuándo podrás hacer el pago? Si ya lo has hecho, ignora este mensaje. ¡Gracias!
```

## /entrega

```text
Hola, {input:nombre}. Ya tienes disponible la entrega de {input:proyecto}:
{input:enlace}
El presupuesto incluye {menu:cambios=una ronda de cambios;dos rondas de cambios}. Cuéntame qué te parece.
```

## /avance

```text
Hola, {input:nombre}. Te paso un resumen de cómo va {input:proyecto}:
- Hecho: {textarea:hecho}
- Siguiente paso: {input:siguiente paso}
Seguimos en plazo para el {input:fecha de entrega}.
```

## /briefing

```text
Para prepararte el presupuesto necesito saber:
1) Qué necesitas y para qué
2) Fecha límite
3) Presupuesto aproximado
4) Referencias que te gusten
```

## /extra

```text
Lo que comentas queda fuera del alcance que acordamos. Puedo hacerlo con un coste adicional de {input:importe} y {input:días} días más de plazo. ¿Te parece bien?
```

## /fuera

```text
Estaré fuera hasta el {input:fecha de vuelta} y responderé a tu mensaje a la vuelta.
Para algo urgente, llámame al [Teléfono].
```

## /gracias

```text
¡Gracias por la confianza, {input:nombre}! Ha sido un placer trabajar en {input:proyecto}. Si te ha gustado el resultado, me ayudaría mucho que me recomendaras.
```

---
https://pineshortcut.com/es/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
