# 💎 Veronik Balance

> **Versión actual:** `1.2.0` · **Última actualización:** 14 de diciembre de 2026

![Versión](https://img.shields.io/badge/versi%C3%B3n-1.2.0-714553?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-3C4444?style=flat-square)
![Servidor](https://img.shields.io/badge/PostgreSQL-red%20local-5C7A6B?style=flat-square)

**[⬇️ Descargar la última versión](https://github.com/adancortes-ing/veronik-balance-releases/releases/latest)**

---

## 🌸 ¿Qué es Veronik Balance?

**Veronik Balance** es una aplicación de escritorio local diseñada especialmente para **Veronik Diseños**, un emprendimiento de bisutería hecha a mano y reventa de artículos.

El objetivo principal es resolver el problema común de mezclar el dinero personal con el del negocio:

* 🎯 **Ganancia real:** te muestra cuánto ganó el negocio en verdad, sin fórmulas contables complicadas.
* 📦 **Compra de materiales:** registra las compras de insumos para cotizar tus piezas y descontar el gasto una sola vez.
* 💵 **Caja del negocio separada:** mantiene el efectivo operativo protegido de los gastos o retiros personales.
* 🤝 **Bitácora de préstamos:** lleva el control claro de préstamos a conocidos sin revolver ese dinero con las ventas del negocio.
* 🏠 **En tu red local:** guarda todo en el motor PostgreSQL de tu red (o del propio equipo), con respaldos automáticos en el servidor.

---

## 🌟 Características principales

* 💰 **Control financiero sin complicaciones:** calcula tu beneficio real descontando automáticamente gastos y compras de material.
* 🧮 **Cotizador inteligente de piezas:** calcula el precio justo de tus accesorios según los materiales que usas y el costo de tu mano de obra.
* 🛍️ **Punto de venta rápido y flexible:** registra ventas de varios artículos en un solo ticket, incluyendo ventas improvisadas de artículos no catalogados.
* 🔄 **Existencias flexibles:** el sistema calcula las piezas disponibles y te avisa cuándo conviene refabricar, sin bloquear nunca una venta por falta de stock.
* 📝 **Préstamos personales al día:** lleva el registro de quién te debe, los abonos recibidos y el total adeudado por persona.
* 📊 **Reportes en PDF:** Genera e imprime tu balance general, estado de caja y productos más rentables en cualquier momento.
* 🧭 **Panel que responde lo importante:** cuánto hay en caja, cuánto puedes retirar sin descapitalizar el negocio, cómo van las ventas del mes y qué pide atención hoy.
* 🗄️ **Respaldos en el servidor:** copias diarias, semanales y mensuales guardadas en la carpeta compartida, con restauración guiada.
* 🌗 **A tu gusto:** tema claro, oscuro o automático, y formularios en paneles laterales que no tapan tu trabajo.

---

## 🧩 Módulos del sistema

| Módulo | Nombre | ¿Qué puedes hacer aquí? |
| :--- | :--- | :--- |
| **M1** | 💵 **Caja y Movimientos** | Registrar saldo inicial, entradas de dinero, retiros personales, gastos del negocio, compras de material y consultar la ganancia real del mes o periodo. |
| **M2** | 💎 **Catálogo y Cotizador** | Guardar tus insumos, registrar productos (hechos a mano, reventa o personalizados) y usar la calculadora de precios para no regalar tu trabajo. |
| **M3** | 🛒 **Ventas y Existencias** | Realizar cobros rápidos, vender artículos libres, registrar salidas (regalos, muestras, mermas) y ver avisos de piezas por refabricar. |
| **M4** | 🤝 **Préstamos Personales** | Administrar la lista de deudores, anotar préstamos y abonos recibidos, sin afectar las cuentas del negocio. |

---

## 📸 Capturas

| Caja y movimientos |
| :---: | :---: |
| ![Panel de inicio con saldo, ventas del periodo y ganancia](screenshots/01-panel-inicio.png) | ![Movimientos con historial de caja, gastos y filtros](screenshots/02-caja-finanzas.png) |
| **Catálogo y cotizador** | **Ventas** |
| ![Cotizador con líneas de insumos y precio calculado](screenshots/03-catalogo-cotizador.png) | ![Venta con un ticket de varios artículos](screenshots/04-ventas.png) |
| **Préstamos** | **Reportes** |
| ![Bitácora de préstamos con deudores y saldo adeudado](screenshots/05-prestamos.png) | ![Reporte de balance en la vista previa](screenshots/06-reportes.png) |

> Las capturas usan datos de ejemplo y no muestran información real de nadie.

---

## 🚀 Instalación

1. Entra a la sección **[Releases](https://github.com/adancortes-ing/veronik-balance-releases/releases)** y descarga el instalador más reciente.
2. Ejecuta el archivo `VeronikBalance-1.2.0-win-x64.msi`.
3. Sigue el asistente de instalación (no necesitas permisos de administrador).
4. Al abrirla por primera vez, escribe en **Configuración → Servidor** los datos de tu base PostgreSQL y la ruta de la carpeta de respaldos con su usuario y contraseña.
5. Si vienes de la versión 1.0.0, importa tu archivo anterior antes de empezar a capturar.

**Requisitos:** Windows 10 u 11 de 64 bits y un servidor **PostgreSQL 17** accesible en la red local (puede ser el mismo equipo). No necesitas internet.

> ⚠️ **Aviso de Windows SmartScreen:** el instalador no está firmado con un certificado de código, así que Windows puede mostrar la advertencia "Windows protegió tu PC". Elige **Más información → Ejecutar de todas formas** solo si descargaste el archivo desde esta página oficial; puedes comprobar su integridad con el archivo `SHA256SUMS.txt` de la versión.

> 💡 Al actualizar, la aplicación conserva tus datos; aun así, el sistema crea un respaldo automático antes de cada migración.

---

## 🔐 Tus datos son tuyos

* **Sin cuentas ni contraseñas:** un solo usuario, sin registro en línea.
* **En tu servidor:** la información vive en la base PostgreSQL de tu red local.
* **Respaldo automático en el servidor:** copia diaria al abrir y cerrar (se conservan las últimas 7), más 4 semanales y 6 mensuales, sin duplicar si la base no cambió.
* **Copia manual cuando quieras:** exporta tu base de datos a una USB o carpeta.
* **Sin nube:** no se envía información a internet ni a servicios de terceros.

---

## 📋 Historial de versiones

Consulta el **[CHANGELOG](CHANGELOG.md)** para ver las novedades de cada versión, o la sección de **[Releases](https://github.com/adancortes-ing/veronik-balance-releases/releases)** para descargar versiones anteriores.

---

## 💬 Soporte

Si encuentras un problema o tienes una sugerencia, abre un **[reporte en Issues](https://github.com/adancortes-ing/veronik-balance-releases/issues)** indicando la versión que usas y los pasos para reproducirlo. Adjuntar una captura de pantalla ayuda mucho.

---

## 📄 Licencia

Este software es de uso libre y gratuito para **Veronik Diseños**, pero su código y su distribución están reservados. Todos los derechos reservados. Consulta **[LICENSE.txt](LICENSE.txt)** para las condiciones completas.

Desarrollado por **Adán Cortés · Corlogic**.
