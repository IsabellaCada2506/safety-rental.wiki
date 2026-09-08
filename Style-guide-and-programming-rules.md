# Guía de estilo y reglas de programación

Proyecto: Plataforma de alquiler de carros — Laravel 13

## Guía de estilo (Laravel Pint)

- Usamos **Laravel Pint** con el preset por defecto (`laravel`) para formatear el código automáticamente.
- Antes de cada commit, correr:
  ```bash
  ./vendor/bin/pint
  ```
- Estándar base: PSR-12, indentación de 4 espacios.

### Convenciones de nombres

| Elemento | Convención | Ejemplo |
|---|---|---|
| Clases / Modelos | PascalCase, singular | `Car`, `Reserve`, `Location` |
| Métodos | camelCase | `calculateRentalCost()` |
| Tablas de BD | snake_case, plural | `cars`, `reserves` |
| Columnas | snake_case | `license_plate`, `start_date` |
| Rutas | kebab-case | `/admin/vehicle-catalog` |
| Branches | tipo/nombre-tarea | `feature/panel-admin` |

### Idioma

Todo el código, comentarios y documentación técnica (PHPDoc, README, nombres de variables/métodos) se escriben **en inglés**. Esta guía queda en español porque es para el equipo, pero el código no.

### Comentario de autor obligatorio

Todo archivo `.php`, `.blade.php` o `.sql` creado o modificado debe iniciar con:

```php
/**
 * Author: [Team member name]
 * Date: [dd/mm/yyyy]
 * Description: [brief purpose of the file]
 */
```

### Documentación de atributos en modelos

Los modelos **no declaran atributos como propiedades de la clase** — Eloquent los trae dinámicamente desde la base de datos. Para que sigan siendo legibles, cada modelo documenta sus columnas en un bloque `@property` justo encima de la clase:

```php
/**
 * Author: [Team member name]
 * Date: [dd/mm/yyyy]
 * Description: Car model, represents a rentable vehicle.
 *
 * @property int $id
 * @property string $plate
 * @property string $color
 * @property float $cost
 * @property int $price
 */
class Car extends Model
{
    use HasFactory;
    // ...
}
```

## Reglas de programación

### Rutas

1. **Prohibido `echo` fuera de Blade.** En vistas se usa `{{ }}` / `{!! !!}`; en controladores se retorna con `response()` o `redirect()`.
2. **Toda ruta apunta a un método de controlador**, nunca a un closure (salvo pruebas rápidas temporales que se eliminan antes de mergear).
3. **Referencia por clase, no por string.** Usar `[CarController::class, 'index']` en vez de `'CarController@index'` — así el IDE detecta errores y refactors.
4. **Un controlador por recurso**, usando `Route::resource()` cuando aplique (CRUDs de `/admin/*`).

### Controladores

5. **El controlador no contiene capa visual.** Nada de HTML ni lógica de presentación ahí — eso vive en Blade.
6. **El controlador no es reutilizable ni contiene lógica reutilizable.** Si una función se repite entre controladores, se extrae a un Service, Trait o Helper (principio DRY).
7. **El controlador no maneja listas de datos "a mano".** No declarar arrays de productos/carros directamente en el método — esos datos vienen del modelo (Eloquent) o, si son de prueba, de un archivo de datos aparte, nunca hardcodeados en el controlador.
8. **Cada método de controlador = una vista.** La carpeta de vistas lleva el nombre del controlador, y dentro cada archivo `.blade.php` corresponde a un método (ej. `resources/views/cars/index.blade.php` para `CarController@index`).
9. **Tipado obligatorio.** Argumentos y retornos de todos los métodos deben estar tipados (`public function store(CarRequest $request): RedirectResponse`).
10. **Importaciones (`use`) siempre arriba del archivo**, nunca con nombres de clase completos inline.
11. **Datos hacia la vista siempre como arreglo asociativo llamado `viewData`**, incluso si es un solo dato:
    ```php
    $viewData = ['cars' => $cars];
    return view('cars.index', $viewData);
    ```

### Validaciones

12. **Las validaciones no van en el controlador.** Se usan clases `FormRequest` (o reglas en el modelo si aplica) — nunca sueltas dentro del método del controlador.

### Vistas

13. **Blade obligatorio, no se mezcla HTML con PHP plano.**
14. **Las vistas se mantienen simples y reutilizables** — la menor cantidad de elementos posible.
15. **Los enlaces de imágenes van en la vista**, no en el controlador ni el modelo.

### Modelos y base de datos

