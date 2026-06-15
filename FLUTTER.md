# 📱 Manual de Instalación de Flutter para el Taller

> Guía paso a paso para dejar tu computadora lista y poder ejecutar una aplicación Flutter en un emulador de Android.
> **Sistema operativo de referencia: Windows.**

---

## 📋 Tabla de contenido

1. [Requerimientos de la máquina](#1-requerimientos-de-la-máquina)
2. [Instalación de Git](#2-instalación-de-git)
3. [Instalación del SDK de Flutter](#3-instalación-del-sdk-de-flutter)
4. [Añadir Flutter a la ruta (PATH)](#4-añadir-flutter-a-la-ruta-path)
5. [Instalación de Android Studio](#5-instalación-de-android-studio)
6. [Instalación de los plugins de Flutter y Dart](#6-instalación-de-los-plugins-de-flutter-y-dart)
7. [Configuración de las herramientas de Android (SDK)](#7-configuración-de-las-herramientas-de-android-sdk)
8. [Configurar JAVA_HOME (¡importante!)](#8-configurar-java_home-importante)
9. [Verificar todo con flutter doctor](#9-verificar-todo-con-flutter-doctor)
10. [Crear el emulador de Android](#10-crear-el-emulador-de-android)
11. [Ejecutar tu primer proyecto](#11-ejecutar-tu-primer-proyecto)
12. [Optimización de memoria RAM](#12-optimización-de-memoria-ram)
13. [Solución de problemas comunes](#13-solución-de-problemas-comunes-troubleshooting)

---

## 1. Requerimientos de la máquina

Antes de empezar, asegúrate de que tu computadora cumpla con lo siguiente:

### Espacio en disco

Necesitas al menos **10 GB libres**, repartidos aproximadamente así:

| Componente | Espacio aproximado |
|---|---|
| SDK de Flutter | 3 GB |
| Git | ~64 MB |
| Android Studio (con paquetes) | 3 GB |
| Emulador de Android | 2.1 GB |

### Hardware

- **Memoria RAM:** mínimo **8 GB**. Con menos, el emulador funcionará lento (más adelante hay una sección dedicada a optimizar esto).
- **Procesador:** AMD Ryzen 5 serie 5000 (o su equivalente en Intel, como un Core i5) **o superior**.

> 💡 **Recomendación:** si tu equipo tiene 8 GB de RAM o menos, lee con atención la [sección 12 (Optimización de RAM)](#12-optimización-de-memoria-ram) y la [sección 13 (Solución de problemas)](#13-solución-de-problemas-comunes-troubleshooting) **antes** de compilar. Te ahorrarán muchos dolores de cabeza.

---

## 2. Instalación de Git

> *Si ya tienes Git instalado (no confundir con GitHub), puedes saltarte esta sección.*

La instalación de Git es **necesaria**, porque Flutter se descarga clonando su repositorio.

Para verificar si ya lo tienes, abre PowerShell y ejecuta:

```powershell
git --version
```

Si te muestra un número de versión (ej. `git version 2.45.0`), ya lo tienes y puedes pasar a la sección 3. Si dice que el comando no se reconoce, instálalo con una de estas dos opciones:

### Opción A — Instalación desde la web

1. Entra al enlace de descarga: **https://git-scm.com/download/win**
<img width="921" height="575" alt="image" src="https://github.com/user-attachments/assets/89b66ca8-aa30-4b3d-95d0-a7085f66c89b" />

2. Descarga el instalador de 64 bits y ejecútalo.
3. Durante la instalación, **acepta todas las opciones que el instalador sugiere por defecto** (no necesitas cambiar nada para este taller).

### Opción B — Instalación por PowerShell (más rápida)

Abre PowerShell y ejecuta:

```powershell
winget install --id Git.Git -e --source winget
```

Cuando termine, **cierra y vuelve a abrir PowerShell** y verifica con `git --version`.

---

## 3. Instalación del SDK de Flutter

1. Ingresa al siguiente enlace: **https://docs.flutter.dev/install/manual**
<img width="921" height="429" alt="image" src="https://github.com/user-attachments/assets/14fd0c82-9793-4119-a508-5853e33d258d" />

2. Haz clic en el botón para descargar el archivo `.zip` del SDK de Flutter. *(La descarga suele tardar un par de minutos.)*
3. Decide dónde vas a guardar Flutter. **Se recomienda una ruta sencilla, sin espacios ni caracteres especiales**, por ejemplo:
   ```
   C:\Users\TU_USUARIO\flutter
   ```
   > ⚠️ **Evita** carpetas como `C:\Program Files\`, porque tienen restricciones de permisos que causan errores.

4. Descomprime el `.zip`. Puedes hacerlo de dos formas:

   **Forma fácil:** clic derecho sobre el `.zip` → *Extraer todo…* → elige tu carpeta destino.

   **Forma por terminal:** abre PowerShell y ejecuta (reemplazando las rutas):
   ```powershell
   Expand-Archive -Path "C:\Users\TU_USUARIO\Downloads\flutter_windows.zip" -DestinationPath "C:\Users\TU_USUARIO\"
   ```
<img width="1039" height="78" alt="image" src="https://github.com/user-attachments/assets/6a4f6703-3620-4c18-ba31-74d3c181d669" />

Al terminar, deberías tener una carpeta como `C:\Users\TU_USUARIO\flutter` que contiene, entre otras cosas, una subcarpeta llamada **`bin`**. Anota esta ruta, la necesitarás en el siguiente paso.

---

## 4. Añadir Flutter a la ruta (PATH)

Esto le permite a Windows reconocer el comando `flutter` desde cualquier terminal.

1. En el buscador de Windows escribe **"Variables de entorno"** y selecciona la opción **"Editar las variables de entorno del sistema"**.
<img width="921" height="419" alt="image" src="https://github.com/user-attachments/assets/c62b0ce8-cb9c-4421-bb5e-32a749684dab" />

2. En la ventana que aparece, haz clic en el botón **"Variables de entorno…"**.
3. En el recuadro de abajo (*Variables del sistema* o *Variables de usuario*), busca y selecciona la variable llamada **`Path`** y haz clic en **"Editar…"**.
<img width="688" height="729" alt="image" src="https://github.com/user-attachments/assets/316446a8-889f-4e7f-a8ce-bd0c22141c5b" />

4. Haz clic en **"Nuevo"** y pega la ruta de la carpeta **`bin`** de Flutter, por ejemplo:
   ```
   C:\Users\TU_USUARIO\flutter\bin
   ```
<img width="765" height="846" alt="image" src="https://github.com/user-attachments/assets/5a3c0f64-b1ab-4419-a013-348b08e0cbb7" />

5. Haz clic en **"Aceptar"** en **todas** las ventanas abiertas para guardar los cambios.

### Verificar la instalación

⚠️ **Importante:** cierra cualquier terminal que tengas abierta y abre una **nueva** (los cambios del PATH solo se aplican en terminales nuevas). Luego ejecuta:

```powershell
flutter --version
```

Si te muestra la versión de Flutter, ¡vas excelente! 🎉

---

## 5. Instalación de Android Studio

1. Descarga Android Studio desde **https://developer.android.com/studio** e instálalo.
2. Durante la instalación, asegúrate de que vengan marcados (suelen venir por defecto):
   - **Android SDK**
   - **Android SDK Platform**
   - **Android Virtual Device (AVD)**
3. Acepta las opciones por defecto y deja que termine la instalación. La primera vez que abras Android Studio, completará una configuración inicial descargando componentes; déjalo terminar.

### consideraciones a marcar 
----
<img width="1120" height="837" alt="image" src="https://github.com/user-attachments/assets/f95bc379-09a6-4c7e-8478-1b5aa0c63ad1" />
### Acepta todas las licencias 
<img width="1121" height="843" alt="image" src="https://github.com/user-attachments/assets/80da2436-ae8b-4f57-98ec-8a7dd678f706" />

---

## 6. Instalación de los plugins de Flutter y Dart

1. Abre Android Studio.
2. Ve a **Settings** (icono de engranaje, o `Ctrl + Alt + S`) → **Plugins**.
<img width="576" height="329" alt="image" src="https://github.com/user-attachments/assets/9e3e008a-c516-4d4e-9359-21f456bb2ed2" />

3. En la pestaña **Marketplace**, busca **Flutter** e instálalo.
   - Al instalar Flutter, te preguntará si quieres instalar también **Dart**. **Acepta** (Dart es obligatorio) si no te aparece busca dart y descargalo.
<img width="644" height="485" alt="image" src="https://github.com/user-attachments/assets/6b117a79-743e-4b2f-817c-cd962e39cae9" />

4. **Reinicia Android Studio** (ciérralo y vuelve a abrirlo) para que los plugins se activen.

---

## 7. Configuración de las herramientas de Android (SDK)

1. En Android Studio, ve a **Settings** → **Languages & Frameworks** → **Android SDK**.
   - *(También puedes buscar "SDK Manager" en la barra de búsqueda de Settings.)*
2. Entra a la pestaña **SDK Tools** y asegúrate de que estén **marcadas e instaladas** las siguientes opciones:
   - ✅ Android SDK Build-Tools
   - ✅ Android SDK Command-line Tools
   - ✅ Android Emulator
   - ✅ Android SDK Platform-Tools
3. Algunas vienen marcadas por defecto; solo confirma que estén todas presentes. Haz clic en **OK / Apply** para que se descarguen e instalen.
<img width="921" height="696" alt="image" src="https://github.com/user-attachments/assets/e65477d8-cdc5-47e2-924d-254d855bbcb5" />

---

## 8. Configurar JAVA_HOME (¡importante!)

> 🛑 **No te saltes este paso.** Si la terminal no sabe dónde está Java, al compilar verás el error:
> `ERROR: JAVA_HOME is not set and no 'java' command could be found in your PATH.`

La buena noticia es que **Android Studio ya incluye su propia versión de Java**; solo hay que indicarle a Windows dónde está.

### Paso 1 — Verifica la ruta de Java

Android Studio normalmente instala Java aquí:

```
C:\Program Files\Android\Android Studio\jbr
```

Confírmalo ejecutando en PowerShell:

```powershell
Test-Path "C:\Program Files\Android\Android Studio\jbr"
```

Si responde `True`, esa es la ruta correcta. *(Si responde `False`, búscala manualmente dentro de la carpeta de instalación de Android Studio: la carpeta `jbr`.)*

### Paso 2 — Configura las variables de entorno

Ejecuta estos **dos comandos** en PowerShell, uno por uno (presiona Enter después de cada uno):

```powershell
[System.Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Android\Android Studio\jbr", "User")
```

```powershell
[System.Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\Program Files\Android\Android Studio\jbr\bin", "User")
```

### Paso 3 — Reinicia la terminal y verifica

Cierra la terminal, abre una **nueva** y ejecuta:

```powershell
java -version
```

Debería mostrar algo como `openjdk version "21..."`. Si lo hace, ¡Java ya está configurado! ✅

---

## 9. Verificar todo con flutter doctor

`flutter doctor` es tu mejor amigo: revisa toda la instalación y te dice exactamente qué falta.

```powershell
flutter doctor
```

Verás una lista con checks✓ (correcto) y posibles ✗ (falta algo). Lo ideal es tener ✓ en:

- Flutter
- Android toolchain
- Android Studio
<img width="921" height="211" alt="image" src="https://github.com/user-attachments/assets/24b7b127-765d-4995-b1cd-fb920032bd9b" />

### Aceptar las licencias de Android


```powershell
flutter doctor --android-licenses
```

Escribe **`y`** y presiona Enter en cada licencia que aparezca, hasta aceptarlas todas. Luego vuelve a correr `flutter doctor` para confirmar.

> 💡 No te preocupes si aparece una ✗ en "Chrome" o "Visual Studio (Windows desktop)": no los necesitamos para correr en el emulador de Android.

---

## 10. Crear el emulador de Android

El emulador es un "teléfono virtual" donde correrá tu app.

1. En Android Studio, abre el **Device Manager**:
   - **Tools → Device Manager**, o el icono de teléfono 📱 en la barra lateral derecha.
<img width="921" height="200" alt="image" src="https://github.com/user-attachments/assets/5c5d88de-ef55-4fab-916a-bb6da8c128c7" />
1.1 En algunas versiones esta acciones se encuentran en _more actions_
<img width="1600" height="748" alt="image" src="https://github.com/user-attachments/assets/08979b5f-6a70-4dc2-acd9-b34e7d8f6f28" />

2. Haz clic en **+** → **Create Virtual Device**.
<img width="846" height="335" alt="image" src="https://github.com/user-attachments/assets/e730fc70-f7d7-4722-9d28-000b9e2fdb68" />

3. Selecciona un dispositivo: se recomienda **Pixel 7** o superior. Clic en **Next**.
<img width="672" height="502" alt="image" src="https://github.com/user-attachments/assets/01382f22-1d4c-47b7-a2e2-a5e694b0f3eb" />

4. Elige una imagen del sistema (una versión reciente de Android, por ejemplo **API 34, 35 o 36**). Si no está descargada, haz clic en el icono de descarga ⬇ junto al nombre y espera a que termine.
<img width="921" height="677" alt="image" src="https://github.com/user-attachments/assets/39579ac6-0f1b-4c54-a7fb-0bf84d45f5ed" />

5. Clic en **Finish**.
6. Para probarlo, presiona el botón **▶ (Play)** junto al dispositivo.
   > ⏳ La **primera vez** que arranca el emulador puede tardar **hasta 15 minutos** en levantar. Ten paciencia; las siguientes veces será mucho más rápido.

### Verificar que el emulador fue detectado

Con el emulador **encendido**, ejecuta en la terminal:

```powershell
flutter devices
```

Si tu emulador aparece en la lista (algo como `sdk gphone64 x86 64`), ¡está listo! ✅

**Recuerda apagar el emulador **

---

## 11. Ejecutar tu primer proyecto

### Crear el proyecto

**Desde Android Studio:** **File → New → New Flutter Project** → selecciona el SDK de Flutter → elige *Application* → ponle nombre → **Create**.
<img width="1037" height="917" alt="image" src="https://github.com/user-attachments/assets/38977249-d65e-4b42-8aae-c78e3271e2b5" />
Si no te aparece la  ruta por defecto --> Selecciona los tres puntos --> Busca el archivo de la ruta

**Desde la terminal:**
```powershell
flutter create prueba_ff
cd prueba_ff
```

### Correr la app

1. **Enciende el emulador** desde el Device Manager y espera a que cargue **por completo** (hasta ver la pantalla de inicio de Android).
2. En la barra superior de Android Studio, en el selector **"Select Device"**, elige tu emulador (aparecerá como *"Pixel 7 API 36 (mobile)"*).

   > ❗ **Si el emulador NO aparece en esa lista**, es porque todavía no terminó de encender, o el daemon de Flutter está "dormido". Enciéndelo primero y, si hace falta, usa la opción **Restart Flutter Daemon** del mismo menú desplegable.

3. Presiona el botón verde **Run ▶** (o `Shift + F10`). También puedes usar la terminal:
   ```powershell
   flutter run
   ```

### Qué esperar

- La **primera compilación** descarga dependencias y compila todo desde cero: puede tardar **de 5 a 15 minutos**. Mientras veas *"Running Gradle task 'assembleDebug'..."* y la barra de progreso moviéndose (sin errores rojos), **está trabajando bien**.
- Las siguientes compilaciones serán mucho más rápidas (segundos o 1–2 minutos) gracias al caché.
- En caso de generar error avance al punto 12 

Cuando termine, tu app aparecerá en el emulador. 🎉

> 💡 **Hot reload:** mientras la app corre, guarda cambios y presiona `r` en la terminal (o el icono del rayo ⚡) para ver los cambios al instante sin reiniciar la app.
---
> 💡 **Ejecución exitosa:** Sí tu programa ejecuta, no realices el paso 12 
---

## 12. Optimización de memoria RAM

El emulador de Android y Gradle (el compilador) consumen **mucha** RAM. Si los ejecutas juntos en una máquina con poca memoria, Windows puede "matar" el proceso de compilación y verás errores como *"the daemon has disappeared"*. Estas configuraciones lo previenen.

### A. Limitar la memoria que usa Gradle

1. En tu proyecto, abre el archivo **`android/gradle.properties`**.
2. Busca la línea `org.gradle.jvmargs` (o agrégala si no existe) y déjala así:
   ```properties
   org.gradle.jvmargs=-Xmx1536M
   ```
   Esto limita Gradle a 1.5 GB en lugar de los 4+ GB que intenta usar por defecto.
3. Guarda el archivo.

### B. Reducir la RAM del emulador

En **Device Manager** → icono de lápiz ✏️ (editar tu dispositivo) → **Show Advanced Settings** → busca **RAM** y bájala a **1536 MB**.
<img width="1155" height="892" alt="image" src="https://github.com/user-attachments/assets/c99be3b3-2674-49bc-b255-437303fecda5" />


### C. Estrategia recomendada: compilar primero, ejecutar después

En máquinas con poca RAM, conviene **separar** la compilación pesada de la ejecución:

1. **Cierra el emulador** por completo.
2. Compila desde la terminal (esto hace el trabajo pesado con la RAM libre):
   ```powershell
   flutter build apk --debug
   ```
   > Si el proceso se interrumpe a la mitad, simplemente **vuelve a ejecutar el mismo comando**: retoma desde donde quedó gracias al caché.
3. Cuando termine (verás `✓ Built build\app\outputs\flutter-apk\app-debug.apk`), **enciende el emulador** y ejecuta:
   ```powershell
   flutter run
   ```
   Esta vez será rápido porque la compilación ya está hecha.

### D. Aumentar la memoria virtual de Windows (colchón extra)

1. Presiona `Win + R`, escribe `sysdm.cpl` y Enter.
2. Pestaña **Opciones avanzadas** → en *Rendimiento*, botón **Configuración** → pestaña **Opciones avanzadas** → botón **Cambiar** (Memoria virtual).
3. Desmarca *"Administrar automáticamente"*, selecciona el disco **C:**, elige **Tamaño personalizado** y pon: **Inicial `4096`**, **Máximo `8192`** (MB).
4. Acepta y **reinicia la PC**.

---

## 13. Solución de problemas comunes (Troubleshooting)

A continuación, los errores más frecuentes durante el taller y cómo resolverlos.

### ❌ El emulador no aparece en "Select Device"

**Causa:** el emulador está creado pero apagado. Android Studio solo muestra los dispositivos que están **encendidos**.

**Solución:** abre **Device Manager**, presiona **▶** junto a tu dispositivo, espera a que cargue por completo y vuelve a abrir el selector. Si aun así no aparece, usa **Restart Flutter Daemon** en el menú desplegable de dispositivos.

---

### ❌ `JAVA_HOME is not set and no 'java' command could be found`

**Causa:** la terminal no sabe dónde está Java (Android Studio usa su Java interno automáticamente, pero la terminal no lo conoce hasta que lo configuras).

**Solución:** sigue la [sección 8 (Configurar JAVA_HOME)](#8-configurar-java_home-importante).

---

### ❌ `The message received from the daemon indicates that the daemon has disappeared`

**Causa:** Gradle se quedó **sin RAM** y Windows lo cerró. Es el error más común en máquinas con 8 GB o menos.

**Solución:**
1. Aplica las configuraciones de la [sección 12 (Optimización de RAM)](#12-optimización-de-memoria-ram), especialmente limitar Gradle a `1536M` y usar la estrategia de "compilar primero, ejecutar después".
2. Detén los procesos de Gradle colgados y limpia el proyecto:
   ```powershell
   cd android
   .\gradlew --stop
   cd ..
   flutter clean
   flutter pub get
   ```
   > 💡 **Cada intento de compilación avanza un poco más** (Gradle guarda lo que ya descargó), así que si falla, vuelve a intentarlo.

---

### ❌ Error de PowerShell al escribir comandos: `No se encuentra ningún parámetro de posición…`

**Causa:** se escribieron **dos comandos en una sola línea**. Por ejemplo:
```powershell
cd android.\gradlew --stop   # ❌ INCORRECTO
```

**Solución:** cada comando va en **su propia línea**, presionando Enter después de cada uno:
```powershell
cd android
.\gradlew --stop
cd ..
```
O, si prefieres una sola línea, sepáralos con punto y coma `;`:
```powershell
cd android; .\gradlew --stop; cd ..; flutter clean; flutter pub get
```

> 💡 **Tip:** sabrás que estás en la carpeta correcta porque el *prompt* cambia. Tras `cd android` dirá `...\prueba_ff\android>`, y tras `cd ..` volverá a `...\prueba_ff>`.

---

### ❌ La compilación parece "congelada" en *Running Gradle task 'assembleDebug'...*

**Causa:** normalmente **no está congelada**, solo es lenta la primera vez.

**Solución:** ten paciencia (5–15 minutos la primera vez). Mientras no aparezca texto **en rojo** con un error, está trabajando. Cierra otros programas pesados (Chrome, juegos) para liberar RAM.

---

### 🧹 Archivos `hs_err_pid*.log` en la carpeta `android`

Son "reportes de error" que Java genera cuando se queda sin memoria y crashea. **Confirman que el problema era de RAM.** Una vez que todo funcione, puedes **borrarlos sin problema**.

---

## ✅ Checklist final

Antes de dar por terminada la instalación, confirma que:

- [ ] `git --version` responde correctamente
- [ ] `flutter --version` responde correctamente
- [ ] `java -version` responde correctamente
- [ ] `flutter doctor` muestra ✓ en Flutter, Android toolchain y Android Studio
- [ ] El emulador enciende y aparece en `flutter devices`
- [ ] La app de demostración corre en el emulador


---




