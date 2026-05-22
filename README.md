# morena

MVP front-end de una plataforma de noticias inspirada en Latinus, con identidad
visual del Movimiento (paleta guinda, amarillo y negro). Pensado para mostrar la
idea a la agencia y, una vez aprobada, evolucionar a un sitio completo.

## Stack

Una sola landing en HTML + CSS + JS vainilla, sin frameworks ni build.
El archivo `index.html` es autocontenido y se abre directamente con doble clic
o sirviendo el directorio con cualquier servidor estatico.

## Como verlo

```
python -m http.server 8765
```

y abrir http://localhost:8765/

## Estructura de la landing

- Barra superior con ticker, fecha y redes
- Header sticky guinda con navegacion
- Breaking news en vivo
- Portada: nota principal + Top Stories
- Secciones: Nacional, Politica, Opinion, Videos, Lo Ultimo
- CTA para editores (publicacion rapida de notas)
- Footer con apps moviles, redes y links institucionales

## Siguientes pasos

- Vista de articulo
- Panel editorial simple para subir notas
- Conexion a un backend / CMS
