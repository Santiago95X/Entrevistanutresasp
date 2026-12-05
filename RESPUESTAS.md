# Evaluación de Backend: API REST con Spring Boot
## TCC: Sistema de gestión de novedades logísticas

**Estudiante:** Santiago Padilla Valencia

---

## Pregunta 1. Comprensión del problema (0.5)

### 1. ¿Qué problema busca solucionar la empresa?
Hoy los transportadores reportan las novedades de entrega (destinatario ausente, dirección incorrecta, paquete averiado, retrasos, acceso difícil, entrega rechazada) por **llamadas y WhatsApp**. Eso causa tres problemas:

- **Información dispersa:** cada reporte queda en un chat o en una llamada, no en un solo lugar.
- **No hay seguimiento:** no se sabe qué novedad está pendiente, cuál se está revisando y cuál ya se resolvió.
- **Malas decisiones:** sin datos organizados, operaciones no puede saber, por ejemplo, en qué municipio hay más direcciones incorrectas.

La empresa necesita **centralizar** las novedades, **seguir su estado** y tener datos confiables para decidir.

### 2. ¿Qué es una API REST?
Una **API** (interfaz de programación de aplicaciones) es un conjunto de reglas para que dos sistemas se comuniquen. Una API **REST** organiza esa comunicación sobre el protocolo **HTTP** así:

- Cada cosa que el sistema maneja es un **recurso** con su propia dirección (URL), por ejemplo `/api/novedades`.
- Las acciones sobre el recurso se expresan con los **métodos HTTP**: `GET` (consultar), `POST` (crear), `PUT`/`PATCH` (actualizar) y `DELETE` (eliminar).
- Los datos viajan en un formato estándar, normalmente **JSON**.
- El servidor contesta con **códigos de estado** que dicen qué pasó: `200 OK`, `201 Created`, `404 Not Found`, `400 Bad Request`, etc.
- Es **sin estado** (*stateless*): cada petición trae toda la información necesaria, y el servidor no recuerda peticiones anteriores.

### 3. ¿Por qué una API REST es una buena alternativa?
- **Centraliza:** todos los reportes llegan a un único servicio y a una única base de datos, en lugar de chats sueltos.
- **Sirve a muchos clientes a la vez:** la misma API la pueden usar la app del transportador, el panel web de operaciones y otros sistemas. La lógica se escribe una sola vez.
- **Es estándar:** HTTP y JSON los entiende cualquier lenguaje o plataforma, así que es fácil de integrar y de mantener.
- **Aplica las reglas de negocio de forma automática:** que la guía sea obligatoria, que toda novedad empiece en "Pendiente", etc. Ya no depende de que alguien lo recuerde.
- **Escala:** si crece el número de transportadores, se puede escalar el servidor sin cambiar los clientes.
- **Deja trazabilidad:** cada novedad queda guardada con su fecha y su estado, y se puede consultar y medir.

### 4. ¿Qué aplicaciones o sistemas podrían consumir esta API?
- **App móvil del transportador:** para registrar la novedad en el momento en que ocurre.
- **Panel web del equipo de operaciones:** para consultar, filtrar por estado y actualizar el estado.
- **Servicio al cliente / chatbot de WhatsApp:** para que el destinatario consulte qué pasó con su envío.
- **Sistemas internos de TCC:** el sistema de rastreo de guías o el de facturación.
- **Herramientas de reportes y BI** (Power BI, por ejemplo): indicadores por municipio, tipo de novedad o tiempo de solución.

---

## Pregunta 2. Arquitectura por capas (1.0)

### Diagrama

```mermaid
flowchart TB
    subgraph CLIENTES["Clientes"]
        A1["App móvil del transportador"]
        A2["Panel web de operaciones"]
        A3["Otros sistemas de TCC"]
    end
    subgraph API["API REST con Spring Boot"]
        C["CONTROLADOR<br/>NovedadController<br/>Recibe la petición, valida el formato y responde"]
        S["SERVICIO<br/>NovedadService<br/>Aplica las reglas de negocio"]
        R["REPOSITORIO<br/>NovedadRepository<br/>Guarda y consulta los datos"]
        E["MANEJADOR DE ERRORES<br/>ManejadorErrores<br/>Convierte excepciones en 400, 404 y 409"]
    end
    DB[("BASE DE DATOS<br/>tabla novedades")]

    CLIENTES <-->|"HTTP + JSON"| C
    C <-->|"DTO / entidad"| S
    S <-->|"entidad Novedad"| R
    R <-->|"SQL generado por JPA"| DB
    C -.->|"datos inválidos"| E
    S -.->|"regla incumplida o no existe"| E
    E -.->|"error en JSON"| CLIENTES
```

