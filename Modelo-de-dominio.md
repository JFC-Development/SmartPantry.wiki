- buscar un producto  
- agregarlo a la despensa  
- consumir una cantidad  
- consultar próximos vencimientos
- actualizar preferencias
```mermaid
classDiagram

    namespace Usuario_Aggregate {
        class Usuario {
            <<AggregateRoot>>
            +Guid id
            +String nombreVisible
            +String correo
        }
        class PerfilAlimentario {
            <<Entity>>
            +Boolean mostrarAlertas
        }
        class AlergenoAVigilar {
            <<ValueObject>>
            +String nombre
        }
    }
    Usuario "1" *-- "1" PerfilAlimentario
    PerfilAlimentario "1" *-- "*" AlergenoAVigilar

    namespace Producto_Aggregate {
        class Producto {
            <<AggregateRoot>>
            +String codigoBarras
            +String nombre
            +String marca
            +String ingredientes
            +String alergenos
        }
    }

    namespace Despensa_Aggregate {
        class Despensa {
            <<AggregateRoot>>
            +Guid usuarioId
        }
        class ItemDespensa {
            <<Entity>>
            +Date fechaVencimiento
            +Boolean consumido
        }
        class Cantidad {
            <<ValueObject>>
            +Decimal valor
            +String unidad
        }
        class NotaPrivada {
            <<Entity>>
            +String contenido
            +Date fechaCreacion
        }
    }
    Despensa "1" *-- "*" ItemDespensa
    ItemDespensa "1" *-- "1" Cantidad
    ItemDespensa "1" *-- "*" NotaPrivada

    ItemDespensa "*" --> "1" Producto : hace referencia a >

    
    class PerfilAppService {
        <<ApplicationService>>
    }
    class DespensaAppService {
        <<ApplicationService>>
    }
    class ProductoAppService {
        <<ApplicationService>>
    }
    class IUsuarioRepository {
        <<Repository>>
    }
    class IProductoRepository {
        <<Repository>>
    }
    class IDespensaRepository {
        <<Repository>>
    }
    class ProductoManager {
        <<DomainService>>
    }
```
Una cantidad o valor numérico de un ítem en la despensa no puede ser negativa ni menor a cero.

Solo el usuario propietario puede leer, modificar o eliminar los ítems y las notas privadas de su propia despensa.

Un producto interno no puede duplicarse; cada registro se identifica de manera única por su código de barras externo.

Las advertencias alimentarias solo se generan y comunican utilizando la información de ingredientes o alérgenos que esté disponible en el producto; si esos datos faltan, el resultado se marca como no verificable.

Un producto externo consultado solo se persiste de manera interna si el usuario decide agregarlo, evitando duplicaciones para un mismo código de barras.

Las métricas de las llamadas a la API externa registran duración y tipo, excluyendo por completo los datos sensibles de autenticación o el contenido completo de la respuesta de los logs.