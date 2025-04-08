## Análisis de Parámetros de Calidad

### 1. Usabilidad

**Aspectos positivos:**

- El sistema proporciona mensajes de retroalimentación al usuario mediante el uso de `messages`, lo que mejora la experiencia al informar sobre el resultado de sus acciones.
- La aplicación permite el filtrado de prendas por múltiples criterios (nombre, precio, estado, talla), facilitando la búsqueda de productos.
- La gestión del carrito resulta intuitiva, con funciones claras como agregar productos y limpiar el carrito.

**Aspectos a mejorar:**

- La interfaz de usuario no contempla el manejo de errores ante situaciones como la indisponibilidad de productos o fallos de conexión.
- La función `process_registration` realiza múltiples validaciones, pero no verifica la fortaleza de las contraseñas, lo que podría permitir el uso de contraseñas débiles.
- No se ha implementado paginación para la visualización de prendas, lo cual podría impactar negativamente la experiencia del usuario ante una gran cantidad de productos.
- No se muestra un conteo real del total de prendas disponibles en el sistema.

### 2. Compatibilidad

**Aspectos positivos:**

- La utilización de Django como framework garantiza compatibilidad con distintos navegadores y sistemas operativos.
- La estructura del proyecto sigue el patrón MVC (Model-View-Controller) propio de Django, lo que facilita su integración con otras aplicaciones.

**Aspectos a mejorar:**

- No se han implementado adaptaciones para dispositivos móviles ni un diseño *responsive*.
- El proyecto carece de documentación sobre los requisitos específicos de versiones de Python o Django, lo que podría derivar en problemas de compatibilidad en diferentes entornos.

### 3. Rendimiento

**Aspectos positivos:**

- La implementación de repositorios permite optimizar las consultas realizadas a la base de datos.
- El servicio `PrendaFilterService` centraliza la lógica de filtrado, lo que evita la duplicación de código.
- El uso de `get_or_create` en la gestión del carrito previene consultas innecesarias.

**Aspectos a mejorar:**

- La operación de filtrado actualmente utiliza múltiples consultas unidas mediante operadores `&` (AND), lo cual puede resultar ineficiente con grandes volúmenes de datos. Sería recomendable construir una única consulta con todos los filtros aplicados.
- No se ha implementado ningún mecanismo de caché para consultas frecuentes, como la visualización de la lista de productos.
- El cálculo del total del carrito se realiza en memoria mediante la expresión `sum(prenda.precio for prenda in prendas_en_carrito)`, lo que puede ser ineficiente en carritos grandes. Sería más adecuado utilizar agregaciones proporcionadas por Django.

### 4. Seguridad

**Aspectos positivos:**

- Se utiliza el sistema de autenticación nativo de Django para gestionar usuarios y sesiones.
- Se valida que el usuario esté autenticado antes de permitir operaciones relacionadas con el carrito.
- Se realiza verificación de duplicidad de nombres de usuario y correos electrónicos durante el proceso de registro.

**Aspectos a mejorar:**

- No se observa la implementación de protección contra ataques CSRF en formularios personalizados.
- La función `agregar_al_carrito` no valida la existencia de la prenda antes de agregarla, lo cual podría causar errores si se manipula la URL.
- No se valida adecuadamente la entrada de datos en los filtros, lo que podría exponer el sistema a inyecciones SQL si no se manejan correctamente.
- No se ha implementado un sistema de *rate limiting* para prevenir ataques de fuerza bruta durante el inicio de sesión.