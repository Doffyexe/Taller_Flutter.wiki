# Manual de instalación de Flutter

> Guía para instalar Flutter usando **Visual Studio Code** como entorno de desarrollo.
> Curso: *Lenguajes para aplicaciones comerciales* — Universidad de Costa Rica.

Al momento de escribir este manual, la versión estable de Flutter es **3.44.x** (con Dart **3.12.x**). Los pasos son válidos para versiones posteriores.

---

## 1. Requisitos previos

Antes de empezar, asegurate de tener:

- **Visual Studio Code** instalado. Toda la instalación de Flutter se hará desde aquí.
- **Git** instalado, ya que Flutter se descarga clonando su repositorio. Verificalo con `git --version` en una terminal.
- **Conexión a internet** estable (la descarga del SDK pesa varios cientos de MB).
- **Espacio en disco**: al menos ~3 GB libres para el SDK de Flutter.

---

## 2. Instalar la extensión de Flutter en VS Code

1. Abrí Visual Studio Code.
2. Andá al panel de **Extensiones** (`Ctrl + Shift + X`).
3. Buscá **Flutter** e instalá la extensión oficial (publicada por *Dart-Code* / Flutter). Esto instala automáticamente también la extensión **Dart**.

![Extensión oficial de Flutter en VS Code](img/01-extension-flutter.png)

---

## 3. Descargar e instalar el SDK de Flutter

La instalación se hace desde la propia paleta de comandos de VS Code.

1. Abrí la **paleta de comandos**:

   **`Ctrl + Shift + P`**

2. Escribí y seleccioná **`Flutter: New Project`**.

   ![Paleta de comandos con Flutter: New Project](img/02-new-project.png)

3. VS Code detectará que no tenés el SDK y mostrará la opción **`Download SDK`**. Seleccionala.

4. En el cuadro de diálogo **"Seleccionar carpeta para Flutter SDK"**, elegí dónde querés instalar Flutter (por ejemplo, `C:\Users\TuUsuario\flutter`).

   > Recomendación: evitá carpetas con espacios o caracteres especiales en la ruta.

5. Hacé clic en **`Clone Flutter`**. VS Code clonará el SDK desde GitHub.

6. Podés ver el avance de la descarga en la **terminal** de VS Code.

7. Cuando termine, hacé clic en **`Add SDK to PATH`** para que el comando `flutter` quede disponible en cualquier terminal.

8. Si vuelve a aparecer el aviso de que falta el SDK (el mismo del paso 3.3), **reiniciá VS Code**: cerralo por completo y volvé a abrirlo. El cambio en el PATH se aplica al reiniciar.

---

## 4. Verificar la instalación

Abrí la terminal integrada de VS Code:

- En teclado en español: **`Ctrl + ñ`**
- Alternativa universal: **`Ctrl + ` `** (la tecla del acento grave)

Ejecutá:

```bash
flutter doctor -v
```

Este comando revisa tu entorno y muestra qué está listo y qué falta.

### Cómo leer el resultado

Lo más importante es la **primera línea**. Si ves algo como:

```
[√] Flutter (Channel stable, 3.44.x, on Microsoft Windows ...)
```

…la instalación fue **exitosa**. Eso es lo único imprescindible para empezar a programar.

> **⚠️ Importante: no todos los errores son problemas reales.**
> En Windows es normal que `flutter doctor` muestre estas dos marcas, y **ninguna impide programar ni desarrollar para web**:
>
> | Marca | Qué significa | ¿Hay que arreglarlo? |
> |-------|---------------|----------------------|
> | `[X] Android toolchain` — *Unable to locate Android SDK* | No tenés instalado Android Studio / el SDK de Android. | Solo si querés usar un **emulador de Android**. Ver sección 6. |
> | `[!] Visual Studio - missing components` | Falta el componente de C++ para compilar apps **nativas de Windows** (`.exe`). | Solo si vas a generar ejecutables de Windows. Para web no se necesita. |
>
> Si en cambio ves `[√] Connected device (... available)` con **Chrome** o **Edge**, ¡ya podés ejecutar apps Flutter en el navegador!

---

## 5. Crear y ejecutar tu primer proyecto (en el navegador)

Como en Windows sin Android SDK la opción más rápida es la web, podés correr tu app en Chrome:

1. Creá un proyecto: paleta de comandos (`Ctrl + Shift + P`) → **`Flutter: New Project`** → **`Application`** → elegí carpeta y nombre.
2. En la terminal de VS Code, ejecutá:

   ```bash
   flutter run -d chrome
   ```

3. Se abrirá tu app en Chrome. Probá el **Hot Reload**: cambiá un texto en `lib/main.dart`, guardá y mirá cómo se actualiza al instante.

---

## 6. (Opcional) Emulador de Android

Si necesitás ver la app en un dispositivo Android virtual:

1. Instalá **Android Studio** desde <https://developer.android.com/studio>. Esto instala el Android SDK y resuelve la `[X]` del paso 4.
2. Abrí Android Studio → **Virtual Device Manager** → creá un dispositivo (por ejemplo, un Pixel).
3. Aceptá las licencias en la terminal:

   ```bash
   flutter doctor --android-licenses
   ```

4. En VS Code, elegí el emulador en la barra de estado (abajo a la derecha) o con la paleta de comandos → **`Flutter: Launch Emulator`**.

---

## 7. (Opcional) Previsualizar la app como iPhone y Android

> **Nota técnica:** el simulador de **iOS** solo funciona en macOS (lo requiere Apple), así que **no se puede correr iOS real en Windows**. Para *visualizar* cómo se ve la app en distintos dispositivos sin un Mac, se usa el paquete `device_preview`, que dibuja la app dentro de marcos de iPhone, Android, tablets, etc. Es apariencia, no el sistema operativo real.

1. Agregá el paquete:

   ```bash
   flutter pub add device_preview
   ```

2. Envolvé tu app en `lib/main.dart`:

   ```dart
   import 'package:flutter/material.dart';
   import 'package:device_preview/device_preview.dart';

   void main() {
     runApp(
       DevicePreview(
         enabled: true, // poné false para ver la app a pantalla completa
         builder: (context) => const MyApp(),
       ),
     );
   }

   class MyApp extends StatelessWidget {
     const MyApp({super.key});

     @override
     Widget build(BuildContext context) {
       return MaterialApp(
         useInheritedMediaQuery: true,
         locale: DevicePreview.locale(context),
         builder: DevicePreview.appBuilder,
         home: const Scaffold(
           body: Center(child: Text('Hola desde varios dispositivos')),
         ),
       );
     }
   }
   ```

3. Ejecutá con `flutter run -d chrome` y usá el panel lateral para cambiar de dispositivo en vivo.

---

## 8. Solución de problemas comunes

| Problema | Solución |
|----------|----------|
| El comando `flutter` no se reconoce en la terminal | No se agregó al PATH o no reiniciaste VS Code. Repetí el paso 3.7 y reiniciá. |
| Sigue apareciendo "Unable to locate Android SDK" | Normal si no instalaste Android Studio. Ignoralo si solo usás web (sección 5). |
| `flutter doctor` marca Visual Studio con `[!]` | Solo afecta a apps nativas de Windows. No es necesario para web. |
| La descarga del SDK se interrumpe | Verificá tu conexión y volvé a ejecutar `Flutter: New Project` → `Download SDK`. |
| No aparece Chrome como dispositivo | Confirmá que Chrome está instalado y volvé a correr `flutter doctor`. |

---

## 9. Referencia rápida de comandos

```bash
flutter doctor -v              # Diagnóstico del entorno
flutter create mi_app          # Crear un proyecto nuevo
flutter run -d chrome          # Ejecutar la app en Chrome
flutter pub add <paquete>      # Agregar una dependencia
flutter pub get                # Descargar dependencias del pubspec.yaml
flutter --version              # Ver versión instalada
```

---

## 10. Recursos oficiales

- Documentación: <https://docs.flutter.dev>
- Instalación oficial: <https://docs.flutter.dev/get-started/install>
- Catálogo de widgets: <https://docs.flutter.dev/ui/widgets>
- DartPad (probar Flutter sin instalar nada): <https://dartpad.dev>

---

*Manual basado en el documento original del equipo, reorganizado y ampliado para uso en el repositorio.*


