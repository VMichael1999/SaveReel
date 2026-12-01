# Lista de verificación para publicar SaveReel

> Borrador del 21 de octubre de 2026. Marca `[x]` lo que ya está hecho según el repo y `[ ]` lo
> pendiente. Las reglas de las tiendas cambian: lo que dice «verifica» hay que confirmarlo en
> App Store Connect y Play Console el día que publiques.

## 0. El riesgo que decide todo: descargar contenido de terceros

SaveReel guarda videos de TikTok e Instagram. Es el punto con más probabilidad de rechazo y
conviene mirarlo **antes** de gastar en cuentas o cuidar detalles menores.

- **Apple.** La regla 5.2.3 de las Pautas de revisión dice que una app no debe incluir la
  capacidad de guardar, convertir o descargar contenido de fuentes de terceros sin autorización
  explícita de ellas. Apps de este tipo se han rechazado con frecuencia. Lee la regla vigente.
- **Google Play.** La política de propiedad intelectual y las de comportamiento engañoso
  también aplican; apps que facilitan descargar contenido de plataformas que no lo permiten se
  han retirado. Lee las políticas vigentes.
- **TikTok e Instagram** tampoco autorizan descargar con un servicio no oficial, y SaveReel usa
  uno de terceros (tikwm.com) y una página de inserción sin API pública.

No hay forma de garantizar la aprobación. Lo que sí puedes decidir con tiempo:

- [ ] Decidir si publicas igual, probando suerte en una tienda primero (lo habitual es que
      Google Play sea menos estricta que App Store, pero no está asegurado).
- [ ] Decidir si limitas el producto a contenido propio o con permiso (por ejemplo, el texto de
      la ficha y las notas para el revisor deben dejar claro que el usuario descarga solo lo que
      tiene permiso de guardar).
- [ ] Hablar con un abogado de propiedad intelectual antes de publicar, no después.
- [ ] Tener un plan si la app se rechaza o se retira (otro canal de distribución, o publicar
      solo donde sea aceptada).

## 1. Cuentas y costos

- [ ] **Apple Developer Program**, cuenta de pago (unos 99 USD al año). Sin ella no se puede
      publicar ni usar TestFlight. Hoy se firma con un equipo personal de desarrollo.
- [ ] **Google Play Console**, pago único (unos 25 USD). Si la cuenta es personal y nueva, verifica
      si exige una **prueba cerrada con varios testers durante varias semanas** antes de pasar a
      producción: fue un requisito para cuentas nuevas desde 2023.
- [ ] Decidir si la publicas como persona o como empresa (cambia el nombre que ve el público y,
      en Apple, pide número D-U-N-S para una organización).
- [ ] Datos de pago y, si cobras algo en el futuro, datos fiscales.

## 2. Nombre e identidad

- [ ] **Nombre «SaveReel».** Comprobar que no esté tomado en App Store y Google Play, que no
      choque con una marca registrada (Perú: consulta en INDECOPI) y que no sugiera afiliación
      con TikTok o Instagram. El nombre ya está puesto en la app.
- [ ] **Identificador definitivo.** Hoy es `com.michaeldevtool.savetic` (paquete de Android y
      bundle de iOS) y la extensión de Compartir es `com.michaeldevtool.savetic.ShareExtension`.
      Una vez publicado **no se puede cambiar**. Si quieres uno acorde a SaveReel, hay que
      cambiarlo en iOS (Xcode), Android (`build.gradle.kts` y el manifiesto) y en los pares de
      claves que dependan de él.
- [ ] Esquema de enlace `savetic://` (para compartir desde iOS): es interno, pero conserva el
      nombre antiguo; decide si lo renombras antes de publicar.
- [ ] Sitio web o página de contacto y correo de soporte (las dos tiendas piden un contacto).

## 3. Privacidad

- [ ] Completar y revisar `docs/politica-de-privacidad.md` (campos entre corchetes y revisión
      legal).
- [ ] **Publicar el texto en una URL pública** (por ejemplo GitHub Pages): las dos tiendas piden
      una dirección web, no un archivo.
- [ ] **App Store: «etiquetas de privacidad».** Decidir cómo declarar que el enlace del video se
      envía a un servicio de terceros; la app no tiene cuentas, analítica ni anuncios.
- [ ] **Google Play: formulario «Seguridad de los datos».** Misma decisión; se declara lo que la
      app recopila y comparte, con terceros incluidos.
- [ ] **iOS: manifiesto de privacidad (`PrivacyInfo.xcprivacy`).** Hoy **no existe en el
      proyecto**. Apple lo pide a las apps que usan ciertas APIs del sistema (por ejemplo,
      fechas de archivos o preferencias) y a los SDK de terceros; verifica qué requiere tu app y
      qué incluyen ya los plugins.
- [ ] **iOS: cifrado.** Falta la clave `ITSAppUsesNonExemptEncryption` en `Info.plist`. La app solo
      usa HTTPS del sistema, así que normalmente es `false`; sin la clave, App Store Connect
      pregunta en cada subida.
- [ ] Permisos con texto claro: ya están los de la galería (`NSPhotoLibrary…UsageDescription`), en
      español. Falta traducirlos al inglés con `InfoPlist.strings` si quieres que se vean en el
      idioma del usuario.

## 4. Clasificación de edad y contenido

- [ ] Contestar el cuestionario de edad de cada tienda. La app no genera contenido ni tiene
      chat, pero puede guardar videos que contengan cualquier cosa; piensa cómo lo declaras.
