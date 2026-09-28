[English](Themes) · **Español**

# Temas

CyberClock usa una paleta estructural única y sobria (superficies de azul marino profundo, texto neutro) donde el color entra solo a través de un **tinte de acento** configurable: resplandores, bordes, resaltados y un sutil toque ambiental en los paneles.

---

## Tintes de acento disponibles

10 presets, todos normalizados a una banda compartida de luminosidad/saturación para que ningún acento pueda lavar la interfaz:

| Tinte | Descripción |
|---|---|
| **Hielo** *(predeterminado)* | Hielo pálido sobre azul marino profundo |
| **Cian** | Cian tropical tranquilo |
| **Azul** | Azul aciano apagado |
| **Menta** | Verde hierbabuena suave |
| **Salvia** | Verde salvia suave |
| **Oro** | Oro suave a la luz de una vela |
| **Ámbar** | Ámbar cálido y arenoso |
| **Coral** | Coral apagado |
| **Rosa** | Rosa empolvado |
| **Violeta** | Lavanda empolvada |

---

## Cómo funciona

- Los tintes se derivan de un color semilla único mediante el motor de tinte de acento (`src/shared/tint.js`) y luego se aplican mediante propiedades CSS personalizadas: cada superficie, borde, resplandor y conmutador sigue el acento automáticamente.
- Las configuraciones guardadas con el antiguo sistema de temas de 5 skins migran automáticamente a su tinte heredero.
- Elige tu tinte en **Configuración › Apariencia › Tinte de Acento**; el cambio se aplica en vivo en todas las ventanas (reloj, mini, menús, Acerca de).