# Changelog

Todos los cambios notables de este proyecto serán documentados en este archivo.

---

## [1.0.0] - 2026-02-14

### 🎉 Lanzamiento Inicial

#### ✨ Características Principales

- **30 Fases Progresivas**: Sistema completo de fases desde Llanuras hasta End Infinito
  - Cada fase con configuración individual en archivos YAML
  - Soporte para bloques, mobs, bonus drops, cofres y comandos personalizados
  - Bloques fijos en posiciones específicas
  - Biomas configurables por fase

- **Sistema de Equipos**:
  - Invitaciones a islas (`/oneblock invite`)
  - Gestión de miembros (kick, leave)
  - Permisos diferenciados (dueño vs miembros)
  - Progreso compartido entre miembros

- **Sistema TPA (Teleport Request)**:
  - Solicitudes de teletransporte entre jugadores (`/oneblock tp <jugador>`)
  - Comandos de aceptar/rechazar (`/oneblock accept`, `/oneblock deny`)
  - Sistema unificado para invitaciones y TPA

- **Sistema de Visitas**:
  - Visitar islas de otros jugadores (`/oneblock visit <jugador>`)
  - Control de privacidad (islas públicas/privadas)
  - Notificaciones al dueño cuando alguien visita

- **Auto-Pickup**:
  - Items van directo al inventario al romper el OneBlock
  - Si inventario lleno, items caen a los pies (no al vacío)
  - Sonidos de pickup para bonus items
  - Compatible con Fortune y Silk Touch

- **Texturas Personalizadas**:
  - Soporte completo para cabezas Base64 en iconos de fases
  - Parser robusto usando GSON para decodificar texturas
  - Compatibilidad con cualquier formato de JSON en Base64

- **Sistema de Niveles**:
  - Cálculo de nivel basado en bloques valiosos
  - Comando `/oneblock level` para ver nivel actual
  - Ranking de islas con `/oneblock top`
  - Persistencia en base de datos

- **GUI Interactivo**:
  - Menú de fases con navegación por páginas (`/oneblock phases`)
  - Menú de configuración de isla (`/oneblock settings`)
  - Iconos personalizables con texturas Base64
  - Botones de navegación (anterior/siguiente)

- **Mensajes Premium**:
  - Broadcasts limpios sin prefijo `[Server]`
  - Colores y formato personalizables
  - Prefijo bold y dorado: `[&6&lOneBlock&8]`
  - Mensajes de fase completada con formato especial

#### 🗄️ Base de Datos

- Soporte para SQLite (por defecto) y MySQL
- Guardado automático de islas
- Persistencia de:
  - Ubicación de isla
  - Fase actual y progreso
  - Miembros del equipo
  - Nivel de isla
  - Configuración de privacidad

#### 🔒 Protección

- Sistema completo de protección de islas
- Solo dueño y miembros pueden modificar
- Protección contra:
  - Romper bloques
  - Colocar bloques
  - Interactuar con contenedores
  - Daño de entidades

#### 🎨 Personalización

- 30 archivos de fase individuales en `plugins/OneBlock/phases/`
- Configuración completa en `config.yml`
- Mensajes personalizables
- Items iniciales configurables
- Distancia entre islas ajustable

#### 🚀 Comandos

**Jugador:**

- `/oneblock create` - Crear isla
- `/oneblock delete` - Eliminar isla
- `/oneblock reset` - Resetear isla
- `/oneblock go` / `home` - Ir a tu isla
- `/oneblock tp <jugador>` - Enviar solicitud de TP
- `/oneblock visit <jugador>` - Visitar isla
- `/oneblock accept` - Aceptar invitación/solicitud
- `/oneblock deny` - Rechazar invitación/solicitud
- `/oneblock info` - Ver información de isla
- `/oneblock level` - Calcular nivel
- `/oneblock top` - Ver ranking
- `/oneblock settings` - Configuración de isla
- `/oneblock phases` - Ver menú de fases

**Equipo:**

- `/oneblock invite <jugador>` - Invitar a isla
- `/oneblock kick <jugador>` - Expulsar miembro
- `/oneblock leave` - Abandonar isla

**Admin:**

- `/oneblock setspawn` - Cambiar ubicación del OneBlock
- `/oneblock admin reload` - Recargar configuración
- `/oneblock admin save` - Guardar todas las islas

#### 🔑 Permisos

- `oneblock.*` - Acceso completo
- `oneblock.create` - Crear isla
- `oneblock.delete` - Eliminar isla
- `oneblock.reset` - Resetear isla
- `oneblock.tp` - Teletransporte a propia isla
- `oneblock.tpa` - Enviar solicitudes de TP
- `oneblock.visit` - Visitar islas
- `oneblock.info` - Ver información
- `oneblock.level` - Calcular nivel
- `oneblock.top` - Ver ranking
- `oneblock.settings` - Abrir configuración
- `oneblock.phases` - Ver menú de fases
- `oneblock.admin` - Comandos de administración

#### 🛠️ Técnico

- **Java 21+** requerido
- **Paper 1.20.6+** recomendado (Spigot 1.20.1+ compatible)
- Uso de GSON para parsing JSON robusto
- Sistema de eventos optimizado
- Generación automática de mundo void
- Patrón espiral para distribución de islas
- GitHub Actions para CI/CD automático

#### 🐛 Correcciones

- Arreglado: Items cayendo al vacío al romper OneBlock
- Arreglado: Prefijo `[Server]` en broadcasts
- Arreglado: Texturas Base64 no cargando por formato JSON inconsistente
- Arreglado: Cabezas sin nombre no renderizando texturas
- Arreglado: Errores de parsing con espacios en códigos Base64

#### 📚 Documentación

- README.md completo con todas las características
- GUIA_INICIO.md con instrucciones paso a paso
- GUIA_AVANZADA.md con temas avanzados
- Ejemplos de configuración de fases
- Guía de texturas Base64

---

## Formato

Este changelog sigue el formato de [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/),
y este proyecto adhiere a [Semantic Versioning](https://semver.org/lang/es/).

### Tipos de Cambios

- **✨ Añadido** - Para nuevas características
- **🔄 Cambiado** - Para cambios en funcionalidad existente
- **❌ Obsoleto** - Para características que serán removidas
- **🗑️ Removido** - Para características removidas
- **🐛 Arreglado** - Para corrección de bugs
- **🔒 Seguridad** - Para vulnerabilidades

---

**Desarrollado por:** Jared  
**Licencia:** Propietario - Todos los derechos reservados  
**Repositorio:** https://github.com/jaredofff/Oneblock
