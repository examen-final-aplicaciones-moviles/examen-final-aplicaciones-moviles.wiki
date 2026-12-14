## Documentación: Test de Automatización — Ingreso

### Resumen del Caso de Prueba
* **Módulo:** Acceso / Ingreso a la Plataforma (UI)
* **Título:** Automatización de validación del ingreso a la aplicación
* **Herramienta:** Appium con Java
* **Responsable:** Carlos Eduardo Balbastro
* **Evidencias asociadas:** `appium-start-server`, `appium-ingreso-test`

### Detalle del Flujo Probado
1. **Inicio:** Se levanta el entorno de Appium y se abre `FlorApp` en la pantalla de inicio (`IngresoActivity`).
2. **Navegación / Selección:** Se ejecuta la acción de ingreso desde la pantalla principal hacia el flujo correspondiente.
3. **Validación:** Se comprueba que la interfaz responda y avance al destino esperado sin bloqueos inesperados.

### Estado y Observaciones de Entorno
* **Script de Código:** Integrado en la suite de pruebas automatizadas con Appium en Java.
* **Ejecución y Entorno:** Respaldado con las capturas `appium-start-server` y `appium-ingreso-test` (recordando que en el dispositivo físico `Samsung SM-A035M` puede presentarse el fallo de Keystore `Error::Km(-30)` al operar con `EncryptedSharedPreferences`).
<img width="1861"  alt="appium-ingreso-test" src="https://github.com/user-attachments/assets/998875ff-72f8-4d43-b028-6a802fe631cd" />
