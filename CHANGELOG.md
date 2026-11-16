# 📋 Historial de versiones — Veronik Balance

Todas las versiones publicadas de **Veronik Balance**. Cada entrada resume lo que
cambió para la usuaria; los instaladores están en la sección
[Releases](https://github.com/adancortes-ing/veronik-balance-releases/releases).

El formato sigue la convención [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el versionado [SemVer](https://semver.org/lang/es/).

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
