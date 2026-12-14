# TP: Comandos Básicos, Procesos y Utilidades en Linux

- **Materia:** Mantenimiento de Software
- **Estudiante:** Exequiel Díaz
- **Fecha de entrega:** 2026

> **Evidencias:** Las capturas deben ser reales, tomadas de tu propia terminal. Este documento prepara los espacios y las explicaciones, pero no inventa resultados de comandos ni capturas.

## Objetivo

Practicar la navegación y manipulación de archivos y directorios, el monitoreo de procesos, la consulta de información del sistema y el diagnóstico básico de red y espacio en disco mediante comandos de Linux.

---

## 1. Gestión de archivos, directorios y copias

### Comandos ejecutados

```bash
pwd
mkdir practica_comandos
cd practica_comandos
touch archivo_original.txt
cp archivo_original.txt copia_archivo.txt
ls -al
```

### Evidencia

![Navegación y archivos](assets/01_navegacion_archivos.png)

### Explicación de `ls` y `ls -al`

El comando `ls` muestra los nombres de los archivos y directorios de la ubicación actual. Al agregar las opciones `-al`, se obtiene un listado en formato largo e incluyendo también los elementos ocultos:

- `-a` (*all*): muestra todos los elementos, incluidos los nombres ocultos que comienzan con punto (`.`).
- `-l` (*long*): presenta información detallada, como permisos, cantidad de enlaces, propietario, grupo, tamaño y fecha de modificación.

Por lo tanto, `ls -al` permite inspeccionar más información que el listado simple.

---

## 2. Monitoreo y control de procesos

### Comandos ejecutados

Primero consultar los procesos asociados a la terminal:

```bash
ps
```

Luego iniciar el monitor interactivo:

```bash
top
```

Dentro de `top`, se puede presionar `h` para consultar la ayuda y `q` para salir.

### Evidencia

![Procesos y top](assets/02_procesos_top.png)

### Diferencia entre `ps` y `top`

El comando `ps` muestra una fotografía estática de los procesos en el momento en que se ejecuta. Sin opciones, normalmente presenta los procesos asociados a la terminal actual.

La herramienta `top` ofrece una vista interactiva y dinámica que se actualiza periódicamente. Permite observar los procesos y el uso de recursos del sistema en tiempo real, además de ordenar y consultar información mientras está abierta.

### Uso del comando `kill`

El comando `kill` se utiliza para enviar una señal a un proceso identificado por su PID (*Process ID*). Por ejemplo:

```bash
kill PID
```

Se reemplaza `PID` por el identificador numérico real del proceso. Por defecto, envía la señal `SIGTERM`, que solicita al proceso finalizar de manera ordenada. Si no responde, existen otras señales, como `SIGKILL` (`kill -9 PID`), que fuerza su finalización y debe utilizarse como último recurso.

---

## 3. Información del sistema y del núcleo (Kernel)

### Comandos ejecutados

```bash
uname -a
arch
cat /proc/cpuinfo
free
```

### Evidencia

![Información del sistema](assets/03_info_sistema.png)

### Información aportada por `uname -a` y `free`

- **`uname -a`** muestra información general del sistema y del núcleo (*kernel*), incluyendo el nombre del sistema operativo, el nombre del equipo, la versión y compilación del kernel, la arquitectura y otros datos del entorno.
- **`free`** muestra el estado de la memoria principal (RAM) y de la memoria de intercambio (*swap*): memoria total, usada, libre y disponible, entre otros valores.

Los otros comandos de esta actividad complementan la inspección:

- **`arch`** informa la arquitectura de la máquina.
- **`cat /proc/cpuinfo`** muestra información del procesador expuesta por el sistema, como modelo y características de la CPU.

---

## 4. Diagnóstico de red y espacio en disco

### Comandos ejecutados

Consultar el espacio de los sistemas de archivos:

```bash
df
```

Comprobar conectividad enviando cuatro paquetes:

```bash
ping -c 4 8.8.8.8
```

### Evidencia

![Red y espacio en disco](assets/04_red_espacio.png)

### Objetivo principal del comando `ping`

El comando `ping` se utiliza para comprobar si un destino de red puede alcanzarse mediante mensajes ICMP Echo Request y si responde con mensajes Echo Reply. También permite observar el tiempo de ida y vuelta y posibles pérdidas de paquetes.

En esta práctica, `-c 4` indica que se deben enviar cuatro solicitudes a la dirección `8.8.8.8`. Una falta de respuesta no demuestra por sí sola que el equipo esté desconectado: la red o el destino pueden filtrar o bloquear mensajes ICMP.

---

## Lista de verificación para la entrega

- [ ] Ejecutar los comandos en una terminal Linux real.
- [ ] Guardar la captura de navegación y archivos como `assets/01_navegacion_archivos.png`.
- [ ] Guardar la captura de monitoreo de procesos como `assets/02_procesos_top.png`.
- [ ] Guardar la captura de información del sistema como `assets/03_info_sistema.png`.
- [ ] Guardar la captura de red y espacio en disco como `assets/04_red_espacio.png`.
- [ ] Cada captura debe mostrar la ventana completa de terminal, el prompt con usuario y host, los comandos y sus salidas.
- [ ] Revisar que las imágenes estén en la carpeta `assets/` y tengan exactamente los nombres indicados.
- [ ] Entregar en Google Classroom la URL del repositorio público de GitHub.

## Ubicación en GitHub

Este trabajo se encuentra organizado en `linux/tp-comandos-basicos/` dentro del repositorio `mantenimiento-de-software`.
