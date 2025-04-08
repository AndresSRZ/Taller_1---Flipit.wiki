## ¿Por qué utilizar el patrón Singleton?

### 1. Problema identificado

Actualmente, los repositorios y servicios se instancian directamente en el archivo `views.py`:

```python
prenda_repository: PrendaRepositoryInterface = PrendaRepository()
carrito_repository: CarritoRepositoryInterface = CarritoRepository()
user_service: UserServiceInterface = UserService()
prenda_filter_service = PrendaFilterService(prenda_repository)
```

Este enfoque puede ocasionar los siguientes problemas:

- Creación de múltiples instancias innecesarias si se importa en diferentes archivos.
- Dificultad para gestionar el estado compartido.
- Inconsistencias en la configuración de los servicios.

### 2. Ventajas del patrón Singleton en este caso

- Garantiza una única instancia de cada repositorio o servicio.
- Proporciona un punto de acceso global.
- Facilita la gestión de recursos compartidos.
- Permite la inicialización perezosa (*lazy initialization*).

## Explicación de la implementación del patrón Singleton

### 1. Clase Singleton

Se ha creado una clase Singleton genérica que:

- Mantiene un diccionario de instancias únicas por clase.
- Proporciona un método `get_instance()` para obtener la instancia única.
- Incluye un método `clear_instance()`, útil durante la ejecución de pruebas.

### 2. Service Locator

Se ha implementado un *Service Locator* que:

- Utiliza la clase Singleton para gestionar las instancias de los servicios y repositorios.
- Proporciona métodos estáticos para acceder a cada servicio o repositorio.
- Garantiza que las dependencias (como el repositorio de prendas requerido por el servicio de filtrado) también sean tratadas como Singletons.

### 3. Actualización de las vistas

Las vistas han sido refactorizadas para:

- Obtener los servicios y repositorios a través del `ServiceLocator`.
- Eliminar las instancias globales creadas al inicio del archivo.
- Obtener las instancias solo cuando son necesarias, aplicando así la inicialización perezosa.

