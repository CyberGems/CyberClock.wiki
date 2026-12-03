[English](Clock) · **Español**

# Reloj

CyberClock ofrece visualización de hora analógica y digital con animaciones suaves, además de un nombre de reloj personalizable.

---

## Reloj analógico

### Diseños de esfera
- Elige entre 10 diseños de esfera analógica: Segmentos, Minimalista, Clásica, HUD, Cuántica, Cronógrafo, Matriz Hex, Núcleo Reactor, Circuito PCB y Corona de Gemas.
- **Corona de Gemas** añade un bisel facetado iluminado con el tinte de acento elegido, índices de gema y un barrido de brillos animado.

### Renderizado
- Renderizado en canvas para una animación suave
- Colores de acento neón para las manecillas e índices, siguiendo el tema activo
- Movimiento suave del segundero (no basado en tics)

### Elementos del reloj
| Elemento | Descripción |
|---|---|
| **Manecilla de horas** | Manecilla corta y gruesa |
| **Manecilla de minutos** | Manecilla larga de grosor medio |
| **Segundero** | Manecilla larga y fina con resplandor neón |
| **Índices de hora** | 12 índices principales |
| **Índices de minutos** | 60 índices secundarios |
| **Punto central** | Tapa decorativa del centro |

### Ocultar el reloj analógico
El reloj analógico puede ocultarse en el modo completo (**Configuración → Modo Full**): el panel del calendario ocupa entonces todo el ancho de la vista Inicio.

- Los mismos interruptores están en el menú **Más opciones** de la barra de título, bajo *Ampliar reloj digital / Ocultar reloj análogo / Ocultar calendario*, junto a los grip laterales de la vista Inicio.
- El reloj análogo y el calendario no pueden ocultarse a la vez: ocultar uno cuando el otro está oculto lo vuelve a mostrar.
- Esto afecta solo a la vista Inicio del modo completo.

---

## Pantalla digital

### Funciones
- **Fuente:** Space Grotesk con celdas de dígitos de ancho fijo para una alineación estable

### Formatos de hora
| Formato | Ejemplo |
|---|---|
| **12 horas** | `11:45:30 PM` |
| **24 horas** | `23:45:30` |

---

## Reloj ampliado

Haz clic en el reloj o la fecha de la barra de título en el modo completo para llenar toda la pantalla con el reloj digital:

- **Saludo** con el nombre opcional definido en **Configuración → General → Toque personal**
- **Barra de progreso de segundos** que se llena una vez por minuto; aquí los segundos se muestran siempre, de forma independiente al interruptor **Mostrar Segundos**
- **Línea de próxima alarma** cuando hay una alarma programada
- **Texto de la marca** con el mismo barrido de brillo por letras que la esfera analógica; haz clic para editar el nombre en **Configuración → Modo Full**, igual que en el reloj analógico

Vuelve al panel con **Esc**, el botón de flecha de la esquina o un clic en el fondo; hacer clic sobre el reloj mismo lo mantiene abierto.

- Un **botón de Modo Mini** se sitúa a su lado, así puedes pasar al mini sin salir del reloj, y el reloj ampliado sigue abierto al volver.
- El estado se recuerda entre reinicios: si cierras CyberClock con el reloj ampliado, el modo completo vuelve directamente a él.
- Respeta el formato de hora, el acento del tema y el idioma activos.

---

## Saludo de bienvenida

El modo completo puede mostrar un mensaje de bienvenida según la hora junto a la marca CyberClock al abrirse. Añade un nombre opcional en **Configuración → General → Toque personal** para personalizarlo, por ejemplo **Buenos días, Carlos**.

---

## Texto de la marca

Una marca personalizada reemplaza el texto **CYBERGEMS** predeterminado junto al reloj:
- Edítalo en **Configuración → Modo Full → Texto de la marca**
- Un **icono de restaurar** en línea devuelve la marca predeterminada
- Se muestra en el modo completo y en las skins del Modo Mini que lo muestran

---

## Opciones de pantalla

| Opción | Dónde | Descripción |
|---|---|---|
| **Formato de hora** | Configuración → Modo Full | 12H / 24H para la pantalla digital |
| **Mostrar segundos** | Configuración → Modo Full | Activa o desactiva los segundos de la pantalla digital (el reloj ampliado los muestra siempre) |
| **Texto de la marca** | Configuración → Modo Full | Marca personalizada con restauración en línea |
| **Ocultar reloj analógico** | Configuración → Modo Full | Da al calendario todo el ancho (modo completo) |

> 💡 Escape o Intro cierra el panel de Configuración desde cualquier lugar.