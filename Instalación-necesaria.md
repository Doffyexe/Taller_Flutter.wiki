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

<img width="393" height="181" alt="image" src="https://github.com/user-attachments/assets/ead30d0a-c9ad-48f9-86a7-e7ba7a7a1cad" />


---

## 3. Descargar e instalar el SDK de Flutter

La instalación se hace desde la propia paleta de comandos de VS Code.

1. Abrí la **paleta de comandos**:

   **`Ctrl + Shift + P`**

2. Escribí y seleccioná **`Flutter: New Project`**.

  <img width="921" height="507" alt="image" src="https://github.com/user-attachments/assets/c48ea4f4-c800-4855-8885-48759eac4df4" />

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

## 4. Recursos oficiales

- Documentación: <https://docs.flutter.dev>
- Instalación oficial: <https://docs.flutter.dev/get-started/install>
- Catálogo de widgets: <https://docs.flutter.dev/ui/widgets>
- DartPad (probar Flutter sin instalar nada): <https://dartpad.dev>

---