**Regla de dependencia:** cada capa solo habla con la que tiene inmediatamente debajo. El controlador **nunca** usa el repositorio directamente, y la base de datos solo se toca a través del repositorio.

### Responsabilidad de cada componente

| Componente | Responsabilidad | En esta solución |
|---|---|---|
| **Cliente** | Envía las peticiones y muestra los resultados | La app del transportador registra la novedad; el panel de operaciones la consulta y cambia su estado |
| **Controlador** (`NovedadController`) | Exponer los endpoints, recibir y validar el formato de los datos, devolver el código HTTP correcto | `POST /api/novedades` recibe el JSON, valida que traiga guía y descripción y responde `201` |
| **DTO** (`NovedadRequest`, `CambioEstadoRequest`) | Definir qué datos acepta la API, separados de la entidad | El cliente no puede fijar el `id`, la fecha ni el estado inicial |
| **Servicio** (`NovedadService`) | Aplicar las **reglas de negocio** de TCC | Crea la novedad sin aceptar un estado inicial del cliente; impide borrar las solucionadas; lanza un error si la novedad no existe |
| **Repositorio** (`NovedadRepository`) | Guardar y consultar los datos | `save`, `findById`, `findAll`, `findByEstado`, `delete` |
| **Modelo / Entidad** (`Novedad`, `EstadoNovedad`) | Representar la información y su mapeo a la tabla | Una fila de la tabla `novedades` |
| **Manejador de errores** (`@RestControllerAdvice`) | Convertir las excepciones en respuestas HTTP claras | `NovedadNoEncontrada` → `404`; regla violada → `409`; datos inválidos → `400` |
| **Base de datos** | Persistir la información de forma permanente | Tabla `novedades` |

### Flujo de una solicitud: un transportador registra una novedad
1. **Cliente:** el transportador llena el formulario en la app y la app envía
   `POST /api/novedades` con un JSON (guía, transportador, municipio, descripción).
2. **Controlador:** Spring convierte el JSON en un `NovedadRequest`. `@Valid` revisa que la guía y la descripción no estén vacías; si falta alguna, responde de inmediato **400** y la petición no sigue.
3. **Servicio:** construye la entidad `Novedad` con los datos recibidos. No copia el estado que mande el cliente, porque toda novedad nueva debe empezar en `PENDIENTE`.
4. **Repositorio:** `repositorio.save(novedad)`. Al guardar, JPA/Hibernate genera el `id`, el método `@PrePersist` de la entidad asigna la **fecha actual** y el estado **`PENDIENTE`**, y se arma el `INSERT INTO novedades ...`.
5. **Base de datos:** guarda la fila de forma permanente.
6. **Respuesta de vuelta:** el repositorio devuelve la entidad guardada (ya con `id`), el servicio se la pasa al controlador y el controlador responde **`201 Created`** con el JSON de la novedad creada.
7. **Cliente:** la app muestra "Novedad registrada" y el número de la novedad. Desde ese momento operaciones ya la ve como **Pendiente** en su panel.

```mermaid
sequenceDiagram
    actor T as Transportador (app)
    participant C as Controlador
    participant S as Servicio
    participant R as Repositorio
    participant B as Base de datos
    T->>C: POST /api/novedades (JSON)
    alt Falta la guía o la descripción
        C-->>T: 400 Bad Request
    else Datos completos
        C->>S: registrar(datos)
        S->>R: save(novedad)
        Note over R: Se asignan id, fecha y estado PENDIENTE
        R->>B: INSERT INTO novedades
        B-->>R: fila guardada
        R-->>S: novedad guardada
        S-->>C: novedad guardada
        C-->>T: 201 Created (JSON)
    end
```

---

## Pregunta 3. Modelado de la información (1.0)

### Enum de estados
```java
package co.tcc.novedades.model;

/** Únicos estados permitidos por la empresa. */
public enum EstadoNovedad {
    PENDIENTE,
    EN_REVISION,
    SOLUCIONADA
}
```

