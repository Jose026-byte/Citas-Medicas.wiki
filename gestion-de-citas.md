# Wiki - Documentación de la Aplicación de Gestión de Citas Médicas

## **Acerca de**
Esta aplicación está diseñada para facilitar la gestión de citas en consultorios médicos, permitiendo registrar, consultar y modificar información de doctores, pacientes y citas.

### **Principales Características:**
- Registro y gestión de doctores.
- Registro y consulta de pacientes.
- Creación, modificación y eliminación de citas médicas.
- Validación automática de archivos de base de datos.

---

## **Proyecto**
![Diagrama de fl
[Diagrama de flujo.pdf](https://github.com/user-attachments/files/18739803/Diagrama.de.flujo.pdf)
ujo de la entrega anterior](https://acrobat.adobe.com/id/urn:aaid:sc:VA6C2:80831280-8f09-4428-a958-d71dd69edd71)
### **Diagrama de Flujo del Proyecto:**
El flujo del programa sigue los siguientes pasos principales:

1. Inicio del programa.
2. Validación de la estructura de archivos en `db`.
3. Despliegue del menú principal:
   - Gestión de Doctores.
   - Gestión de Pacientes.
   - Gestión de Citas.
4. Ejecución de la opción seleccionada.
5. Cierre del programa.

### **Descripción de Clases:**

#### **Clase `DBFileValidator`**
- **Propósito:** Verificar y crear la estructura de archivos en la carpeta `db`.
- **Principales métodos:**
  - `verificarOCrearArchivosDB()`: Valida la existencia de archivos requeridos y los crea si faltan.

#### **Clase `App`**
- **Propósito:** Clase principal que inicia la aplicación.
- **Principales métodos:**
  - `main(String[] args)`: Punto de entrada del programa.

#### **Clase `Menu`**
- **Propósito:** Mostrar y manejar las opciones del menú principal.
- **Principales métodos:**
  - `mostrarMenuPrincipal()`: Despliega el menú principal.
  - `gestionarCitas()`: Administra el flujo de operaciones relacionadas con citas.

---

## **Guías**

### **Configuración del Entorno**
1. Instala [[JDK 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html).
2. Clona el repositorio del proyecto:
   ```bash
   git clone <//github.com/Jose026-byte/Citas-Medicas.git>
   cd <Gestion de citas medicas>
   ```
### **Creación de un FAT JAR**
Si deseas un JAR ejecutable con todas las dependencias:
1. Configura una tarea de construcción en IntelliJ.
2. Alternativamente, usa:
   ```bash
   ./gradlew clean build  # Para Gradle
   mvn clean package       # Para Maven
   ```

### **Validación de Archivos de Base de Datos**
El sistema verificará automáticamente que la carpeta `db` contenga los archivos necesarios:
- `doctores.txt`
- `pacientes.txt`
- `citas.txt`

Si no existen, el sistema los generará. Para esto, usa:
```java
DBFileValidator.verificarOCrearArchivosDB();
```

---

