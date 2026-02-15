# OneBlock Plugin Premium

Plugin de OneBlock profesional y completamente personalizable para Minecraft 1.20.1+

## 🔒 Licencia

Este software es **propietario**. Al adquirir este plugin, obtienes una licencia de uso que **NO** incluye:

- ❌ Redistribución del archivo .jar
- ❌ Reventa o cesión a terceros
- ❌ Acceso al código fuente
- ❌ Modificación del plugin

**Uso permitido:** Un servidor por licencia. Para múltiples servidores, contacta para licencias empresariales.

---

## 🎮 Características

- ✅ **30 Fases Progresivas** - Desde Llanuras hasta el End Infinito
- ✅ **Sistema de Equipos** - Invita jugadores y comparte progreso
- ✅ **Texturas Personalizadas** - Soporte para cabezas Base64 en iconos
- ✅ **Sistema de Visitas** - Visita islas de otros jugadores
- ✅ **TPA (Teleport Request)** - Solicitudes de teletransporte entre jugadores
- ✅ **Auto-Pickup** - Items directo al inventario, sin pérdidas al vacío
- ✅ **Completamente Personalizable** - Configura bloques, mobs, drops y comandos por fase
- ✅ **Base de Datos** - Soporte para SQLite y MySQL
- ✅ **Protección de Islas** - Sistema completo con permisos configurables
- ✅ **Sistema de Spawning** - Mobs, bonus drops y cofres configurables
- ✅ **Mensajes Premium** - Broadcasts limpios, colores personalizados
- ✅ **GUI Interactivo** - Menús visuales con navegación
- ✅ **Efectos Visuales** - Partículas, títulos y sonidos
- ✅ **Optimizado** - Diseñado para servidores con múltiples jugadores

---

## 📋 Requisitos

- **Minecraft:** 1.20.1+
- **Servidor:** Paper 1.20.6+ (recomendado) o Spigot 1.20.1+
- **Java:** 21+

---

## 📖 Comandos

### Comandos de Jugador

| Comando                     | Descripción                           | Permiso             |
| --------------------------- | ------------------------------------- | ------------------- |
| `/oneblock create`          | Crear una isla                        | `oneblock.create`   |
| `/oneblock delete`          | Eliminar tu isla                      | `oneblock.delete`   |
| `/oneblock reset`           | Resetear tu isla                      | `oneblock.reset`    |
| `/oneblock go` / `home`     | Ir a tu isla                          | `oneblock.tp`       |
| `/oneblock tp <jugador>`    | Enviar solicitud de TP a un jugador   | `oneblock.tpa`      |
| `/oneblock visit <jugador>` | Visitar la isla de otro jugador       | `oneblock.visit`    |
| `/oneblock accept`          | Aceptar invitación o solicitud de TP  | -                   |
| `/oneblock deny`            | Rechazar invitación o solicitud de TP | -                   |
| `/oneblock info`            | Ver información de tu isla            | `oneblock.info`     |
| `/oneblock level`           | Calcular nivel de tu isla             | `oneblock.level`    |
| `/oneblock top`             | Ver ranking de islas                  | `oneblock.top`      |
| `/oneblock settings`        | Abrir configuración de isla           | `oneblock.settings` |
| `/oneblock phases`          | Ver menú de fases                     | `oneblock.phases`   |

### Comandos de Equipo

| Comando                      | Descripción                    | Permiso |
| ---------------------------- | ------------------------------ | ------- |
| `/oneblock invite <jugador>` | Invitar a un jugador a tu isla | -       |
| `/oneblock kick <jugador>`   | Expulsar a un miembro          | -       |
| `/oneblock leave`            | Abandonar una isla             | -       |

### Comandos de Administración

| Comando                  | Descripción                    | Permiso          |
| ------------------------ | ------------------------------ | ---------------- |
| `/oneblock setspawn`     | Cambiar ubicación del OneBlock | `oneblock.admin` |
| `/oneblock admin reload` | Recargar configuración         | `oneblock.admin` |
| `/oneblock admin save`   | Guardar todas las islas        | `oneblock.admin` |

**Alias disponibles:** `/ob`, `/1block`

---

## 🔑 Permisos

- `oneblock.*` - Acceso completo al plugin
- `oneblock.create` - Crear isla
- `oneblock.delete` - Eliminar isla
- `oneblock.reset` - Resetear isla
- `oneblock.tp` - Teletransportarse a propia isla
- `oneblock.tpa` - Enviar solicitudes de TP
- `oneblock.visit` - Visitar islas de otros jugadores
- `oneblock.info` - Ver información de isla
- `oneblock.level` - Calcular nivel de isla
- `oneblock.top` - Ver ranking
- `oneblock.settings` - Abrir configuración
- `oneblock.phases` - Ver menú de fases
- `oneblock.admin` - Comandos de administración

---

## 🎨 Personalización de Fases

Las fases se configuran en archivos YAML individuales en `plugins/OneBlock/phases/`. Cada fase soporta:

- **Texturas personalizadas** - Códigos Base64 para iconos custom
- **Bloques con pesos** - Probabilidades de aparición
- **Mobs configurables** - Tipos y frecuencia de spawn
- **Bonus drops** - Items extra aleatorios
- **Cofres** - Sistema de loot configurable
- **Comandos** - Ejecuta comandos al iniciar/completar fase
- **Bloques fijos** - Bloques específicos en posiciones exactas

**Ejemplo:**

```yaml
icon:
  material: PLAYER_HEAD
  texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly8uLi4ifX19"
```

---

## 📚 Documentación

- **GUIA_INICIO.md** - Instalación y configuración básica
- **GUIA_AVANZADA.md** - Personalización avanzada de fases
- **CHANGELOG.md** - Historial de versiones

---

## 💬 Soporte

Para soporte técnico, reportar bugs o sugerencias, contacta al desarrollador.

---

## 📝 Notas Legales

- Este plugin es **software propietario**
- Queda prohibida la redistribución sin autorización
- Una licencia = un servidor
- No se proporciona acceso al código fuente
- Todas las actualizaciones futuras incluidas en la licencia

---

**Versión:** 1.0.0  
© 2026 - Todos los derechos reservados