### Entidad Novedad
```java
package co.tcc.novedades.model;

import jakarta.persistence.*;
import java.time.LocalDateTime;
import java.util.UUID;

@Entity
@Table(name = "novedades")
public class Novedad {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(name = "numero_guia", nullable = false, length = 30)
    private String numeroGuia;

    @Column(name = "nombre_transportador", nullable = false, length = 100)
    private String nombreTransportador;

    @Column(nullable = false, length = 60)
    private String municipio;

    @Column(nullable = false, length = 1000)
    private String descripcion;

    @Column(name = "fecha_registro", nullable = false, updatable = false)
    private LocalDateTime fechaRegistro;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private EstadoNovedad estado;

    /** Antes de guardar por primera vez: fecha actual y estado inicial PENDIENTE. */
    @PrePersist
    void alCrear() {
        this.fechaRegistro = LocalDateTime.now();
        this.estado = EstadoNovedad.PENDIENTE;
    }

    public Novedad() {
    }

    // Getters y setters (encapsulamiento)
    public UUID getId() { return id; }

    public String getNumeroGuia() { return numeroGuia; }
    public void setNumeroGuia(String numeroGuia) { this.numeroGuia = numeroGuia; }

    public String getNombreTransportador() { return nombreTransportador; }
    public void setNombreTransportador(String nombreTransportador) { this.nombreTransportador = nombreTransportador; }

    public String getMunicipio() { return municipio; }
    public void setMunicipio(String municipio) { this.municipio = municipio; }

    public String getDescripcion() { return descripcion; }
    public void setDescripcion(String descripcion) { this.descripcion = descripcion; }

    public LocalDateTime getFechaRegistro() { return fechaRegistro; }

    public EstadoNovedad getEstado() { return estado; }
    public void setEstado(EstadoNovedad estado) { this.estado = estado; }
}
```

### Justificación de los tipos de datos y decisiones

| Atributo | Tipo | Por qué |
|---|---|---|
| `id` | `UUID` | Es único a nivel global y JPA/Hibernate lo genera automáticamente. Además no deja adivinar cuántas novedades hay, como sí pasaría con 1, 2, 3… (`Long` con autoincremento también sería válido) |
| `numeroGuia` | `String` | Aunque parezca un número, **no se hacen cálculos con él**: puede tener ceros a la izquierda, letras o guiones, y es largo. Con un número se perderían los ceros |
| `nombreTransportador` | `String` | Es texto libre |
| `municipio` | `String` | Texto (Medellín, Envigado, Itagüí…). Más adelante podría pasar a una tabla o a un enum de municipios del Valle de Aburrá |
| `descripcion` | `String` con `length = 1000` | Necesita más espacio que los 255 caracteres por defecto para explicar la novedad |
| `fechaRegistro` | `LocalDateTime` | Guarda fecha **y hora**, lo cual sirve para medir los tiempos de solución. Lo asigna el sistema (`@PrePersist`) y no se puede modificar (`updatable = false`) |
| `estado` | `enum EstadoNovedad` | **Solo permite los 3 estados definidos**: no se puede guardar "Cancelada". Con `@Enumerated(EnumType.STRING)` se guarda el texto ("PENDIENTE") y no la posición (0, 1, 2), así reordenar el enum no daña los datos |

- **Encapsulamiento:** todos los atributos son `private` y solo se accede por getters y setters. A `id` y `fechaRegistro` a propósito **no** se les puso setter, para que nadie los cambie.
- **Anotaciones de persistencia:** `@Entity` y `@Table` (la clase es una tabla), `@Id` y `@GeneratedValue` (identificador generado), `@Column` (restricciones de cada columna), `@Enumerated` (cómo se guarda el enum) y `@PrePersist` (valores iniciales automáticos).

---

## Pregunta 4. Diseño de endpoints (1.5)

| Operación | Método HTTP | Endpoint | Código HTTP exitoso |
|---|---|---|---|
| Registrar una novedad | `POST` | `/api/novedades` | **201 Created** |
| Consultar todas las novedades | `GET` | `/api/novedades` | **200 OK** |
| Consultar una novedad por identificador | `GET` | `/api/novedades/{id}` | **200 OK** |
| Consultar novedades por estado | `GET` | `/api/novedades?estado=PENDIENTE` | **200 OK** |
| Actualizar el estado de una novedad | `PATCH` | `/api/novedades/{id}/estado` | **200 OK** |
| Eliminar una novedad | `DELETE` | `/api/novedades/{id}` | **204 No Content** |

