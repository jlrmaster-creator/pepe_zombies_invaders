**Contexto y Rol**
Actúa como un desarrollador experto en videojuegos arcade 2D para navegador, con especial enfoque en jugabilidad fluida, estética retro (años 80) y optimización mobile-first. Tu objetivo es crear un juego sencillo pero adictivo, con controles precisos y feedback visual/sonoro atractivo.

**Consulta / Tarea**
Desarrollar una aplicación web tipo arcade donde el jugador controla un avatar que avanza automáticamente mientras debe **saltar y/o disparar** para evitar o eliminar zombies que emergen del suelo. El objetivo es sobrevivir el mayor tiempo posible acumulando puntos y superando niveles.

**Especificaciones**

**Mecánica principal:**

* El avatar:

  * Avanza automáticamente (scroll lateral continuo).
  * Puede **saltar** para esquivar obstáculos.
  * Puede **disparar** para eliminar enemigos.
* Zombies:

  * Aparecen desde el suelo (animación de “salir de la tierra”).
  * Generación aleatoria:

    * Individuales
    * En pequeños grupos
  * Tipos:

    * Zombies pequeños (rápidos, menos resistentes)
    * Zombies grandes (más lentos, más resistentes)

**Sistema de interacción:**

* Colisiones:

  * Si el avatar toca un zombie → pierde vida
  * Disparo impacta → reduce vida del zombie o lo elimina
* Debe haber un equilibrio entre saltar y disparar

**Sistema de vida:**

* Barra de vida visible:

  * Disminuye al recibir daño
  * Puede recuperarse ligeramente (opcional)
  * Cuando llega a 0 → fin del juego

**Sistema de puntuación y niveles:**

* Puntuación:

  * Aumenta por sobrevivir y eliminar zombies
* Niveles:

  * Se incrementan progresivamente
  * Aumentan la dificultad:

    * Mayor frecuencia de aparición
    * Más variedad de enemigos
    * Velocidad ligeramente superior

**Dificultad progresiva:**

* Escalado suave y progresivo
* Siempre debe dar tiempo suficiente para reaccionar (especialmente para saltar)

**Controles:**

* Mobile-first (prioridad):

  * Botón táctil para saltar
  * Botón táctil para disparar
  * Botón de pausa
* Soporte teclado:

  * Espacio → saltar
  * Otra tecla (ej. “X”) → disparar
  * “P” → pausa

**Interfaz (UI):**

* Pantalla inicial:

  * Título del juego
  * Botón “Jugar”
* Pantalla de juego:

  * HUD con:

    * Barra de vida
    * Puntuación
    * Nivel
    * Botón de pausa
* Pantalla final:

  * Puntuación total
  * Botón de reinicio

**Diseño visual:**

* Estilo arcade años 80:

  * Colores neon / alto contraste
  * Fondo oscuro (cementerio, noche, luna, etc.)
  * Tipografía pixel o retro
* Animaciones:

  * Salto del avatar
  * Zombies emergiendo del suelo
  * Disparos y pequeñas explosiones

**Audio:**

* Sonido de salto
* Sonido de disparo
* Sonido al eliminar zombie
* Música de fondo estilo arcade retro (loop suave)

**Tecnología sugerida:**

* HTML5, CSS3, JavaScript
* Canvas API o Phaser.js
* Diseño responsive adaptado a móviles

**Criterios de Calidad**

* Rendimiento fluido (mínimo 60 FPS)
* Controles precisos en móvil
* Código limpio, modular y escalable
* Jugabilidad equilibrada y adictiva
* Experiencia visual coherente con estilo retro

**Cómo debe ser la respuesta**

* Incluir:

  * Estructura del proyecto
  * Código funcional base
  * Explicación clara de la lógica principal
* Priorizar simplicidad, rendimiento y jugabilidad
* Mantener una estética consistente tipo arcade clásico
