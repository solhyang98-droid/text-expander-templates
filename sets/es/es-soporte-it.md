# Soporte informático

## /recibido

```text
Hola, {input:nombre}. Hemos recibido su incidencia con el número {input:número de ticket}.
Un técnico la revisará y le contestará {menu:plazo=hoy mismo;en las próximas 24 horas;el próximo día hábil}.
```

## /reiniciar

```text
Antes de nada, pruebe estos pasos:
1) Guarde su trabajo y reinicie el equipo
2) Compruebe que está conectado a la red de la oficina o a la VPN
3) Vuelva a intentarlo y díganos si el problema continúa
```

## /contrasena

```text
Hemos restablecido su contraseña. Recibirá un correo con un enlace para crear una nueva.
El enlace caduca en {menu:caducidad=1 hora;24 horas}. Por seguridad, nunca le pediremos su contraseña por correo ni por chat.
```

## /remoto

```text
Para ayudarle mejor, me gustaría conectarme a su equipo en remoto.
Abra {input:herramienta de acceso remoto} y envíeme el código que aparece en pantalla. Solo veré su pantalla mientras dure la sesión.
```

## /resuelto

```text
Hola, {input:nombre}. Damos por resuelta la incidencia {input:número de ticket}.
Solución: {textarea:qué se hizo}
Si el problema vuelve a aparecer, responda a este correo y la reabriremos.
```

## /mantenimiento

```text
Aviso de mantenimiento
El {input:fecha}, de {input:hora de inicio} a {input:hora de fin}, {input:sistema} no estará disponible.
Guarde su trabajo antes de esa hora. Gracias por su paciencia.
```

## /caida

```text
Estamos teniendo problemas con {input:servicio} desde las {time}. El equipo ya está trabajando en ello.
Iremos informando por este canal.
```

## /equiponuevo

```text
Hola, {input:nombre}. Su equipo nuevo ya está listo.
Puede recogerlo en {menu:lugar=el departamento de IT;recepción} a partir del {date+1:EEEE dd/MM}. Traiga el equipo antiguo para pasar sus archivos.
```

## /acceso

```text
Para darle acceso a {input:aplicación o carpeta} necesitamos la aprobación de su responsable.
Pídale que responda a este correo autorizando el permiso.
```

---
https://pineshortcut.com/es/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
