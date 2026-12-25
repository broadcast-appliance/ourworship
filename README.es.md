[English](README.md) · **Español**

<h1 align="center">OurWorship</h1>

<p align="center">
  <strong>La música, las lecturas y las cámaras, listas en un lugar.</strong><br>
  Poné las letras en pantalla, seguí la celebración y compartila con los que están lejos.
</p>

<p align="center">
  <img alt="Estado: beta" src="https://img.shields.io/badge/estado-beta-orange">
  <img alt="Windows y macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="Licencia: GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="La pantalla de inicio: plantillas, lo guardado y el asistente" src="docs/screenshots/es/start.jpg" width="860">
</p>

Nadie quiere estar buscando un archivo mientras todos esperan para cantar. OurWorship te deja poner todo en orden antes, y
durante la celebración alcanza con un botón grande que dice qué viene.

## Qué podés hacer

- **Mostrar la letra por estrofa.** Repetís el estribillo, salteás una estrofa o dejás la pantalla limpia con un botón.
- **Llevar la letra al proyector.** El mismo botón la pasa en la sala y en la transmisión, o solo en la sala. Elegís los colores y
  el tamaño; mientras la gente entra se ve el orden de hoy, y quienes cantan tienen su propio monitor.
- **Guardar los cantos una sola vez.** Quedan para todas las semanas, y los que ya tenías en otro programa se traen juntos.
  Al final, la lista de lo que se cantó sale lista para el informe de derechos.
- **Cuidar los silencios.** Marcás los momentos de oración: la pantalla queda limpia y no sale nada por error.
- **Tapar lo que no se transmite.** Un rato privado se tapa para las casas, imagen y sonido, y en la sala todo sigue.
- **Cuidar a quien no quiere salir.** Las caras se pueden tapar en la transmisión. Ayuda, y no reemplaza pedir permiso.
- **Imprimir la hoja del día.** El orden, las lecturas y quién lee cada una, en una hoja para repartir.
- **Dejar resuelto el vivo de cada semana.** Cargás los horarios una vez, y el de la próxima celebración queda
  armado en YouTube o en Facebook. Salir en vivo lo decidís vos.
- **Repetir la semana anterior.** Con un toque queda lista para la próxima fecha, desde el principio.
- **Terminar sin apuro.** Se tapan la imagen y el sonido antes de cortar: nadie escucha lo que se conversa después.
- **Darle a la familia solo los votos.** Cada momento queda anotado mientras se graba, lo marcás con un toque si querés, y al
  terminar se separa en su propio video, con la misma calidad.
- **Transmitir en privado.** Un casamiento o una despedida va por YouTube con un enlace que solo ve quien lo recibe, y su página
  también se cierra.
- **Dar una página para seguir la celebración.** El video, el orden, los avisos y los horarios, con letra que se
  puede agrandar. Se ve mientras el programa está abierto, y se puede guardar para subirla al sitio de la comunidad.
- **Dejarle el lugar a otro.** Una lista de nueve puntos dice qué falta antes de empezar, para quien lo hace por
  primera vez.
- **Pedir lo que necesitás con tus palabras.** «Buscá las lecturas de esta semana y ponelas en orden», «Agregá un
  canto para empezar». El asistente incluido lo hace.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

<p align="center">
  <img alt="La página que abre el público en su teléfono o su computadora" src="docs/screenshots/es/page.jpg" width="600">
</p>

## Arrancá con una celebración armada, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Celebración** | Cantos, lecturas y mensaje, en el orden de tu comunidad |
| **Culto con alabanza** | Letras en pantalla y mensaje |
| **Misa** | Lecturas, cantos y homilía |
| **Casamiento** | Entrada, votos y familia lejos |

Seis pasos te llevan desde los cantos hasta la grabación: preparar, música, la sala, el vivo, probar y terminar.

Cuatro temas cambian todo el aspecto con un clic: Vitral, Violeta, Piedra y Noche.

<p align="center">
  <img alt="La misma pantalla de inicio con otro tema" src="docs/screenshots/es/themes.jpg" width="860">
</p>

Las canciones y sus letras pueden tener derechos de autor. Fijate que puedas mostrar y transmitir las que uses.

## Probalo

> [!NOTE]
> Todavía no hay un instalador para bajar. El primero va a aparecer en **Releases**, en este repositorio.
> Mientras tanto se puede compilar.

Necesitás Windows 10 (1809) o posterior de 64 bits, o una Mac con Apple Silicon y macOS 13.3 o posterior.
Con los dos repositorios uno al lado del otro:

```bash
git clone https://github.com/broadcast-appliance/ourworship.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourworship/BASE)"
make deps
make app VERSION_ARCHIVO=../ourworship/version.json BUILD_DIR=build/ourworship
```

Estos comandos son para Mac. La
[guía para compilar](https://github.com/blairq/broadcast-appliance/blob/master/docs/es/compilar.md) dice qué
herramientas hacen falta antes y los pasos para Windows.

## Conviene saber

- **La ventana está en español y en inglés.** Al asistente le podés escribir en tu idioma.
- **El asistente usa una cuenta tuya:** Claude o Google Antigravity o, en «Avanzado», OpenCode o una clave de
  API. Todo lo demás anda sin él.
- **Es una beta.** Ensayá con tus equipos y tu conexión antes de algo importante.

## Cómo está hecho

OurWorship es una versión de [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), un estudio
libre de producción en vivo. Usa el mismo motor y muestra solo lo que hace falta para este trabajo. Este
repositorio guarda los ajustes de la versión; el código del programa, y el lugar para avisar de problemas o
colaborar, es el repositorio principal. Los archivos de acá se generan desde ahí, así que los cambios van allá.

## Licencia

Software libre, [GPL-3.0](LICENSE).
