# 🎮 OneBlock Plugin - Guía de Inicio Rápido

## 📦 Instalación

1. **Descarga el archivo** `OneBlock.jar`
2. **Copia el archivo** a la carpeta `plugins` de tu servidor Minecraft
3. **Inicia el servidor** - El plugin se cargará automáticamente
4. **Configura** el archivo `plugins/OneBlock/config.yml` según tus preferencias
5. **Personaliza las fases** en `plugins/OneBlock/phases/`
6. **Recarga** con `/oneblock admin reload`

---

## 🎯 Primeros Pasos

### Para Jugadores:

```
/oneblock create         - Crear tu isla
/oneblock go             - Ir a tu isla
/oneblock info           - Ver tu progreso
/oneblock phases         - Ver menú de fases
/oneblock visit <jugador> - Visitar isla de otro jugador
/oneblock tp <jugador>   - Enviar solicitud de TP
```

### Para Administradores:

```
/oneblock admin reload  - Recargar configuración
/oneblock admin save    - Guardar todas las islas
/oneblock setspawn      - Cambiar ubicación del OneBlock
```

---

## ⚙️ Configuración Rápida

### Cambiar Distancia Entre Islas

```yaml
world:
  island-distance: 1000 # Cambia este valor
```

### Modificar Items Iniciales

```yaml
general:
  starter-items:
    - "LAVA_BUCKET:1"
    - "ICE:2"
    - "BREAD:5"
    - "DIAMOND_PICKAXE:1" # Agregar más items
```

### Personalizar Mensajes

```yaml
messages:
  prefix: "&8[&6&lOneBlock&8] &r"
  island-created: "&a&l¡ÉXITO! &7Isla creada correctamente."
  phase-complete: "&a&l¡FASE COMPLETADA! &7Ahora exploras: &6&l{phase}"
```

---

## 🎨 Personalización de Fases

Las fases se configuran en archivos YAML individuales en `plugins/OneBlock/phases/`.

### Ejemplo: Crear Fase Personalizada

Crea `plugins/OneBlock/phases/31_custom.yml`:

```yaml
display-name: "&dMi Fase Custom"
blocks-required: 500
biome: PLAINS
icon:
  material: PLAYER_HEAD
  texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvLi4uIn19fQ=="
blocks:
  DIAMOND_ORE: 10.0
  EMERALD_ORE: 5.0
  GOLD_ORE: 15.0
mobs:
  ZOMBIE: 50.0
  SKELETON: 50.0
mob-spawn-chance: 0.2
bonus-drops:
  DIAMOND: 0.05
  EMERALD: 0.03
chests:
  chance: 0.1
  items:
    DIAMOND_SWORD: 0.3
    ENCHANTED_BOOK: 0.2
fixed-blocks:
  0: GRASS_BLOCK
  50: CHEST
start-commands:
  - "say ¡[player] ha entrado a la Fase Custom!"
end-commands:
  - "minecraft:give [player] minecraft:diamond 5"
```

### Obtener Texturas Base64

1. Visita [minecraft-heads.com](https://minecraft-heads.com)
2. Busca la cabeza que quieras
3. Copia el código "Value" (Base64)
4. Pégalo en `texture: "..."`

---

## 🗄️ Base de Datos

### SQLite (Por Defecto)

No requiere configuración adicional. Los datos se guardan en `plugins/OneBlock/database.db`

### MySQL (Opcional)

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

---

## 👥 Sistema de Equipos

### Comandos de Equipo

```
/oneblock invite <jugador>  - Invitar a tu isla
/oneblock accept            - Aceptar invitación
/oneblock deny              - Rechazar invitación
/oneblock kick <jugador>    - Expulsar miembro
/oneblock leave             - Abandonar isla
```

### Permisos de Equipo

- Solo el **dueño** puede invitar/expulsar
- Los **miembros** comparten progreso de fases
- Todos pueden romper el OneBlock

---

## 🚀 Sistema TPA (Teleport Request)

```
/oneblock tp <jugador>  - Enviar solicitud de TP
/oneblock accept        - Aceptar solicitud
/oneblock deny          - Rechazar solicitud
```

**Nota:** Las solicitudes expiran automáticamente si no se aceptan.

---

## 🎮 Cómo Funciona

1. **Jugador crea isla** → Se genera en mundo void con plataforma
2. **Rompe el OneBlock** → Aparece nuevo bloque aleatorio de la fase actual
3. **Auto-pickup** → Items van directo al inventario (no caen al vacío)
4. **Progresa en bloques** → Al llegar al límite, avanza a siguiente fase
5. **30 Fases totales** → Desde Llanuras hasta End Infinito
6. **Sistema de equipos** → Invita amigos y comparte progreso
7. **Visitas y TPA** → Interactúa con otros jugadores

---

## 🌟 Características Destacadas

✅ **30 Fases Únicas** - Cada una con bloques, mobs, drops y comandos diferentes  
✅ **Sistema de Equipos** - Invita jugadores y comparte progreso  
✅ **Auto-Pickup** - Items directo al inventario, sin pérdidas  
✅ **TPA y Visitas** - Sistema completo de interacción entre jugadores  
✅ **Texturas Base64** - Iconos personalizados para cada fase  
✅ **Completamente Personalizable** - Modifica todo desde archivos YAML  
✅ **Base de Datos** - SQLite o MySQL para persistencia  
✅ **Protección de Islas** - Sistema completo de protección  
✅ **GUI Interactivo** - Menús visuales con navegación  
✅ **Optimizado** - Diseñado para múltiples jugadores  
✅ **Mensajes Premium** - Broadcasts limpios sin [Server]

---

## 🐛 Solución de Problemas

### El plugin no carga

- Verifica que estés usando Paper 1.20.6+ o Spigot 1.20.1+
- Revisa la consola para errores
- Asegúrate de tener Java 21+

### No se crea el mundo

- Verifica permisos de escritura en la carpeta del servidor
- Revisa `config.yml` para el nombre del mundo

### Las texturas no aparecen

- Asegúrate de copiar el código Base64 completo
- Verifica que no haya espacios extra al copiar
- Reinicia el cliente de Minecraft (las texturas se cachean)
- Revisa la consola por errores de decodificación

### Base de datos no conecta (MySQL)

- Verifica credenciales en `config.yml`
- Asegúrate de que el servidor MySQL esté corriendo
- Crea la base de datos manualmente si no existe

---

## 📝 Notas Importantes

- Cada jugador puede tener **solo una isla** (como dueño)
- Puedes ser **miembro** de otra isla
- Las islas se generan en **patrón espiral** automáticamente
- Los datos se **guardan automáticamente** en la base de datos
- El mundo OneBlock se genera **automáticamente** al iniciar

---

## 🚀 ¡Listo para Usar!

Tu servidor OneBlock está completamente configurado y listo para que tus jugadores disfruten.

¡Que lo disfrutes! 🎮

---

**Versión:** 1.0.0  
**Última actualización:** 14 de Febrero, 2026
