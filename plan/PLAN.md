# PLAN — Sintenedor

> Plan de ejecución del coaching. Se actualiza en cada sesión.
> El estado actual vive acá y también en la memoria persistente (engram).

---

## ✅ R1 — Aprende desde el final (COMPLETADA)

## Fase actual: R2 — Reducción (EN CURSO)

### Esqueleto identificado (20% esencial de React)
- [x] Componente → piezas reutilizables (funciones)
- [x] Estado → instantánea de data que dispara re-render
- [x] Props → argumentos, solo lectura, padre → hijo
- [x] Eventos → onClick/onChange → handler → setter → re-render
- [x] Listas → .map() + key estable y única
- [ ] Última pieza: effects + fetching (de dónde sale la data, loading/error)

### Correcciones importantes (R3 Feynman)
- React es una **LIBRERÍA**, no framework (inversión de control).
- Al agregar una pizza, lo que cambia es el **CARRITO** (array + total), no la pizza.
- Props son argumentos de **SOLO LECTURA**; la data fluye padre → hijo.
- Las listas se renderizan con **.map()** (no `for`); la key debe ser id estable, **NUNCA index**.

### Pregunta pendiente (para retomar)
¿Cómo trae React datos desde afuera (mock API / servidor) y los mete al estado? ¿Y qué se muestra mientras no llegan (loading/error)?

### Objetivo final definido
Un producto completo, funcionando y desplegado, que el estudiante pueda **explicar y defender** en una entrevista.

### Camino elegido
**Camino 2: "Construí esto"** — evidencia real por sobre teoría.

- Descartado Camino 1 (algoritmos): ROI bajo para junior sin título en CS.
- Descartado Camino 3 (diseño de sistemas): timing equivocado para un primer laburo.

### Producto a construir
**Sintenedor** — app de comida rápida (pizza).

### Flujo del usuario (definido por el estudiante)
1. **Abrir app** → ir al menú lo más rápido y fluido posible. Diseño minimalista pero "super cool" y facilísimo de usar.
2. **Menú** → llamativo, provocativo, muy intuitivo. Escoger alimentos (pizza), agregar al carrito fácilmente. Agregar / eliminar productos.
3. **Checkout** → el sistema de pago guía al usuario para completar su info o registrarse breve y fluidamente. Guardar el pedido en base de datos.
4. **Ordenar pedido**.
5. **Seguimiento** → ver el estado del pedido en tiempo real hasta llegar a domicilio.

> Decisión del estudiante: **el backend lo hará por aparte.**

### Progreso de R1
- [x] Definir el objetivo final (producto que se defiende en entrevista).
- [x] Elegir camino de preparación (Construí esto).
- [x] Identificar features del producto (login, menú, pedidos).
- [x] Definir el flujo completo del usuario.
- [x] Definir alcance del MVP → **menú + carrito + checkout** (contra mock API).
- [x] Elegir stack técnico → **Vite + React (SPA pura)**. Next.js en ciclo posterior.
- [ ] Definir contrato de API (backend por aparte → mock).

### Definition of Done (primer ciclo)
Un usuario ve el menú, agrega/quita pizzas al carrito (con cantidades), ve el total actualizarse, y completa un checkout con registro breve que guarda el pedido en el mock. Responsive, desplegado, y el estudiante puede explicar cada línea de estado.

### Pendiente de decidir
- (Más adelante) TypeScript sí/no.
- Pagos reales y tiempo real → ciclos posteriores, con backend real.
