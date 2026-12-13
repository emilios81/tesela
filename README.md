# Tesela

**Composición de figuras científicas en el navegador: fondo, escalas, rótulos y normas de las revistas.**

[![Versión](https://img.shields.io/badge/versi%C3%B3n-0.7-145d56)](#versiones)
[![Licencia](https://img.shields.io/badge/licencia-MIT-5BBFB0)](LICENSE)
[![Sin instalación](https://img.shields.io/badge/sin%20instalaci%C3%B3n-100%25%20navegador-8A9BA8)](#uso)

<a href="https://latdaa.com.ar"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/latdaa-fondo-oscuro.png">
  <img src="assets/latdaa.png" alt="LATDAA · Laboratorio de Tecnologías Digitales Aplicadas a la Arqueología" width="300">
</picture></a>

Creado por **Dr. Emilio Villafañez** · Escuela de Arqueología (UNCA) · Fundación Azara · CONICET

### ▶ [Abrir Tesela](https://emilios81.github.io/tesela/)

*Interfaz en español e inglés · [English below](#english)*

*Las imágenes no salen de tu computadora: el programa no tiene permiso para conectarse a ningún servidor.*

---

## ¿Qué es Tesela?

Una tesela es cada pieza de un mosaico: la figura de un artículo también se arma con piezas sueltas, cada una en su lugar y a su escala.

Tesela arma las figuras de un artículo a partir de las fotos de las piezas: quita el fondo, calibra cada foto con una distancia conocida, ubica las piezas en una grilla con sus letras y barras de escala, y exporta la figura con el tamaño, la resolución y el formato que pide la revista.

- **Fondo.** Selección por color conectado al píxel elegido, con tolerancia, vista de máscara roja y pinceles para borrar y recuperar. No usa IA generativa: no redibuja la pieza.
- **Escalas.** Calibración con dos clics sobre una referencia. Escala común (las piezas conservan su tamaño relativo), individual (una barra por foto) o sin barra. Ocho estilos de barra y posición por filas o columnas.
- **Armado.** Rótulos, textos libres, recorte de cada foto y de la figura completa con proporciones fijas, cuadrícula milimetrada y ajuste a 1 mm.
- **Revistas.** Catálogo de 30 revistas de arqueología y antropología (35 perfiles) de Argentina, Bolivia, Brasil, Chile, Colombia, Costa Rica, Ecuador, México, Perú, Uruguay y *Latin American Antiquity*, cada una con el enlace a sus normas. Al aplicar una ficha se ajustan el tamaño de salida, la resolución y los avisos. Se pueden sumar revistas propias pegando sus normas.
- **Exportación.** JPG, PNG o TIFF, aviso cuando los píxeles de una foto no alcanzan para el tamaño elegido, copia en escala de grises y epígrafe en DOCX o TXT.
- **Idiomas.** Interfaz en español e inglés, con el botón **ES / EN** de la cabecera. La primera vez sigue el idioma del navegador.
- **Proyecto.** Guardar descarga un archivo `.tesela` con las fotos originales, las máscaras, las calibraciones y el diseño, para seguir otro día o en otra computadora.

## Uso

**Opción A — online:** entrá a **[emilios81.github.io/tesela](https://emilios81.github.io/tesela/)**. No requiere instalación ni registro.

**Opción B — sin conexión:** descargá [`index.html`](index.html) (o el repositorio completo: **Code → Download ZIP**) y abrilo con doble clic en Chrome o Edge. Es un único archivo con todo su código; funciona sin internet. Solo los enlaces a las normas de las revistas necesitan conexión.

La guía completa, paso a paso, está en [`GUIA.txt`](GUIA.txt) (en inglés: [`GUIDE.txt`](GUIDE.txt)).

> **Guardá seguido.** No hay guardado automático. Las fichas de revistas propias y las favoritas quedan en el navegador; usá **Revistas → Respaldar** para llevarlas a otra computadora.

## Límites

- Hasta 80 fotos por proyecto, 52 MP y 16 000 px de lado por foto. Salida de hasta 50 MP y 15 000 px por lado, según la memoria disponible.
- No corrige la perspectiva ni la profundidad: comprobá las medidas con una referencia independiente.
- La selección del fondo es binaria y puede dejar bordes dentados en objetos finos.
- La salida es sRGB del navegador. Si la revista pide CMYK, un perfil ICC o un canal único, completá esa conversión en un editor de imagen.
- Las fichas de revistas son una selección y no se actualizan solas. Revisá siempre las normas vigentes antes de enviar.

## Versiones

Cada versión está marcada en el historial (`v0.1` … `v0.7`); las anteriores se pueden descargar desde las [etiquetas](https://github.com/emilios81/tesela/tags).

Antes se llamaba **Lámina** (versiones 0.1 a 0.7). Tesela abre sin cambios los proyectos `.lamina` y los respaldos de revistas de esas versiones.

| Versión | Novedad principal |
|---|---|
| 0.7 | Cuadrícula milimetrada, posición X/Y y ajuste a 1 mm; interfaz en inglés |
| 0.6 | Alinear rótulos y posición de las escalas |
| 0.5 | Recortar conjunto con proporciones fijas |
| 0.4 | Pinceles de borrado y recuperación, recorte con tiradores |
| 0.3 | Catálogo de revistas y control de exportación |
| 0.2 | Abrir trabajos previos y primer perfil de revista |
| 0.1 | Fondo, calibración, armado y exportación |

## Licencia y cita

Código bajo licencia [MIT](LICENSE). Si usás Tesela en una publicación, podés citarlo con los datos de [`CITATION.cff`](CITATION.cff) (GitHub ofrece el formato en el botón **Cite this repository**).

---

## English

**Tesela** builds the figures for an article from photos of the pieces: it removes the background, calibrates each photo against a known distance, places the pieces on a grid with their letters and scale bars, and exports the figure at the size, resolution and format the journal asks for. A *tesela* (tessera) is each piece of a mosaic: a figure, too, is put together from separate pieces, each in its place and at its scale.

- **Open it** at **[emilios81.github.io/tesela](https://emilios81.github.io/tesela/)**, or download [`index.html`](index.html) and open it in Chrome or Edge; it works offline. Your images never leave your computer: the page is not allowed to connect to any server.
- **Language.** The interface is in Spanish and English: switch with the **ES / EN** button in the header. On the first visit it follows your browser's language.
- **Background.** Selection by connected colour with tolerance, a red mask preview and erase/restore brushes. No generative AI: the piece is never redrawn.
- **Scale bars.** Two-click calibration on a known reference. Shared scale bar (pieces keep their relative size), one bar per photo, or none. Eight bar styles, placed by rows or columns.
- **Layout.** Labels, free text, cropping of each photo and of the whole figure with fixed ratios, a millimetre grid and 1 mm snapping.
- **Journals.** A catalogue of 30 archaeology and anthropology journals (35 profiles) from Argentina, Bolivia, Brazil, Chile, Colombia, Costa Rica, Ecuador, Mexico, Peru, Uruguay and *Latin American Antiquity*, each linked to its guidelines. Applying a profile sets the output size, the resolution and the checks. You can add your own journals by pasting their guidelines.
- **Export.** JPG, PNG or TIFF, a warning when a photo lacks the pixels for the chosen size, a greyscale copy and the caption as DOCX or TXT.
- **Project.** Save downloads a `.tesela` file with the original photos, masks, calibrations and layout, to carry on another day or on another computer. There is no autosave.

The step-by-step guide is in [`GUIDE.txt`](GUIDE.txt).

**Limits.** Up to 80 photos per project, 52 MP and 16,000 px per side per photo. It does not correct perspective or depth. Output is the browser's sRGB. The journal profiles are a selection and are not updated automatically: always check the current guidelines before submitting.

Formerly called **Lámina** (versions 0.1 to 0.7); Tesela opens `.lamina` projects and journal backups unchanged.

Created by **Dr. Emilio Villafañez** · School of Archaeology (UNCA) · Fundación Azara · CONICET. Code under the [MIT](LICENSE) licence; citation data in [`CITATION.cff`](CITATION.cff).
