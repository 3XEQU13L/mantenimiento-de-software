# TP: Administración de Usuarios y Grupos en Linux

- **Materia:** Mantenimiento de Software
- **Estudiante:** Exequiel Díaz
- **Fecha de entrega:** 2026

> **Evidencias:** Las capturas deben ser reales, tomadas de tu propia terminal Linux. Este README deja preparadas las ubicaciones y explicaciones, pero no inventa ejecuciones ni capturas.

## Objetivo

Administrar usuarios y grupos en Linux mediante comandos con privilegios administrativos, modificar parámetros de cuentas, inspeccionar los ficheros de configuración del sistema y eliminar usuarios y grupos.

---

## 1. Creación de grupos y usuarios con directorio personal

### Comandos

Crear el grupo primario `docentes`:

```bash
sudo groupadd docentes
```

Crear la usuaria `marta`, asignándole el grupo principal `docentes`, el directorio personal `/home/marta` y la shell `/bin/bash`:

```bash
sudo useradd -g docentes -d /home/marta -m -s /bin/bash marta
```

Establecer su contraseña:

```bash
sudo passwd marta
```

### Evidencia

![Creación de grupo y usuario](assets/01_creacion_grupo_usuario.png)

### Explicación del parámetro `-m`

La opción `-m` de `useradd` indica que se debe crear el directorio personal del usuario si no existe. En este caso, crea `/home/marta`. Si se omite, el directorio personal no se crea automáticamente; la cuenta puede quedar configurada con esa ruta, pero sin la carpeta correspondiente.

---

## 2. Gestión de grupos secundarios

### Comandos

Crear el grupo secundario `sistema`:

```bash
sudo groupadd sistema
```

Añadir a `marta` al grupo secundario:

```bash
sudo adduser marta sistema
```

Verificar los grupos a los que pertenece:

```bash
groups marta
```

### Evidencia

![Pertenencia a grupos](assets/02_pertenencia_grupos.png)

### Comando para quitar un usuario de un grupo secundario

En sistemas Debian/Ubuntu se puede utilizar:

```bash
sudo deluser marta sistema
```

Este comando quita a la usuaria `marta` del grupo secundario `sistema`, sin eliminar la cuenta de usuario.

---

## 3. Modificación de parámetros de usuario

### Comando

Cambiar el directorio personal de `marta` a `/home/marta_docente`:

```bash
sudo usermod -d /home/marta_docente marta
```

### Evidencia

![Modificación de usuario](assets/03_modificacion_usuario.png)

### Diferencia entre `useradd` y `usermod`

- **`useradd`** se utiliza para crear una cuenta de usuario nueva y definir sus parámetros iniciales, como el grupo principal, el directorio personal y la shell.
- **`usermod`** se utiliza para modificar los parámetros de una cuenta que ya existe, por ejemplo, cambiar su directorio personal o su pertenencia a grupos.

En resumen, `useradd` crea usuarios y `usermod` modifica cuentas existentes.

---

## 4. Inspección de ficheros de configuración

### Comandos

Consultar la entrada de `marta` en el fichero de cuentas:

```bash
grep marta /etc/passwd
```

Consultar la información del grupo `docentes`:

```bash
grep docentes /etc/group
```

### Evidencia

![Ficheros de configuración](assets/04_ficheros_configuracion.png)

### Información almacenada en los ficheros

| Fichero | Contenido y función |
|---|---|
| `/etc/passwd` | Contiene información general de las cuentas de usuario, como nombre de usuario, identificador UID, identificador del grupo principal GID, descripción, directorio personal y shell de inicio. |
| `/etc/group` | Contiene la información de los grupos del sistema: nombre del grupo, contraseña de grupo (normalmente representada por un marcador), GID y lista de miembros adicionales. |
| `/etc/shadow` | Almacena los datos de autenticación protegidos, principalmente los hashes de contraseñas y datos relacionados con su caducidad. Su lectura está restringida a usuarios privilegiados. |

---

## 5. Eliminación de cuentas y grupos

### Comandos

Quitar a `marta` del grupo secundario `sistema`:

```bash
sudo deluser marta sistema
```

Eliminar la cuenta de `marta` junto con su directorio personal:

```bash
sudo userdel -r marta
```

Eliminar el grupo `docentes`:

```bash
sudo groupdel docentes
```

### Evidencia

![Eliminación de usuario y grupo](assets/05_eliminacion_usuario_grupo.png)

### Uso del parámetro `-r` en `userdel`

La opción `-r` solicita eliminar también el directorio personal del usuario y su contenido, además de borrar la cuenta. Debe utilizarse con cuidado porque la eliminación de esos datos puede ser irreversible.

### Condición para borrar un grupo con `groupdel`

Para que `groupdel` permita eliminar un grupo, este no debe ser el grupo principal de ningún usuario. Por eso, primero se elimina la cuenta `marta` (que tenía a `docentes` como grupo principal) y luego se elimina el grupo.

---

## Lista de verificación para la entrega

- [ ] Ejecutar los comandos en una terminal Linux real y con los privilegios indicados.
- [ ] Guardar la captura completa de creación de grupo y usuario como `assets/01_creacion_grupo_usuario.png`.
- [ ] Guardar la captura de pertenencia a grupos como `assets/02_pertenencia_grupos.png`.
- [ ] Guardar la captura de modificación de usuario como `assets/03_modificacion_usuario.png`.
- [ ] Guardar la captura de consulta de ficheros como `assets/04_ficheros_configuracion.png`.
- [ ] Guardar la captura de eliminación de usuario y grupo como `assets/05_eliminacion_usuario_grupo.png`.
- [ ] Verificar que cada captura muestre la ventana completa de terminal, el prompt con usuario y host, los comandos y sus salidas.
- [ ] Confirmar que los comandos terminaron correctamente. Si el usuario o grupo ya existen, revisar el estado antes de repetir los comandos.
- [ ] Entregar en Google Classroom la URL del repositorio público.

## Ubicación en GitHub

Este trabajo está organizado en `linux/tp-usuarios-y-grupos/` dentro del repositorio `mantenimiento-de-software`.
