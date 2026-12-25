# Slime Rancher IA

Proyecto de inteligencia artificial para videojuegos inspirado en *Slime Rancher*: slimes amistosos y hostiles que perciben su entorno y deciden qué hacer.

- **Origen:** Proyecto final del curso de Inteligencia Artificial (2025).
- **Motor:** Unity 6 (6000.0.38f1)

## Qué incluye

- Árboles de comportamiento con nodos propios de acción, movimiento, rango y visión
- Sensor de visión con ángulo, distancia y obstáculos
- Movimiento con NavMesh: deambular, perseguir y evadir
- Lógica difusa y sistema de vida

## Dependencia obligatoria: Behavior Designer

El proyecto usa **Behavior Designer - Behavior Trees for Everyone**, de Opsive, un plugin de pago de la Unity Asset Store. Por su licencia no se incluye en este repositorio, y sin él el proyecto no compila.

1. Consigue Behavior Designer en la Unity Asset Store (se usó la versión 1.7.12).
2. Abre el proyecto; al principio mostrará errores de compilación porque falta el plugin.
3. Impórtalo desde **Window > Package Manager > My Assets**, en su ruta original: `Assets/Behavior Designer`.

Esa carpeta está en `.gitignore` para no volver a subirla.

Proyecto de práctica, sin desarrollo activo.
