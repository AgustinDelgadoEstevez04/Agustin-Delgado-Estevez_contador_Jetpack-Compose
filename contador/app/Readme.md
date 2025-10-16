# 🧮 Contador

**Autor/a:** Agustin Delgado Estevez  
**Fecha:** 16/10/2025  
**Versión de la app:** 1.0 (versionCode 1)

---

## 🚀 Tecnología elegida
**Jetpack Compose (Kotlin)**

Elegí esta tecnología porque permite crear interfaces de usuario modernas y reactivas de forma declarativa, sin usar archivos XML. Compose facilita mucho el desarrollo nativo en Android y es ideal para aprender los fundamentos del ciclo de vida, el estado y la composición visual.

---

## ⚙️ Configuración del entorno y ejecución

**Entorno utilizado:**
- Android Studio Narwhal 3 Feature Drop | 2025.1.3
- Kotlin: integrado con Android Studio
- Jetpack Compose: administrado mediante Compose BOM
- Gradle Plugin: según configuración del proyecto
- targetSdk: 36
- minSdk: 24
- Emulador: Agustin phone

**Pasos para ejecutar el proyecto:**
1. Abrí **Android Studio** y seleccioné **“Open”** → carpeta del proyecto `contador`.
2. Reemplacé el contenido de `MainActivity.kt` con el código del contador.
3. Abrí **Device Manager**, seleccioné el emulador **Agustin phone**, y lo inicié.
4. Presioné **Run ▶️ (Shift + F10)** para compilar e instalar la app en el emulador.
5. Verifiqué que la app funcione correctamente: botones `+`, `-`, `Reset`, y mensaje 🎉 al llegar a 10.

---

## 📁 Estructura del proyecto

contador/
├── app/
│ ├── src/main/java/com/example/contador/
│ │ └── MainActivity.kt # Lógica del contador
│ ├── res/
│ │ ├── values/ # Colores, strings, temas
│ │ └── mipmap/ # Íconos de la app
│ └── AndroidManifest.xml
├── build.gradle.kts # Configuración Gradle y dependencias
└── settings.gradle.kts

- **MainActivity.kt** → Contiene la función `@Composable` con el contador.
- **Theme.kt / Color.kt / Type.kt** → Personalizan el tema visual.
- **res/** → Archivos de recursos (textos, colores, íconos).
- **AndroidManifest.xml** → Configuración general del proyecto.

---

## 📱 Perfil de despliegue

| Parámetro | Valor |
|-----------|-------|
| **Emulador** | Agustin phone |
| **Resolución (px)** | 1080 x 2400 |
| **Resolución (dp)** | 412 x 915 |
| **Densidad** | predeterminada del emulador |
| **targetSdk** | 36 |
| **minSdk** | 24 |
| **compileSdk** | 36 |

---

## 🔢 Funcionamiento de la app

La app muestra un contador que:
- Inicia en **0**.
- Incrementa al presionar **“+”**.
- Decrementa al presionar **“−”**.
- Se reinicia a **0** con **“Reset”**.
- Muestra 🎉 **“¡Meta alcanzada!”** al llegar a 10 o más.

### Captura:
📸 `apellidoNombre_actEv_ut1_app_contador.png`  
*(Ejemplo de ejecución en el emulador Agustin phone)*

---

## 🧠 Conceptos clave utilizados

- `@Composable`: define funciones que dibujan la interfaz en pantalla.
- `remember { mutableStateOf() }`: guarda el estado del contador y actualiza la UI automáticamente cuando cambia.
- **Recomposición:** Compose vuelve a dibujar solo lo que cambia en la pantalla.
- **Material3:** se usa para los botones y colores por defecto del tema.

---

## 🧭 Conclusión y limitaciones

Durante el desarrollo aprendí a:
- Configurar un entorno de desarrollo Android con Compose.
- Usar funciones `@Composable` y manejo de estado con `remember`.
- Ejecutar y depurar una app en un emulador de Android.
- Entender la estructura base de un proyecto Compose.

**Limitaciones encontradas:**
- La primera compilación puede tardar por Gradle.
- En algunos casos, el emulador necesita reiniciarse si no detecta la app.
- La UI es simple, sin persistencia de datos ni animaciones (posibles mejoras futuras).

---

## 📤 Entrega

**Repositorio GitHub:**  


**Captura o video (≤ 30 s):**  
`contador_agustin.png`

---

✅ **Checklist de autoevaluación**
- [x] Proyecto creado con Jetpack Compose
- [x] Uso de `@Composable` y `remember { mutableStateOf() }`
- [x] App ejecutada en emulador
- [x] Contador funcional (sumar, restar, reset)
- [x] README completo con todos los apartados
- [x] Captura o video de funcionamiento
- [x] Repositorio subido a GitHub

---
