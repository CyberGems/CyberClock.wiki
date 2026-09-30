[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía cubre la instalación de CyberClock, la compilación desde el código fuente y cómo mantenerlo actualizado.

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **SO** | Windows 10 (64 bits) o posterior |
| **Arquitectura** | x64 |
| **Runtime** | Ninguno (Tauri incluye todas las dependencias) |
| **Espacio en disco** | ~100 MB |
| **RAM** | 2 GB |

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
- Ofrece iniciar con Windows

### Paquete portable
- Descarga el ZIP portable desde el [último release](https://github.com/CyberGems/CyberClock/releases/latest)
- Extráelo a cualquier carpeta y ejecuta `CyberClock.exe`
- La configuración y los sonidos de alarma importados se guardan en la carpeta `data/` junto al ejecutable
- Las copias portables no crean accesos directos ni entradas de inicio automático; actualízalas descargando el siguiente ZIP portable

### Windows SmartScreen

Windows puede mostrar un aviso de SmartScreen la primera vez que ejecutas el instalador de CyberClock; esto es esperado hasta que Windows construya suficiente reputación para el archivo.

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

---

## Compilación desde el código fuente

### Requisitos previos
| Herramienta | Versión |
|---|---|
| **Node.js** | Última LTS |
| **Rust** | 1.77+ |
| **Tauri CLI** | Última |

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

## Actualizaciones automáticas

### Cómo funcionan
1. CyberClock comprueba GitHub Releases al iniciar
2. Cuando hay una actualización disponible, aparece una notificación
3. Descarga con indicador de progreso
4. El instalador se lanza al completarse

### Actualización manual
1. Ve a **Configuración** → Acerca de… → **Buscar actualizaciones**
2. O bien: descarga el instalador más reciente desde releases

---

## Bandeja del sistema

### Funciones de la bandeja
- Minimizar a la bandeja
- Menú emergente HTML personalizado
- Acceso rápido a todos los módulos

### Menú de la bandeja
Haz clic derecho en el icono de la bandeja para ver:
| Acción | Descripción |
|---|---|
| **Mostrar Reloj / Ocultar Reloj** | Muestra u oculta la ventana del reloj |
| **Modo Completo / Modo Mini** | Alterna entre la ventana completa y el Modo Mini |
| **Nuevo Temporizador** | Abre un temporizador flotante |
| **Nuevo Cronómetro** | Abre un cronómetro flotante |
| **Nuevo Calendario** | Abre un calendario flotante |
| **Nuevo Reloj Análogo** | Abre un reloj analógico flotante |
| **Nueva Relajación** | Abre una sesión de relajación flotante |
| **Configuración...** | Abre la configuración |
| **Zoom** | Zoom del reloj mini, en su propio grupo |
| **Click-through** | Los clics atraviesan el reloj mini y los widgets flotantes |
| **Salir** | Cierra CyberClock |

---

## Ubicación de los datos

### Ubicaciones predeterminadas
| Dato | Ubicación |
|---|---|
| **Configuración** | `%APPDATA%\CyberClock\` |
| **Sonidos** | `assets/sounds/` (incluidos) |

---

## Desinstalación

### Desinstalación estándar
1. Configuración de Windows → Aplicaciones → Aplicaciones instaladas
2. Busca CyberClock → haz clic en **Desinstalar**

### Qué se elimina
- Archivos del programa
- Accesos directos del Menú Inicio
- Entrada de inicio automático

### Qué se conserva
- La configuración (en `%APPDATA%\CyberClock`)

> ⚠️ Para eliminar todos los datos, borra manualmente `%APPDATA%\CyberClock` después de desinstalar.