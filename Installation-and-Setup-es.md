[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía cubre la instalación de CyberClock, la compilación desde el código fuente y cómo mantenerlo actualizado.

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 de 64 bits o posterior |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 1 GHz o equivalente |
| **Memoria** | 2 GB |
| **Espacio en disco** | ~100 MB |
| **Entorno de ejecución** | WebView2 Evergreen Runtime (el instalador lo descarga) |
| **Privilegios** | Usuario estándar |
---

## Métodos de instalación

### Instalador (recomendado)
1. Descarga el instalador más reciente desde [Releases](https://github.com/CyberGems/CyberClock/releases/latest)
2. Ejecuta el instalador `.exe`
3. Sigue el asistente de instalación
4. Inicia CyberClock

### Qué hace el instalador
- Instala la aplicación
- Crea accesos directos en el Menú Inicio
- Crea un acceso directo en el escritorio (opcional)
- Ofrece iniciar con Windows (última pantalla del asistente, junto a las opciones de acceso directo en el escritorio y de ejecutar)
- Muestra un selector de idioma en cada ejecución (inglés, español, alemán, francés, italiano o portugués de Brasil)
- Muestra su propia etiqueta de casilla en los seis idiomas del instalador

### Paquete portable
- Descarga el ZIP portable desde el [último release](https://github.com/CyberGems/CyberClock/releases/latest)
- Extráelo a cualquier carpeta y ejecuta `CyberClock.exe`
- La configuración y los sonidos de alarma importados se guardan en la carpeta `data/` junto al ejecutable
- Las copias portables no crean accesos directos, pero Iniciar con Windows sí funciona: la entrada del registro apunta al ejecutable portable. Actualízalas descargando el siguiente ZIP portable.

### Windows SmartScreen

Windows puede mostrar un aviso de SmartScreen la primera vez que ejecutas el instalador de CyberClock; esto es esperado hasta que Windows construya suficiente reputación para el archivo.

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

---

## Primer arranque

En el primer inicio, CyberClock abre la configuración rápida de tres pasos:

1. **Bienvenida**: elige el idioma de la interfaz y el color de acento
2. **Reloj y vista**: elige el formato de 24 horas o de 12 horas (AM/PM) y si CyberClock se abre como ventana completa o como widget compacto Mini
3. **Listo**: consejos rápidos para mostrar u ocultar el reloj (`Alt+Shift+C`), fijar widgets y usar el menú de la bandeja

Usa **Omitir** o `Esc` para cerrar la configuración rápida antes de tiempo. Tus elecciones se guardan a medida que las haces y la configuración rápida no vuelve a aparecer automáticamente. Para volver a abrirla, usa **Configuración → General → Configuración rápida → Mostrar configuración rápida**.

---

## Compilación desde el código fuente

### Requisitos previos
| Herramienta | Versión |
|---|---|
| **Node.js** | Última LTS |
| **Rust** | 1.90+ |
| **Tauri CLI** | La instala `npm install` |

### Preparación

```powershell
# Clonar el repositorio
git clone https://github.com/CyberGems/CyberClock.git
cd CyberClock

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm run dev
```

### Compilación para producción

```powershell
# Compilar la app Tauri con instalador
npm run build
```

El instalador compilado quedará en:
```
src-tauri/target/release/bundle/nsis/
```

---

## Inicio automático

CyberClock puede iniciarse automáticamente al iniciar sesión:

### Activar/desactivar
- **Configuración** → General → **Iniciar con Windows**
- O bien: Configuración de Windows → Aplicaciones → Inicio → activa o desactiva CyberClock

### Inicio en Modo Mini
- **Configuración** → General → **Iniciar en Modo Mini**: la app arranca directamente en el reloj compacto
- La app también puede minimizarse a la bandeja con **Configuración** → General → **Al cerrar la ventana** → **Minimizar a la bandeja**

---

## Avisos de actualización

### Cómo funcionan

Con **Avisos de actualización** activado, CyberClock consulta GitHub Releases al iniciar. En **Modo Mini**, selecciona **Abrir aviso de actualización** en el recordatorio para abrir el aviso en **Modo Completo**. El aviso muestra una vista previa de las notas de la versión en los tres pasos.

1. En el aviso de actualización disponible, elige **Ver en GitHub**, **Omitir versión**, **Más tarde** o **Actualizar ahora**. La edición portable ofrece **Descargar ZIP portable**.
2. Consulta el progreso, elige **Descargar en segundo plano** o selecciona **Cancelar descarga**.
3. Cuando la descarga esté lista, elige **Más tarde** o **Reiniciar para actualizar**.

### Actualización manual

1. Abre **Acerca de CyberClock** y elige **Buscar ahora**, o selecciona **Buscar actualizaciones...** en el menú de la bandeja. Acerca de muestra el resultado y abre el aviso cuando hay una actualización disponible.
2. También puedes descargar un instalador desde [GitHub Releases](https://github.com/CyberGems/CyberClock/releases/latest).

---

## Bandeja del sistema

Consulta [Bandeja del sistema](System-Tray-es) para el comportamiento del icono, el menú completo y cada uno de sus submenús.

---

## Ubicación de los datos

### Ubicaciones predeterminadas
| Dato | Ubicación |
|---|---|
| **Configuración** | `%APPDATA%\com.cybergems.cyberclock\` |
| **Caché de WebView2** | `%LOCALAPPDATA%\com.cybergems.cyberclock\EBWebView\` |
| **Sonidos** | `assets/sounds/` (incluidos) |
| **Edición portable** | `data/` junto a `CyberClock.exe` |

---

## Desinstalación

### Desinstalación estándar
1. Configuración de Windows → Aplicaciones → Aplicaciones instaladas
2. Busca CyberClock → haz clic en **Desinstalar**

### Qué se elimina
- Archivos del programa
- Accesos directos del Menú Inicio
- Entrada de inicio automático
- La carpeta de instalación recordada (guardada en el registro para restaurarla al reinstalar)

### Qué se conserva
- La configuración (en `%APPDATA%\com.cybergems.cyberclock`)

El desinstalador ofrece la casilla **Eliminar los datos de aplicación** en su página de confirmación. Márcala para borrar también la configuración, los sonidos de alarma y las copias; las ejecuciones silenciosas aceptan `/DELETEAPPDATA`. Elimina `%APPDATA%\com.cybergems.cyberclock` y `%LOCALAPPDATA%\com.cybergems.cyberclock`.

> ⚠️ Si no marcaste la casilla, borra `%APPDATA%\com.cybergems.cyberclock` a mano después de desinstalar.
