<a href="https://tizimessina.com.ar/es/"><img src="img/banner-es.webp" width="100%" alt="Tiziano Messina. Hago el sistema entero, de la pantalla al servidor. Al costado, las cuatro capas de Argos: la web, las reglas de precios, la base de datos y el servidor."></a>

**Español** · [English](https://github.com/tizimessina/tizimessina/blob/main/README.en.md)

Estudio Ingeniería en Sistemas en la UTN Rosario y me recibo en 2027. Hago la pantalla, la lógica, la base de datos y el servidor donde corre todo.

**Busco mi primer puesto en desarrollo, infraestructura, cloud o IA**, remoto, híbrido o presencial en Rosario.

**[Mi sitio](https://tizimessina.com.ar/es/)** · **[CV en PDF](https://tizimessina.com.ar/cv/Tiziano-Messina-CV.pdf)** · **[LinkedIn](https://www.linkedin.com/in/tizimessina/)**

## Argos

<a href="https://meli.tga-system.com.ar"><img src="img/argos.webp" width="100%" alt="Pantalla de inicio de Argos con datos de ejemplo: 12 publicaciones pierden plata hoy y una lista de tareas para corregirlas."></a>

<sub>Datos de ejemplo.</sub>

Un concesionario de Fiat y BAIC de Rosario me llamó para cargar promociones en MercadoLibre y terminé haciendo este sistema. Argos cruza todos los días el stock, los precios, las promociones y la publicidad, y arma una lista con las publicaciones que pierden plata y lo que conviene corregir primero.

- **Precios:** comparé el cálculo con tres meses de ventas reales antes de confiar en él.
- **Acceso:** corre en mi servidor, detrás de un túnel cifrado, con doble factor y sin puertos abiertos a internet.
- **Backups:** se hacen todos los días y van cifrados. En cada pull request, la CI hace uno y prueba restaurarlo.

`TypeScript` `React` `Express` `PostgreSQL` `Prisma` `Vitest` `Playwright` `Docker` `GitHub Actions`

El código es privado. La [portada](https://meli.tga-system.com.ar) es pública y muestra el panel con datos de ejemplo. La idea es empezar a usarlo en el trabajo diario en enero de 2027.

## Mi homelab

Una Lenovo all-in-one de 2014, con un Celeron de dos núcleos y 4 GB de RAM, corre Argos, AgroApp y el DNS de mi casa.

<picture>
<source media="(prefers-color-scheme: dark)" srcset="img/homelab-es-dark.webp">
<img src="img/homelab-es-light.webp" width="100%" alt="Diagrama del homelab: internet entra por Cloudflare Tunnel a Caddy, que lleva a Argos y su base PostgreSQL. La red de casa usa Caddy para llegar a AgroApp, y Pi-hole con Unbound como DNS. Uptime Kuma avisa por Telegram.">
</picture>

En el repo anoto también lo que se rompe y cómo lo encontré. Por ejemplo, un `apt upgrade` deshizo un arreglo mío sin avisar y el DNS falló recién tres días después, al reiniciar. Lo encontré comparando la fecha de cambio del archivo con el log de apt.

**[Ver la configuración y los problemas resueltos](https://github.com/tizimessina/homelab)**

## Proyectos de la facultad

<table>
<tr>
<td width="50%" valign="top">
<a href="https://aeroeb.alwaysdata.net"><img src="img/aeroeb.webp" width="100%" alt="Listado de vuelos de AeroEB con precio, asientos y filtros."></a>
<h3>AeroEB</h3>
<p>Junta los vuelos de varias aerolíneas para buscarlos, compararlos y reservarlos. Sus 74 páginas pasan el validador del W3C sin errores. Lo hicimos entre cuatro.</p>
<p><code>PHP sin frameworks</code> <code>MySQL</code> <code>Bootstrap</code></p>
<p><b><a href="https://aeroeb.alwaysdata.net">Abrir</a></b> · <b><a href="https://github.com/tizimessina/entornos-graficos-messina-costantini-burgos-beccaria">Código</a></b></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/JereC4/TP-DSW-2025-3k03-Messina-Costantini-Enrico"><img src="img/agroapp.webp" width="100%" alt="Catálogo de AgroApp con datos de ejemplo: servicios de siembra y cosecha con precio por hectárea."></a>
<h3>AgroApp</h3>
<p>Conecta a productores con contratistas rurales que ofrecen siembra, cosecha o pulverización por hectárea. Tiene tests unitarios, de integración y de punta a punta. La hice con Jeremías Costantini.</p>
<p><code>TypeScript</code> <code>React</code> <code>Express</code> <code>Prisma</code> <code>MySQL</code></p>
<p><b><a href="https://github.com/JereC4/TP-DSW-2025-3k03-Messina-Costantini-Enrico">Código</a></b></p>
</td>
</tr>
</table>

En octubre de 2026 compartimos el **segundo puesto entre 13 equipos** en [TecnoHack](https://tecnohack26.vercel.app/), de la UTN Rosario, con una propuesta para sacar los camiones del centro en hora pico.

## Con qué trabajo

- **Programo** en TypeScript, React, Node, Express, PHP, PostgreSQL, MySQL y Prisma.
- **Pruebo** con Vitest, Playwright y GitHub Actions.
- **Publico** con Linux, Docker, Caddy y Cloudflare Tunnel.

¿Tenés un puesto o un negocio que necesita un sistema? **[Escribime desde mi sitio](https://tizimessina.com.ar/es/)**.
