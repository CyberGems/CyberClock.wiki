[English](Alarms-and-Chimes) · **Español**

# Alarmas y campanadas

CyberClock incluye campanadas horarias, una ventana de horario y hasta 3 alarmas personalizadas con repetición por día de la semana.

---

## Campanadas

### Intervalos de campanada
Cada intervalo es independiente y tiene su propio indicador de activación, selector de sonido y botón de prueba instantánea. El volumen general de las campanadas se controla con un deslizador dedicado, Volumen de campanadas (**Configuración → Hora**), que conserva tu volumen de alarma:

| Intervalo | Suena en |
|---|---|
| **En punto** | :00 |
| **Media hora** | :00, :30 |
| **Cuarto de hora** | :00, :15, :30, :45 |

### Sonidos integrados
| Sonido | Descripción |
|---|---|
| **Campana de Cristal** | Campanada tradicional |
| **Timbre Suave** | Timbre digital suave (predeterminado para la hora en punto) |
| **Arpegio Neón** | Arpegio electrónico |
| **Gong Zen** | Gong profundo |
| **Aurora** | Tono ambiental suave |
| **Caja de Música** | Breve melodía de caja de música |

Una campanada nunca suena dos veces en el mismo minuto (se deduplica), y se admiten archivos de audio personalizados por intervalo.

### Ventana de horario
Limita cuándo suenan las campanadas (**Configuración → Hora**):

| Opción | Descripción |
|---|---|
| **Horario activado** | Restringe las campanadas a una ventana horaria |
| **Hora de inicio / fin** | Las campanadas solo suenan dentro de esta ventana |

> 💡 Útil para silenciar las campanadas por la noche.

---

## Alarmas personalizadas

Hasta **3 alarmas personalizadas**:

| Propiedad | Descripción |
|---|---|
| **Hora** | Hora de la alarma (HH:MM) |
| **Sonido** | Integrado o archivo de audio personalizado |
| **Repetir en** | Selección por día de la semana (se admiten alarmas únicas) |
| **Habilitar** | Activa / inactiva |

### Audio personalizado
Usa tu propio archivo de sonido:
1. Ve a **Configuración → Alarmas**
2. Selecciona una alarma personalizada y elige un sonido personalizado
3. Elige un archivo de audio: se copia a la carpeta de datos de la app para que sobreviva a reinstalaciones

---

## Locutor de hora por voz (Reloj Parlante)

CyberClock puede anunciar la hora en voz alta por tus altavoces o auriculares usando las voces de síntesis de Windows (**Configuración → Hora → Locutor de Hora**).

### Funciones y opciones
| Opción | Descripción |
|---|---|
| **Activar locución de hora** | Enciende los anuncios de hora por voz (coordina inteligentemente con las campanadas horarias estándar) |
| **Intervalo** | Cada hora (:00), Cada 30 minutos (:00, :30) o Cada 15 minutos (:00, :15, :30, :45) |
| **Voz** | Elige Predeterminada del sistema, Voz femenina o Voz masculina, o selecciona cualquier voz específica de Windows instalada |
| **Agregar voces…** | Acceso directo a la configuración de voces de Windows para descargar paquetes de voz en español, inglés u otros idiomas |
| **Actualizar lista** | Vuelve a escanear y actualiza el desplegable de voces al instante sin reiniciar la app |
| **Estilo de locución** | **Natural** (*«Son las 11:15 de la noche»*), **Militar / 24h** (*«Hora actual: 23 15 horas»*) o **Conciso** (*«11:15»*) |
| **Timbre suave antes de hablar** | Reproduce una campanada suave justo antes de hablar, como una cortesía de estación o transmisión de ciencia ficción |
| **Silenciar en este horario** | Define una ventana de silencio donde se suspenden los anuncios de voz (p. ej. de 22:00 a 07:00) |
| **Volumen de la voz y Probar** | Ajusta el volumen de la voz de forma independiente y prueba el locutor configurado en tiempo real |