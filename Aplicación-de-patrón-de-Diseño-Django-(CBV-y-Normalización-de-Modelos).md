Para cumplir con el requisito de implementar al menos dos patrones de diseño de Django en diferentes partes de la arquitectura, se aplicaron:

1. **Class-Based Views (CBV)** - Para mejorar la estructura de las vistas y aplicar el principio DRY.
2. **Normalización de Modelos** - Para mejorar la estructura de la base de datos.

## 1. Class-Based Views (CBV)

### ¿Por qué CBV?

Actualmente, el proyecto utiliza vistas basadas en funciones (Function-Based Views), lo que puede generar:

- Repetición de código para operaciones CRUD similares.
- Dificultad para reutilizar lógica común.
- Código menos estructurado y más difícil de mantener.

Las Class-Based Views (CBV) de Django permiten:

- Reutilizar código común a través de herencia.
- Separar claramente la lógica para diferentes métodos HTTP.
- Aprovechar mixins para funcionalidades comunes como autenticación.

### Implementación

Se llevó a cabo la conversión de vistas basadas en funciones (Function-Based Views, FBV) a vistas basadas en clases (Class-Based Views, CBV) con el objetivo de mejorar la organización, reutilización y mantenibilidad del código.

Se reemplazaron funciones como `Home` por clases como `HomeView`, que heredan de vistas genéricas de Django como `ListView`. Durante este proceso, se conservó la lógica funcional de cada vista, pero se reestructuró dentro de clases utilizando atributos como `model` y `template_name`. Además, se sobreescribieron métodos como `get_queryset()` para personalizar el comportamiento según las necesidades del proyecto.

Esta migración permitió aprovechar las ventajas de la herencia y el uso de mixins, como `LoginRequiredMixin`, para implementar autenticación de forma más limpia y reutilizable. Gracias a este enfoque, el código resultante es más claro, modular y fácil de mantener.

Como parte de esta reestructuración, también se implementaron otras mejoras en la organización del proyecto:

- Se creó el archivo `forms.py`, donde se definió un formulario de registro de usuario (`RegistroForm`) utilizado en la vista correspondiente.
- Se creó un archivo `urls.py` dentro de la aplicación `home`, con el fin de mover allí las rutas específicas de dicha app y mantener organizado el archivo principal `urls.py` ubicado en la carpeta `flipit`.

Estas acciones complementan la implementación de CBV y contribuyen a una arquitectura más modular, escalable y coherente con las buenas prácticas de Django.

## 2. Normalización de Modelos

### ¿Por qué Normalización de Modelos?

Actualmente, el modelo Prenda contiene varios campos que podrían beneficiarse de la normalización:

- El campo estado podría tener un conjunto limitado de valores posibles
- El campo talla también podría tener un conjunto limitado de valores
- No hay categorización de las prendas


La normalización de la base de datos nos permite:

- Reducir la redundancia de datos
- Mejorar la integridad de los datos
- Facilitar consultas más complejas
- Optimizar el rendimiento de la base de datos


### Implementación