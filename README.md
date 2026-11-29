# 🌱 Vivero con Producción Propia

Proyecto final de **Programación Orientada a Objetos** (IUE, IF2002, grupo 604, 2026-2).

API web en **C# con .NET 8** para un vivero que **siembra sus propias plantas** y vende plantas, insumos y herramientas. Tiene base de datos **SQLite**, el patrón de diseño **Memento** y **vistas web** para usarla desde el navegador.

## 👥 Integrantes

| Integrante | Parte del proyecto |
| --- | --- |
| Ana Sofía Geovo Jaramillo | Producto, ProductoConStock, Insumo, Herramienta, Cliente, interfaz `ITipoCliente`, excepciones, API de insumos y herramientas, base de datos, patrón Memento y vistas web |
| Manuela Ospina Garavito | Especie, Lote, Labor y API de especies, lotes y labores |
| Santiago Arroyave Valles | Pedido, LineaPedido y API de clientes y pedidos |

## ▶️ Cómo ejecutarlo

1. Instalar el **SDK de .NET 8**.
2. En una terminal, entrar a la carpeta `ViveroWebApi`.
3. Ejecutar `dotnet run`. La primera vez se crea solo el archivo de base de datos `vivero.db`.
4. Abrir en el navegador:
   - **Vistas web:** `http://localhost:5166`
   - **Swagger (documentación de la API):** `http://localhost:5166/swagger`

> Si sale el error *"address already in use"*, hay otra copia de la API prendida. Se apaga con `lsof -ti :5166 | xargs kill`.

## 🏛️ Arquitectura (por capas, siguiendo SOLID)

```
Navegador (wwwroot) / Swagger
          │  HTTP (JSON)
          ▼
   Controllers  ──►  Servicios  ──►  Repositorios  ──►  ViveroDbContext  ──►  SQLite (vivero.db)
     (meseros)      (lógica de       (interfaces de        (Entity
                    la aplicación)   lectura/escritura)     Framework)
          │               │
         DTOs          Dominio  (Entidades, reglas de negocio, excepciones)
        Mappers
```

| Carpeta | Qué contiene |
| --- | --- |
| `Dominio/Entidades` | Clases del negocio: Producto, ProductoConStock, Insumo, Herramienta, Especie, Lote, Labor, Cliente, Pedido, LineaPedido |
| `Dominio/Enumeraciones` | TipoProducto, EstadoInsumo, EstadoLote, TamanioMatera, EstadoPedido |
| `Dominio/Interfaces` | `ITipoCliente` y los tipos ClienteParticular, ClienteJardinero y ClienteEmpresa |
| `Dominio/Excepciones` | `DatoInvalidoException`, `PedidoInvalidoException` |
| `Dominio/Memento` | Patrón Memento: `InsumoMemento` (la foto) e `HistorialInsumos` (el cuidador) |
| `DTOs` | Request (lo que llega) y Response (lo que se devuelve), como `record` |
| `Mappers` | Convierten entre DTO y dominio |
| `Repositorios` | Interfaces de lectura y de escritura, implementación en memoria y en SQLite |
| `Data` | `ViveroDbContext`: el puente con la base de datos (Entity Framework Core) |
| `Servicios` | Lógica de la aplicación, a través de interfaces |
| `Controllers` | Endpoints de la API (sin try/catch) |
| `Excepciones` | `RecursoNoEncontradoException` y el manejador global de errores (404, 400 y 500) |
| `wwwroot` | Vistas web: inicio, productos, lotes y pedidos |

**Principios SOLID que se ven en el código:**
- **S (Responsabilidad única):** cada capa hace una sola cosa. El controlador recibe, el servicio coordina, el repositorio guarda y el dominio decide.
- **O (Abierto/cerrado):** se agrega un tipo de cliente nuevo creando una clase que implemente `ITipoCliente`, sin tocar `Cliente`.
- **L (Sustitución de Liskov):** un `Insumo`, una `Herramienta` o una `Especie` se usan donde se espera un `Producto`.
- **I (Segregación de interfaces):** los repositorios están divididos en interfaces de **lectura** y de **escritura**. `PedidoServicio` solo pide las de lectura de clientes y productos.
- **D (Inversión de dependencias):** los servicios dependen de interfaces. Para pasar de memoria a SQLite solo se cambió el registro en `Program.cs`.

## 🧩 Diagrama de clases (dominio)

