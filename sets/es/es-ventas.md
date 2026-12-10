# Ventas y citas

## /presentacion

```text
Hola, {input:nombre}. Gracias por su interés en [Empresa]. Me encantaría mostrarle cómo funciona.
¿Le viene bien una llamada breve el {date+2:EEEE} o el {date+3:EEEE}?
```

## /presupuesto

```text
Hola, {input:nombre}. Le envío el presupuesto que nos pidió.
Producto o servicio: {input:producto o servicio}
Precio: {input:precio}
Este presupuesto es válido hasta el {date+15:dd/MM/yyyy}.
```

## /seguimiento

```text
Hola, {input:nombre}. Le escribo para saber si pudo revisar el presupuesto que le envié el {input:fecha de envío}. ¿Tiene alguna duda en la que pueda ayudarle?
```

## /reunion

```text
Hola, {input:nombre}. Le confirmo nuestra reunión:
Fecha: {input:fecha}
Hora: {input:hora}
Lugar o enlace: {input:lugar o enlace}
```

## /cambiocita

```text
Hola, {input:nombre}. Disculpe, me ha surgido un imprevisto y necesito cambiar nuestra reunión. ¿Le vendría bien el {input:nueva fecha y hora}?
```

## /resumen

```text
Hola, {input:nombre}. Gracias por su tiempo hoy. Le resumo lo que acordamos:
{cursor}
```

## /recordatorio

```text
Hola, {input:nombre}. Le recuerdo nuestra reunión de mañana, {date+1:EEEE dd/MM}, a las {input:hora}. Si necesita cambiarla, avíseme.
```

## /pedido

```text
Hola, {input:nombre}. Hemos recibido su pedido n.º {input:número de pedido}. Gracias por confiar en [Empresa].
Le avisaremos cuando esté listo para enviar.
```

## /firma

```text
Un saludo,
[Tu nombre]
[Empresa]
Tel.: [Teléfono]
```

---
https://pineshortcut.com/es/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
