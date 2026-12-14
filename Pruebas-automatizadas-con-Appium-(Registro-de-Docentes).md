## Documentación: Test de Automatización — Registro de Docentes

### Resumen del Caso de Prueba
* **Módulo:** Autenticación / Registro de Docentes (UI)
* **Título:** Automatización del flujo de registro de cuenta docente
* **Herramienta:** Appium con Java
* **Responsable:** Carlos Eduardo Balbastro
* **Evidencias asociadas:** `appium-start-server`, `appium-register-test`, `appium-register-test-2`

### Detalle del Flujo Probado
1. **Inicio de Sesión / Acceso:** Se inicia el servidor de Appium y la aplicación `FlorApp` desde la pantalla principal, accediendo al flujo de registro de docente.
2. **Carga de datos:** Se completan los campos requeridos del formulario de registro (datos de identificación, correo y contraseña válida).
3. **Validación:** Se envía el formulario y se verifica la respuesta de la interfaz y la creación correcta de la cuenta/navegación posterior.

### Estado y Observaciones de Entorno
* **Script de Código:** Integrado en la suite de pruebas automatizadas con Appium en Java.
* **Ejecución y Entorno:** Respaldado con las capturas `appium-start-server`, `appium-register-test` y `appium-register-test-2`, sujeto a las condiciones del entorno de prueba en di
<img width="783"  alt="appium-register-test-2" src="https://github.com/user-attachments/assets/9f2e3601-4db5-4876-8c43-1ca05903e603" />
spositivo físico.
<img width="1851"  alt="appium-register-test" src="https://github.com/user-attachments/assets/f3ae85ea-ac31-4714-bd96-bda619f31b89" />
