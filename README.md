# Orquestador de microservicios hospitalarios

Servicio REST en **Python + Flask** que integra dos microservicios independientes (**citas** y **laboratorio**) en una sola respuesta, con manejo explícito de tiempos de espera y errores.

Es parte de una práctica de integración de sistemas en la que cada área del hospital vive en su propio microservicio. El orquestador consulta los servicios por HTTP y traduce cualquier fallo en una respuesta clara para quien lo consume.

## Cómo funciona

```
Cliente ──► GET /atencion/<id> ──► Orquestador
                                      ├──► Microservicio de citas        GET /citas/<id>
                                      └──► Microservicio de laboratorio  GET /ordenes/<id>
                                      ◄── respuesta combinada (JSON)
```

1. Valida que el ID sea positivo (si no, responde `400`).
2. Consulta el microservicio de **citas**.
3. Si la consulta fue exitosa, consulta el microservicio de **laboratorio**.
4. Devuelve ambos resultados en un único JSON con `estado: CONSULTA_COMPLETADA`.

## Manejo de errores

Cada falla se traduce en un código HTTP y un mensaje que indica qué servicio falló:

| Situación | Código | Mensaje |
|---|---|---|
| URL del microservicio no configurada | `503` | URL del microservicio no configurada |
| El microservicio no responde a tiempo | `504` | Tiempo de espera agotado |
| No se pudo conectar | `502` | No se pudo conectar al microservicio |
| El registro no existe | `404` | Registro no encontrado |
| El microservicio responde con error | `502` | El microservicio devolvió HTTP *n* |
| La respuesta no es JSON válido | `502` | El microservicio no devolvió JSON válido |

Ejemplo de error:

```json
{ "estado": "ERROR", "servicio": "laboratorio", "mensaje": "Tiempo de espera agotado" }
```

## Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/` | Información del servicio |
| `GET` | `/atencion/<id>` | Consulta combinada de cita y orden de laboratorio |

## Configuración

| Variable | Descripción | Por defecto |
|---|---|---|
| `CITAS_URL` | URL base del microservicio de citas | — |
| `LABORATORIO_URL` | URL base del microservicio de laboratorio | — |
| `HTTP_TIMEOUT` | Tiempo máximo de espera por consulta (segundos) | `20` |
| `PORT` | Puerto del servidor | `5000` |

## Ejecutar en local

```bash
pip install -r requirements.txt
export CITAS_URL=http://localhost:5001
export LABORATORIO_URL=http://localhost:5002
python app.py
```

En producción se ejecuta con Gunicorn:

```bash
gunicorn app:app --bind 0.0.0.0:$PORT
```

## Microservicios del sistema

- [Citas](https://github.com/DanielDiaz2805/MIGRUPO-hospital-citas)
- [Laboratorio](https://github.com/DanielDiaz2805/MIGRUPO-hospital-laboratorio)
- [Pacientes](https://github.com/DanielDiaz2805/MIGRUPO-hospital-pacientes)
- [Facturación](https://github.com/DanielDiaz2805/MIGRUPO-hospital-facturacion)
- [Farmacia](https://github.com/DanielDiaz2805/MIGRUPO-hospital-farmacia)
- [Notificaciones](https://github.com/DanielDiaz2805/MIGRUPO-hospital-notificaciones)

Proyecto relacionado: [middleware hospitalario con JWT](https://github.com/DanielDiaz2805/middleware-hospitalario).

## Stack

Python · Flask · Requests · Gunicorn · REST

---

Desarrollado por [Daniel Díaz Montiel](https://danieldiaz2805.github.io) · [LinkedIn](https://www.linkedin.com/in/danieldiazmontiel)
