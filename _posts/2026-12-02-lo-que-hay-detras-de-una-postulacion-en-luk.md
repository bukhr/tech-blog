---
layout: post
title: "Lo que hay detrás de una postulación en Luk"
subtitle: "Cómo usamos puertos, adaptadores y contratos de datos para integrar distintos sistemas de selección y mantener una experiencia común para quien postula."
author: tfernandez | jgranados
tags:
- ruby
- rails
- arquitectura
- integraciones
- luk
date: 2026-12-02 12:00 -0300
image: "/assets/images/2026-12-02-lo-que-hay-detras-de-una-postulacion-en-luk/background.png"
background: "/assets/images/2026-12-02-lo-que-hay-detras-de-una-postulacion-en-luk/background.png"
images_path: "/assets/images/2026-12-02-lo-que-hay-detras-de-una-postulacion-en-luk"
---

Luk es el portal de empleos desarrollado por Buk. Reúne vacantes de empresas que publican desde sus sistemas de selección y de otras que crean sus ofertas directamente en el portal. Para quien busca trabajo, esas oportunidades forman parte de un mismo catálogo.

Las empresas publican sus ofertas de trabajo de distintas maneras. Algunas empresas usan un sistema de seguimiento de postulantes, o ATS (*Applicant Tracking System*), como Buk, Teamtailor o Evaluar. Cada sistema tiene sus propias estructuras y reglas para publicar ofertas y recibir postulaciones.

Esas diferencias se vuelven concretas al mostrar un formulario. Una empresa define sus preguntas en Buk y otra en Teamtailor: ambas publican en Luk, pero sus preguntas, validaciones y consentimientos llegan en formatos distintos. Además, no todas las integraciones permiten completar la postulación dentro del portal; en Evaluar, la persona continúa en el sitio del proveedor.

El desafío técnico es incorporar esas diferencias sin repartir lógica específica de cada proveedor por el buscador y los formularios. Para las integraciones externas, concentramos la traducción de formatos en adaptadores y definimos contratos con los que puede trabajar el código compartido. En este artículo contamos cómo usamos esos límites para reunir las ofertas, presentar preguntas y gestionar el envío de postulaciones.

## El puerto define cómo se comunica el adaptador

Usamos puertos y adaptadores como base de la arquitectura de integraciones. El puerto define las operaciones que necesita Luk y los datos que intercambian el adaptador y el núcleo. El adaptador implementa esas operaciones y traduce las particularidades del proveedor. El núcleo usa el contrato para validar y guardar la información y coordinar el flujo.

En Ruby, esta relación se apoya en *duck typing*. Un servicio puede trabajar con cualquier objeto que responda a los métodos esperados. Para recuperar un formulario, nuestro puerto declara `fetch_application_form`, `application_form_available?` y `application_form_error`. Cada adaptador que implemente este puerto debe responder a esos métodos.

El núcleo recibe una instancia de ese adaptador y le pide el formulario. El siguiente fragmento muestra el punto de contacto entre ambos, extraído del servicio que recupera las preguntas.

```ruby
form = adapter.fetch_application_form
return unavailable unless adapter.application_form_available? && form

Result.new(
  status: :available,
  fields: form.fields,
  consents: form.consents
)
```

El puerto también define los DTO (*Data Transfer Objects*, objetos de transferencia de datos). Son las estructuras que cruzan esa frontera. Por ejemplo, `ApplicationFormData` contiene campos y consentimientos, mientras que `JobOfferData` representa los atributos de una vacante. El puerto establece el contrato y los DTO describen los datos que ese contrato intercambia.

El siguiente diagrama muestra cómo los adaptadores traducen datos del proveedor a esos DTO y cómo los consume Luk. Los ejemplos omiten otros atributos, validaciones y manejo de errores para concentrarse en el intercambio de datos.

![Los adaptadores de Teamtailor y Evaluar producen JobOfferData para guardar ofertas. El adaptador de formularios de Teamtailor produce ApplicationFormData para presentar preguntas en Luk.]({{page.images_path}}/contratos-dto.png)

Esta es una aplicación pragmática de la arquitectura hexagonal en Rails. Decidimos mantener la persistencia y los modelos ActiveRecord dentro del núcleo. En una implementación que aísla también la base de datos, harían falta puertos y adaptadores para acceder a ella. Nuestra decisión aprovecha las validaciones y transacciones de Rails y mantiene el núcleo acoplado a ActiveRecord.

El ATS de Buk conserva su flujo previo de sincronización y envío. Las empresas que publican directamente usan el flujo nativo del portal. La capa de puertos y adaptadores se desarrolló para incorporar otras integraciones externas y compartir las operaciones que encajan en sus contratos.

## Distintas fuentes, un solo catálogo

El ATS de Buk avisa de los cambios mediante eventos de RabbitMQ. Luk recibe el evento y consulta el detalle de la vacante para actualizar su copia. Teamtailor envía *webhooks* (notificaciones HTTP). Evaluar aporta un feed XML que Luk consulta periódicamente. Los adaptadores de estos proveedores externos convierten los datos recibidos a las estructuras que consume la capa de ingesta.

Al final de ese recorrido, las vacantes se representan como `JobOffer`. Eso permite indexarlas en Algolia y aplicar los mismos filtros al catálogo, cualquiera sea el origen de cada oferta. El buscador aplica las reglas de Luk sobre esa representación común de las ofertas.

![Los flujos de Buk, Teamtailor, Evaluar y publicación directa convergen en el catálogo de Luk, que se indexa en Algolia y alimenta el buscador.]({{page.images_path}}/publicacion.png)

