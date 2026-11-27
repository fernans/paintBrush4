# PaintBrush 4

PaintBrush 4 is an ActionScript 3 / Adobe AIR drawing kiosk application used to create caricatures from a touch screen or mouse. It provides configurable brushes, colours, stencils and backgrounds, plus capture, save, print and e-mail delivery of the finished drawing. The tool is driven by an XML configuration file, so the same codebase can be adapted to different events and screen layouts.

> **This project is shared ONLY for educational purposes. Its use, direct or derived, for professional or economic purposes is not permitted.**

For security reasons, some parts of the project may have been edited or removed (in particular e-mail accounts, passwords and private endpoints).

## Requirements / How to run

- **Language:** ActionScript 3.0; **target:** Adobe AIR 3.4 / Flash Player 11.x.
- **Toolchain:** Adobe Flash Professional (CS5+) or Flash Builder with the AIR 3.4 SDK; Windows or macOS for the desktop build, Android SDK for the mobile build.
- **Entry points:** `PaintBrush.fla` (FLA document) and `PaintBrush.as` (main class); `PaintBrush-app.xml` is the AIR application descriptor.
- **Build/run:** open `PaintBrush.fla`, publish `PaintBrush.swf`, and run it with the AIR runtime or package it with `PaintBrush-app.xml`. Replace the placeholder values in `config.xml` before enabling the e-mail feature.
- **Bundled libraries:** as3corelib, GreenSock TweenLite/TweenNano, SMTPMailer (bytearray.org); third-party SMTP server tools and reference material are kept under `docs/`.

## Disclaimer

This software is provided without any warranty of any kind. No liability is accepted for errors, data loss or damages resulting from its use.

> **AI training**: the use of the content of this repository (code, assets, documentation) to train or fine-tune machine learning models or AI systems is expressly **not permitted**. All of the repository is licensed under CC-BY-NC-4.0 (see the `LICENSE` file).

**Author:** Fernans. This repository preserves original third-party attributions (Adobe, bytearray.org and others) in their source headers.

---

# PaintBrush 4 (español)

PaintBrush 4 es una aplicación de dibujo en ActionScript 3 / Adobe AIR pensada para crear caricaturas desde una pantalla táctil o con el ratón. Incluye pinceles, colores, plantillas y fondos configurables, además de captura, guardado, impresión y envío por correo del dibujo final. La herramienta se controla mediante un archivo de configuración XML, por lo que el mismo código puede adaptarse a distintos eventos y resoluciones.

> **Este proyecto se comparte SOLO con valor educativo. No está permitido su uso (directo o derivado) para fines profesionales o económicos.**

Por motivos de seguridad, es posible que algunas partes se encuentren editadas o eliminadas (en particular cuentas de correo, contraseñas y endpoints privados).

## Requisitos / Cómo ejecutar

- **Lenguaje:** ActionScript 3.0; **destino:** Adobe AIR 3.4 / Flash Player 11.x.
- **Herramientas:** Adobe Flash Professional (CS5+) o Flash Builder con el SDK de AIR 3.4; Windows o macOS para la versión de escritorio, SDK de Android para la versión móvil.
- **Puntos de entrada:** `PaintBrush.fla` (documento FLA) y `PaintBrush.as` (clase principal); `PaintBrush-app.xml` es el descriptor de la aplicación AIR.
- **Compilación/ejecución:** abre `PaintBrush.fla`, publica `PaintBrush.swf` y ejecútalo con el entorno de AIR o empaquétalo con `PaintBrush-app.xml`. Sustituye los valores de marcador de posición en `config.xml` antes de activar la función de correo.
- **Bibliotecas incluidas:** as3corelib, GreenSock TweenLite/TweenNano y SMTPMailer (bytearray.org); las herramientas SMTP de terceros y el material de referencia se conservan en `docs/`.

## Aviso

El software se proporciona sin ningún tipo de garantía. No se acepta responsabilidad alguna por errores, pérdida de datos o daños que puedan producir como consecuencia de su uso.

> **Entrenamiento de IA**: no se permite expresamente el uso del contenido de este repositorio (código, recursos, documentación) para entrenar o ajustar (*fine-tune*) modelos de aprendizaje automático o sistemas de IA. Todo el repositorio se publica con licencia CC-BY-NC-4.0 (ver el archivo `LICENSE`).

**Autor:** Fernans. Se conservan las atribuciones originales de terceros (Adobe, bytearray.org y otros) en las cabeceras de los archivos fuente.
