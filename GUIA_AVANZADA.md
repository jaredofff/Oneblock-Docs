# 🎮 OneBlock - Guía Avanzada

Esta guía cubre la personalización avanzada del plugin OneBlock.

---

## 🏗️ Personalización de Fases

Las fases se configuran en archivos YAML individuales en `plugins/OneBlock/phases/`.

### Estructura Completa de una Fase

```yaml
display-name: "&aNombre de la Fase"
blocks-required: 500
biome: PLAINS # Bioma de Minecraft

# Icono para el menú GUI
icon:
  material: PLAYER_HEAD
  texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvLi4uIn19fQ=="

# Bloques con probabilidades (peso relativo)
blocks:
  GRASS_BLOCK: 40.0
  DIRT: 30.0
  STONE: 20.0
  DIAMOND_ORE: 1.0 # Más bajo = más raro

# Mobs que pueden aparecer
mobs:
  ZOMBIE: 50.0
  SKELETON: 30.0
  CREEPER: 20.0

# Probabilidad de spawn de mob (0.0 - 1.0)
mob-spawn-chance: 0.15

# Bonus drops (items extra aleatorios)
bonus-drops:
  DIAMOND: 0.05
  EMERALD: 0.03
  GOLDEN_APPLE: 0.01

# Sistema de cofres
chests:
  chance: 0.08 # 8% de probabilidad
  items:
    DIAMOND_SWORD: 0.3
    IRON_INGOT: 0.5
    ENCHANTED_BOOK: 0.2

# Bloques fijos en posiciones específicas
fixed-blocks:
  0: GRASS_BLOCK # Primer bloque
  1: GRASS_BLOCK # Segundo bloque
  50: CHEST # Bloque 50 siempre será cofre
  100: SPAWNER # Bloque 100 siempre será spawner

# Comandos al iniciar fase
start-commands:
  - "say ¡[player] ha entrado a {phase}!"
  - 'minecraft:title [player] title {"text":"Nueva Fase","color":"gold"}'

# Comandos al completar fase
end-commands:
  - "minecraft:give [player] minecraft:diamond 5"
  - "say ¡[player] completó {phase}!"
```

### Variables Disponibles en Comandos

- `[player]` - Nombre del jugador
- `{phase}` - Nombre de la fase actual

---

## 🎨 Texturas Personalizadas (Base64)

### Obtener Códigos Base64

**Opción 1: Minecraft-Heads.com**