```mermaid
classDiagram
    direction TB

    class Producto {
        <<abstract>>
        -string _codigo
        -string _nombre
        -decimal _precio
        +string Codigo
        +string Nombre
        +decimal Precio
        +bool ActivoCatalogo
        +TipoProducto Tipo*
        +Disponibilidad() int*
        +Apartar(cantidad, tamanio)*
        +Liberar(cantidad, tamanio)*
        +Entregar(cantidad, tamanio)*
        +PrecioPara(tamanio) decimal
        +DisponibilidadPara(tamanio) int
        +ActualizarPrecio(nuevoPrecio)
        +ActivarCatalogo()
        +DesactivarCatalogo()
    }

    class ProductoConStock {
        <<abstract>>
        +int CantidadDisponible
        +ActualizarStock(nuevoStock)
        +Disponibilidad() int
        +Apartar(cantidad, tamanio)
        +Liberar(cantidad, tamanio)
        +Entregar(cantidad, tamanio)
    }

    class Insumo {
        +string UnidadMedida
        +decimal CostoProveedor
        +DateTime? FechaVencimiento
        +EstadoInsumo Estado
        +EstaVencido() bool
        +Disponibilidad() int
        +CrearMemento() InsumoMemento
        +Restaurar(memento)
    }

    class Herramienta {
        +string Ubicacion
        +bool TieneGarantia
    }

    class Especie {
        -Dictionary~TamanioMatera,decimal~ _precios
        -List~Lote~ _lotes
        +string NombreCientifico
        +CalcularPrecio(tamanio) decimal
        +ActualizarPrecios(pequena, mediana, grande)
        +AgregarLote(lote)
        +ObtenerLote(idLote) Lote
        +Disponibilidad() int
        +PrecioPara(tamanio) decimal
        +DisponibilidadPara(tamanio) int
        +Apartar(cantidad, tamanio)
        +Liberar(cantidad, tamanio)
        +Entregar(cantidad, tamanio)
    }

    class Lote {
        +string IdLote
        +DateTime FechaSiembra
        +int CantidadSembrada
        +int CantidadViva
        +int CantidadComprometida
        +int CantidadEntregada
        +string Ubicacion
        +TamanioMatera TamanioMatera
        +EstadoLote Estado
        +CalcularMortalidad() double
        +CalcularDisponibilidad() int
        +RegistrarBaja(cantidad)
        +Comprometer(cantidad)
        +LiberarComprometidas(cantidad)
        +Entregar(cantidad)
        +MarcarListo()
        +Descartar()
        +Trasplantar(nuevoTamanio)
        +AgregarLabor(descripcion, periodicidadDias) Labor
    }

    class Labor {
        +int IdLabor
        +string Descripcion
        +int PeriodicidadDias
        +DateTime? FechaUltimaRealizacion
        +DateTime FechaProxima
        +EstaVencida() bool
        +EsCritica() bool
        +RegistrarRealizacion(fecha)
    }

    class Cliente {
        +string Documento
        +string Nombre
        +string Correo
        +string Direccion
        +ITipoCliente TipoCliente
        +bool Activo
        +decimal CupoCredito
        +decimal CreditoUsado
        +decimal CupoDisponible
        +TieneCupoPara(valor) bool
        +UsarCredito(valor)
        +LiberarCredito(valor)
        +Descuento(producto) decimal
        +PuedeReservar() bool
    }

    class ITipoCliente {
        <<interface>>
        +string Nombre
        +Descuento(tipoProducto) decimal
        +PuedeReservar() bool
    }
    class ClienteParticular
    class ClienteJardinero
    class ClienteEmpresa

    class Pedido {
        +const decimal MontoMinimo = 50000
        -List~LineaPedido~ _lineas
        +int Numero
        +DateTime Fecha
        +EstadoPedido Estado
        +bool ACredito
        +bool AceptaDespachoParcial
        +string Observaciones
        +decimal Total
        +AgregarLinea(producto, cantidad, tamanio) LineaPedido
        +CalcularTotal() decimal
        +AlcanzarMinimo() bool
        +Reservar() bool
        +DespacharPedido() bool
        +Cancelar()
    }

    class LineaPedido {
        +int IdLinea
        +int Cantidad
        +decimal PrecioUnitario
        +TamanioMatera? TamanioMatera
        +int CantidadComprometida
        +int CantidadDespachada
        +int CantidadPendiente
        +decimal Subtotal
        +Reservar()
        +Despachar()
        +LiberarReserva()
        +EstaCompleta() bool
        +EstaEntregada() bool
    }

    class InsumoMemento {
        <<record>>
        +string Nombre
        +decimal Precio
        +int CantidadDisponible
        +string UnidadMedida
        +decimal CostoProveedor
        +DateTime? FechaVencimiento
    }

    class HistorialInsumos {
        -Dictionary~string,Stack~ _historial
        +Guardar(codigo, memento)
        +SacarUltimo(codigo) InsumoMemento
    }

    Producto <|-- ProductoConStock
    Producto <|-- Especie
    ProductoConStock <|-- Insumo
    ProductoConStock <|-- Herramienta

    Especie "1" *-- "0..*" Lote : tiene
    Lote "1" *-- "0..*" Labor : tiene

    ITipoCliente <|.. ClienteParticular
    ITipoCliente <|.. ClienteJardinero
    ITipoCliente <|.. ClienteEmpresa
    Cliente "1" o-- "1" ITipoCliente : es de tipo

    Pedido "0..*" --> "1" Cliente : pertenece a
    Pedido "1" *-- "1..*" LineaPedido : tiene
    LineaPedido "0..*" --> "1" Producto : pide

    Insumo ..> InsumoMemento : crea / restaura
    HistorialInsumos "1" o-- "0..*" InsumoMemento : guarda
```

