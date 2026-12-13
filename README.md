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
- **Proyecto.** Guardar descarga un archivo `.tesela` con las fotos originales, las máscaras, las calibraciones y el diseño, para seguir otro día o en otra computadora.

## Uso

**Opción A — online:** entrá a **[emilios81.github.io/tesela](https://emilios81.github.io/tesela/)**. No requiere instalación ni registro.

**Opción B — sin conexión:** descargá [`index.html`](index.html) (o el repositorio completo: **Code → Download ZIP**) y abrilo con doble clic en Chrome o Edge. Es un único archivo con todo su código; funciona sin internet. Solo los enlaces a las normas de las revistas necesitan conexión.

La guía completa, paso a paso, está en [`GUIA.txt`](GUIA.txt).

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
| 0.7 | Cuadrícula milimetrada, posición X/Y y ajuste a 1 mm |
| 0.6 | Alinear rótulos y posición de las escalas |
| 0.5 | Recortar conjunto con proporciones fijas |
| 0.4 | Pinceles de borrado y recuperación, recorte con tiradores |
| 0.3 | Catálogo de revistas y control de exportación |
| 0.2 | Abrir trabajos previos y primer perfil de revista |
| 0.1 | Fondo, calibración, armado y exportación |

## Licencia y cita

Código bajo licencia [MIT](LICENSE). Si usás Tesela en una publicación, podés citarlo con los datos de [`CITATION.cff`](CITATION.cff) (GitHub ofrece el formato en el botón **Cite this repository**).