16. **Solo Eloquent.** Nada de SQL crudo ni otro ORM.
17. **Tablas en plural** (`cars`, `reserves`), siguiendo la convención de Laravel.
18. **Timestamps siempre** (`$table->timestamps()` en la migración; Eloquent los maneja por defecto).
19. **Migraciones siempre que sea posible**, un archivo por tabla, con métodos `up()` y `down()` completos para poder revertir cualquier cambio.
20. **Eager loading para evitar N+1.** Si se van a mostrar relaciones (ej. carros con su categoría), usar `with()` para traerlas en una sola consulta, no una por cada fila.
21. **Cada modelo documenta sus columnas** con un bloque `@property` (ver sección de comentarios arriba) — el modelo no declara los atributos como propiedades de PHP, Eloquent los trae dinámicamente de la BD.
22. **Encapsulamiento: getters y setters siempre**, incluyendo relaciones (`getCategory()` / `setCategory()`). Se accede a los atributos únicamente a través de ellos, nunca directo (`$car->price` está prohibido si hay un `getPrice()` definido).
23. **Asignación masiva controlada.** Usar `$fillable` (lista blanca de lo asignable) o `$guarded` (lista negra, ej. `$guarded = ['id']`) en cada modelo.
24. **Factories:** si un modelo tiene su factory, debe declarar `use HasFactory;` en la clase.
25. **Seeders:** poblar la base con datos ficticios vía `php artisan db:seed` para poder probar la app sin depender de datos reales.

### Estilo y calidad general

26. **Corregir el estilo con Laravel Pint siempre** antes de cada commit.
27. **Usar lo menos posible las herramientas del framework** — si Laravel ofrece varias formas de hacer algo, el equipo se casa con una sola y la usa consistentemente en todo el proyecto.
28. **Principio DRY** en todo el código, no solo en controladores.

### Antes de abrir el Pull Request hacia `development`

- Cumplimiento de todas las reglas anteriores.
- Estructura correcta de `resources/lang/` para internacionalización.
- Comentario de autor y bloque `@property` (si es un modelo) presentes en cada archivo tocado.
- Código y comentarios en inglés.

## Flujo de trabajo del equipo (por historia de usuario)

El repositorio ya contiene todas las historias de usuario (HU) asignadas. El desarrollo es **secuencial y acumulativo**, no en paralelo libre:

1. Cada integrante trabaja únicamente en la rama de la HU que tiene asignada.
2. Antes de empezar una HU, [nombre del coordinador] confirma que la HU anterior ya fue revisada e integrada en `development`.
3. Cada rama nueva parte de la última versión de `development` (traer los últimos cambios antes de empezar), ya que el trabajo se construye de forma acumulativa sobre lo anterior.
4. Al terminar la HU: commit, push, y Pull Request hacia `development`.
5. [nombre del coordinador] revisa el PR y hace el merge si todo está correcto.
6. **Nadie hace push directo a `main` ni a `development`.** Son ramas protegidas.
7. Tras verificar que la integración funciona, se avisa a la siguiente persona para que comience su HU.

### Ramas

| Rama | Propósito |
|---|---|
| `main` | Código estable / producción (GCP) |
| `development` | Rama de integración acumulativa. Protegida — solo se actualiza vía PR revisado |
| `feature/nombre-hu` (o convención equivalente que definan para el nombre de la HU) | Una rama por historia de usuario, nace de `development` actualizada |

### Cambios a criterios de aceptación

Si durante el desarrollo alguien detecta que un criterio de aceptación no aplica, tiene un problema, o debería cambiar:

- Puede proponer y realizar el cambio.
- Debe avisar a [nombre del coordinador] **antes o inmediatamente después**, explicando qué cambió y por qué.
- Esto mantiene la HU documentada alineada con lo realmente implementado.

Cualquier duda o bloqueo durante el proceso se comunica antes de continuar, para revisarlo en equipo.

## Convención de commits (Conventional Commits)

Formato: `tipo: descripción breve en presente`

| Tipo | Uso | Ejemplo |
|---|---|---|
| `feat` | Nueva funcionalidad | `feat: agregar CRUD de categorías` |
| `fix` | Corrección de errores | `fix: corregir cálculo de costo de renta` |
| `test` | Pruebas | `test: agregar pruebas para Reserve` |
| `docs` | Documentación | `docs: actualizar README con pasos de despliegue` |
| `refactor` | Refactorización (sin cambiar comportamiento) | `refactor: extraer lógica de disponibilidad a Service` |
| `chore` | Mantenimiento o configuración | `chore: actualizar dependencias de Composer` |
| `style` | Formato o estilo (sin cambiar lógica) | `style: aplicar Laravel Pint a controladores` |

Reglas adicionales:

- Un commit = un cambio lógico. No mezclar `feat` y `fix` en el mismo commit.
- Descripción en minúscula, en modo imperativo/presente ("agregar", no "agregado" ni "agregando").
- Si el commit toca un módulo específico, se puede agregar el scope: `feat(admin): agregar filtro de vehículos disponibles`.