**Cómo leer el diagrama:**
- `<|--` **herencia** (Insumo **es un** ProductoConStock, que **es un** Producto).
- `<|..` **implementación** de una interfaz.
- `*--` **composición**: el lote no existe sin su especie, ni la línea sin su pedido.
- `o--` **agregación** y `-->` **asociación**: la línea de pedido **apunta** a un producto que existe por su cuenta.
- Los métodos con `*` son **abstractos**: cada hijo los implementa a su manera (**polimorfismo**).

## 📋 Reglas de negocio principales

- **Descuentos por tipo de cliente** (sin `if`, con un diccionario en cada tipo):

  | Tipo de cliente | Plantas | Insumos | Herramientas | ¿Puede reservar? |
  | --- | --- | --- | --- | --- |
  | Particular | 0 % | 0 % | 0 % | No |
  | Jardinero | 12 % | 8 % | 0 % | Sí |
  | Empresa | 20 % | 15 % | 0 % | Sí |

- **Precio de la planta según el tamaño de matera:** cada especie tiene precio para matera pequeña, mediana y grande. Al pedir una planta hay que indicar el tamaño, y solo se apartan plantas de lotes con esa matera.
- **Monto mínimo del pedido:** $50.000 para poder reservar.
- **Cupo de crédito:** si el pedido es a crédito, se descuenta del cupo del cliente al reservar y se devuelve si se cancela.
- **Despacho parcial:** si no hay todo disponible y el cliente lo acepta, se despacha una parte y el pedido queda *ParcialmenteDespachado*.
- **Inventario:** al **reservar**, el producto se aparta (insumos y herramientas salen del estante, las plantas se comprometen en sus lotes). Al **cancelar** vuelve al inventario. Al **despachar**, las plantas salen del lote.
- **Insumos vencidos:** su disponibilidad es 0 y no se pueden vender.
- **Mortalidad del lote:** si muere más del 30 % de lo sembrado, el lote pasa a *EnRevision*. Las plantas vendidas **no** cuentan como muertas.
- **Trasplante:** solo a una matera más grande.
- **Labores:** cada labor (riego, abono…) tiene una periodicidad. Si se pasa de la fecha está *vencida*, y si se pasa por más de la mitad de su periodicidad es *crítica*.
- **Valores calculados, no guardados:** subtotal, total, estado del insumo, cupo disponible, cantidad pendiente y mortalidad.

## 🗄️ Base de datos

- **SQLite** con **Entity Framework Core 8** (un ORM: cada clase se guarda como tabla y cada atributo como columna).
- La cadena de conexión está en `appsettings.json` (`"ViveroDb": "Data Source=vivero.db"`), no quemada en el código.
- `ViveroDbContext` define las tablas:
  - **Productos**: Insumo, Herramienta y Especie en una sola tabla, con la columna `TipoRegistro` (herencia TPH).
  - **Lotes**, **Labores** y **LineasPedido**: con `OwnsMany`, porque son composición.
  - **Clientes**: `TipoCliente` se guarda como texto y se vuelve a crear el objeto al leer (conversión de valor).
  - **Pedidos**.
- La base se crea sola al arrancar (`EnsureCreated`). Si cambia el modelo, se borra `vivero.db` y se vuelve a crear.

## 🧠 Patrones de diseño