1. Visita [minecraft-heads.com](https://minecraft-heads.com)
2. Busca la cabeza que quieras
3. Copia el código "Value" (Base64)
4. Pégalo en `texture: "..."`

**Opción 2: Mineskin.org**

1. Sube tu propia skin personalizada
2. Obtén el código Base64 generado
3. Úsalo en tus fases

### Ejemplo Práctico

```yaml
icon:
  material: PLAYER_HEAD
  texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZjkxMjA5YTIxMzAyZjc2NGIzNzA2MGM4NjA2MmE1MTVmNTMzYjFhNGY5MDU5MzY1M2FiMjNiMzNiZmQ3YTA2OCJ9fX0="
```

**Importante:** El código debe estar completo (suelen ser ~200-300 caracteres).

---

## 🖥️ Menús GUI

### Menú de Fases (`/oneblock phases`)

- Muestra todas las fases disponibles
- Navegación por páginas (28 fases por página)
- Iconos personalizables con Base64
- Información de bioma y bloques requeridos

### Menú de Configuración (`/oneblock settings`)

Configurable en `plugins/OneBlock/panels/phases_panel.yml`:

```yaml
phases_panel:
  title: "&6&lFases de OneBlock"
  background:
    icon: BLACK_STAINED_GLASS_PANE
```

---

## 👥 Sistema de Equipos

### Gestión de Miembros

**Permisos de Equipo:**

- **Dueño:** Puede invitar, expulsar, eliminar isla
- **Miembros:** Pueden romper bloques, ver info, usar comandos básicos
- **Visitantes:** Solo pueden visitar si la isla es pública

### Configurar Privacidad de Isla

Las islas pueden ser públicas o privadas:

- **Pública:** Cualquier jugador puede visitarla con `/oneblock visit`
- **Privada:** Solo miembros pueden acceder

---

## 🚀 Sistema TPA (Teleport Request)

### Flujo de Trabajo

1. Jugador A ejecuta `/oneblock tp JugadorB`
2. JugadorB recibe notificación
3. JugadorB usa `/oneblock accept` o `/oneblock deny`
4. Si acepta, JugadorA se teletransporta a JugadorB

---

## 📊 Sistema de Niveles

### Cálculo de Nivel

El nivel de una isla se calcula basándose en los bloques valiosos colocados:

- Bloques valiosos (DIAMOND_BLOCK, EMERALD_BLOCK, etc.) dan más puntos
- Bloques comunes (STONE, DIRT, etc.) dan menos puntos

### Comandos

```
/oneblock level  - Calcular nivel de tu isla
/oneblock top    - Ver ranking de islas
```

---

## 🔒 Sistema de Protección

### Eventos Protegidos

- Romper bloques (solo dueño/miembros)
- Colocar bloques (solo dueño/miembros)
- Interactuar con contenedores (solo dueño/miembros)
- Daño PvP (configurable)
- Explosiones (configurable)

---

## 🌐 Base de Datos

### SQLite (Por Defecto)

No requiere configuración. Los datos se guardan en `plugins/OneBlock/database.db`

### MySQL (Recomendado para servidores grandes)

```yaml
database:
  type: MYSQL
  mysql:
    host: localhost
    port: 3306
    database: oneblock
    username: root
    password: tu_contraseña
```

**Ventajas de MySQL:**

- Mejor rendimiento en servidores grandes
- Backups más fáciles
- Acceso desde múltiples servidores (network)

---

## 🎯 Auto-Pickup

### Características

- ✅ Items van directo al inventario al romper el OneBlock
- ✅ Si inventario lleno, items caen a los pies (no al vacío)
- ✅ Sonido de pickup para bonus items
- ✅ Compatible con Fortune/Silk Touch

---

## 🚀 Optimización para Servidores Grandes

### Recomendaciones

1. **Usa MySQL** en lugar de SQLite
2. **Limita distancia de islas** para reducir chunks cargados
3. **Configura auto-save** apropiadamente

### Configuración Recomendada

```yaml
world:
  island-distance: 500 # Menor = más compacto

performance:
  auto-save-interval: 300 # Segundos
```

---

## 🎨 Efectos Visuales

### Títulos y ActionBars

Usa comandos en fases para crear efectos visuales:

```yaml
start-commands:
  - 'minecraft:title [player] title {"text":"¡Nueva Fase!","color":"gold"}'
  - 'minecraft:title [player] subtitle {"text":"{phase}","color":"yellow"}'
```

---

## 📝 Consejos y Buenas Prácticas

### Diseño de Fases

- **Progresión gradual:** Aumenta dificultad poco a poco
- **Recompensas balanceadas:** No hagas fases muy fáciles o muy difíciles
- **Variedad:** Mezcla bloques comunes y raros
- **Temática:** Mantén coherencia con el bioma

### Configuración de Probabilidades

```yaml
# Ejemplo de distribución balanceada
blocks:
  COMMON_BLOCK: 50.0 # 50% del total
  UNCOMMON_BLOCK: 30.0 # 30%
  RARE_BLOCK: 15.0 # 15%
  EPIC_BLOCK: 5.0 # 5%
```

### Comandos Creativos

```yaml
# Dar efectos de poción
start-commands:
  - "minecraft:effect give [player] minecraft:speed 60 1"

  # Reproducir sonidos
  - "minecraft:playsound minecraft:entity.ender_dragon.growl master [player]"

  # Títulos animados
  - "minecraft:title [player] times 10 70 20"
```

---

## 🐛 Solución de Problemas Avanzados

### Las texturas no cargan

**Causa:** Código Base64 incompleto o con espacios
**Solución:**

1. Verifica que el código esté completo
2. Elimina espacios o saltos de línea
3. Reinicia el cliente de Minecraft

### Lag en el servidor

**Causa:** Demasiadas islas cargadas
**Solución:**

1. Reduce `island-distance` en config
2. Usa MySQL en lugar de SQLite
3. Aumenta `auto-save-interval`

### Items desaparecen

**Causa:** Auto-pickup desactivado o inventario lleno
**Solución:**

- El auto-pickup está siempre activo
- Si inventario lleno, items caen a los pies
- Verifica que no haya plugins conflictivos

---

## 📞 Soporte

Para asistencia técnica o reportar problemas, contacta al desarrollador.

---

**Versión:** 1.0.0  
**Última actualización:** 14 de Febrero, 2026
