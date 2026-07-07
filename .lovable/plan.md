
# Rediseño UX Premium — Pantalla Perfil

## Diagnóstico actual

Al agregar la tarjeta de "Plan / Próximo pago / Historial de pagos" justo debajo del header, la pantalla ahora tiene **dos bloques compitiendo por la atención** (la píldora "Inscripción Activo" en el header y la card de membresía debajo), información **duplicada** (estado de inscripción aparece dos veces), y una jerarquía visual rota: el usuario ya no sabe qué es lo primero importante. Además, "Historial de pagos" queda enterrado como sub-acción cuando debería ser una acción secundaria clara.

## Principios de rediseño

1. **Una sola fuente de verdad para el estado de membresía** — eliminar duplicación.
2. **Jerarquía en 3 niveles**: Identidad → Membresía (acción principal) → Datos personales → Identidad artística → Configuración.
3. **Densidad premium**: menos ruido, más aire, tipografía como protagonista (consistente con el estilo editorial serif ya presente).
4. **Acciones claras**: pago = acción primaria destacada; historial = acción secundaria discreta.

## Cambios propuestos

### 1. Header simplificado
- Mantener avatar, nombre (serif), disciplina y "Nivel · Miembro desde".
- **Eliminar** la píldora "● Inscripción Activo" del header (se moverá a la card de membresía como única fuente).

### 2. Nueva sección "MEMBRESÍA" (reemplaza la card actual de pagos)
Card premium unificada con estructura clara:

```text
MEMBRESÍA                                    
┌─────────────────────────────────────────┐
│  Plan Intermedio          [● Activo]    │  ← estado aquí, único lugar
│  ─────────────────────────────────────  │
│  Próximo pago                           │
│  15 Agosto 2026 · €45                   │  ← añadir monto si aplica
│                                         │
│  [   Gestionar pago   →   ]             │  ← CTA primario (gold)
│                                         │
│  Historial de pagos              ›      │  ← link discreto, no card
└─────────────────────────────────────────┘
```

- CTA primario "Gestionar pago" en `bg-gold text-white`, ancho completo, redondeado, con ícono `CreditCard`.
- "Historial de pagos" pasa a ser un link de texto pequeño con chevron, dentro de la misma card (no card separada).
- Si `hasPendingPayment` es true, mostrar banner sutil arriba del CTA con tono ámbar y cambiar el CTA a "Pagar ahora".

### 3. Información personal
Sin cambios estructurales. Solo pulir el toggle "Editar/Guardar" para que el estado "Guardar" sea visualmente más afirmativo (fondo olive suave cuando está en modo edición).

### 4. Contacto de emergencia
Sin cambios — el patrón acordeón funciona bien.

### 5. Tu identidad en pista
Sin cambios — es una sección distintiva y bien resuelta.

### 6. Configuración
Mantener las 3 filas. **Separar visualmente "Cerrar sesión"** con un pequeño margen superior extra o moverla fuera de la card, como link de texto centrado al final (patrón iOS/premium apps). Esto reduce el riesgo de tap accidental y jerarquiza mejor.

### 7. Espaciado y ritmo
- Aumentar el espacio vertical entre secciones a `space-y-8` para respiración editorial.
- Section headers en `uppercase tracking-[0.18em] text-gold text-[11px]` (ya presente) — verificar consistencia en la nueva sección Membresía.

## Detalles técnicos

- **Archivo único a modificar**: `src/routes/_tabs/perfil.tsx`.
- Eliminar la píldora de estado del header (líneas del bloque `StatusPill` en el header).
- Reemplazar el JSX de la card de pagos actual por la nueva card unificada de Membresía.
- Reutilizar `PremiumCard`, `SectionHeader`, `StatusPill` (tono `dark` para activo).
- Añadir un componente local `PrimaryButton` (o inline) con el estilo gold para el CTA.
- Mover "Cerrar sesión" fuera de la card de Configuración como link centrado (`text-charcoal/60 text-sm`) debajo de la card.
- No tocar `mock/data`, no tocar componentes compartidos, no tocar lógica de negocio — solo capa de presentación.

## Fuera de alcance
- No se implementa la lógica real de pagos ni la pantalla de historial.
- No se cambia el sistema de tokens (colores olive/gold/ivory/charcoal ya definidos).
- No se toca la navegación de tabs.
