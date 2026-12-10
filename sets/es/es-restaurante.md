# Restaurante y cafetería

## /reserva

```text
Hola, {input:nombre}. Su reserva está confirmada:
Día: {input:fecha}
Hora: {input:hora}
Personas: {input:número de personas}
¡Le esperamos!
```

## /recordar

```text
Hola, {input:nombre}. Le recordamos su reserva de mañana, {date+1:EEEE dd/MM}, a las {input:hora}.
Si al final no puede venir, avísenos para liberar la mesa.
```

## /horario

```text
Nuestro horario:
De lunes a viernes: {input:horario entre semana}
Fines de semana y festivos: {input:horario fin de semana}
Día de descanso: {input:día de cierre}
```

## /completo

```text
Lo sentimos, {input:nombre}, a esa hora ya no nos quedan mesas libres.
Podemos ofrecerle mesa a las {input:otra hora} o apuntarle en la lista de espera. ¿Qué prefiere?
```

## /alergias

```text
Por supuesto. Indíquenos qué alergias o intolerancias hay en la mesa y se lo comunicaremos a cocina.
El personal de sala le dirá qué platos puede tomar sin problema.
```

## /grupo

```text
Para grupos de más de {input:número} personas ofrecemos menú cerrado.
Le envío las opciones y precios. Para confirmar, necesitamos la reserva con {menu:antelación=48 horas;una semana} de antelación.
```

## /parallevar

```text
Hola, {input:nombre}. Hemos recibido su pedido y estará listo en unos {menu:minutos=20;30;45} minutos.
Gracias por pedir en [Empresa].
```

## /resena

```text
Muchas gracias por su reseña, {input:nombre}. Nos alegra mucho que lo disfrutara. ¡Esperamos verle pronto!
```

## /cierre

```text
El {input:fecha} el local permanecerá cerrado por {menu:motivo=vacaciones;obras;un evento privado}.
Disculpe las molestias y gracias por su comprensión.
```

---
https://pineshortcut.com/es/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
