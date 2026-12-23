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

El domingo nadie quiere estar buscando un archivo durante el canto de entrada. OurWorship te deja poner todo en orden
antes, y durante la celebración solo apretás «Siguiente».

## Qué podés hacer

- **Mostrar letras y lecturas en su momento.** Las cargás como láminas y las pasás con un botón.
- **Seguir la celebración momento por momento.** Cada parte figura con lo que dura, así el que ayuda ese día sabe
  qué sigue.
- **Ordenar las canciones de antemano.** Con el volumen a mano.
- **Pasar del altar al ambón con un clic.** Cada cámara es una miniatura.
- **Llegar a los que no pudieron ir.** Transmitís por YouTube o Facebook, grabás la celebración y compartís una
  página con las familias.
- **Pedir lo que necesitás con tus palabras.** «Buscá las lecturas del domingo y ponelas en orden», «Poné el salmo
  en letra más grande». El asistente incluido lo hace.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

## Arrancá con una celebración armada, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Misa** | Lecturas, cantos y homilía |
| **Culto con alabanza** | Letras en pantalla y mensaje |
| **Casamiento** | Entrada, votos y familia lejos |
| **Otra celebración** | Bautismo, oración o fiesta patronal |

Cinco pasos te llevan desde las lecturas hasta la grabación: preparar, música, probar, celebrar y terminar.

Cuatro temas cambian todo el aspecto con un clic: Vitral, Adviento, Piedra y Vigilia.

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