**Por qué estas decisiones:**
- Las URL usan el **sustantivo en plural** (`novedades`), no verbos: la acción la dice el método HTTP.
- Para filtrar por estado se usa un **parámetro de consulta** (`?estado=`), porque es un filtro sobre la misma lista y no un recurso distinto.
- Para cambiar el estado se usa **`PATCH`**, porque solo se modifica un campo y no la novedad completa. `PUT` reemplazaría todo el recurso.
- `DELETE` responde **204** porque no hay nada que devolver.
- Errores posibles: `400` (datos inválidos), `404` (no existe) y `409` (viola una regla de negocio, como borrar una solucionada).

### 1. Anotaciones de Spring Boot
- `@RestController`: la clase expone endpoints REST y lo que devuelve se convierte en JSON.
- `@RequestMapping("/api/novedades")`: ruta base del controlador.
- `@GetMapping`, `@PostMapping`, `@PatchMapping`, `@DeleteMapping`: el método HTTP de cada endpoint.
- `@PathVariable`: toma el `{id}` de la URL.
- `@RequestParam(required = false)`: toma el `?estado=` opcional.
- `@RequestBody`: convierte el JSON del cuerpo en un objeto Java.
- `@Valid`, junto con `@NotBlank` y `@NotNull` en el DTO: valida los datos de entrada.
- `ResponseEntity`: permite controlar el código HTTP (`ResponseEntity.status(HttpStatus.CREATED)`).
- En las otras capas: `@Service`, la interfaz `JpaRepository`, `@RestControllerAdvice` y `@ExceptionHandler`.

