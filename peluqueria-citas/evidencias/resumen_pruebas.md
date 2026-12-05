# Resumen de ejecucion de pruebas Python

Generado: 2026-12-05 06:24

**Total:** 217 | **OK:** 208 | **Fallos:** 0 | **Omitidas:** 8 | **Observaciones (xfail):** 1

| Archivo | Tipo | Alcance | OK | Fallos | Omitidas | Obs. |
|---|---|---|---|---|---|---|
| `test_01_funcional_publico` | Funcional | Zona publica, registro y login | 16 | 0 | 0 | 0 |
| `test_02_funcional_cliente` | Funcional | Catalogo, reserva, cruces, cancelacion, preferencias | 16 | 0 | 0 | 0 |
| `test_03_funcional_admin_estilista` | Funcional | Panel, servicios, clientes, reportes, agenda | 14 | 0 | 1 | 0 |
| `test_04_seguridad_acceso` | Seguridad A01 / CSRF | Control de acceso por rol, IDOR, CSRF | 56 | 0 | 6 | 0 |
| `test_05_seguridad_entradas` | Seguridad A05 | SQL injection, XSS, validacion, open redirect | 56 | 0 | 0 | 0 |
| `test_06_seguridad_configuracion` | Seguridad A02 / A10 | Cabeceras, cookies, errores, archivos sensibles | 36 | 0 | 1 | 0 |
| `test_07_seguridad_autenticacion` | Seguridad A07 | Mensajes genericos, bloqueo por intentos | 5 | 0 | 0 | 1 |
| `test_08_e2e_navegador` | E2E (Playwright) | Interfaz, filtros, asistente de reserva, CSP | 9 | 0 | 0 | 0 |

## Observaciones conocidas (xfail)

| Archivo | Prueba | Motivo |
|---|---|---|
| `test_07_seguridad_autenticacion` | `test_obs02_registro_no_revela_si_un_correo_existe` | OBS-02 (bajo, aceptado): el registro revela si un correo ya existe (enumeracion). Mitigar con verificacion por correo o mensaje neutro. |
