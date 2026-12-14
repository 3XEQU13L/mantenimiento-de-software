# TP: Sistema de Archivos en Linux

- **Materia:** Mantenimiento de Software
- **Estudiante:** Exequiel Díaz
- **Fecha de entrega:** 2026

> **Evidencias:** Las capturas deben ser reales y tomadas de tu propia terminal. Este README prepara las explicaciones y los espacios para las imágenes; no incluye capturas simuladas.

## Objetivo

Explorar la estructura del sistema de archivos de Linux, comprender la distinción entre mayúsculas y minúsculas, reconocer archivos ocultos, aplicar buenas prácticas al nombrar archivos y directorios, e inspeccionar los directorios `/proc` y `/dev`.

---

## 1. Estructura del árbol de directorios

### Comando ejecutado

```bash
ls -l /
```

### Evidencia

![Listado de la raíz](assets/01_raiz_ls.png)

### Función de los directorios

| Directorio | Función |
|---|---|
| `/etc` | Contiene archivos de configuración del sistema y de la mayoría de los programas instalados. |
| `/home` | Contiene los directorios personales de los usuarios, donde guardan sus archivos y configuraciones. |
| `/dev` | Contiene archivos especiales que representan dispositivos de hardware y otros recursos del sistema. |
| `/var` | Almacena datos variables, como registros del sistema (*logs*), colas y otros datos que cambian durante el funcionamiento. |

---

## 2. Sensibilidad a mayúsculas y minúsculas (Case Sensitivity)

### Comandos ejecutados

```bash
touch Ejercicio.txt
touch ejercicio.txt
ls -l ejercicio* Ejercicio*
```

### Evidencia

![Case sensitivity](assets/02_case_sensitivity.png)

### ¿Por qué Linux permite tener ambos archivos en la misma carpeta?

Linux distingue las letras mayúsculas de las minúsculas en los nombres de archivos. Por eso, `Ejercicio.txt` y `ejercicio.txt` se consideran nombres diferentes y pueden existir al mismo tiempo en un mismo directorio.

En muchos entornos Windows, el sistema de archivos suele tratar esos nombres sin distinguir mayúsculas y minúsculas de forma predeterminada. Por esa razón, normalmente no permite crear ambos nombres en la misma carpeta.

---

## 3. Visualización y gestión de archivos ocultos

### Comandos ejecutados

```bash
touch .mi_configuracion_oculta
ls
ls -la
```

### Evidencia

![Archivos ocultos](assets/03_archivos_ocultos.png)

### ¿Para qué sirven los archivos ocultos?

En Linux, un archivo o directorio cuyo nombre comienza con un punto (`.`) se considera oculto. Esta convención permite mantener menos visibles en los listados comunes los archivos de configuración y otros elementos auxiliares, evitando que se mezclen con los archivos de uso cotidiano.

El archivo no está cifrado ni protegido por el hecho de ser oculto: se puede mostrar con `ls -a` o `ls -la`. En esta actividad, `ls` no muestra normalmente `.mi_configuracion_oculta`, mientras que `ls -la` sí lo incluye junto con información detallada.

---

## 4. Buenas prácticas en nombres de archivos

### Comando ejecutado

```bash
mkdir tp_sistema_ficheros_2026
```

### Evidencia

![Creación de directorio](assets/04_creacion_directorio.png)

### Justificación del nombre

El nombre `tp_sistema_ficheros_2026` cumple con las recomendaciones porque utiliza letras minúsculas, guiones bajos para separar palabras y números. No contiene espacios, acentos, caracteres especiales ni la letra ñ.

En cambio, `TP Sistema de Ficheros (Año 2026)!.doc` incluye espacios, mayúsculas, paréntesis, un signo de exclamación y una letra con tilde. Estos caracteres pueden complicar la escritura de comandos, requerir comillas o caracteres de escape y generar inconvenientes en algunos scripts o herramientas. Por eso se recomienda utilizar nombres simples y consistentes.

---

## 5. Exploración de dispositivos y procesos

### Comandos ejecutados

```bash
ls /proc
ls /dev
```

### Evidencia

![Directorios proc y dev](assets/05_proc_dev.png)

### ¿Qué información almacena el directorio `/proc`?

El directorio `/proc` es un sistema de archivos virtual que expone información del kernel y del estado del sistema. No contiene archivos comunes almacenados de forma permanente en el disco: sus entradas se generan dinámicamente.

Entre otros datos, permite consultar información sobre procesos en ejecución (mediante directorios identificados con sus PID), información del procesador, memoria, dispositivos y parámetros del kernel. Es una interfaz para inspeccionar el estado interno del sistema operativo.

---

## Lista de verificación para la entrega

- [ ] Ejecutar los comandos en una terminal Linux real.
- [ ] Guardar la captura del listado de la raíz como `assets/01_raiz_ls.png`.
- [ ] Guardar la captura de sensibilidad a mayúsculas y minúsculas como `assets/02_case_sensitivity.png`.
- [ ] Guardar la captura de archivos ocultos como `assets/03_archivos_ocultos.png`.
- [ ] Guardar la captura de creación del directorio como `assets/04_creacion_directorio.png`.
- [ ] Guardar la captura de exploración de `/proc` y `/dev` como `assets/05_proc_dev.png`.
- [ ] Cada captura debe mostrar el prompt de la terminal (usuario y nombre del equipo), el comando ejecutado y su salida.
- [ ] Verificar que las imágenes estén dentro de `assets/` y tengan exactamente los nombres indicados.
- [ ] Entregar en Google Classroom la URL directa del repositorio público.

## Ubicación en GitHub

Este trabajo está organizado en `linux/tp-sistemas-de-archivos/` dentro del repositorio `mantenimiento-de-software`.
