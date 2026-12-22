# Portafolio de Luis Antonio Rosas Gómez

Ingeniero en Sistemas Computacionales. Full stack e infraestructura. Ciudad de México.

**[Abrir el portafolio](https://zerlb.github.io/portafolio_luis_antonio_rosas_gomez/)** · [In English](https://zerlb.github.io/portafolio_luis_antonio_rosas_gomez/?lang=en) · [Mi perfil de GitHub](https://github.com/ZERLB) · [luisrosasgom@gmail.com](mailto:luisrosasgom@gmail.com)

![Portada del portafolio](img/compartir.jpg)

## Qué cuenta

- **Sobre mí.** En qué trabajo, qué hago y con qué estoy ahora.
- **Proyectos.** Los sistemas que he hecho para la universidad (SIGU, NEXUS v2, campos clínicos, reactivos, asistente virtual con voz, 100 UNISOS dijeron y otros), mi código abierto ([Liquid Glass Web](https://github.com/ZERLB/liquid-glass-web) y mis correcciones a [agent-desktop](https://github.com/vercel-labs/agent-desktop)) y un juego en Godot 4. El código institucional es privado, así que cada sistema se describe por lo que hace.
- **Stack**, por capa: lenguajes, backend, frontend, bases de datos, servidores, redes, plataformas y videojuegos.
- **Experiencia, certificaciones y contacto.** El formulario abre tu correo con el mensaje ya escrito; no guarda nada en ningún servidor.

## Cómo está hecho

Un `index.html` con su CSS y su JavaScript adentro, sin frameworks, sin compilar y sin rastreadores. No pide nada a otros sitios: las letras y las imágenes viven aquí.

| | |
|---|---|
| **Idiomas** | El español está escrito en la página; el inglés, en el diccionario `EN` del final. Cada texto se une por su clave `data-i`. `?lang=en` y `?lang=es` mandan sobre lo que la persona eligió antes. |
| **Tema** | Sigue el claro u oscuro del sistema. El botón pone el contrario y al volver a tocarlo regresa al del sistema. |
| **Accesibilidad** | Se usa completo con teclado y lector de pantalla, aguanta la letra al 200 % y se lee aunque no haya JavaScript. |
| **Impresión** | Al imprimir quita menús y formulario, y muestra la dirección de cada enlace. |

```
index.html   la página
fuentes/     Source Serif 4 y Source Sans 3, con su licencia (SIL Open Font License)
img/         foto, icono, tarjeta para redes y figura de Liquid Glass Web
```

Para agregar un proyecto: copia un `<li class="fila eje">` de la sección `#proyectos`, cambia sus claves `data-i` y agrega las mismas claves en inglés a `EN`.

## Verlo en tu computadora

```sh
git clone https://github.com/ZERLB/portafolio_luis_antonio_rosas_gomez.git
cd portafolio_luis_antonio_rosas_gomez
python3 -m http.server 8080
```

Y abre `http://127.0.0.1:8080/`. Se publica con GitHub Pages desde la rama `main`.
