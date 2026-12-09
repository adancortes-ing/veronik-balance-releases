# 📋 Historial de versiones — Veronik Balance

Todas las versiones publicadas de **Veronik Balance**. Cada entrada resume lo que
cambió para la usuaria; los instaladores están en la sección
[Releases](https://github.com/adancortes-ing/veronik-balance-releases/releases).

El formato sigue la convención [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el versionado [SemVer](https://semver.org/lang/es/).

---

## [1.1.0] — 09/12/2026

La aplicación deja de guardar en un archivo local y pasa a trabajar contra una base
**PostgreSQL** en la red local, con respaldos automáticos en el servidor. Trae además
un panel rediseñado y una pantalla de carga que muestra la conexión real.

### Agregado

- **Persistencia central en PostgreSQL:** una sola base en el servidor de la red, con
  la conexión configurable desde la aplicación (host, puerto, base, usuario y
  contraseña cifrada). La migración del esquema se aplica al abrir, con copia previa.
- **Panel rediseñado** en cuatro filas: caja con lo retirable y la reserva, ventas de
  los últimos 14 días, últimos movimientos, gastos por categoría, productos que más
  dejan, stock bajo, capital dormido y dinero personal por cobrar.
- **Reserva de caja configurable** (0–90 %): el panel calcula cuánto puedes retirar sin
  descapitalizar el negocio.
- **Pantalla de carga** con conexión real en segundo plano y barra de progreso.
- **Modo sin conexión:** si el servidor no responde, la aplicación ofrece reintentar,
  abrir en solo lectura o salir, en lugar de mostrar un panel vacío.
- **Credenciales de la carpeta compartida:** la aplicación abre la sesión Samba con su
  propio usuario y contraseña (cifrados en el equipo), sin depender de que el
  explorador de Windows haya entrado antes a la carpeta.
- **Importador de datos de la 1.0.0** (`VeronikBalance.DbImport`) para llevar el archivo
  SQLite existente a la nueva base, con verificación de huellas por tabla.

### Cambiado

- El guardado de la configuración del servidor ya no depende de que la prueba de
  conexión tenga éxito: se escribe siempre y se avisa si el servidor no respondió.
- La ficha **Servidor** tiene un solo botón **Guardar configuración** al pie: escribe la
  conexión y la carpeta de respaldos con sus credenciales.
- La barra de estado muestra el último respaldo del servidor.
- El instalador ya no requiere permisos de administrador y la aplicación necesita un
  servidor PostgreSQL accesible en la red local.

### Corregido

- **Cierre inesperado al volver al panel** después de visitar otro módulo.
- **El menú lateral no marcaba** la sección activa al navegar desde una tarjeta del panel.
- **El campo de la meta mensual no mostraba el número** escrito.
- **Icono en la barra de tareas** ausente o tardío: identidad propia del proceso, splash
  fuera de la barra y el icono del ejecutable aplicado a la ventana.
- Anchos de cantidad y costo en los formularios de gasto, inventario y producto; el
  control de cantidad ya no corta los dígitos ni salta el cursor al inicio.

---

## [1.0.0] — 15/11/2026

Primera versión estable. Incluye los cuatro módulos del sistema operando de punta
a punta, reportes en PDF, respaldos automáticos e instalador para Windows.

### Agregado

- **Caja y finanzas:** saldo inicial, entradas de capital, retiros personales,
  ajustes, gastos operativos y compras de material con desglose de insumos.
- **Beneficio real:** cálculo de ganancia del periodo descontando gastos y
  compras de material una sola vez, sin doble conteo.
- **Catálogo:** productos de reventa, elaborados y personalizados, insumos con
  costo de referencia derivado del historial de compras, y recetas opcionales.
- **Cotizador:** cálculo de precio con tres estrategias (margen, factor
  multiplicador y mano de obra), líneas libres y guardado opcional como producto.
- **Ventas:** ticket unificado que mezcla artículos de distinta naturaleza, venta
  libre sin catálogo, precio editable por línea y cobro de contado.
- **Existencias:** stock calculado a partir de entradas y salidas, con motivos
  Producción, Ajuste y Stock Inicial; nunca bloquea una venta.
- **Salidas sin ingreso:** registro de regalos, muestras, uso personal y mermas.
- **Alertas de stock mínimo:** avisos de Resurtir o Refabricar con mínimo propio o
  global, que se apagan al reponer.
- **Préstamos personales:** deudores, préstamos, abonos, interés simple opcional
  (anual o mensual) y estados de condonado o incobrable, siempre fuera de la caja
  y del beneficio del negocio.
- **Panel de inicio:** indicadores del negocio y meta de venta semanal o mensual.
- **Reportes en PDF:** balance general, estado de caja y rentabilidad por producto.
- **Anulación global:** movimientos, gastos, compras y ventas se anulan sin
  borrarse, revirtiendo su efecto en saldo, beneficio, stock y alertas.
- **Respaldos:** copia automática diaria (últimas 7), más copias semanales (4) y
  mensuales (6), y exportación manual a USB o carpeta, con restauración guiada y
  confirmación explícita.
- **Instalador para Windows 10 y 11** de 64 bits, por usuario y sin dependencias
  externas.
- **Ficha Acerca de** con versión, desarrollador y marca.

### Notas de la versión

- La aplicación no requiere internet ni creación de cuentas.
- Las fechas de los movimientos son editables, pero no se aceptan fechas futuras.
- No se importan movimientos históricos anteriores al inicio de uso; solo el
  catálogo puede capturarse por adelantado.

---

## Cómo leer las versiones

| Tipo de cambio | Significado |
| :--- | :--- |
| **Mayor** (1.0.0 → 2.0.0) | Cambios que modifican reglas de negocio o la forma de trabajar. |
| **Menor** (1.0.0 → 1.1.0) | Funciones nuevas que no rompen lo existente. |
| **Parche** (1.0.0 → 1.0.1) | Correcciones de errores y ajustes de texto o interfaz. |
