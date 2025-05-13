
# Reporte: Configuración y Uso de Vim, Java y Git/GitHub

## Introducción
Documentación del proceso de configuración y uso de herramientas para desarrollo Java en terminal, incluyendo Vim para edición, javac para compilación y Git/GitHub para control de versiones.

## Configuración inicial de Git (Nueva sección añadida)
```bash
# Configurar usuario (requerido antes de hacer commits)
git config --global user.name "Tu Nombre"
git config --global user.email "124049803@upq.edu.mx"

# Verificar configuración
git config --list
```

## Trabajando con Java en la terminal

### Creación y edición con Vim
```bash
vim HelloWorld.java
```
**Comandos Vim básicos:**
- `i` → Modo inserción
- `ESC` → Salir de modo inserción
- `:wq` → Guardar y salir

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

## Configuración de Git

### Comandos básicos
| Comando | Descripción | Estados que muestra |
|---------|-------------|---------------------|
| `git init` | Inicializa repositorio | Crea directorio .git |
| `git status` | Muestra estado actual | **M**: Modified (archivo cambiado)<br>**A**: Added (nuevo archivo)<br>**D**: Deleted (archivo eliminado)<br>**??**: Untracked (no añadido) |
| `git add .` | Añade todos los archivos | Cambia estados ??/M → staged (listos para commit) |
| `git commit -m "mensaje"` | Guarda cambios con descripción | Archivos pasan a estado committed |
| `git remote add origin [url]` | Conecta con repositorio remoto | Muestra URL configurada |
| `git push -u origin main` | Sube cambios a GitHub | Indica progreso de upload |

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

## Configuración SSH para GitHub

### Generación de claves
```bash
ssh-keygen -t ed25519 -C "124049803@upq.edu.mx"  # Usa tu email institucional
eval "$(ssh-agent -s)"  # Inicia el agente SSH
ssh-add ~/.ssh/id_ed25519  # Añade la clave
cat ~/.ssh/id_ed25519.pub  # Muestra clave pública (copiar esto)
```

**Pasos en GitHub:**
1. Settings → SSH and GPG keys
2. New SSH key
3. Pegar clave pública (debe comenzar con `ssh-ed25519...`)
4. Verificar conexión: `ssh -T git@github.com` (debe mostrar tu usuario)

## Flujo de trabajo con GitHub
```bash
# Clonar repositorio (usa SSH)
git clone git@github.com:usuario/repositorio.git

# Trabajar en rama nueva
git checkout -b nueva-rama  # Crea y cambia a rama nueva

# Subir cambios (ejemplo con estados)
git add .  # Prepara todos los archivos (M/?? → staged)
git status  # Muestra "Changes to be committed"
git commit -m "Agregado HelloWorld.java"  # Confirma cambios
git push origin nueva-rama  # Sube la rama al repositorio remoto
```

**.gitignore para Java:**
```
# Archivos compilados
*.class

# Archivos de configuración local
/config.properties

# Archivos generados por IDE
/.idea/
*.iml

# Archivos temporales
*.tmp
*.bak
```

## Conclusión
Esta configuración permite:
1. Identificar claramente los estados de archivos en Git (M, A, D, ??)
2. Compilar y ejecutar programas Java desde terminal
3. Trabajar con repositorios GitHub mediante SSH seguro
4. Gestionar adecuadamente archivos con .gitignore

**Verificación final:**
```bash
java -version  # Debe mostrar versión Java
git --version  # Debe mostrar versión Git
ssh -T git@github.com  # Debe mostrar tu usuario
```