```java
@RestController
@RequestMapping("/api/novedades")
public class NovedadController {

    private final NovedadService servicio;

    public NovedadController(NovedadService servicio) { // inyección por constructor
        this.servicio = servicio;
    }

    @PostMapping
    public ResponseEntity<Novedad> registrar(@Valid @RequestBody NovedadRequest datos) {
        return ResponseEntity.status(HttpStatus.CREATED).body(servicio.registrar(datos));
    }

    @GetMapping
    public List<Novedad> listar(@RequestParam(required = false) EstadoNovedad estado) {
        return estado == null ? servicio.listarTodas() : servicio.listarPorEstado(estado);
    }

    @GetMapping("/{id}")
    public Novedad buscar(@PathVariable UUID id) {
        return servicio.buscarPorId(id);
    }

    @PatchMapping("/{id}/estado")
    public Novedad cambiarEstado(@PathVariable UUID id, @Valid @RequestBody CambioEstadoRequest cambio) {
        return servicio.cambiarEstado(id, cambio.estado());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> eliminar(@PathVariable UUID id) {
        servicio.eliminar(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 2. ¿Qué información debe enviar el cliente para registrar una novedad?
Solo lo que el transportador conoce:
- `numeroGuia` (**obligatorio**)
- `nombreTransportador`
- `municipio`
- `descripcion` (**obligatoria**)

El cliente **no necesita** enviar el `id`, la `fechaRegistro` ni el `estado`: los asigna el sistema. El estado siempre empieza en `PENDIENTE`, por regla de negocio.

### 3. Ejemplo del JSON para registrar una novedad
```http
POST /api/novedades
Content-Type: application/json
```
```json
{
  "numeroGuia": "0091234567",
  "nombreTransportador": "Carlos Restrepo",
  "municipio": "Envigado",
  "descripcion": "Destinatario ausente. Se tocó tres veces y nadie respondió; el vecino indica que llega después de las 6 p. m."
}
```
Respuesta `201 Created`:
```json
{
  "id": "6f1c2a9e-3b7d-4c5a-9e2f-1a8b7c6d5e40",
  "numeroGuia": "0091234567",
  "nombreTransportador": "Carlos Restrepo",
  "municipio": "Envigado",
  "descripcion": "Destinatario ausente. Se tocó tres veces y nadie respondió; el vecino indica que llega después de las 6 p. m.",
  "fechaRegistro": "2026-12-01T10:42:15",
  "estado": "PENDIENTE"
}
```

---

## Pregunta 5. Lógica de negocio y manejo de errores (1.0)

**Criterio general:** las validaciones de **formato** de los datos (campos vacíos, valores de un tipo inválido) se hacen en la **entrada**, es decir en el controlador con `@Valid` y el DTO. Las **reglas de negocio** (que dependen de los datos guardados) se hacen en el **servicio**. Un **manejador global** (`@RestControllerAdvice`) convierte cada error en una respuesta HTTP uniforme.

### Resumen

| Situación | Capa | Cómo se implementa | Código HTTP | Mensaje al cliente |
|---|---|---|---|---|
| **A.** Registrar sin número de guía | Controlador (DTO + `@Valid`), con respaldo en la entidad (`nullable = false`) | `@NotBlank` en `numeroGuia` | **400 Bad Request** | "El número de guía es obligatorio" |
| **B.** Eliminar una novedad solucionada | Servicio | `if (estado == SOLUCIONADA) throw new ReglaNegocioException(...)` | **409 Conflict** | "No se puede eliminar una novedad que ya está solucionada" |
| **C.** Actualizar una novedad que no existe | Servicio | `findById(id).orElseThrow(() -> new NovedadNoEncontradaException(id))` | **404 Not Found** | "No existe una novedad con id ..." |
| **D.** Estado "Cancelada" | Controlador (conversión del JSON al enum) | El campo es de tipo `EstadoNovedad`; Jackson falla con un valor inválido y el manejador lo captura | **400 Bad Request** | "Estado no válido. Valores permitidos: PENDIENTE, EN_REVISION, SOLUCIONADA" |

### Situación A: registrar sin número de guía
1. **Capa:** en la entrada (DTO + controlador). Es un dato que falta, así que debe rechazarse antes de llegar a la lógica de negocio. La base de datos tiene `nullable = false` como última barrera.
2. **Implementación:**
```java
public record NovedadRequest(
        @NotBlank(message = "El número de guía es obligatorio") String numeroGuia,
        @NotBlank(message = "El nombre del transportador es obligatorio") String nombreTransportador,
        @NotBlank(message = "El municipio es obligatorio") String municipio,
        @NotBlank(message = "La descripción de la novedad es obligatoria") String descripcion,
        EstadoNovedad estado) { // opcional: solo sirve para rechazar valores fuera del enum (situación D)
}
// En el controlador:  registrar(@Valid @RequestBody NovedadRequest datos)
```
3. **Código HTTP:** `400 Bad Request`, porque el cliente envió datos incompletos.
4. **Mensaje:** `{ "error": "El número de guía es obligatorio" }`

### Situación B: eliminar una novedad solucionada
1. **Capa:** **servicio**. Es una regla de negocio y depende del estado guardado en la base de datos.
2. **Implementación:**
```java
public void eliminar(UUID id) {
    Novedad novedad = repositorio.findById(id)
            .orElseThrow(() -> new NovedadNoEncontradaException(id));
    if (novedad.getEstado() == EstadoNovedad.SOLUCIONADA) {
        throw new ReglaNegocioException("No se puede eliminar una novedad que ya está solucionada");
    }
    repositorio.delete(novedad);
}
```
3. **Código HTTP:** `409 Conflict`. La petición está bien escrita, pero choca con el estado actual del recurso. (`422 Unprocessable Entity` también es aceptable.)
4. **Mensaje:** `{ "error": "No se puede eliminar una novedad que ya está solucionada" }`

### Situación C: actualizar una novedad que no existe
1. **Capa:** **servicio**. Solo él consulta el repositorio para saber si la novedad existe.
2. **Implementación:**
```java
public Novedad cambiarEstado(UUID id, EstadoNovedad nuevoEstado) {
    Novedad novedad = repositorio.findById(id)
            .orElseThrow(() -> new NovedadNoEncontradaException(id));
    novedad.setEstado(nuevoEstado);
    return repositorio.save(novedad);
}
```
3. **Código HTTP:** `404 Not Found`.
4. **Mensaje:** `{ "error": "No existe una novedad con id 6f1c2a9e-..." }`

### Situación D: registrar con estado "Cancelada"
1. **Capa:** en la **entrada**. El estado es de tipo `EstadoNovedad`, así que un valor que no está en el enum ni siquiera se puede convertir y nunca llega al servicio. Para que esto funcione al **registrar**, el DTO `NovedadRequest` debe tener el campo opcional `estado`: si no lo tuviera, Spring Boot ignoraría ese dato del JSON y respondería 201. Si el estado enviado es válido, el servicio igual guarda la novedad como `PENDIENTE`.
2. **Implementación:** el `enum` limita los valores posibles. Cuando "Cancelada" no se puede convertir, Spring lanza `HttpMessageNotReadableException` (en el cuerpo JSON) o `MethodArgumentTypeMismatchException` (en `?estado=`), y el manejador global la captura.
3. **Código HTTP:** `400 Bad Request`.
4. **Mensaje:** `{ "error": "Estado no válido. Valores permitidos: PENDIENTE, EN_REVISION, SOLUCIONADA" }`

### Código que une las 4 situaciones

**DTO para cambiar el estado**
```java
public record CambioEstadoRequest(
        @NotNull(message = "El estado es obligatorio") EstadoNovedad estado) {
}
```

**Repositorio**
```java
public interface NovedadRepository extends JpaRepository<Novedad, UUID> {
    List<Novedad> findByEstado(EstadoNovedad estado);
}
```

**Excepciones propias**
```java
public class NovedadNoEncontradaException extends RuntimeException {
    public NovedadNoEncontradaException(UUID id) {
        super("No existe una novedad con id " + id);
    }
}
```
```java
public class ReglaNegocioException extends RuntimeException {
    public ReglaNegocioException(String mensaje) {
        super(mensaje);
    }
}
```

**Servicio completo**
```java
@Service
public class NovedadService {

