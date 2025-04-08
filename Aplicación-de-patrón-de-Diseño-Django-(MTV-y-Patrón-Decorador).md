## Primer Patrón: MTV (Model-Template-View) con Vistas Basadas en Clases

El patrón **MTV** es la adaptación que realiza Django del clásico patrón **MVC (Model-View-Controller)**. En este caso, se ha realizado una transformación de todas las vistas basadas en funciones a **vistas basadas en clases**, logrando una implementación más estructurada del patrón.

### ¿Qué es el patrón MTV en Django?

- **Model:** Representa los datos y la lógica de negocio (por ejemplo, las clases `Prenda` y `Carrito`).
- **Template:** Son las plantillas HTML que definen cómo se presentan los datos.
- **View:** Actúa como intermediario entre el modelo y la plantilla, procesando solicitudes y devolviendo respuestas.

### ¿Por qué se usó este patrón?

Se eligió el patrón MTV porque es el modelo nativo de Django, optimizado para mantener una **separación clara de responsabilidades**. Además, su estructura permite desarrollar aplicaciones escalables y modulares, facilitando la reutilización de componentes como vistas y plantillas.  

El uso de vistas basadas en clases refuerza este patrón al **mejorar la organización del código**, aprovechar la **herencia**, y simplificar tareas comunes mediante las **vistas genéricas** que ofrece Django.

### ¿Cómo se implementó?

Se reemplazaron funciones de vista por clases que heredan de las **vistas genéricas de Django**:

1. **`HomeView`:** Hereda de `ListView` para mostrar la lista de prendas con filtros.
   - Se sobreescribió `get_queryset()` para aplicar los filtros.
   - Se sobreescribió `get_context_data()` para añadir información del carrito.

2. **`RegistroView` y `ProcessRegistrationView`:** Se separó la lógica de mostrar y procesar el formulario.
   - `RegistroView` muestra la plantilla.
   - `ProcessRegistrationView` maneja la validación y creación de usuarios.

3. **`LoginView`:** Hereda de `FormView` para manejar el formulario de inicio de sesión.
   - Se sobreescribió `form_valid()` para autenticar al usuario.

4. **`LogoutView`:** Hereda de `RedirectView` para cerrar sesión y redirigir.
   - Se aplicó un decorador para mostrar un mensaje de éxito.

5. **Vistas del carrito:** `AgregarAlCarritoView`, `VerCarritoView`, `LimpiarCarritoView`.
   - Se utilizó `LoginRequiredMixin` para proteger las vistas que requieren autenticación.

---

## Segundo Patrón: Decorator (Decorador)

El patrón **Decorator** permite añadir funcionalidad a objetos existentes sin modificar su estructura. En Python, los decoradores son una forma elegante de implementar este patrón.

### ¿Qué es el patrón Decorator?

Este patrón permite "envolver" un objeto o función con otro para añadirle funcionalidad adicional. En Python, se aplica a través de funciones que modifican el comportamiento de otras funciones o métodos.

### ¿Por qué se usó este patrón?

Se eligió el patrón Decorator porque permite **extender funcionalidad sin alterar el código original** de las vistas. A diferencia de repetir lógica o usar múltiples condiciones dentro de cada clase, los decoradores permiten centralizar y **modularizar comportamientos transversales**, como la autenticación, el manejo de mensajes o la auditoría.  

Esto hace que el código sea más limpio, fácil de mantener y altamente reutilizable, especialmente en proyectos que comparten muchas validaciones o comportamientos comunes entre vistas.

### ¿Cómo se implementó?

Se crearon varios decoradores en un archivo separado (`decorators.py`):

1. **`login_required_with_message`:**
   - Verifica si el usuario está autenticado.
   - Si no lo está, muestra un mensaje personalizado y redirige.
   - Evita repetir esta lógica en cada vista.

2. **`add_message`:**
   - Añade un mensaje al sistema de mensajes de Django después de ejecutar una vista.
   - Centraliza el manejo de mensajes.

3. **`confirm_action`:**
   - Solicita confirmación antes de ejecutar acciones importantes.
   - Previene acciones accidentales como eliminar datos.

4. **`track_user_activity`:**
   - Registra las acciones del usuario.
   - Útil para auditoría o análisis de comportamiento.

También se implementaron decoradores directamente en `views.py`, como `message_decorator` y `login_required_message`, aplicados a métodos específicos de las vistas.