# Pedidos360 · notifications-ms

Microservicio de **notificaciones por correo**. Envía correos reales por **Gmail SMTP**.

- **Puerto:** 8084
- **Stack:** Java 21 · Spring Boot 4.1.1 · Maven · JavaMailSender · RabbitMQ

## Funciones

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/api/notificaciones/enviar` | Autenticado | Envía un correo de prueba (útil desde Postman) |

### Mensajería
- **Consume:** cola `notificaciones.enviar-correo` (routing key `pedido.creado`, exchange `pedidos.eventos`).
- Envía un correo HTML de **confirmación de pedido** al email del usuario que viene en el evento.

## Variables de entorno

| Variable | Descripción |
|---|---|
| `SERVER_PORT` | Por defecto 8084 |
| `GMAIL_USERNAME` | Cuenta Gmail remitente |
| `GMAIL_APP_PASSWORD` | **Contraseña de aplicación** de Google (no la contraseña de la cuenta) |
| `AZURE_CLIENT_ID` · `AZURE_API_AUDIENCE` | Validación de tokens |
| `RABBITMQ_*` | Conexión a RabbitMQ |
| `FRONTEND_URL` | Origen permitido por CORS |

> Para generar la contraseña de aplicación: cuenta Google → Seguridad → Verificación en 2 pasos → Contraseñas de aplicaciones. Nunca la subas al repositorio.

## Ejecución

```bash
./mvnw spring-boot:run

docker build -t pedidos360-notifications-ms .
docker rm -f notifications-ms
docker run -d --name notifications-ms --restart unless-stopped -p 8084:8084 \
  --env-file notifications.env pedidos360-notifications-ms
```

## Dependencias
RabbitMQ · Gmail SMTP.