# Jomi Reports - Project Instructions

Este archivo contiene las directrices fundamentales para el desarrollo de Jomi Reports. Todas las interacciones y cambios en el código deben seguir estas reglas.

## 1. Arquitectura y Tecnologías
- **Framework:** Next.js (App Router).
- **Componentes:** Priorizar Server Components para la recuperación de datos. Usar Client Components solo cuando sea necesario (interactividad, hooks de React).
- **Estilos:** Tailwind CSS 4. Evitar estilos en línea o CSS Modules a menos que sea estrictamente necesario.
- **UI:** Usar Shadcn UI. Los nuevos componentes deben instalarse en `components/ui/` y seguir el patrón de composición.
- **Tipado:** TypeScript estricto. Evitar el uso de `any`.

## 2. Convenciones de Código
- **Componentes:** Usar PascalCase para archivos y nombres de componentes (ej. `ClientList.tsx`).
- **Funciones:** Usar camelCase.
- **Imports:** Agrupar imports de la siguiente manera:
    1. React/Next.js
    2. Librerías externas
    3. Componentes locales
    4. Utils/Lib
    5. Estilos/Tipos

## 3. Lógica de Negocio (Nutrición)
- Las fórmulas de cálculo se encuentran en `docs/`.
- Antes de implementar un nuevo cálculo, verificar si ya existe en un archivo de utilidades en `lib/`.
- Los cálculos complejos deben estar aislados en funciones puras y testeadas.

## 4. Flujo de Trabajo para Agentes
- **Investigación:** Antes de crear un nuevo componente, buscar en `components/ui` si existe algo similar.
- **Validación:** Después de cada cambio importante, verificar que el proyecto compile (`pnpm build`) y no tenga errores de lint (`pnpm lint`).
- **Documentación:** Mantener actualizados los archivos en `docs/product/` si se añaden nuevas funcionalidades.

## 5. Sprint 1 - Foco
El objetivo es el Dashboard del Nutricionista. No implementar login ni multi-tenancy en esta etapa a menos que se solicite explícitamente. Usar datos mockeados si la base de datos no está configurada aún.