    private final NovedadRepository repositorio;

    public NovedadService(NovedadRepository repositorio) {
        this.repositorio = repositorio;
    }

    public Novedad registrar(NovedadRequest datos) {
        Novedad novedad = new Novedad();
        novedad.setNumeroGuia(datos.numeroGuia());
        novedad.setNombreTransportador(datos.nombreTransportador());
        novedad.setMunicipio(datos.municipio());
        novedad.setDescripcion(datos.descripcion());
        // El estado no se copia: @PrePersist siempre pone PENDIENTE
        return repositorio.save(novedad);
    }

    public List<Novedad> listarTodas() {
        return repositorio.findAll();
    }

    public List<Novedad> listarPorEstado(EstadoNovedad estado) {
        return repositorio.findByEstado(estado);
    }

    public Novedad buscarPorId(UUID id) {
        return repositorio.findById(id)
                .orElseThrow(() -> new NovedadNoEncontradaException(id));
    }

    public Novedad cambiarEstado(UUID id, EstadoNovedad nuevoEstado) {
        Novedad novedad = buscarPorId(id);
        novedad.setEstado(nuevoEstado);
        return repositorio.save(novedad);
    }

    public void eliminar(UUID id) {
        Novedad novedad = buscarPorId(id);
        if (novedad.getEstado() == EstadoNovedad.SOLUCIONADA) {
            throw new ReglaNegocioException("No se puede eliminar una novedad que ya está solucionada");
        }
        repositorio.delete(novedad);
    }
}
```

**Manejador global de errores**
```java
@RestControllerAdvice
public class ManejadorErrores {

    private static final String ESTADO_NO_VALIDO =
            "Estado no válido. Valores permitidos: PENDIENTE, EN_REVISION, SOLUCIONADA";

    // A: campos obligatorios vacíos
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> datosInvalidos(MethodArgumentNotValidException e) {
        return error(HttpStatus.BAD_REQUEST, e.getBindingResult().getFieldErrors().get(0).getDefaultMessage());
    }

    // B: regla de negocio incumplida
    @ExceptionHandler(ReglaNegocioException.class)
    public ResponseEntity<Map<String, String>> reglaNegocio(ReglaNegocioException e) {
        return error(HttpStatus.CONFLICT, e.getMessage());
    }

    // C: la novedad no existe
    @ExceptionHandler(NovedadNoEncontradaException.class)
    public ResponseEntity<Map<String, String>> noEncontrada(NovedadNoEncontradaException e) {
        return error(HttpStatus.NOT_FOUND, e.getMessage());
    }

    // D: estado fuera del enum dentro del JSON
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ResponseEntity<Map<String, String>> jsonInvalido(HttpMessageNotReadableException e) {
        boolean esEstado = e.getCause() instanceof InvalidFormatException causa
                && causa.getTargetType() == EstadoNovedad.class;
        return error(HttpStatus.BAD_REQUEST, esEstado ? ESTADO_NO_VALIDO : "El cuerpo de la petición no es válido");
    }

    // D: estado fuera del enum en la URL (?estado=...), o un id que no es UUID
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ResponseEntity<Map<String, String>> parametroInvalido(MethodArgumentTypeMismatchException e) {
        boolean esEstado = e.getRequiredType() == EstadoNovedad.class;
        return error(HttpStatus.BAD_REQUEST, esEstado ? ESTADO_NO_VALIDO : "El identificador no es válido");
    }

    private ResponseEntity<Map<String, String>> error(HttpStatus codigo, String mensaje) {
        return ResponseEntity.status(codigo).body(Map.of("error", mensaje));
    }
}
```

**Ventaja de este diseño:** los controladores quedan limpios, sin `try/catch`, todos los errores tienen el mismo formato JSON y cada regla vive en un solo lugar.
