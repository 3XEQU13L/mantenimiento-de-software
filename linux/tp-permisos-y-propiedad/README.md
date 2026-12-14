# TP: Permisos de Archivos, Directorios y Propiedad en Linux

- **Materia:** Mantenimiento de Software
- **Estudiante:** Exequiel Díaz
- **Fecha de entrega:** 2026

> **Importante:** reemplazar el nombre del estudiante si corresponde. Las imágenes indicadas abajo deben ser capturas reales de la terminal utilizada para realizar la práctica. No se incluyen capturas simuladas.

## Objetivo

Practicar la lectura e interpretación de permisos en Linux, asignar permisos mediante notación octal y simbólica, cambiar la propiedad y el grupo de archivos y aplicar permisos de forma recursiva sobre directorios.

## Preparación

Abrir una terminal y trabajar en un directorio propio. Para mantener ordenados los archivos de prueba se puede crear una carpeta de trabajo:

```bash
mkdir -p ~/tp-permisos
cd ~/tp-permisos
```

Los comandos de las actividades se ejecutan dentro de esa carpeta. Antes de la actividad 4, comprobar que existan el grupo `docentes` y el usuario secundario `marta`:

```bash
getent group docentes
id marta
```

La guía propone esos nombres como ejemplos de grupo y usuario creados previamente. Si no existen, utilizar los nombres reales creados en trabajos anteriores y actualizar los comandos y la explicación. No crear cuentas o grupos nuevos sin autorización del docente.

---

## 1. Lectura e interpretación del formato long (`ls -l`)

### Comandos ejecutados

```bash
touch informe.txt
ls -l informe.txt
```

### Evidencia

![Listado de permisos](assets/01_lectura_permisos_ls.png)

### Interpretación

En la salida de `ls -l`, el primer bloque muestra el tipo de elemento y los permisos. Por ejemplo, una cadena como `-rw-r--r--` se interpreta así:

| Posición | Representación | Significado |
|---|---|---|
| Tipo | `-` | Archivo regular. |
| Tipo | `d` | Directorio. |
| Tipo | `l` | Enlace simbólico. |
| Propietario (`u`) | Primer grupo de tres caracteres | Permisos del usuario dueño. |
| Grupo (`g`) | Segundo grupo de tres caracteres | Permisos de los usuarios pertenecientes al grupo del archivo. |
| Otros (`o`) | Último grupo de tres caracteres | Permisos del resto de los usuarios. |

Los nueve caracteres posteriores al indicador de tipo se dividen en tres grupos de tres:

- `r` (*read*): permite leer el contenido de un archivo. En un directorio permite listar sus nombres, sujeto también a los permisos correspondientes.
- `w` (*write*): permite modificar un archivo. En un directorio permite crear, borrar o renombrar entradas, sujeto también a los permisos correspondientes.
- `x` (*execute*): permite ejecutar un archivo si es ejecutable. En un directorio permite atravesarlo/acceder a elementos conocidos dentro de él.
- `-`: indica que ese permiso no está concedido.

Por ejemplo, `-rw-r--r--` significa: archivo regular; el propietario puede leer y escribir; el grupo puede leer; y los demás usuarios pueden leer.

---

## 2. Asignación de permisos en modo octal (`chmod`)

### Comandos ejecutados

```bash
chmod 640 informe.txt
ls -l informe.txt

touch script.sh
chmod 755 script.sh
ls -l script.sh
```

### Evidencia

![Permisos chmod en modo octal](assets/02_chmod_octal.png)

### Cálculo de los valores

Cada permiso tiene un valor numérico:

| Permiso | Valor |
|---|---:|
| Lectura (`r`) | 4 |
| Escritura (`w`) | 2 |
| Ejecución (`x`) | 1 |
| Sin permiso (`-`) | 0 |

Se suman los valores de cada grupo (propietario, grupo y otros):

**Permiso `640` para `informe.txt`:**

- Propietario: `rw-` = 4 + 2 = **6**.
- Grupo: `r--` = 4 = **4**.
- Otros: `---` = **0**.

Por eso, `chmod 640 informe.txt` asigna lectura y escritura al propietario, solo lectura al grupo y ningún permiso a otros.

**Permiso `755` para `script.sh`:**

- Propietario: `rwx` = 4 + 2 + 1 = **7**.
- Grupo: `r-x` = 4 + 1 = **5**.
- Otros: `r-x` = 4 + 1 = **5**.

Por eso, `chmod 755 script.sh` asigna lectura, escritura y ejecución al propietario, y lectura y ejecución al grupo y a otros.

---

## 3. Asignación de permisos en modo simbólico

### Comandos ejecutados

