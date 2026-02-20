# U1_Post1_02230132004_Rizo_Miguel

**Universidad de Santander (UDES)**  
**Programa:** Ingeniería de Sistemas / Ingeniería de Software  
**Asignatura:** APLICACIONES MOVILES 
**Actividad:** Post-Contenido 1 – Laboratorio: Configuración de Entornos de Desarrollo  
**Fecha:** 20 de febrero de 2026  

**Estudiante:** Miguel Rizo  
**Código de estudiante:** 02230132004  

## Objetivo de la Actividad

Instalar, configurar y verificar el funcionamiento de **Android Studio** como entorno de desarrollo principal para aplicaciones móviles.  
Crear un proyecto base en **Kotlin**, ejecutarlo en un emulador (AVD), y utilizar herramientas de depuración como **Logcat** y **breakpoints** para analizar el comportamiento de la aplicación.

## Entorno de Desarrollo Utilizado

- **Sistema Operativo:** Windows 11 (o el que estés usando – cámbialo si es diferente)  
- **Android Studio:** Panda 1 | 2025.3.1 Patch 1 (versión estable más reciente – febrero 2026)  
- **JDK:** 17 (incluido con Android Studio)  
- **SDK Platform:** API 34 (Android 14)  
- **Emulador (AVD):** Pixel 7 – API 34 (x86_64)  
- **Lenguaje:** Kotlin  
- **Minimum SDK:** API 26 (Android 8.0 Oreo)  

## Capturas de Pantalla (Entregables)

Todas las capturas están incluidas en la carpeta `capturas/` del repositorio:

1. **captura1_sdk_manager.png**  
   SDK Manager mostrando componentes instalados (API 34, Build-Tools, Emulator, etc.)

2. **captura2_estructura_proyecto.png**  
   Vista Android del proyecto en Android Studio (carpetas java, res, manifests, build.gradle.kts)

3. **captura3_hello_world.png**  
   Aplicación original ejecutándose en emulador mostrando "Hello World!"

4. **captura4_paradigmas.png**  
   Aplicación modificada mostrando las tres tarjetas con información de los paradigmas (Nativo, Híbrido, Multiplataforma)

5. **captura5_logcat.png**  
   Logcat filtrado por tag "EcosistemaMovil" mostrando mensajes Log.d, Log.i (y opcionalmente Log.w / Log.e)

6. **captura6_debugger.png**  
   Debugger detenido en breakpoint dentro del bucle forEachIndexed, mostrando valores de las variables (index, nombre, tech, desc)

## Instrucciones para Ejecutar el Proyecto

Clonar repo (git clone ...)
Abrir en Android Studio
Sincronizar Gradle
Configurar/empezar emulador (Pixel 7 API 34)
Run la app (Shift+F10)
Debug: breakpoint en forEachIndexed, Shift+F9, revisar variables
Logcat: filtrar por "EcosistemaMovil"

## Problemas Encontrados y Soluciones

Gradle no sincroniza → Invalidate Caches / Restart, eliminar .gradle, verificar internet.

Emulador lento → Habilitar virtualización en BIOS (VT-x/AMD-V), instalar HAXM, asignar más RAM al AVD (mínimo 2 GB).

Error de compilación → Verificar coincidencia de package name, Clean/Rebuild Project.

App crashea → Revisar Logcat (nivel Error), stack trace, package name.

Logcat no muestra mensajes → Filtrar correctamente por tag.

Di que los resolviste y no hubo crashes graves.
