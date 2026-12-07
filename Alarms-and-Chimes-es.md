[English](Alarms-and-Chimes) · **Español**

# Alarmas y campanadas

CyberClock incluye campanadas horarias y una vista de Alarmas para tantas alarmas como necesites: una vez, todos los días, entre semana, fines de semana o días seleccionados.

---

## Campanadas

### Intervalos de campanada
Solo hay un intervalo activo a la vez. Elegir En punto, Media hora o Cuarto de hora desactiva los demás, y cada intervalo conserva su selector de sonido, su botón de prueba instantánea y su archivo personalizado. El volumen general de las campanadas se controla con un deslizador dedicado, Volumen de campanadas, en **Configuración → Hora → Campanadas horarias**, que conserva tu volumen de alarma:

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
Limita cuándo suenan las campanadas (**Configuración → Hora → Campanadas horarias**):

| Opción | Descripción |
|---|---|
| **Limitar las campanadas a este horario** | Las campanadas solo suenan dentro de esta ventana; actívalo con el interruptor de la fila |

> 💡 Útil para silenciar las campanadas por la noche.

---

## Alarmas

La vista **Alarmas** (modo completo) es la lista. Al abrir una alarma, el nombre se edita en el título grande. Cada alarma puede tener:

| Propiedad | Descripción |
|---|---|
| **Icono** | Catálogo de 24 iconos para etiquetar visualmente la alarma en tarjetas, avisos y la nota emergente mini |
| **Programación** | Una vez, todos los días, entre semana, fines de semana o días seleccionados |
| **Hora / fecha** | La hora, con la fecha al lado cuando la alarma es de una vez |
| **Mensaje** | Texto que aparece al sonar |
| **Sonido** | Sin sonido, una de catorce alarmas sintetizadas, o tu propio archivo MP3, WAV, OGG, M4A, FLAC o AAC |
| **Repetición** | Fila única con indicadores LED cyber (una vez, contador o continuo) |
| **Pausa** | Preajustes desplegables de pausa con temática cyber (0s, 1s, 2s…30s) entre repeticiones |
| **Posponer** | De 3 min a 12 h: 3, 5, 10, 15, 20, 30 y 45 min, luego 1, 2, 3, 4, 6, 8 y 12 h. Elige la demora en el desplegable junto al botón |
| **Eliminar después de la alarma** | Quita la alarma al cerrar el aviso. Posponer la conserva |

Una alarma de una vez se apaga sola después de sonar. Mientras suena, el modo completo lo ocupa el aviso, y el Modo Mini muestra el suyo. Posponer mantiene la alarma activa y la tarjeta de la próxima alarma cuenta hasta ese momento. Cerrar el aviso en cualquiera de las dos ventanas lo cierra en ambas.

**Duplicar** está en el menú de la tarjeta y, en el diseñador, solo mientras editas una alarma que ya existe. La copia se guarda y queda resaltada en la lista.

**Plantillas** guardan una configuración sin programarla. **Guardar plantilla** lo confirma dentro del diseñador. El mismo nombre reemplaza la plantilla anterior. **PLANTILLAS** aparece en la vista Alarmas solo cuando hay al menos una. Elige una para empezar una alarma nueva, o quítala con la ×.

### Sonido propio
1. Abre la alarma en la vista **Alarmas**
2. Elige **Usar un sonido propio** y selecciona un archivo MP3, WAV, OGG, M4A, FLAC o AAC
3. El archivo se copia a la carpeta de datos de la app y suena en lugar de la lista de tonos. **Probar** reproduce solo ese archivo

---

## Locutor de hora por voz (Reloj Parlante)

CyberClock dice la hora una sola vez por tus altavoces o auriculares, con la voz de Windows (**Configuración → Hora → Locución de hora**).

### Funciones y opciones
| Opción | Descripción |
|---|---|
| **Activar locución de hora** | Activa la locución de hora y desactiva las campanadas horarias |
| **Intervalo** | Cada hora (:00), Cada 30 minutos (:00, :30) o Cada 15 minutos (:00, :15, :30, :45) |
| **Voz** | Elige Predeterminada del sistema, Voz femenina o Voz masculina, o selecciona cualquier voz específica de Windows instalada |
| **Agregar voces…** | Acceso directo a la configuración de voces de Windows para descargar paquetes de voz en español, inglés u otros idiomas |
| **Actualizar voces** | Vuelve a escanear las voces de Windows instaladas sin reiniciar la app |
| **Estilo de locución** | **Natural** (*«Son las 11:15 de la noche»*), **Militar / 24h** (*«Hora actual: 23 15 horas»*) o **Conciso** (*«11:15»*) |
| **Timbre suave antes de hablar** | Reproduce un timbre al 70 % del volumen de la voz y deja una pausa breve antes de hablar |
| **Silenciar en este horario** | Define una ventana de silencio donde se suspenden los anuncios de voz (p. ej. de 22:00 a 07:00) |
| **Leer las alarmas en voz alta** | Dice el nombre y el mensaje de la alarma al sonar (**Configuración → Alarmas → Voz en alarmas**, apagado por defecto); cada alarma puede anularlo desde su editor |
| **Volumen de la voz y Probar** | En **Voz**, elige la voz y el estilo, ajusta su volumen y prueba la locución |