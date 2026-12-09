# Rain Collector — Videojuego 2D en Java (LibGDX)

Videojuego arcade 2D desarrollado en **Java** con **LibGDX** y **Gradle**, enfocado en la aplicación práctica de **Programación Orientada a Objetos (POO)** y **patrones de diseño** para extender mecánicas, comportamientos dinámicos y progresión de dificultad.

> *(Opcional: agrega aquí un GIF o captura de pantalla del juego corriendo)*

---

## Arquitectura y Patrones de Diseño aplicados

El proyecto toma una base de juego 2D y la refactoriza/extiende aplicando principios POO (encapsulamiento, herencia, polimorfismo e interfaces) junto con tres patrones de diseño clave:

- **Singleton:** Gestión centralizada del ciclo de vida y lanzamiento de la instancia principal del juego.
- **Factory:** Creación desacoplada de los distintos objetos que caen en pantalla (gotas buenas, gotas dañinas y power-ups), facilitando agregar nuevos tipos sin modificar la lógica principal.
- **Strategy:** Cambio dinámico del comportamiento del tarro/balde recolector (movimiento, respuesta a power-ups y reglas de captura) en tiempo de ejecución.

---

## Mecánicas y progresión

### Controles
| Tecla | Acción |
|---|---|
| `←` / `→` | Mover el tarro recolector |
| `ESC` | Pausar / reanudar la partida |
| `F3` | Mostrar / ocultar *hitboxes* de colisión (modo debug) |
| `R` | Reinicio rápido de la partida |

### Etapas de dificultad y eventos
- **Etapa 1 (Inicio):** Caída estándar de gotas buenas y malas.
- **Etapa 2 (1.000 puntos):** Aumento de velocidad de caída y cambio a trayectoria **diagonal**.
- **Etapa 3 (2.500 puntos):** Patrón combinado **diagonal + serpenteante** para distintos objetos.
- **Escenario Bonus Tormenta:** Al recolectar **3 power-ups Tormenta**, se activa una lluvia torrencial compuesta únicamente por gotas buenas para maximizar puntaje por tiempo limitado.

---

## Stack tecnológico

- **Lenguaje:** Java
- **Framework gráfico:** LibGDX (resolución `800×480`)
- **Gestor de dependencias y build:** Gradle
- **IDE de desarrollo:** IntelliJ IDEA

---

## Instalación y ejecución

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/PochiFly29/rain-collector-libgdx.git
   ```
2. Abrir la carpeta en **IntelliJ IDEA** (o tu IDE Java preferido) mediante **Open / Import Project**.
3. Permitir que **Gradle** sincronice y descargue las dependencias definidas en `build.gradle`.
4. Ubicar el lanzador de escritorio:
   ```text
   desktop/src/com/mygdx/game/Lwjgl3Launcher.java
   ```
5. Clic derecho → **Run `Lwjgl3Launcher`**.
