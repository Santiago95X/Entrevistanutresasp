# Sistema de gestión de novedades logísticas – TCC

**Evaluación de Backend: diseño de una API REST con Spring Boot**

| | |
|---|---|
| **Autor** | Santiago Padilla Valencia |
| **Docente** | Juan José Gallego Mesa |
| **Tecnología** | Java 17, Spring Boot 3, Spring Data JPA |
| **Fecha** | Diciembre de 2026 |

## Contenido

1. [Comprensión del problema](#1-comprensión-del-problema)
2. [Arquitectura por capas](#2-arquitectura-por-capas)
3. [Modelado de la información](#3-modelado-de-la-información)
4. [Diseño de endpoints](#4-diseño-de-endpoints)
5. [Lógica de negocio y manejo de errores](#5-lógica-de-negocio-y-manejo-de-errores)
6. [Trazabilidad con el enunciado](#6-trazabilidad-con-el-enunciado)
7. [Anexo: código de la solución](#7-anexo-código-de-la-solución)

---

## 1. Comprensión del problema

### 1.1 Problema que busca solucionar la empresa

Los transportadores de TCC reportan las novedades de entrega por llamadas telefónicas y mensajes de WhatsApp. Esta forma de trabajo tiene tres consecuencias para la operación:

| Situación actual | Consecuencia |
|---|---|
| Los reportes quedan repartidos en chats y llamadas | No existe una fuente única de información |
| Las novedades no tienen un estado registrado | No se sabe cuáles están pendientes, en revisión o solucionadas |
| Los datos no están estructurados | Operaciones no puede medir causas, municipios críticos ni tiempos de solución |

La empresa necesita centralizar las novedades, hacer seguimiento a su estado y contar con datos confiables para tomar decisiones.

### 1.2 Qué es una API REST

Una API es un contrato que permite que dos sistemas se comuniquen sin conocer cómo está construido el otro. Una API REST define ese contrato sobre el protocolo HTTP, con estos principios:

- **Recursos:** cada elemento del negocio se identifica con una URL, por ejemplo `/api/novedades`.
- **Métodos HTTP:** la acción se expresa con `GET`, `POST`, `PUT`, `PATCH` o `DELETE`.
- **Representación estándar:** los datos se intercambian normalmente en formato JSON.
- **Códigos de estado:** la respuesta indica el resultado, por ejemplo `201 Created` o `404 Not Found`.
- **Sin estado:** cada petición contiene toda la información necesaria para procesarla.

### 1.3 Por qué es adecuada para esta necesidad

- **Centraliza la información.** Todos los reportes llegan a un mismo servicio y a una misma base de datos.
- **Atiende varios clientes con una sola lógica.** La aplicación del transportador y el panel de operaciones usan la misma API.
- **Garantiza las reglas de negocio.** El sistema valida la guía, la descripción y los estados, sin depender de la memoria de las personas.
- **Facilita la integración.** HTTP y JSON son compatibles con prácticamente cualquier lenguaje o plataforma.
- **Permite crecer.** Al no guardar estado entre peticiones, se pueden agregar servidores sin modificar los clientes.

### 1.4 Sistemas que podrían consumirla

| Consumidor | Uso |
|---|---|
| Aplicación móvil del transportador | Registrar la novedad en el lugar de la entrega |
| Panel web de operaciones | Consultar, filtrar y actualizar el estado de las novedades |
| Servicio al cliente o chatbot | Informar al destinatario qué ocurrió con su envío |
| Sistema de rastreo de guías | Mostrar las novedades asociadas a un envío |
| Herramienta de analítica | Generar indicadores por municipio, estado y periodo |

---

## 2. Arquitectura por capas

### 2.1 Diagrama de la solución

```mermaid
flowchart TB
    subgraph CLI["Clientes"]
        direction LR
        A1["App móvil<br/>transportador"]
        A2["Panel web<br/>operaciones"]
        A3["Otros sistemas<br/>de TCC"]
    end

    subgraph API["API REST · Spring Boot"]
        C["<b>Controlador</b><br/>NovedadController"]
        S["<b>Servicio</b><br/>NovedadService"]
        R["<b>Repositorio</b><br/>NovedadRepository"]
        E["<b>Manejador de errores</b><br/>ManejadorErrores"]
    end

    DB[("<b>Base de datos</b><br/>tabla novedades")]

    CLI <-->|"HTTP / JSON"| C
    C <-->|"DTO / entidad"| S
    S <-->|"entidad"| R
    R <-->|"SQL generado por JPA"| DB
    C -.->|"datos inválidos"| E
    S -.->|"excepción de negocio"| E
    E -.->|"error en JSON"| CLI

    classDef cliente fill:#e8eef7,stroke:#34558b,color:#1b2a41
    classDef capa fill:#34558b,stroke:#1b2a41,color:#ffffff
    classDef error fill:#fbe9e7,stroke:#b23b2e,color:#5c1a12
    classDef datos fill:#e6f2ec,stroke:#2f6b4f,color:#173627
    class A1,A2,A3 cliente
    class C,S,R capa
    class E error
    class DB datos
    style CLI fill:#f7f9fc,stroke:#b8c4d6,color:#1b2a41
    style API fill:#f7f9fc,stroke:#b8c4d6,color:#1b2a41
```

Las líneas continuas muestran el recorrido normal de una solicitud y su respuesta. Las punteadas, el recorrido cuando ocurre un error.

### 2.2 Responsabilidad de cada componente

| Componente | Responsabilidad | Propósito en la solución de TCC |
|---|---|---|
| **Controlador** | Recibir la petición HTTP, validar el formato de los datos y construir la respuesta | Es la puerta de entrada de los transportadores y de operaciones |
| **DTO** | Definir qué datos acepta la API, separados de la entidad | Evita que el cliente fije el identificador, la fecha o el estado inicial |
| **Servicio** | Aplicar las reglas de negocio | Impide eliminar novedades solucionadas y actualizar las que no existen |
| **Repositorio** | Guardar y consultar los datos | Evita escribir SQL manualmente y aísla el acceso a la base de datos |
| **Entidad y enum** | Representar la información y su correspondencia con la tabla | Define qué es una novedad y cuáles son sus tres estados |
| **Manejador de errores** | Convertir las excepciones en respuestas HTTP uniformes | Entrega mensajes claros al transportador y a operaciones |
| **Base de datos** | Conservar la información de forma permanente | Es la fuente única de novedades |

### 2.3 Relación entre los componentes

Cada capa se comunica únicamente con la capa contigua. El controlador depende del servicio, el servicio depende del repositorio y solo el repositorio accede a la base de datos. Las dependencias se reciben por constructor, lo que facilita probar cada capa por separado y cambiar una sin afectar a las demás.

### 2.4 Flujo al registrar una novedad

```mermaid
sequenceDiagram
    autonumber
    actor T as Transportador
    participant C as Controlador
    participant S as Servicio
    participant R as Repositorio
    participant B as Base de datos

    T->>C: POST /api/novedades (JSON)
    C->>C: Validar el formato de los datos
    alt Datos incompletos o inválidos
        C-->>T: 400 Bad Request
    else Datos válidos
        C->>S: registrar(datos)
        S->>R: save(novedad)
        Note over R: Se asignan id, fecha y estado PENDIENTE
        R->>B: INSERT INTO novedades
        B-->>R: Fila guardada
        R-->>S: Novedad guardada
        S-->>C: Novedad guardada
        C-->>T: 201 Created (JSON)
    end
```

1. El transportador diligencia el formulario y la aplicación envía la petición con la guía, el transportador, el municipio y la descripción.
2. El controlador convierte el JSON en un `NovedadRequest` y `@Valid` comprueba los campos obligatorios. Si falta alguno, responde `400` y la solicitud no avanza.
3. El servicio construye la entidad `Novedad`. No copia ningún estado enviado por el cliente, porque toda novedad nueva debe iniciar como pendiente.
4. El repositorio guarda la entidad. En ese momento JPA genera el identificador y el método `@PrePersist` asigna la fecha actual y el estado `PENDIENTE`.
5. La base de datos almacena el registro y la novedad guardada regresa por las mismas capas.
6. El controlador responde `201 Created` y la novedad queda disponible para el equipo de operaciones.

---

## 3. Modelado de la información

### 3.1 Estados permitidos

```java
package co.tcc.novedades.model;

/** Estados definidos por la empresa para una novedad. */
public enum EstadoNovedad {
    PENDIENTE,
    EN_REVISION,
    SOLUCIONADA
}
```

### 3.2 Entidad `Novedad`

```java
package co.tcc.novedades.model;

import jakarta.persistence.*;
import java.time.LocalDateTime;
import java.util.UUID;

/** Novedad presentada durante la entrega de un envío. */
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

    /** Constructor requerido por JPA. */
    public Novedad() {
    }

    /** Valores que asigna el sistema al guardar por primera vez. */
    @PrePersist
    void alCrear() {
        this.fechaRegistro = LocalDateTime.now();
        this.estado = EstadoNovedad.PENDIENTE;
    }

    public UUID getId() {
        return id;
    }

    public String getNumeroGuia() {
        return numeroGuia;
    }

    public void setNumeroGuia(String numeroGuia) {
        this.numeroGuia = numeroGuia;
    }

    public String getNombreTransportador() {
        return nombreTransportador;
    }

    public void setNombreTransportador(String nombreTransportador) {
        this.nombreTransportador = nombreTransportador;
    }

    public String getMunicipio() {
        return municipio;
    }

    public void setMunicipio(String municipio) {
        this.municipio = municipio;
    }

    public String getDescripcion() {
        return descripcion;
    }

    public void setDescripcion(String descripcion) {
        this.descripcion = descripcion;
    }

    public LocalDateTime getFechaRegistro() {
        return fechaRegistro;
    }

    public EstadoNovedad getEstado() {
        return estado;
    }

    public void setEstado(EstadoNovedad estado) {
        this.estado = estado;
    }
}
```

### 3.3 Justificación de los tipos de datos

| Atributo | Tipo | Justificación |
|---|---|---|
| `id` | `UUID` | Es único, se genera automáticamente y no revela cuántas novedades existen. Un `Long` autoincremental también sería válido |
| `numeroGuia` | `String` | Es un código, no una cantidad: no se opera con él y puede tener ceros a la izquierda o letras |
| `nombreTransportador` | `String` | Es texto libre |
| `municipio` | `String` | Es texto. Si se requiere controlar los valores, puede evolucionar a una tabla de municipios |
| `descripcion` | `String` (1000) | Los 255 caracteres que JPA asigna por defecto pueden ser insuficientes para explicar lo ocurrido |
| `fechaRegistro` | `LocalDateTime` | Conserva fecha y hora, necesarias para ordenar las novedades y medir tiempos |
| `estado` | `EstadoNovedad` | Restringe el valor a los tres estados definidos por la empresa |

### 3.4 Decisiones de diseño

- **Encapsulamiento.** Los atributos son privados. `id` y `fechaRegistro` no tienen método `set` porque solo los asigna el sistema.
- **Estado guardado como texto.** `EnumType.STRING` almacena el nombre del estado y no su posición. Así, reordenar el enum no altera los datos existentes.
- **Valores iniciales en la entidad.** `@PrePersist` garantiza la fecha y el estado pendiente en cualquier registro nuevo, sin importar desde dónde se cree.
- **Restricciones en la base de datos.** `nullable = false` actúa como última barrera si una validación anterior fallara.

---

## 4. Diseño de endpoints

### 4.1 Tabla de endpoints

| Operación | Método HTTP | Endpoint | Código HTTP exitoso |
|---|---|---|---|
| Registrar una novedad | `POST` | `/api/novedades` | `201 Created` |
| Consultar todas las novedades | `GET` | `/api/novedades` | `200 OK` |
| Consultar una novedad por identificador | `GET` | `/api/novedades/{id}` | `200 OK` |
| Consultar novedades por estado | `GET` | `/api/novedades?estado=PENDIENTE` | `200 OK` |
| Actualizar el estado de una novedad | `PATCH` | `/api/novedades/{id}/estado` | `200 OK` |
| Eliminar una novedad | `DELETE` | `/api/novedades/{id}` | `204 No Content` |

**Criterios de diseño**

- Las rutas usan el sustantivo en plural. La acción la expresa el método HTTP.
- El estado se consulta con un parámetro porque es un filtro sobre la misma colección, no un recurso diferente.
- Se usa `PATCH` porque solo cambia un campo. `PUT` implicaría reemplazar la novedad completa.
- La eliminación responde `204` porque no hay contenido que devolver.

### 4.2 Anotaciones de Spring Boot

| Anotación | Función |
|---|---|
| `@RestController` | Declara la clase que expone los endpoints y convierte las respuestas a JSON |
| `@RequestMapping` | Define la ruta base `/api/novedades` |
| `@PostMapping`, `@GetMapping`, `@PatchMapping`, `@DeleteMapping` | Asocian cada método Java con un método HTTP |
| `@RequestBody` | Convierte el JSON recibido en un objeto Java |
| `@PathVariable` | Obtiene el identificador desde la ruta |
| `@RequestParam` | Obtiene el filtro opcional `estado` |
| `@Valid` | Activa las validaciones declaradas en el DTO |

La implementación del controlador se encuentra en el [anexo](#7-anexo-código-de-la-solución).

### 4.3 Información que envía el cliente

| Campo | Obligatorio | Origen |
|---|---|---|
| `numeroGuia` | Sí, por regla de negocio | Cliente |
| `descripcion` | Sí, por regla de negocio | Cliente |
| `nombreTransportador` | Sí, por ser un dato mínimo de la novedad | Cliente |
| `municipio` | Sí, por ser un dato mínimo de la novedad | Cliente |
| `id`, `fechaRegistro`, `estado` | No se solicitan | Sistema |

### 4.4 Ejemplo de solicitud y respuesta

**Solicitud:** `POST /api/novedades`

```json
{
  "numeroGuia": "0091234567",
  "nombreTransportador": "Carlos Restrepo",
  "municipio": "Envigado",
  "descripcion": "Destinatario ausente. Se realizaron dos intentos de entrega sin respuesta."
}
```

**Respuesta:** `201 Created`

```json
{
  "id": "6f1c2a9e-3b7d-4c5a-9e2f-1a8b7c6d5e40",
  "numeroGuia": "0091234567",
  "nombreTransportador": "Carlos Restrepo",
  "municipio": "Envigado",
  "descripcion": "Destinatario ausente. Se realizaron dos intentos de entrega sin respuesta.",
  "fechaRegistro": "2026-12-01T10:42:15",
  "estado": "PENDIENTE"
}
```

---

## 5. Lógica de negocio y manejo de errores

### 5.1 Criterio general

- **Validaciones de formato:** se resuelven en la entrada (DTO y controlador), porque no requieren consultar datos guardados.
- **Reglas de negocio:** se resuelven en el servicio, porque dependen de la información almacenada.
- **Respuesta al cliente:** un manejador global convierte cada excepción en un código HTTP y un mensaje con la misma estructura.

### 5.2 Resumen de las situaciones

| Situación | Capa | Código HTTP | Mensaje |
|---|---|---|---|
| **A.** Registro sin número de guía | Controlador y DTO | `400 Bad Request` | El número de guía es obligatorio |
| **B.** Eliminación de una novedad solucionada | Servicio | `409 Conflict` | No se puede eliminar una novedad que ya está solucionada |
| **C.** Actualización de una novedad inexistente | Servicio | `404 Not Found` | No existe una novedad con id {id} |
| **D.** Registro con el estado "Cancelada" | Entrada JSON y enum | `400 Bad Request` | Estado no válido. Valores permitidos: PENDIENTE, EN_REVISION, SOLUCIONADA |

### 5.3 Situación A: registro sin número de guía

1. **Capa.** Controlador, mediante el DTO. Es un dato faltante que se detecta sin consultar la base de datos.
2. **Implementación.** El campo se marca como obligatorio y el controlador activa la validación con `@Valid`. `@NotBlank` rechaza valores nulos, vacíos o con solo espacios.

   ```java
   @NotBlank(message = "El número de guía es obligatorio") String numeroGuia
   ```

3. **Código HTTP.** `400 Bad Request`, porque la solicitud está incompleta.
4. **Mensaje.**

   ```json
   { "error": "El número de guía es obligatorio" }
   ```

### 5.4 Situación B: eliminación de una novedad solucionada

1. **Capa.** Servicio. La decisión depende del estado guardado.
2. **Implementación.** Se consulta la novedad, se revisa su estado y se lanza una excepción propia si ya está solucionada.

   ```java
   if (novedad.getEstado() == EstadoNovedad.SOLUCIONADA) {
       throw new ReglaNegocioException("No se puede eliminar una novedad que ya está solucionada");
   }
   ```

3. **Código HTTP.** `409 Conflict`, porque la solicitud es correcta pero entra en conflicto con el estado actual del recurso.
4. **Mensaje.**

   ```json
   { "error": "No se puede eliminar una novedad que ya está solucionada" }
   ```

### 5.5 Situación C: actualización de una novedad inexistente

1. **Capa.** Servicio, que consulta al repositorio antes de modificar.
2. **Implementación.** Si la búsqueda no encuentra resultados, se lanza una excepción y no se realiza ningún cambio.

   ```java
   return repositorio.findById(id)
           .orElseThrow(() -> new NovedadNoEncontradaException(id));
   ```

3. **Código HTTP.** `404 Not Found`, porque el recurso solicitado no existe.
4. **Mensaje.**

   ```json
   { "error": "No existe una novedad con id 6f1c2a9e-3b7d-4c5a-9e2f-1a8b7c6d5e40" }
   ```

### 5.6 Situación D: registro con el estado "Cancelada"

1. **Capa.** Entrada de datos, durante la conversión del JSON. La solicitud no llega al servicio.
2. **Implementación.** El DTO declara `estado` como un campo opcional de tipo `EstadoNovedad`. Como "Cancelada" no pertenece al enum, la conversión falla y el manejador global captura el error. Si el DTO no tuviera ese campo, Spring Boot ignoraría el dato y registraría la novedad sin advertir el error. Cuando el estado recibido sí es válido, la novedad se guarda igualmente como `PENDIENTE`.

   ```java
   @ExceptionHandler(HttpMessageNotReadableException.class)
   ```

3. **Código HTTP.** `400 Bad Request`, porque el valor enviado no es aceptado por la API.
4. **Mensaje.**

   ```json
   { "error": "Estado no válido. Valores permitidos: PENDIENTE, EN_REVISION, SOLUCIONADA" }
   ```

---

## 6. Trazabilidad con el enunciado

### 6.1 Requerimientos funcionales

| Requerimiento | Endpoint | Método del servicio |
|---|---|---|
| Registrar una novedad asociada a un envío | `POST /api/novedades` | `registrar` |
| Consultar todas las novedades | `GET /api/novedades` | `listarTodas` |
| Consultar una novedad por identificador | `GET /api/novedades/{id}` | `buscarPorId` |
| Consultar las novedades según su estado | `GET /api/novedades?estado=` | `listarPorEstado` |
| Actualizar el estado de una novedad | `PATCH /api/novedades/{id}/estado` | `cambiarEstado` |
| Eliminar una novedad registrada por error | `DELETE /api/novedades/{id}` | `eliminar` |

### 6.2 Reglas de negocio

| Regla | Dónde se garantiza |
|---|---|
| No registrar sin número de guía | `@NotBlank` en `NovedadRequest` y `nullable = false` en la entidad |
| Descripción obligatoria | `@NotBlank` en `NovedadRequest` y `nullable = false` en la entidad |
| Estado inicial pendiente | `@PrePersist` en `Novedad` |
| No eliminar novedades solucionadas | `NovedadService.eliminar` |
| No actualizar novedades inexistentes | `NovedadService.buscarPorId`, usado por `cambiarEstado` |
| Aceptar solo los estados definidos | Enum `EstadoNovedad` |

---

## 7. Anexo: código de la solución

Por brevedad se omiten las declaraciones `package` e `import`. El enum y la entidad se encuentran en la [sección 3](#3-modelado-de-la-información).

### 7.1 DTO

```java
public record NovedadRequest(
        @NotBlank(message = "El número de guía es obligatorio") String numeroGuia,
        @NotBlank(message = "El nombre del transportador es obligatorio") String nombreTransportador,
        @NotBlank(message = "El municipio es obligatorio") String municipio,
        @NotBlank(message = "La descripción de la novedad es obligatoria") String descripcion,
        EstadoNovedad estado) { // Opcional: permite rechazar estados no definidos
}
```

```java
public record CambioEstadoRequest(
        @NotNull(message = "El estado es obligatorio") EstadoNovedad estado) {
}
```

### 7.2 Controlador

```java
@RestController
@RequestMapping("/api/novedades")
public class NovedadController {

    private final NovedadService servicio;

    public NovedadController(NovedadService servicio) {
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
    public Novedad buscarPorId(@PathVariable UUID id) {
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

### 7.3 Servicio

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

### 7.4 Repositorio

```java
public interface NovedadRepository extends JpaRepository<Novedad, UUID> {

    List<Novedad> findByEstado(EstadoNovedad estado);
}
```

### 7.5 Excepciones y manejador de errores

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

```java
@RestControllerAdvice
public class ManejadorErrores {

    private static final String ESTADO_NO_VALIDO =
            "Estado no válido. Valores permitidos: PENDIENTE, EN_REVISION, SOLUCIONADA";

    /** Situación A: campos obligatorios sin diligenciar. */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> datosInvalidos(MethodArgumentNotValidException e) {
        return error(HttpStatus.BAD_REQUEST, e.getBindingResult().getFieldErrors().get(0).getDefaultMessage());
    }

    /** Situación B: regla de negocio incumplida. */
    @ExceptionHandler(ReglaNegocioException.class)
    public ResponseEntity<Map<String, String>> reglaIncumplida(ReglaNegocioException e) {
        return error(HttpStatus.CONFLICT, e.getMessage());
    }

    /** Situación C: la novedad no existe. */
    @ExceptionHandler(NovedadNoEncontradaException.class)
    public ResponseEntity<Map<String, String>> noEncontrada(NovedadNoEncontradaException e) {
        return error(HttpStatus.NOT_FOUND, e.getMessage());
    }

    /** Situación D: estado no definido dentro del JSON. */
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ResponseEntity<Map<String, String>> jsonInvalido(HttpMessageNotReadableException e) {
        boolean esEstado = e.getCause() instanceof InvalidFormatException causa
                && causa.getTargetType() == EstadoNovedad.class;
        return error(HttpStatus.BAD_REQUEST, esEstado ? ESTADO_NO_VALIDO : "El cuerpo de la petición no es válido");
    }

    /** Estado no definido en el filtro, o identificador con formato incorrecto. */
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
