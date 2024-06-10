Welcome to the EV1-JAVA wiki!
Documentación de la Aplicación
Acerca de
El sistema de administración de citas médicas es una aplicación desarrollada en Java que permite gestionar de manera eficiente las citas médicas, los doctores y los pacientes. La aplicación está diseñada para proporcionar una solución integral para la administración de un consultorio médico, permitiendo registrar doctores y pacientes, programar y gestionar citas, y controlar el acceso mediante administradores. Con una interfaz de consola simple, los usuarios pueden interactuar fácilmente con el sistema para realizar todas las tareas necesarias.

Proyecto
Diagrama de Flujo
El diagrama de flujo del sistema describe la secuencia de pasos que sigue el programa para cumplir con los requerimientos especificados. Comienza con el inicio del programa, seguido de la presentación del menú principal. El usuario puede seleccionar entre varias opciones, como registrar un doctor, registrar un paciente, crear una cita, relacionar una cita, o acceder como administrador. Cada opción conduce a un conjunto de acciones específicas que el sistema realiza para completar la tarea seleccionada.

Clases Incluidas
Clase Principal (Main)

Propósito: Esta clase contiene el punto de entrada del programa. Es responsable de inicializar el sistema y manejar el flujo de control principal.
Métodos:
main(String[] args): Método principal que inicia el programa y muestra el menú principal.
Clase SistemaDeCitas

Propósito: Gestiona las funcionalidades principales del sistema, incluyendo el registro de doctores y pacientes, la creación y gestión de citas, y el control de acceso de administradores.
Atributos:
BaseDeDatos baseDeDatos: Instancia para manejar el almacenamiento de datos.
Scanner scanner: Para leer la entrada del usuario desde la consola.
Métodos:
iniciar(): Inicia el sistema, inicializa los datos y muestra el menú principal.
inicializarDatos(): Inicializa algunos datos predeterminados.
mostrarMenu(): Muestra el menú principal y maneja la selección del usuario.
registrarDoctor(), registrarPaciente(), crearCita(), relacionarCita(), iniciarSesion(): Métodos específicos para manejar cada funcionalidad.
leerEntero(): Método auxiliar para leer y validar entradas numéricas del usuario.
Clase Doctor

Propósito: Representa a un doctor en el sistema.
Atributos:
int id: Identificador único del doctor.
String nombre: Nombre completo del doctor.
String especialidad: Especialidad médica del doctor.
Métodos:
Doctor(int id, String nombre, String especialidad): Constructor.
getEspecialidad(): Devuelve la especialidad del doctor.
Clase Paciente

Propósito: Representa a un paciente en el sistema.
Atributos:
int id: Identificador único del paciente.
String nombre: Nombre completo del paciente.
Métodos:
Paciente(int id, String nombre): Constructor.
Clase Cita

Propósito: Representa una cita médica en el sistema.
Atributos:
int id: Identificador único de la cita.
Date fecha: Fecha de la cita.
String hora: Hora de la cita.
String motivo: Motivo de la cita.
int doctorId: Identificador del doctor asociado a la cita.
int pacienteId: Identificador del paciente asociado a la cita.
Métodos:
Cita(int id, Date fecha, String hora, String motivo, int doctorId, int pacienteId): Constructor.
getId(), getFecha(), getHora(), getMotivo(), getDoctorId(), getPacienteId(): Métodos para obtener los atributos de la cita.
asignarDoctor(int doctorId), asignarPaciente(int pacienteId): Métodos para asignar un doctor y un paciente a la cita.
Clase Administrador

Propósito: Representa a un administrador del sistema, permitiendo la autenticación y el control de acceso.
Atributos:
String identificador: Identificador del administrador.
String contraseña: Contraseña del administrador.
Métodos:
Administrador(String identificador, String contraseña): Constructor.
getIdentificador(), getContraseña(): Métodos para obtener los atributos del administrador.
autenticar(String id, String pass): Verifica las credenciales del administrador.
Clase Abstracta Persona

Propósito: Define los atributos y métodos comunes para las clases Doctor y Paciente.
Atributos:
int id: Identificador único de la persona.
String nombre: Nombre completo de la persona.
Métodos:
Persona(int id, String nombre): Constructor.
getId(), getNombre(): Métodos para obtener los atributos de la persona.
Interfaz Identificable

Propósito: Define el método para obtener el identificador de una entidad.
Métodos:
int getId(): Devuelve el identificador de la entidad.
Clase BaseDeDatos

Propósito: Simula una base de datos utilizando mapas para almacenar doctores, pacientes, citas y administradores.
Atributos:
Map<Integer, Doctor> doctores, Map<Integer, Paciente> pacientes, Map<Integer, Cita> citas, Map<String, Administrador> administradores: Mapas para almacenar las entidades.
Métodos:
agregarDoctor(Doctor doctor), agregarPaciente(Paciente paciente), agregarCita(Cita cita), agregarAdministrador(Administrador admin): Métodos para agregar entidades a los mapas.
obtenerDoctor(int id), obtenerPaciente(int id), obtenerCita(int id), obtenerAdministrador(String id): Métodos para obtener entidades de los mapas.
Guías
Pasos para Configurar
Instalación del JDK 11: Descargue e instale el JDK 11 desde la página oficial de Oracle.
Instalación de IntelliJ IDEA: Descargue e instale IntelliJ IDEA desde el sitio oficial de JetBrains.
Instalación de Git: Descargue e instale Git desde su sitio oficial.
Configuración del Proyecto
Clonación del Repositorio: Abra su terminal y ejecute git clone https://github.com/tu_usuario/sistema-administracion-citas.git y luego cd sistema-administracion-citas.
Abrir el Proyecto en IntelliJ IDEA: Abra IntelliJ IDEA y seleccione "Open" para abrir el proyecto clonado.
Configuración del SDK: Asegúrese de que el proyecto esté utilizando el JDK 11 configurado previamente en "File" > "Project Structure" > "Project Settings" > "Project".
Configuración del Artefacto JAR: Vaya a "File" > "Project Structure" > "Artifacts", haga clic en el botón "+" y seleccione "JAR" > "From modules with dependencies". Asegúrese de que el punto de entrada sea la clase Main.
Ejecución del Programa
Compilar y Crear el JAR: Vaya a "Build" > "Build Artifacts", seleccione el artefacto configurado y haga clic en "Build".
Ejecutar el JAR: Abra una terminal, navegue hasta la carpeta que contiene el archivo JAR generado y ejecute java -jar sistema-administracion-citas.jar.
Este conjunto de instrucciones proporciona una guía completa y detallada para configurar, ejecutar y entender el sistema de administración de citas médicas, asegurando que los usuarios puedan instalar y utilizar el programa de manera efectiva y sin problemas.