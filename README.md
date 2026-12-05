# Bella Estilo · Sistema de Gestión y Reserva de Citas para una Peluquería

Proyecto Final · Curso Integrador I: Sistemas – Software · UTP

Aplicación web Java (Spring Boot + Thymeleaf + Spring Data JPA + Spring Security) para registrar clientes y estilistas, reservar, confirmar, reprogramar y cancelar citas, administrar el catálogo de servicios, enviar recordatorios automáticos y generar reportes.

> Todo el código está en la carpeta [`peluqueria-citas/`](peluqueria-citas/).

## Integrantes

| Nombre | Rol / etapa responsable |
|---|---|
| _completar_ | _completar_ |

## Stack

| Capa | Tecnología |
|---|---|
| Lenguaje / build | Java 24 (`pom.xml`) + Maven · Spring Boot 3.5.16 |
| Web | Spring MVC + Thymeleaf |
| Persistencia | Spring Data JPA · SQL Server (perfil `sqlserver`), MySQL (perfil `mysql`), H2 (perfil `demo`) |
| Seguridad | Spring Security, control de intentos de login, política de contraseñas, cabeceras defensivas |
| Pruebas | JUnit 5 + Mockito + Spring Boot Test, JaCoCo; Python + pytest + Playwright |
| Seguridad (análisis) | SpotBugs + FindSecBugs, OWASP Dependency-Check, OWASP ZAP |
| Monitoreo | Actuator + Micrometer + Prometheus + Grafana, logs JSON estructurados |
| Despliegue | Maven, Docker / Docker Compose, Nginx, servicio systemd |

## Arquitectura

```mermaid
flowchart LR
    U[Navegador] --> F[Filtros de seguridad<br/>LoginThrottleFilter · RequestIdFilter]
    F --> C[Controller<br/>Spring MVC]
    C --> V[Vista<br/>Thymeleaf]
    C --> S[Service<br/>@Transactional]
    S --> R[Repository / DAO<br/>Spring Data JPA]
    R --> DB[(SQL Server / MySQL / H2)]
    S --> N[NotificacionService]
    SCH[Schedulers<br/>Recordatorio · Mantenimiento] --> S
    C -. métricas .-> M[Actuator / Prometheus]
    M --> G[Grafana]
```

Paquetes principales en `src/main/java/pe/utp/peluqueria/`: `controller`, `service`, `repository`, `model`, `dto`, `config`, `seguridad`, `monitoreo`, `scheduler`, `exception`.

## Cómo ejecutar

Requisitos: JDK, Maven y (opcional) SQL Server. Copiar `.env.example` y definir las variables en el entorno; **no subir claves reales**.

```bash
cd peluqueria-citas

# Modo demo (H2 en memoria, sin base de datos externa)
mvn spring-boot:run

# Con SQL Server
#   SPRING_PROFILES_ACTIVE=sqlserver, DB_URL, DB_USER, DB_PASSWORD
#   Scripts de base de datos en database/SQLServer/
mvn spring-boot:run
```

Aplicación en <http://localhost:8080>. Guías detalladas en [`docs/guias/`](peluqueria-citas/docs/guias/).

## Mapa de la rúbrica → evidencias

| Criterio | Dónde está la evidencia |
|---|---|
| **Pruebas de software** | `src/test/java` (JUnit/Mockito/integración con H2), `tests_python/` (funcionales, E2E), [`docs/pruebas/Informe_Pruebas_Python.md`](peluqueria-citas/docs/pruebas/Informe_Pruebas_Python.md), [`docs/pruebas/Plan_de_Pruebas_S13.docx`](peluqueria-citas/docs/pruebas/Plan_de_Pruebas_S13.docx), cobertura JaCoCo (`mvn test` → `target/site/jacoco/index.html`), capturas y resúmenes en [`peluqueria-citas/evidencias/`](peluqueria-citas/evidencias/) |
| **Pruebas de seguridad** | `tests_python/test_04..07`, [`reportes_seguridad/matriz_hallazgos.md`](peluqueria-citas/reportes_seguridad/matriz_hallazgos.md), [`Reporte_Pruebas_Seguridad_S14.docx`](peluqueria-citas/reportes_seguridad/Reporte_Pruebas_Seguridad_S14.docx), [`docs/SEGURIDAD.md`](peluqueria-citas/docs/SEGURIDAD.md), `scripts/seguridad/` |
| **Despliegue** | [`docs/operacion/PLAN_DESPLIEGUE.md`](peluqueria-citas/docs/operacion/PLAN_DESPLIEGUE.md), `pom.xml`, `Dockerfile`, `deploy/` (compose, Nginx, systemd), `scripts/despliegue/` |
| **Monitoreo** | [`docs/operacion/PLAN_MONITOREO.md`](peluqueria-citas/docs/operacion/PLAN_MONITOREO.md), `monitoreo/` (Prometheus, alertas, Grafana), logs JSON con niveles y `requestId`, `/actuator/health` |
| **Mantenimiento** | [`docs/operacion/PLAN_MANTENIMIENTO.md`](peluqueria-citas/docs/operacion/PLAN_MANTENIMIENTO.md), `scripts/mantenimiento/` (backup, restauración, limpieza de logs, verificación de salud, `crontab.txt`) |
| **Construcción del producto final** | `src/main`, [`docs/DOCUMENTACION_TECNICA.md`](peluqueria-citas/docs/DOCUMENTACION_TECNICA.md), historial de commits de este repositorio |

## Versiones

El historial de versiones está en [`CHANGELOG.md`](CHANGELOG.md) y en los [tags del repositorio](https://github.com/leoqz2004/Peluqueria-citas/tags): `v1.0.0` (versión inicial), `v1.1.0` (pruebas y seguridad S14) y `v1.2.0` (entrega final).

## Documentación

- Técnica: [`docs/DOCUMENTACION_TECNICA.md`](peluqueria-citas/docs/DOCUMENTACION_TECNICA.md)
- Cambios del proyecto final: [`docs/CAMBIOS_PROYECTO_FINAL.md`](peluqueria-citas/docs/CAMBIOS_PROYECTO_FINAL.md)
- Javadoc: `mvn javadoc:javadoc` genera `target/reports/apidocs/`

## Referencias

_Completar con la bibliografía consultada._
