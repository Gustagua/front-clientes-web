# Clientes Web - Portal de Clientes

Portal web para clientes de Gustagua.

## Overview

| Aspecto | Detalle |
|---------|---------|
| Plataforma | Flutter Web |
| Usuarios | Clientes finales |
| Modo | Online |
| Ubicación | `apps/clientes/web/` |

## Características Clave

- 📊 Dashboard de servicios contratados
- 🏊 Estado de piscinas (si tiene piletería)
- 📋 Historial de reportes
- 💰 Presupuestos y facturas
- 🛒 Pedidos de productos

---

## Funcionalidades por Servicio

### Piletería
- Ver estado actual de piscinas
- Histórico de reportes
- Datos de IoT en tiempo real
- Alertas y notificaciones

### Stock
- Catálogo de productos disponibles
- Realizar pedidos
- Historial de compras

### Trabajos
- Ver proyectos activos
- Estado de mantenimientos
- Aprobar presupuestos

### Facturación
- Ver facturas emitidas
- Estado de pagos
- Descargar documentos

---

## Arquitectura

```
lib/
├── core/
├── domain/
│   ├── entities/
│   └── repositories/
├── application/
│   └── usecases/
├── data/
│   ├── datasources/
│   └── repositories/
└── presentation/
    └── features/
        ├── dashboard/
        ├── pools/
        ├── orders/
        ├── projects/
        └── billing/
```

---

## Permisos

Los permisos dependen del tipo de cuenta y rol del usuario:

### Cuenta Individual
Acceso completo a todos los servicios contratados.

### Cuenta Empresa
Permisos granulares por usuario:

```
pileteria.ver          # Ver estado de piscinas
pileteria.reportes     # Ver reportes detallados
pileteria.iot          # Ver datos IoT
pileteria.incidentes   # Reportar incidentes

trabajos.ver           # Ver proyectos
trabajos.presupuestos  # Ver presupuestos
trabajos.aprobar       # Aprobar presupuestos

stock.ver              # Ver catálogo
stock.comprar          # Realizar pedidos
stock.historial        # Ver historial
```

---

## TODO

> Esta documentación está en desarrollo. Secciones pendientes:
> - Flujo de onboarding
> - Notificaciones push
> - Integración de pagos
> - Multi-idioma
