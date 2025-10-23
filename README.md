## ✨ Características Principales

* **Diseño Mobile-First:** La maquetación está pensada primero para móviles y escala a escritorio.
* **Efecto "Glassmorphism":** La descripción de la tarjeta usa `backdrop-filter: blur()` para crear un efecto de vidrio esmerilado sobre la imagen.
* **Animación de "Cortina":** La descripción aparece con una suave animación `transform: translateY(100%)`.
* **Animación en Cascada:** El texto y los íconos dentro de la descripción aparecen con un `transition-delay` para un efecto escalonado.
* **Interacción Dual (Hover/Tap):**
    * **Escritorio:** Responde al `:hover` del mouse.
    * **Móvil:** Responde al `tap` (toque) y mantiene el estado abierto.

---

## 🧠 El Desafío Técnico: Interacción Dual con CSS Puro

El reto principal era solucionar el mal comportamiento del `:hover` en pantallas táctiles y el `:active` (que obliga a mantener presionado).

Este proyecto resuelve el problema usando **CSS puro**, sin necesidad de JavaScript, combinando varias técnicas modernas:

1.  **Media Query `@media (hover:hover)`:** Se usa para separar la lógica. Los estilos de `:hover` solo se aplican a dispositivos que *realmente* pueden hacer hover (como un mouse).
2.  **El "Radio Hack" (`input` + `label`):** En dispositivos sin hover (móviles), la interacción se controla con un `<input type="radio">` oculto.
    * Toda la tarjeta (`<label>`) activa el `input` al ser tocada.
    * El estado `:checked` del radio se usa para mantener la tarjeta "abierta".
    * Como todos los inputs comparten el mismo `name`, solo una tarjeta puede estar activa a la vez.
3.  **Prevención de Conflicto:** Se utiliza `pointer-events` dentro de la media query de hover para *desactivar* el "radio hack" en escritorio, evitando que las tarjetas se queden "atascadas" en el estado `:checked` al hacer clic.

---

## 🛠️ Stack Tecnológico

* **HTML5** (Semántico, usando la técnica de `label` + `input`)
* **CSS3** (Moderno, con `clamp()`, `dvw`, `backdrop-filter` y Media Queries avanzadas)