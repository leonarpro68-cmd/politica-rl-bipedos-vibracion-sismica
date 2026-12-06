# Política de control basada en aprendizaje por refuerzo para robots bípedos en superficies sometidas a vibración sísmica

Política de marcha para **ChaskiBot**, un bípedo de 12 servos (46 cm, 1.6 kg), entrenada con
aprendizaje por refuerzo en simulación y ejecutada a bordo en una Raspberry Pi 5.

Este repositorio contiene **solo la política** (`policy.onnx`). El diseño mecánico y el modelo
de simulación del robot no se publican.

## Videos

| Simulación: SismoBot, búsqueda y rescate con réplicas sísmicas | Robot real: ChaskiBot caminando |
|---|---|
| [![SismoBot en simulación](videos/sismobot_simulacion.gif)](videos/sismobot_simulacion.mp4) | [![ChaskiBot real](videos/chaskibot_robot_real.gif)](videos/chaskibot_robot_real.mp4) |
| [Ver video completo (1 min 12 s)](videos/sismobot_simulacion.mp4) | [Ver video completo (35 s)](videos/chaskibot_robot_real.mp4) |

## La política

`policy.onnx`: red de 47 entradas → 12 salidas, a **50 Hz**.

**Entrada `obs` (1 × 47), en este orden:**

| Tramo | Tamaño | Qué es |
|---|---|---|
| `base_ang_vel` | 3 | velocidad angular del torso (giroscopio), rad/s |
| `projected_gravity` | 3 | vector gravedad visto desde el torso (de pie y quieto: 0, 0, −1) |
| `command` | 3 | velocidad pedida: adelante (m/s), lateral (m/s), giro (rad/s) |
| `phase` | 2 | sen y cos de la fase del paso (periodo 0.5 s); ceros si el comando es casi 0 |
| `joint_pos` | 12 | posición de cada articulación menos la postura inicial, rad |
| `joint_vel` | 12 | velocidad de cada articulación, rad/s |
| `actions` | 12 | la salida anterior de la política |

**Salida `actions` (1 × 12):** objetivo de cada servo = `default_joint_pos + 0.3 × acción` (rad).

Los nombres de las articulaciones, la postura inicial (`default_joint_pos`) y la escala de la
acción (`action_scale` = 0.3) vienen dentro del ONNX como metadatos:

```python
import onnx, onnxruntime as ort
m = onnx.load("policy.onnx")
meta = {p.key: p.value for p in m.metadata_props}
print(meta["joint_names"], meta["default_joint_pos"], meta["action_scale"])
acciones = ort.InferenceSession("policy.onnx").run(None, {"obs": obs})[0]   # obs: float32 (1, 47)
```

## Cómo se entrenó

- **PPO** en MuJoCo Warp ([mjlab](https://github.com/mujocolab/mjlab) /
  [unitree_rl_mjlab](https://github.com/unitreerobotics/unitree_rl_mjlab)), miles de robots en
  paralelo en una GPU.
- **Del simulador al robot real:** fricción, masas, centro de masa y empujones aleatorios, y la
  **respuesta de los servos de cada pierna por separado** (retraso de hasta 160 ms y rigidez
  variable), porque las dos piernas llevan servos distintos.
- **Recompensas:** seguir la velocidad pedida sin irse de lado, levantar el pie al dar el paso, y
  mantener caderas y tobillos cerca de su postura (evita abrir las piernas cuando el robot se
  inclina).
- **Sismo:** en simulación, el robot de pie resiste aceleraciones del suelo de hasta ~0.35 g. El
  entrenamiento específico con sismo se aplica como una gravedad distinta en cada robot simulado
  (equivalente a mover el suelo) y está en desarrollo.
