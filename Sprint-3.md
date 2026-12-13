# Sprint 3 - Cierre y Entrega

* **Proyecto:** FlorApp Móvil 2026
* **Equipo:** 1A Developers
* **Sprint:** 3 (Cierre)
* **Período:** 2/12/2026 al 13/12/2026
* **Integrantes:** Carlos Balbastro, Rubén Darío Bosque, Kiara Fernández, Eric Heredia

---

## Objetivo

Cerrar el proyecto **FlorApp Móvil** para la instancia de entrega y evaluación, consolidando el endurecimiento de seguridad en backend y app, el despliegue en `carlosb.pythonanywhere.com` (HTTPS), las mejoras funcionales y de accesibilidad, la documentación de testing con evidencias y la integración final estable en `main` con su `Release` y archivo `.apk`.

---

## Resumen de lo realizado

* **Alcance y trazabilidad:** se trabajó sobre el alcance definido del Sprint 3 (37 tareas distribuidas entre el equipo y 71 casos de prueba), vinculando tareas por área (**Backend `B`**, **App `A`**, **Testing `T`**, **Gestión `G`**) y verificando el estado de cada ítem con sus pruebas correspondientes.
* **Despliegue y persistencia:** backend desplegado en PythonAnywhere (`https://carlosb.pythonanywhere.com`) con `DEBUG=False`, HTTPS, `JWT_SECRET` propio, `DB_ENGINE` configurado (SQLite en servidor gratuito / MySQL en entorno local) y persistencia real en base de datos.
* **Pruebas automatizadas y accesibilidad:**
  * **Unitarias (JUnit):** ejecutadas y aprobadas (incluyendo `ContactoRepositoryTest` y validaciones/estados de contacto).
  * **Instrumentadas (Espresso):** ejecutadas en dispositivo físico `Samsung SM-A035M` con resultados aprobados en `ContactoFlujoTest` y `GaleriaFiltroTest`, registrándose el bloqueo del Keystore del dispositivo (`Error::Km(-30)` / `KeyMint::finish failed`) al intentar abrir `EncryptedSharedPreferences` en `LoginFlujoCriticoTest`.
  * **Accesibilidad:** auditoría con **Accessibility Scanner** sobre `IngresoActivity` (7 sugerencias detectadas, vinculadas a contraste de botones y tamaño táctil del enlace inferior).
* **Documentación y repositorios:** actualización de `README`, páginas de Wiki (`Testing` / `Ciberseguridad`), revisión de permisos de enlaces externos y preparación de la rama `main` con el `.apk`.

---

## Tareas y Responsables

| Integrante | Tareas y aportes principales |
| :--- | :--- |
| **Carlos Balbastro** | • **Backend y Ciberseguridad:** hasheo de contraseñas al crear usuarios (`B1`), restricción de endpoints de administración al rol Administrador (`B2`), obtención del dueño de la ficha desde el token (`B3`), límite de intentos de login con respuesta `429` (`B7`), clave `JWT_SECRET` separada y refresh tokens (`B8`), y despliegue/mantenimiento en `carlosb.pythonanywhere.com` (`B11`).<br>• **App Móvil:** aviso ante respuesta `403` por permisos (`A6`), contraste de tarjeta de ficha (`A11`) y mostrar/ocultar contraseña en Login (`A12`).<br>• **Gestión y Testing:** plan de seguridad y documentación en Wiki, ejecución de pruebas cruzadas y cierre en `main` / `Release` con `.apk`. |
| **Rubén Darío Bosque** | • **Backend y Ciberseguridad:** corrección del endpoint de imágenes (`B4`), logs de seguridad con fecha, IP y UTF-8 (`B5`), registro de accesos denegados en `security.log` (`B6`), limpieza de código/endpoints débiles (`B9`) y subida de imágenes con validación de tamaño y formato con Pillow (`B12`).<br>• **App Móvil:** preselección de rol al editar usuario (`A8`).<br>• **Testing:** tests automáticos del backend de roles/permisos/seguridad (`B10`), colección Postman con casos negativos (`401`, `403`, `429`) y ejecución con Newman (`T2`), más pruebas cruzadas. |
| **Kiara Fernández** | • **App Móvil:** validador y repositorio de contacto con validación de email (`A3`), accesibilidad de imágenes y navegación (`A5`), validaciones en edición de perfil (`A9`), manejo de `429` en Login y altura mínima táctil de `Spinner`.<br>• **Backend:** serializer de login basado en `TokenObtainPairSerializer` y lista negra de tokens (`token_blacklist`).<br>• **Testing y Gestión:** tests de valores límite (`T1`), pruebas de Espresso (`T3`), gestión de Issues/retest/regresión (`T4`), plan/casos de prueba, matriz e informe de accesibilidad (`T5`), y tablero/enlaces (`G4`). |
| **Eric Heredia** | • **App Móvil y Backend:** logging de red seguro sin token en debug (`A1`), edición de fichas preservando imágenes (`A2`), manejo de `401` con cierre de sesión y aviso (`A4`), conservación de filtro y categoría al editar (`A7`), contraste de `Spinner` en modo oscuro (`A10`), subida de imágenes desde galería con compresión (`A13`), giro de tarjeta (`A14`), carrusel de fotos (`A15`) e identidad/ícono de la app.<br>• **Gestión y Testing:** limpieza de archivos (`G1`), actualización de documentación (`G3`) y ejecución de pruebas cruzadas y de humo. |

---

## Acuerdos y Criterios de Cierre

* **Rama `main` estable:** la rama `main` contiene la versión final entregada para revisión, sin depender de ramas `develop` o `feature/` ni de modificaciones posteriores al cierre.
* **Commits y trazabilidad:** commits identificados con su contexto/Issue y pruebas ejecutadas con registro de resultado y evidencia.
* **Seguridad de credenciales:** ningún secreto, token ni contraseña sensible publicado en repositorios, Wiki, planillas ni capturas (uso de variables de entorno / `.env`).
* **Accesibilidad de enlaces:** toda documentación o recurso externo enlazado desde el repositorio o la Wiki debe contar con permisos de lectura habilitados para los docentes evaluadores.

---

## Problemas y Riesgos Registrados

* **Bloqueo de Keystore en dispositivo de prueba:** en el `Samsung SM-A035M`, `EncryptedSharedPreferences` presentó fallos de KeyMint/Keystore (`Error::Km(-30)`), afectando ejecuciones de flujos que abren sesión/preferencias cifradas en el equipo físico; se documentó con evidencia de Logcat y se respaldó el resto de la suite.
* **Dependencias entre backend y app:** las tareas vinculadas a imágenes y seguridad requirieron coordinación entre endpoints y vistas/tests antes de consolidar la versión final.
* **Integración y pruebas:** los ajustes de autenticación, límites de intentos y configuración del servidor se validaron mediante pruebas y retest para evitar regresiones.
* **Limitaciones del entorno de hosting:** uso de SQLite en el despliegue gratuito de PythonAnywhere (frente a MySQL en desarrollo local) y consideración de cabeceras de proxy para el registro de IP.

---

## Estado Final de Entrega

* **Código y tests:** cambios integrados en `main` con evidencias de pruebas unitarias, instrumentadas y de accesibilidad.
* **Release y APK:** `Release` publicada en el repositorio con el archivo `.apk` correspondiente.
* **Documentación y envío:** `README`, Wiki y enlaces verificados y enviados a los docentes del módulo (`mario.gonzalez@ispc.edu.ar`, `maria.santangelo@ispc.edu.ar`, `viviana.guillen@ispc.edu.ar`) para la revisión y posterior defensa individual[cite: 13, 14].