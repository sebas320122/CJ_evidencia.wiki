## Diagrama de flujo:

![CJ_ev_diagrama_v2](https://github.com/sebas320122/CJ_evidencia/assets/105032591/903369b6-d196-44fe-b18a-6ab535f25e97)

## Explicación de clases

### Instalacion

Tiene como proposito generar las carpetas necesarias para guardar y leer los registros de administradores, doctores, pacientes y citas.
Cuenta con los siguientes metodos:
- verificarRuta()
  - Este metodo busca la ruta "src/db", si la encuentra continua con la ejecución del sistema, si no entonces genera dicha ruta dentro de la carpeta que contiene al .jar

### Administrador

Tiene como proposito manejar a los administradores del sistema, cuenta con los siguientes metodos:
- altaAdministrador()
  - Este metodo se encarga de registrar administradores en el archivo .csv correspondiente. Integra la funcion validarAlta() para evitar registrar un administrador con el mismo nombre, tambien asignarID() para asignarle un id unico al registro.
- listaAdministradores()
  - Este metodo se encarga de mostrar todos los administradores registrados. 
- login()
  - Este metodo se encarga de darle acceso al usuario si cuenta con credenciales de administrador. Integra la funcion valdiarCredenciales() para buscar registros que coincidan con los datos proporcionados.

### Doctor

Tiener como proposito manejar a los doctores del sistema, cuenta con los siguientes metodos:
- altaDoctor()
  - Este metodo registra doctores al .csv correspondiente. Integra validarAlta() para evitar registros duplicados, y asignarId() para asignar a cada registro un id unico. 
- listaDoctores()
  - Este metodo muestra una lista con todos los registros de doctores.

### Paciente

Tiener como proposito manejar a los pacientes del sistema, cuenta con los siguientes metodos:
- altaPaciente()
  - Este metodo registra pacientes al .csv correspondiente. Integra validarAlta() para evitar registros duplicados, y asignarId() para asignar a cada registro un id unico. 
- listaPacientes()
  - Este metodo muestra una lista con todos los registros de pacientes.
 

### Cita

Tiener como proposito manejar a las citas del sistema, cuenta con los siguientes metodos:
- crearCita()
  - Este metodo se encarga de crear registros de citas en su respectivo .csv. Integra validarDoctor() y validarPaciente() para verificar que tanto el doctor como el paciente esten en los registros, tambien asignarId() para asignar un id unico al registro.
- listaCitas()
  - Este metodo se encarga de mostrar todas las citas registradas 

### Main

Tiene como proposito ejecutar las funciones del sistema asi como la de proporcionar una interfaz al usuario. Cuenta con el siguiente metodo:
- main()
  - Este metodo se encarga de agrupar todas las funciones del sistema, asi como la de proporcionar la interfaz de usuario.