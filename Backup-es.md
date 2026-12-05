[English](Backup) · **Español**

# Copias de seguridad

CyberClock guarda toda la configuración y los sonidos personalizados localmente, sin sincronización en la nube, así que una copia es la única forma de llevar tu configuración a otro PC o recuperarla tras reinstalar. Todo se hace en **Configuración → Respaldo y Datos**.

## Copia manual

| Acción | Comportamiento |
|---|---|
| **Exportar copia de seguridad** | Genera un `.zip` descargable con toda la configuración, las notas y tus sonidos de alarma personalizados. Las exportaciones JSON antiguas se siguen importando |
| **Importar copia de seguridad** | Restaura ajustes, notas y sonidos personalizados desde un `.zip` o un archivo JSON anterior; reemplaza tu configuración actual |

## Copias automáticas

| Opción | Valores / Predeterminado |
|---|---|
| **Copias de Seguridad Automáticas** | Se toma una instantánea rotatoria de tus ajustes en cada inicio (3 por defecto) y una instantánea de seguridad antes de cada importación o restauración. Si tienes sonidos de alarma personalizados es un `.zip` que los incluye; si no, sigue siendo un `.json` |
| **Conservar** | Cuántas copias automáticas conservar: 3, 5 o 10; las más antiguas se eliminan |
| **Carpeta de destino** | Las copias automáticas viven en la carpeta de datos de la app por defecto; elige cualquier carpeta y restablécela cuando quieras |
| **Crear copia ahora** | Crea una copia automática bajo demanda |
| **Restaurar** | Reemplaza los ajustes actuales con una copia automática de la lista; antes se toma una instantánea de seguridad, así que la restauración puede deshacerse |

## Dónde viven los archivos

**Carpeta de datos de la aplicación** abre la carpeta con los archivos de configuración local, las copias y los sonidos personalizados. En la misma pestaña está **Restablecer Ajustes**, que devuelve la aplicación, el tema y las preferencias a sus valores de fábrica.

## Relacionado

- [Configuración](Settings-es) — las siete pestañas de configuración
- [Instalación y configuración](Installation-and-Setup-es) — ubicación de los datos y qué elimina una desinstalación
