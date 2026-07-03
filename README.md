# Actividad 1: Implementación de VR en Entorno de Escritorio

**Asignatura:** Realidad Virtual  
**Motor:** Godot Engine 4.5.1 stable  
**Plugin:** CardboardVR v1.1 — Autor: CiaNCI  
**Alumno:** [Tu nombre aquí]  
**Fecha:** Julio 2026  

---

## 1. Escena principal en Godot (main.tscn)

Se creó la escena principal con la siguiente jerarquía de nodos:

```
CharacterBody3D
├── CardboardVRCamera3D
├── MeshInstance3D
├── MeshInstance3D2
├── MeshInstance3D3
├── MeshInstance3D4
├── MeshInstance3D5
├── MeshInstance3D6
├── MeshInstance3D7
└── DirectionalLight3D
```

El escenario consiste en un plano base con varios cubos distribuidos en el espacio 3D y una luz direccional. El nodo `CardboardVRCamera3D` fue colocado directamente dentro del `CharacterBody3D` para heredar su posición y rotación.

![Escena 3D](imagen_escena.png)

---

## 2. Script del plugin (cardboard_vr_camera.gd)

El plugin carga automáticamente la vista estereoscópica desde:

```
res://addons/cardboard_vr/scenes/CardboardView.tscn
```

Las variables exportadas configuradas en el script son:

```gdscript
class_name CardboardVRCamera
extends Camera3D

@export var Active : bool = true

@export_category("Controls")
@export var UseGysroscope : bool = true
@export var Mouse_Sensitivity : float = 0.003
@export var GysroscopeFactor : float = 0.2
@export var RotateParent : bool = true
@export var Handle_Mouse_Capture : bool = true
@export var Input_Cancel : String = "cancel"

@export_category("Eyes")
@export_range(0.1, 2.0) var EyesSeparation : float = 2
@export_range(0, 5.0) var EyeHeight : float = 0.8
@export_range(-360, 360) var EyeConvergenceAngle : float = 3
```

![Script del plugin](imagen_script.png)

---

## 3. Plugin activado en Project Settings

El plugin **CardboardVR v1.1** fue activado desde:  
`Project → Project Settings → Plugins`

| Enabled | Name | Version | Author |
|---|---|---|---|
| ✅ On | CardboardVR | 1.1 | CiaNCI |

![Plugin activado](imagen_plugin.png)

---

## 4. Configuración de exportación Android

Se configuró un preset de exportación para Android con los siguientes parámetros:

| Parámetro | Valor |
|---|---|
| Nombre | Android (Runnable) |
| Export Path | ./CardboardVR11.apk |
| Export Format | Export APK |
| Min SDK | 24 (default) |
| Target SDK | 35 (default) |
| Runnable | ✅ Activado |

![Exportación Android](imagen_export.png)

---

## 5. Registro de Errores

| # | Error | Solución |
|---|---|---|
| 1 | Carpeta del proyecto no estaba vacía al crearlo | Se seleccionó una carpeta nueva vacía |
| 2 | Plugin no aparecía disponible en la escena | Se copió manualmente la carpeta dentro de `addons/` |
| 3 | `Could not find version of build tools that matches Target SDK, using 36.1.0` | Advertencia del SDK de Android; no afecta la ejecución en escritorio |

---

## 6. Bitácora de Uso de IA

**Herramienta:** Claude (Anthropic)

| Prompt utilizado | Cómo se adaptó |
|---|---|
| *"como limplemuntoa godot 4"* | Se obtuvo guía de instalación del plugin; se adaptó desactivando el giroscopio para uso en escritorio |
| *"no descomprimido el archivo"* | Se obtuvo instrucción para copiar manualmente el plugin en la carpeta `addons/` |
| *"ayudame hacer una documentacion algo breve"* | Se generó estructura base del README; se ajustó con capturas reales del proyecto |

---

## Estructura del Proyecto

```
cardboard-vr/
├── addons/
│   └── cardboard_vr/
├── .gitignore
├── export_presets.cfg
├── icon.svg
├── main.tscn
├── openxr_action_map.tres
└── README.md
```