Cada origen conserva su mecanismo de entrada. Compartir el catálogo no implica que todas las integraciones usen el mismo adaptador ni que reciban postulaciones de la misma manera.

Mantener ese catálogo actualizado también exige interpretar el ciclo de publicación. En Teamtailor distinguimos el empleo de la promoción que lo publica en Luk. Si llega tarde una notificación para retirar una promoción anterior, comprobamos su identificador antes de cerrar el aviso. Así protegemos una publicación más reciente del mismo empleo.

## Postular sin salir de Luk

Las diferencias entre proveedores también llegan a la interfaz. La empresa que crea su vacante en Luk configura su formulario en el portal. Para las ofertas externas con postulación directa, obtenemos las preguntas del ATS y las presentamos con componentes de Luk. La traducción de datos permite que la interfaz trabaje con tipos de campo y reglas que ya conoce.

En el flujo de Teamtailor, el adaptador obtiene los datos del formulario y devuelve ApplicationFormData. Un presenter, encargado de estructurar los datos de presentación, los prepara para el componente AtsApplicationFormComponent. Este componente compartido dibuja las preguntas a partir de sus tipos y propiedades. La consulta a la API y la interpretación de su respuesta quedan en el adaptador.

Por ejemplo, una pregunta de sí o no se muestra con botones de opción, o *radio buttons*. Teamtailor puede describirla en sus datos como un campo `select` con valores `true` y `false`. El adaptador reconoce esa combinación y entrega un campo booleano. El presenter y el componente usan ese tipo para mostrar las opciones y aplicar las reglas de la pregunta.

El mismo contrato conserva qué campos son obligatorios y qué preguntas dependen de respuestas anteriores. Si una pregunta solo se habilita cuando otra tiene cierto valor, esos datos llegan a la presentación compartida. Los componentes pueden controlar su visibilidad y mostrar los errores sin conocer la estructura original del proveedor.

Cada integración también determina dónde se completa la postulación. En Evaluar, la persona continúa en el sitio del proveedor y Luk registra la redirección. En Teamtailor, esa salida sirve como respaldo si el formulario no está disponible, ya sea por un error al consultarlo o porque contiene una pregunta obligatoria que todavía no podemos representar.

## Caché para consultar y snapshot para conservar lo enviado

Consultar un ATS tiene un costo de latencia y disponibilidad. Guardamos temporalmente en caché la estructura del formulario, con sus preguntas y reglas, para reutilizarla. En Teamtailor, esa información se guarda bajo una clave que incluye la versión de la publicación.

Si la oferta se actualiza mientras Luk espera el formulario, la respuesta queda guardada bajo la versión anterior. Las siguientes visitas usan la clave de la nueva versión y vuelven a consultar el formulario. Así, una respuesta que llegó tarde no se reutiliza para la publicación actual.

Cuando la persona presiona **Postular** en un formulario externo dentro de Luk, guardamos un snapshot, una copia del formulario y de las respuestas enviadas. Incluye identificadores, etiquetas, tipos, opciones, condiciones, referencias a los archivos y los consentimientos presentados y aceptados. Esa información conserva el contexto con el que se hizo la postulación aunque luego cambie el formulario del ATS.

El snapshot permite investigar qué se envió cuando ocurre un error. También permite reintentar el envío con los datos guardados y recuperar respuestas para volver al formulario cuando se requieren correcciones. La caché facilita la consulta de las preguntas actuales. El snapshot conserva una postulación concreta y el contexto de sus respuestas.

Validamos tanto la estructura común del snapshot como los metadatos de cada integración. Un validador compartido revisa las preguntas, respuestas y referencias a archivos. Después, un registro de validadores selecciona las comprobaciones del proveedor. Para el ATS de Buk verificamos metadatos de versión del formulario y sus preguntas. Para Teamtailor verificamos la integración y los consentimientos, incluidos los obligatorios.

## Confirmar la entrega después de guardar

La postulación externa queda pendiente mientras un trabajo en segundo plano la envía al ATS. A partir del resultado, Luk la marca como sincronizada o registra el motivo del fallo. Esa separación permite conservar los datos de la persona mientras resolvemos problemas de comunicación.

Si Teamtailor recibe la postulación y la confirmación se pierde, el trabajo puede reintentar desde el snapshot. Teamtailor puede responder con un HTTP 409 que, en este flujo, significa que la persona ya postuló. El adaptador traduce esa respuesta a un resultado exitoso. El núcleo puede confirmar la entrega usando el mismo resultado que recibe cuando el primer envío tiene éxito.

Cuando el adaptador identifica un fallo transitorio, el trabajo realiza hasta tres intentos en total con esperas crecientes. Si se agotan, guarda el fallo y permite volver a intentar. Una respuesta que indica que la vacante dejó de aceptar postulaciones sigue otra ruta, con su motivo y notificación correspondientes. Esta clasificación conecta el resultado técnico con lo que podemos comunicar al postulante.

Ese resultado también se refleja en el historial de postulaciones. Desde allí, la persona puede revisar las respuestas que envió y, cuando el tipo de fallo lo permite, volver a intentar. Si necesita corregir una respuesta, Luk recupera los datos guardados en el snapshot para reabrir el formulario con los errores correspondientes.

Integrar distintos ATS nos obligó a definir qué necesita Luk de cada uno y qué capacidades puede compartir. Evaluar amplió las formas de recibir ofertas. Teamtailor exigió traducir formularios y resultados de envío. Los contratos permiten incorporar esas diferencias de forma explícita, y una capacidad que todavía no encaje requiere revisar el contrato antes de extender el flujo.

Si estás buscando tu próximo desafío, [revisa las ofertas de Buk en Luk](https://www.takealuk.com/empleos-buk).