- **Memento** (deshacer cambios de un insumo):
  - **Originador:** `Insumo`. Sabe tomarse una "foto" (`CrearMemento`) y volver a ella (`Restaurar`).
  - **Memento:** `InsumoMemento`. Es la foto, un `record` que no se puede modificar.
  - **Cuidador:** `HistorialInsumos`. Guarda las fotos en una pila (`Stack`) por cada insumo.
  - Cada vez que se edita un insumo se guarda la foto de antes, y `POST /api/insumos/{codigo}/deshacer` lo devuelve a como estaba.
- **Singleton:** `HistorialInsumos` se registra con `AddSingleton`. Hay una sola instancia para toda la aplicación y así no se pierden las fotos entre peticiones.
- **Repositorio** e **Inyección de dependencias**, como se ve en la arquitectura.

## 🌐 Endpoints

| Recurso | Método y ruta | Qué hace |
| --- | --- | --- |
| Insumos | `GET /api/insumos` · `GET /api/insumos/{codigo}` | Listar / consultar |
| | `POST /api/insumos` · `PUT /api/insumos/{codigo}` · `DELETE /api/insumos/{codigo}` | Crear / actualizar / eliminar |
| | `POST /api/insumos/{codigo}/deshacer` | Deshacer el último cambio (Memento) |
| Herramientas | `GET`, `POST /api/herramientas` · `GET`, `PUT`, `DELETE /api/herramientas/{codigo}` | CRUD |
| Especies | `GET`, `POST /api/especies` · `GET`, `PUT`, `DELETE /api/especies/{codigo}` | CRUD |
| Lotes | `POST /api/especies/{codigo}/lotes` | Sembrar un lote |
| | `POST /api/especies/{codigo}/lotes/{idLote}/bajas` | Registrar plantas muertas |
| | `POST /api/especies/{codigo}/lotes/{idLote}/listo` | Marcar el lote listo para vender |
| | `POST /api/especies/{codigo}/lotes/{idLote}/trasplante` | Trasplantar a una matera más grande |
| Labores | `POST /api/especies/{codigo}/lotes/{idLote}/labores` | Agregar una labor |
| | `POST /api/especies/{codigo}/lotes/{idLote}/labores/{idLabor}/realizacion` | Registrar que se hizo |
| Clientes | `GET`, `POST /api/clientes` · `GET`, `PUT`, `DELETE /api/clientes/{documento}` | CRUD |
| Pedidos | `GET`, `POST /api/pedidos` · `GET /api/pedidos/{numero}` | Listar / crear / consultar |
| | `POST /api/pedidos/{numero}/lineas` | Agregar un producto (con `tamanioMatera` si es planta) |
| | `POST /api/pedidos/{numero}/reservar` · `/despachar` · `/cancelar` | Cambiar el estado del pedido |

**Respuestas de error** (las arma el `ManejadorGlobalExcepciones`, no hay try/catch en los controladores):
- `404`: no existe el recurso (`RecursoNoEncontradoException`).
- `400`: dato inválido o regla de negocio que no se cumple (`DatoInvalidoException`, `PedidoInvalidoException`).
- `500`: error inesperado.

## 🖥️ Vistas web

| Página | Qué muestra |
| --- | --- |
| `index.html` | Resumen con tarjetas: productos en catálogo, plantas listas y pedidos |
| `productos.html` | Insumos, herramientas y plantas |
| `lotes.html` | Cada lote con su matera, precio, plantas vivas, disponibles, mortalidad y estado |
| `pedidos.html` | Pedidos con botones para **Reservar**, **Despachar** y **Cancelar** |

Las páginas usan `fetch` para pedirle los datos a la API. **No tienen reglas de negocio**: solo muestran lo que responde el dominio.

## ✅ Estado

- [x] Clases del dominio con encapsulamiento, constructores, validaciones y enumeraciones
- [x] Herencia, clases abstractas, polimorfismo e interfaz `ITipoCliente`
- [x] Excepciones propias y manejador global de errores
- [x] API por capas: controladores, DTOs, mappers, repositorios y servicios
- [x] Base de datos SQLite con Entity Framework Core
- [x] Patrón de diseño Memento (y Singleton)
- [x] Reglas de inventario y precio según tamaño de matera
- [x] Vistas web
- [x] Documentación

## 🤖 Declaración de uso de inteligencia artificial

Usamos **Claude** (asistente de IA de Anthropic) como apoyo para entender los temas de la clase, revisar errores de compilación, proponer la estructura de algunas clases y redactar esta documentación.
Todo el código fue escrito, probado y revisado por el equipo, y cada integrante puede explicar su parte línea por línea.
Las decisiones del diseño del dominio y de las reglas de negocio las tomamos nosotros con base en el enunciado del proyecto.
