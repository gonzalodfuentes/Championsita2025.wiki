
# 💾 Guía de Instalación – Championsita 2025

Esta guía te explicará paso a paso cómo instalar y ejecutar **Championsita 2025** en tu computadora. No hace falta que sepas mucho de computación, solo seguí las instrucciones. 🚀

---

## 📦 Requisitos Previos

Antes de instalar el juego, necesitás tener lo siguiente:

1. **Java JDK 8 o superior**  
   ➤ [Descargar Java JDK](https://www.oracle.com/java/technologies/javase-downloads.html)

2. **Git** (para clonar el repositorio)  
   ➤ [Descargar Git](https://git-scm.com/downloads)

3. **IntelliJ IDEA / Eclipse / NetBeans** (recomendado: IntelliJ)  
   ➤ [Descargar IntelliJ IDEA](https://www.jetbrains.com/idea/)

---

## 📥 Paso 1: Clonar el Repositorio

1. Abrí Git Bash o tu consola preferida.
2. Escribí el siguiente comando:

```
git clone https://github.com/gonzalodfuentes/Championsita2025.git
```

3. Presioná Enter y esperá a que se descargue el proyecto.

---

## 🛠️ Paso 2: Abrir el Proyecto en IntelliJ IDEA

1. Abrí IntelliJ IDEA.
2. Hacé clic en **"Open"** y buscá la carpeta que se descargó (`Championsita2025`).
3. Seleccionala y hacé clic en **"OK"**.

---

## 🔄 Paso 3: Configurar el Proyecto

1. IntelliJ detectará automáticamente que es un proyecto de Gradle o Java.
2. Esperá a que cargue y sincronice las dependencias (esto puede tardar unos minutos).
3. Si el proyecto usa **LibGDX**, asegurate de que esté bien configurada la ruta en el `build.gradle`.

---

## ▶️ Paso 4: Ejecutar el Juego

1. En IntelliJ, abrí el archivo que tenga el método `main`, probablemente en algo como `Main.java` o `DesktopLauncher.java`.
2. Hacé clic derecho sobre el archivo y elegí **"Run"**.
3. ¡Listo! El juego debería abrirse.

---

## ❗ Problemas Comunes

| Problema | Solución |
|---------|----------|
| `Java not found` | Asegurate de haber instalado el JDK y de agregarlo al PATH. |
| Error de Gradle | Revisá que estés conectado a internet y que IntelliJ sincronizó correctamente. |
| No arranca el juego | Verificá que estés ejecutando la clase correcta (`main`). |

---

## 🙋‍♂️ ¿Necesitás ayuda?

Si algo no funciona o tenés dudas, creá un issue en el repo:

🔗 [Ir al repositorio](https://github.com/gonzalodfuentes/Championsita2025)
