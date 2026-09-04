### Arquitectura adoptada:
Monolito en capas basado en ABP Application (Layered). No se evaluaron ni se eligieron arquitecturas alternativas. 

### Despliegue y repositorio:
Contamos con un único backend desplegable, un único repositorio de código y un único pipeline de integración y despliegue continuo. No se utilizan microservicios ni módulos desplegables de manera independiente.

### Separación lógica de capas:
El sistema divide sus responsabilidades de forma lógica entre Presentación, Aplicación, Dominio e Infraestructura.

### Distribución de componentes:
Angular: Implementa la interfaz de usuario del cliente.

HttpApi/Host: Se encarga de exponer la API hacia el exterior.

Application: Coordina los casos de uso del sistema.

Domain: Contiene el modelo de negocio y sus reglas puras.

EntityFrameworkCore: Resuelve toda la persistencia y el acceso a datos.

### Ventaja principal:
Menor complejidad general para desarrollar, probar y desplegar de forma integrada durante toda la cursada.

### Riesgo principal:
El acoplamiento interno que puede generarse si no se respetan de manera estricta las responsabilidades de cada capa.

´´´ mermaid
graph TD
    Angular[Angular] -->|HTTP / REST| HttpApi[HttpApi/Host]
    HttpApi --> Application[Application]
    Application --> Domain[Domain]
    Application --> OFF[Open Food Facts]
    Application --> EF[EntityFrameworkCore]
    EF --> DB[Base de datos] ´´´