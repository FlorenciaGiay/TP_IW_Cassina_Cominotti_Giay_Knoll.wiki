# TP_Grupo1_IngWeb
## Entrega2 - 2022

### Flujo de estados de usuarios:
![flujo-estados-usuario - entrega 2 - correcciones](https://user-images.githubusercontent.com/63884158/189089661-0350a706-6a49-42a9-aa05-0a34d07cd62a.png)

##### Aclaración sobre los estados de usuario:
* No registrado: NO es un estado ya que NO se registra en la base de datos, pero en esta condición el usuario podrá ver eventos y perfiles pero no interactuar con los mismos (no puede crearse el perfil de emprendedor, ni dejar comentarios en los eventos o valorar otros perfiles).
* Pendiente Validación: el usuario se ha registrado pero todavía no ha confirmado su cuenta mediante su correo electrónico.
* Activo: el usuario ya ha confirmado su cuenta y puede realizar todas las funcionalidades que no podía cuando no estaba registrado (ver ítem no registrado).
* Suspendido: al usuario se le han limitado las funcionalidades, como si no estuviera registrado. Esta suspensión fue debido a que ha recibido 5 reportes sobre sus comentarios por parte de otros usuarios, en los últimos 6 meses, lo que puede deberse a que incluían contenido ofensivo y/o inadecuado.
* Eliminado: el usuario decide darse de baja del sitio, es decir, elimina su cuenta, o bien es eliminado por el administrador, por lo tanto si vuelve a ingresar al sitio, deberá volver a registrarse si desea realizar las acciones que requieren login.


### Flujo de páginas de registración y activación de usuarios:
![Flujo de páginas](https://user-images.githubusercontent.com/63884158/185599440-a70fd6ad-aa5c-4ecc-aa86-cc650835ac0d.png)

##### Aclaración sobre el proceso de Registración de Usuario:
Una vez que el usuario accede al Formulario de Registración, carga los datos correctamente y hace click en el botón “Continuar”, seguido de lo cual, en la misma página aparecerá un mensaje informativo indicando que se envió un mail para continuar el proceso de validación de la cuenta. Una vez en el mail recibido, se deberá hacer click en un link de validación que nos redirigirá a la página de Inicio, donde el usuario ya podrá iniciar sesión normalmente.
 
##### Aclaración sobre el proceso de Reestablecer Contraseña:
Desde la página del Formulario de Iniciar Sesión, haciendo click en el botón “Restablecer Contraseña” se nos dirige a la página del Formulario de Solicitud para Restablecer Contraseña, donde se deberá ingresar el correo y hacer click en el botón “Restablecer”, seguido de lo cual, en la misma página aparecerá un mensaje informativo indicando que se envió un mail para continuar el proceso de reestablecer dicha clave. Una vez en el mail recibido, se deberá hacer click en un link de validación que nos redirigirá a una página para el Formulario de Reestablecer Contraseña, en el que se deberá cargar la vieja y la nueva clave. Finalmente haciendo click en el botón “Aceptar”, se nos dirigirá a la página de Inicio y se podrá iniciar sesión con la nueva clave.