- [ ] Declarar que **no** tiene anuncios, compras dentro de la app ni cuentas (hoy es cierto).
- [ ] Categoría: por ejemplo «Utilidades» o «Foto y video»; evita las que inviten a leer la app
      como una herramienta para saltarse una plataforma.

## 5. Ficha de la tienda

- [ ] Descripción corta y larga, en **español e inglés** (la app ya está en los dos idiomas).
- [ ] Palabras clave (App Store) y etiquetas (Google Play), sin usar las marcas TikTok e
      Instagram como reclamo; dejar claro que no hay afiliación (ya aparece en Ajustes).
- [ ] **Capturas.** Hay ocho en `docs/capturas` (inicio, primer uso, vista previa de TikTok e
      Instagram, descargando, aviso de éxito, biblioteca y ajustes). Verifica los tamaños
      exigidos hoy: iPhone de 6,9″ y de 6,5″, **iPad de 13″ si la app lo admite** (el proyecto
      declara iPhone y iPad), y en Android al menos dos capturas de teléfono.
- [ ] Capturas del **iPhone Duo**: averigua si App Store Connect ya las pide o las admite.
- [ ] Icono: ya hay uno en `assets/icon`. Google Play pide el de 512 × 512 y un **gráfico de
      funciones de 1024 × 500**; Apple, el de 1024 × 1024 sin transparencia.
- [ ] Vídeo de presentación (opcional).
- [ ] Texto «Novedades de esta versión».
- [ ] País de distribución y precio (gratis).

## 6. Pendiente técnico de iOS

- [ ] Firmar con el equipo de pago y crear el certificado de distribución y los perfiles de
      aprovisionamiento, también para la extensión de Compartir.
- [ ] Subir la versión: hoy es `1.0.0+1` en `pubspec.yaml`. Cada subida necesita un número de
      compilación nuevo.
- [ ] Generar el archivo con `flutter build ipa` y subirlo a TestFlight.
- [ ] Mínimo **iOS 16**; decidir si se quiere bajar (el cambio a `fc_native_video_thumbnail` lo
      subió de 15 a 16).
- [ ] Frases de Siri y de Atajos solo en español (limitación conocida).
- [ ] Probar la extensión de Compartir y el atajo «Guardar enlace copiado» en un iPhone real.

## 7. Pendiente técnico de Android

- [ ] **La firma de lanzamiento usa la clave de depuración** (el `build.gradle.kts` lo dice con un
      `TODO`). Hay que crear una clave propia, guardarla y su contraseña fuera del repo y
      configurar `key.properties`. Perder esa clave puede impedir actualizar la app.
- [ ] Activar **Play App Signing** y subir un **Android App Bundle** (`flutter build appbundle`),
      no un APK.
- [ ] Revisar el nivel de API de destino exigido hoy (la app usa el de Flutter 3.47.5).
- [ ] **Declaración del servicio en primer plano.** Play Console pide justificar el permiso
      `FOREGROUND_SERVICE_DATA_SYNC` (la app lo usa para descargas en segundo plano) y explicar
      qué ve el usuario.
- [ ] Permiso de notificaciones (Android 13+): la app lo pide en `MainActivity.kt`; comprobar cuándo aparece y que el
      usuario entienda para qué.
- [ ] Reducir y ofuscar el código (`minify`) y guardar los archivos de símbolos.
- [ ] Probar en varios tamaños y versiones; al menos un teléfono real con datos móviles (la
      detección de red usa código nativo y **no se ha probado** con datos móviles).

## 8. Pruebas antes de enviar

- [x] Pruebas automáticas: 366 en verde, sin avisos del analizador.
- [ ] Descarga real de TikTok e Instagram en un teléfono (el formato de carruseles y
      slideshows de Instagram está **supuesto y sin verificar** con publicaciones reales).
- [ ] Descargas en segundo plano en iOS real (hoy solo probadas en simulador).
- [ ] Siri y Atajos en iOS real.
- [ ] iPhone Duo abierto en el simulador (el diseño está probado por tamaño, no a mano).
- [ ] Tema claro revisado en todas las pantallas.
- [ ] Accesibilidad: VoiceOver y TalkBack, tamaños de letra grandes, movimiento reducido.
- [ ] Qué pasa si el servicio de terceros cae o cambia (mensajes de error ya existen; comprobar
      que son claros).

## 9. Revisión y publicación

- [ ] **Notas para el revisor de Apple**: explicar qué hace la app, que no hay cuenta (no hace falta
      usuario de prueba), cómo probar (pegar un enlace público de un video propio) y que el
      usuario es quien decide qué guarda.
- [ ] Enlace de ejemplo que funcione el día de la revisión.
- [ ] Lanzamiento escalonado o manual, para controlar cuándo sale.
- [ ] Prueba en TestFlight con unas cuantas personas antes del envío.
- [ ] Un canal para recibir reseñas y reportes (correo de soporte).

## 10. Después de publicar

- [ ] **Rotar las claves antiguas de RapidAPI** que quedaron expuestas, aunque la app ya no las
      necesite por omisión.
- [ ] Revisar el contador de fallos de las tiendas (sin SDK propio de analítica) y las reseñas.
- [ ] Un plan para cuando los servicios de terceros cambien o dejen de funcionar: la dependencia
      de tikwm.com y de la inserción de Instagram es el riesgo técnico mayor. El servidor
      propio sigue pendiente en el README.
- [ ] Actualizar la política de privacidad si cambia lo que hace la app.