```bash
chmod go-x script.sh
ls -l script.sh

chmod a+w informe.txt
ls -l informe.txt
```

### Evidencia

![Permisos chmod en modo simbólico](assets/03_chmod_simbolico.png)

### Ventaja del modo simbólico

La notación simbólica permite modificar permisos puntuales sin tener que volver a calcular y escribir todos los permisos de propietario, grupo y otros. Por ejemplo, `chmod go-x script.sh` quita únicamente el permiso de ejecución al grupo (`g`) y a otros (`o`), conservando los demás permisos.

En esta práctica:

- `go-x` significa quitar (`-`) ejecución (`x`) al grupo (`g`) y a otros (`o`). El modo de `script.sh` pasa de `755` a `744`.
- `a+w` significa agregar (`+`) escritura (`w`) a todos (`a`: propietario, grupo y otros). Como `informe.txt` estaba en `640`, después de ese comando queda en `662`.

---

## 4. Cambio de propietario (`chown`) y grupo (`chgrp`)

### Comandos ejecutados

Primero verificar que los nombres elegidos existan:

```bash
getent group docentes
id marta
```

Luego ejecutar los comandos solicitados por la guía:

```bash
sudo chgrp docentes informe.txt
ls -l informe.txt

sudo chown marta informe.txt
ls -l informe.txt
```

> Si el grupo `docentes` o el usuario `marta` no existen en el sistema, estos comandos devolverán un error. En ese caso, reemplazar esos nombres por el grupo y el usuario secundario que se hayan creado previamente en las actividades de la materia. No inventar una salida exitosa.

### Evidencia

![Cambio de propietario y grupo](assets/04_cambio_propietario_grupo.png)

### ¿Por qué se requiere `sudo` o el usuario `root` para cambiar el propietario?

Cambiar el propietario de un archivo afecta la propiedad y el control de acceso sobre ese recurso. Por seguridad, Linux reserva esa operación para el superusuario (`root`) o para procesos con los privilegios adecuados. Por eso se utiliza `sudo chown ...`: `sudo` ejecuta el comando con privilegios administrativos, previa autenticación cuando corresponde.

El cambio de grupo puede estar permitido al propietario en ciertos casos y bajo determinadas condiciones, pero la guía solicita utilizar `sudo chgrp` para esta práctica.

---

## 5. Permisos recursivos sobre carpetas (`chmod -R`)

### Comandos ejecutados

```bash
mkdir proyectos
touch proyectos/modulo1.py proyectos/modulo2.py

chmod -R 700 proyectos
ls -ld proyectos
ls -l proyectos/
```

### Evidencia

![Permisos recursivos](assets/05_chmod_recursivo.png)

### Importancia del permiso `x` en un directorio

En un directorio, el permiso de ejecución (`x`) significa que se puede atravesar el directorio y acceder a elementos dentro de él cuando se conoce su nombre y se tienen los demás permisos necesarios. No significa “ejecutar” el directorio como si fuera un programa.

Si se quita el permiso `x`, los usuarios afectados no podrán atravesar el directorio ni acceder normalmente a sus archivos o subdirectorios, incluso si tienen permiso de lectura sobre el directorio. La lectura (`r`) permite listar nombres, mientras que la ejecución (`x`) permite acceder a las entradas.

El comando `chmod -R 700 proyectos` aplica `rwx------` al directorio `proyectos` y también a los archivos y subdirectorios que contiene: el propietario tiene lectura, escritura y ejecución; el grupo y otros no tienen permisos.

---

## Lista de verificación antes de entregar

- [ ] Se ejecutaron los comandos en una terminal Linux real.
- [ ] La captura `01_lectura_permisos_ls.png` muestra `touch` y `ls -l`.
- [ ] La captura `02_chmod_octal.png` muestra los cambios a `640` y `755`.
- [ ] La captura `03_chmod_simbolico.png` muestra `go-x` y `a+w`.
- [ ] La captura `04_cambio_propietario_grupo.png` muestra `chgrp` y `chown` sin errores.
- [ ] La captura `05_chmod_recursivo.png` muestra `chmod -R 700` y los listados.
- [ ] Cada captura incluye la ventana completa de la terminal, con el prompt visible (usuario y equipo), los comandos y sus salidas.
- [ ] Las cinco imágenes están guardadas en `assets/` con los nombres exactos indicados.
- [ ] El `README.md` está en `linux/tp-permisos-y-propiedad/`.
- [ ] Se copió la URL directa del repositorio público de GitHub en Google Classroom.

## Entrega

La resolución debe quedar en el repositorio público `mantenimiento-de-software`, dentro de `linux/tp-permisos-y-propiedad/`. Al finalizar, entregar en Google Classroom la URL directa del repositorio de GitHub.
