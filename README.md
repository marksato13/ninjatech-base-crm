# Tipo E · CRM de clientes y ventas

Repositorio **base** de NinjaTech. Se clona para arrancar un proyecto de cliente
de este tipo, en vez de empezar de cero.

**Finalidad:** Seguimiento comercial, embudos, automatizacion y comunicacion por varios canales.

---

## Cuando NO usar esto

Si lo que se necesita es controlar inventario, facturar y cuadrar caja, es tipo F. Un CRM optimiza CONVERSACIONES; un ERP protege NUMEROS.

El arbol de decision completo, para clasificar lo que pide un cliente en treinta
segundos:
https://github.com/marksato13/ninjatech-arquitectura/blob/main/02-ARQUITECTURAS/README.md

---

## Arquitectura

Orientada a eventos + colas de trabajo. Un lead cambia de etapa, se emite el evento, y en segundo plano se envia el correo, se notifica y se crea la tarea. El vendedor ya volvio a su pantalla.

| | |
|---|---|
| **Stack** | FastAPI (núcleo de Ninja Tech, decisión T-11 del 19 dic 2026). Colas sobre Redis con Celery, la que recomienda T-10; la librería de colas está aún por confirmar. WebSocket para el tablero. |
| **Base de datos** | PostgreSQL + Redis. |

Detalle completo del tipo E:
https://github.com/marksato13/ninjatech-arquitectura/blob/main/02-ARQUITECTURAS/

---

## Reglas de oro

- TODO lo que llame a una API externa va a una cola. Nunca bloqueando la pantalla del vendedor.
- Si el envio de WhatsApp se hace en la misma peticion, el dia que esa API tarde ocho segundos tu CRM tarda ocho segundos. Y las APIs externas siempre acaban tardando.
- Un vendedor usa esto cincuenta veces al dia. NO lleva animaciones: lo que se repite cien veces al dia tiene que ser instantaneo, no bonito.

---

## Extras propios de este tipo

| Extra | Por que |
|---|---|
| **Motor de notificaciones** | Un solo sitio que decide que se envia, por que canal y a quien. |
| **Colas de tareas** | Celery sobre Redis (por confirmar). Envios masivos y sincronizaciones sin congelar la pantalla. |
| **Integraciones y webhooks** | Cada una tras su adaptador (arquitectura hexagonal, Cockburn). |

---

## Estructura

Cada carpeta lleva su propio `LEEME.md` explicando que va dentro.

```
features/leads               Captacion, calificacion y asignacion.
features/pipelines           Embudos y etapas. Vista Kanban.
features/actividades         Linea de tiempo por contacto: llamadas, correos, reuniones.
features/contactos           Personas y empresas.
events/listeners             Que reacciona a que. El corazon de la automatizacion.
queues/workers               Lo que corre en segundo plano. Con reintentos de espera creciente: una API caida no puede perder un lead.
integrations/whatsapp        Tras adaptador. Cambiar de proveedor no debe tocar codigo de negocio.
integrations/correo          Tras adaptador.
integrations/webhooks        Entrada y salida hacia Make, n8n, telefonia, pasarelas.
services                     Capa de API aislada.
schemas                      Validacion compartida.
store                        Filtros activos del tablero, vista seleccionada.
componentes/ui               Alta densidad de informacion bien organizada: Kanban, linea de tiempo, paneles laterales que no pierden la lista.
utils                        Fechas, moneda, puntuacion de leads.

docs/                        Arquitectura, base de datos e instalacion
tests/                       Unitarias, integracion y extremo a extremo
.github/workflows/           CI
```

---

## Lo que lleva esto sin excepcion

Sea cual sea el tipo, aplican las capas base y la ingenieria transversal:

| | |
|---|---|
| Capas base | https://github.com/marksato13/ninjatech-arquitectura/blob/main/03-CAPAS-BASE.md |
| Ingenieria transversal | https://github.com/marksato13/ninjatech-arquitectura/blob/main/04-INGENIERIA-TRANSVERSAL.md |
| Estandares y sus fuentes | https://github.com/marksato13/ninjatech-arquitectura/blob/main/01-ESTANDARES.md |

Tres que se olvidan siempre y cuestan caro:

- **Estados vacio, cargando y error** en toda vista que muestre datos. Disenar
  solo el caso ideal lleno de datos produce una pantalla que se ve bien en
  captura y falla el primer dia real.
- **El dinero nunca en coma flotante.** DECIMAL exacto o centimos enteros.
- **Las fechas en UTC** en la base, convertidas a America/Lima solo al mostrar.

---

## Estado

**Base recien creada.** Estructura y documentacion, sin codigo todavia.

El sistema de diseno compartido (tokens y componentes) vive en la Forja:
https://github.com/marksato13/ninjatech-forja