# Requisitos de la Empresa Salazar
### El Gerente general de la Empresa solicita sus servicios de programacion para automatizar las tareas de sus funcionarios, en conversacion con el analista encargado del Sistema se ha enumerado los siguientes requisitos que seran enconmendado al programador.

***
### Parametros Generales
* Crear un nuevo Proyecto, llamarlo PROYECTO_TAREAS
* Para la definicion de los paquetes utilizar la convenciones de Oracle. Ej.: com.salazar.tarea.models, com.salazar.tarea.formularios, com.salazar.tarea.dao, com.salazar.tarea.util
***


1. Crear una Base de Datos llamado **bd_tareas**, para ello se utilizara el motor de Base de Datos PostgreSQL
2. Realizar el modelado de la tabla **tareas** con los siguientes datos (codigo, nombre, descripcion, prioridad, estado), la prioridad va del 1 al 5, siendo el valor 5 una prioridad alta.
3. Crear la Clase Tarea, utilizando como referencia el modelado del dominio para la definicion de la misma.
4. Crear el Formulario de Tarea llamado **FormTarea**
5. Crear la Clase **ConexionManager** para manejar las conexiones a la Base de Datos, se deberan crear los metodos abrirConexion y cerrarConexion respectivamente.
6. Crear la Clase **TareaDAO**, para manejar los datos que van a ser enviados a la Base Datos. Aqui se debe crear el metodo **registrarTarea** pasando como parametro la Clase Tarea
7. El usuario puede crear una Tarea, al dar click en el boton **Guardar** el Sistema debe registrar esos datos en la tabla **tareas** de la Base de Datos