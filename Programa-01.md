# Reporte: Programa en Java y configuración de Git/GitHub

## Introducción
Este documento describe el proceso de configuración y uso de herramientas clave para el desarrollo en Java desde terminales como Git Bash, Cmder, Windows Powershell: **Vim** para la edición de código, **javac** para la compilación, y **Git/GitHub** para control de versiones y colaboración. Incluye explicaciones prácticas sobre cómo y por qué se realiza cada paso.

---

## Configuración inicial de Git (Nueva sección añadida)
```bash
# Configurar usuario (requerido antes de hacer commits)
git config --global user.name "AxelAlejandroResendizAvila"
git config --global user.email "124049803@upq.edu.mx"

# Verificar configuración
git config --list
```

🔍 *¿Por qué?*  
Git necesita saber quién eres para registrar correctamente tus contribuciones. Esta configuración se guarda de forma global y solo se hace una vez por equipo.

---

## Trabajando con Java en la terminal

### Creación y edición con Vim
```bash
vim HelloWorld.java
```

**Comandos Vim básicos:**
- `i` → Modo inserción  
- `ESC` → Salir de modo inserción  
- `:wq` → Guardar y salir  

🔍 *¿Por qué Vim?*  
Vim es un editor ligero y potente disponible en casi todas las terminales. Aunque al inicio puede parecer complicado, su uso es rápido y eficiente una vez que se aprende.

---

## Ejemplo de código Java:
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hola mundo!");
    }
}
```

### Compilación y ejecución
```bash
# Compilar
javac HelloWorld.java  # Genera HelloWorld.class

# Ejecutar
java HelloWorld  # Debe mostrar "Hola mundo!"
```

🔍 *¿Por qué dos pasos?*  
`javac` traduce el código fuente (.java) a bytecode (.class), y `java` ejecuta ese bytecode en la máquina virtual de Java (JVM).

---

## Configuración de Git

### Comandos básicos

| Comando                  | Descripción                          | Estados que muestra                                       |
|--------------------------|--------------------------------------|-----------------------------------------------------------|
| `git init`               | Inicializa repositorio               | Crea directorio .git                                      |
| `git status`             | Muestra estado actual                | **M**: Modified<br>**A**: Added<br>**D**: Deleted<br>**??**: Untracked |
| `git add .`              | Añade todos los archivos             | Cambia estados ??/M → staged                              |
| `git commit -m "mensaje"`| Guarda cambios con descripción       | Archivos pasan a estado committed                         |
| `git remote add origin [url]` | Conecta con repositorio remoto  | Muestra URL configurada                                   |
| `git push -u origin main`| Sube cambios a GitHub (primera vez) | Establece la rama remota como upstream                    |
| `git pull origin main`   | Trae cambios del remoto (primera vez)| Descarga y fusiona ramas si es necesario                  |

🔍 *¿Por qué `-u` y `main`?*  
- `-u` (abreviatura de `--set-upstream`) le dice a Git que recuerde la rama remota asociada a tu rama local. Esto te permite usar simplemente `git push` o `git pull` sin tener que especificar `origin main` cada vez.  
- `main` es el nombre de la rama principal por convención moderna (antes era `master`). Debes usar el mismo nombre que tenga tu repositorio remoto.

**Ejemplo de `git status`:**
```
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   HelloWorld.java  # Archivo modificado (M)

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        nuevo.txt  # Archivo nuevo (??)
```

---

## Configuración SSH para GitHub

### Generación de claves
```bash
# Generar una nueva clave SSH
ssh-keygen -t ed25519 -C "124049803@upq.edu.mx"

# Presionar Enter para usar la ruta predeterminada (~/.ssh/id_ed25519)

# Iniciar el agente SSH
eval "$(ssh-agent -s)"

# Añadir la clave privada al agente
ssh-add ~/.ssh/id_ed25519

# Mostrar clave pública
cat ~/.ssh/id_ed25519.pub
```

**Ejemplo de clave pública:**
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKbp13U+rZWSh47/aXvJTwzj2eb7JELVusXfWYwvGdJy 124049803@upq.edu.mx
```

🔍 *¿Por qué usar SSH?*  
El uso de SSH permite autenticarse con GitHub de forma segura, sin necesidad de ingresar usuario y contraseña cada vez que se hace `push` o `pull`.

**Pasos en GitHub:**
1. Ir a GitHub.com → Settings  
2. SSH and GPG Keys  
3. New SSH key  
4. Título: por ejemplo `Programa 01`  
5. Pegar clave pública  
6. Guardar  

**Verificar conexión:**
```bash
ssh -T git@github.com
```

**Salida esperada:**
```
Hi AxelAlejandroResendizAvila! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## Flujo de trabajo con GitHub
```bash
# Clonar repositorio (SSH)
git clone git@github.com:usuario/repositorio.git

# Crear y cambiar a nueva rama
git checkout -b nueva-rama

# Subir cambios
git add .
git status
git commit -m "Agregado HelloWorld.java"

# Primer push (establece rama de seguimiento)
git push -u origin nueva-rama

# Primer pull (si fuera necesario)
git pull origin main
```

🔍 *¿Por qué ramas?*  
Las ramas permiten trabajar en nuevas características o correcciones sin afectar la rama principal. Luego se pueden fusionar al terminar.

---

## .gitignore
```
Condidencial/
file1.txt
file2.txt
file*
Programa_01/archivo.txt

```

🔍 *¿Por qué usar .gitignore?*  
Evita subir archivos innecesarios o sensibles al repositorio, lo cual mantiene limpio el historial y previene errores.

---

## Conclusión

Esta configuración permite:

1. Identificar claramente los estados de archivos en Git (M, A, D, ??)
2. Compilar y ejecutar programas Java desde terminal
3. Trabajar con repositorios GitHub mediante SSH seguro
4. Gestionar adecuadamente archivos con .gitignore
5. Usar ramas y comandos correctos para control de versiones profesional

**Verificación final:**
```bash
java -version       # Debe mostrar versión Java
git --version       # Debe mostrar versión Git
ssh -T git@github.com  # Debe mostrar tu usuario
```
