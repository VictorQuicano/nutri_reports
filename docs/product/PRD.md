# Product Requirements Document (PRD) - Jomi Reports

## 1. Visión del Producto

Jomi Reports es una aplicación a medida diseñada para optimizar la gestión de datos y la visualización de progresos para nutricionistas. El objetivo principal es permitir que el profesional (Miguel) centralice la información de sus clientes y genere reportes visuales claros y profesionales basados en métricas antropométricas y de maduración.

## 2. Audiencia Objetivo

- **Nutricionista (Administrador):** Usuario principal que ingresa datos, gestiona clientes y analiza métricas.
- **Clientes (Lectores - Futuro):** En etapas posteriores, los clientes podrían tener acceso a sus propios reportes.

## 3. Alcance - Sprint 1 (MVP)

El objetivo del primer sprint es establecer la estructura base y permitir la visualización de métricas clave.

### 3.1. Funcionalidades Core

- **Gestión de Clientes:**
  - Listado de clientes registrados.
  - Ficha básica del cliente (Nombre, Edad, Sexo).
- **Tablero de Métricas:**
  - Visualización de datos basados en los archivos de Excel (Maduración, Fórmulas de Miguel).
  - Gráficos básicos de progreso (si aplica).
- **Visualización de Reportes:**
  - Pantalla dedicada para ver el resumen de estado de un cliente específico.

### 3.2. Requerimientos No Funcionales

- **Interfaz Limpia:** Diseño profesional y minimalista que facilite la lectura de datos numéricos.
- **Responsividad:** Accesible desde desktop y tablets (herramientas comunes en consulta).
- **Rendimiento:** Carga rápida de dashboards.

## 4. Stack Tecnológico

- **Framework:** Next.js 16 (App Router)
- **Lenguaje:** TypeScript
- **Estilos:** Tailwind CSS 4
- **UI Components:** Shadcn UI + Radix UI
- **Iconografía:** Tabler Icons
- **Gestión de Paquetes:** pnpm

## 5. Referencias de Lógica

La lógica de negocio se basa en los documentos proporcionados en la carpeta `docs/formulas/`:

- `1 Calculo de maduración.xlsx`
- `FORMULAS MIGUEL.docx`
- `Modelo.xlsx`
