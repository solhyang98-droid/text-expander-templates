# Oficina y RR. HH.

## /bienvenida

```text
¡Bienvenido/a, {input:nombre}! Tu primer día es el {input:fecha de incorporación}.
Te esperamos a las {input:hora} en recepción. Trae tu documento de identidad y tus datos bancarios para la nómina.
```

## /entrevista

```text
Hola, {input:nombre}. Gracias por tu interés en el puesto de {input:puesto}.
Nos gustaría hacerte una entrevista el {input:fecha} a las {input:hora} ({menu:formato=en nuestras oficinas;por videollamada}). ¿Te viene bien?
```

## /vacaciones

```text
Hola, {input:nombre}. Tu solicitud de vacaciones del {input:desde} al {input:hasta} ha sido {menu:estado=aprobada;rechazada por necesidades del servicio}.
```

## /ausencia

```text
Hola. Estaré fuera de la oficina hasta el {input:fecha de vuelta}, sin acceso al correo.
Para asuntos urgentes, contacta con {input:persona de contacto}.
```

## /acta

```text
Acta de la reunión del {date:dd/MM/yyyy}
- Asistentes: {input:asistentes}
- Acuerdos: {textarea:acuerdos}
- Tareas: {textarea:tareas y responsables}
```

## /nomina

```text
Ya tienes disponible tu nómina de {date:MM/yyyy} en el portal del empleado. Si ves algún error, escríbenos antes del {input:fecha límite}.
```

## /descarte

```text
Hola, {input:nombre}. Gracias por el tiempo que has dedicado al proceso de selección para {input:puesto}.
En esta ocasión hemos seguido adelante con otra candidatura. Te deseamos mucha suerte.
```

## /formacion

```text
Hola a todos. El {input:fecha} a las {input:hora} tendremos una formación sobre {input:tema} en {input:sala o enlace}.
Por favor, confirmen su asistencia antes del {date+3:EEEE dd/MM}.
```

## /plazo

```text
Recordatorio: el plazo para {input:qué} termina el {input:fecha límite}. Si ya lo has hecho, ignora este mensaje.
```

---
https://pineshortcut.com/es/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
