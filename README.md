# eureka-server
# Servidor de Descubrimiento (eureka-server)

Módulo independiente de la infraestructura encargado de la localización, monitorización y registro dinámico de todos los componentes de la arquitectura.

## Funcionalidades Mínimas Implementadas
*   **Servidor de Descubrimiento Activo:** Habilitado mediante la anotación `@EnableEurekaServer` en la clase de arranque principal.
*   **Aislamiento de Registro:** Propiedades configuradas específicamente para evitar que el propio servidor de descubrimiento se registre de manera redundante a sí mismo.
*   **Mapeo Automático del Ecosistema:** Registro y resolución automática de direcciones para todos los microservicios integrados: `shipment-service`, `courier-service`, `security-service` y `api-gateway`.

## Configuración Principal (`application.yml`)
```yaml
server:
  port: 8761

spring:
  application:
    name: eureka-server

eureka:
  instance:
    hostname: localhost
  client:
    register-with-eureka: false
    fetch-registry: false
    service-url:
      defaultZone: http://instance.hostname:{server.port}/eureka/
```

## Requisitos de Ejecución
1. Este componente debe inicializarse obligatoriamente **en primer lugar**.
2. Una vez levantado, la interfaz gráfica de administración estará disponible en: `http://localhost:8761`.
