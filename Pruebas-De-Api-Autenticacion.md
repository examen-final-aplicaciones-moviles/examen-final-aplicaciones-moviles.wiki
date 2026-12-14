## Pruebas de API — Autenticación

### Caso 1: Renovación y reuso de `refresh` token ya utilizado

* **Endpoint:** `POST /api/token/refresh/`
* **Precondiciones:** Usuario autenticado (`docente20@florapp.com`, ID 11) con un `refresh` token válido y no expirado.
* **Pasos:**
  1. Obtener tokens iniciales mediante `POST /api/token/` (se recibe `refresh_1`, terminado en `...BNfh9YPPuHV0`).
  2. Enviar `POST /api/token/refresh/` con `refresh_1` en el body JSON.
  3. Verificar que responda `200 OK` y entregue nuevos tokens (`refresh_2`, terminado en `...ZN8PrpPYCPA`).
  4. Enviar nuevamente `POST /api/token/refresh/` usando exactamente el mismo `refresh_1` ya utilizado.
* **Resultado esperado:** El servidor rechaza el reuso de `refresh_1` (por ejemplo, `401 Unauthorized` o `400 Bad Request` indicando token inválido o en lista negra) sin emitir nuevos tokens.
* **Resultado obtenido:** **Falló (Bug)** — Al reenviar `refresh_1`, el endpoint devolvió `200 OK` y generó nuevos tokens en lugar de invalidar el token anterior.

### Observación de seguridad / Bug para backend

* **Problema:** El `refresh` token anterior sigue siendo aceptado tras renovarse en `POST /api/token/refresh/`.
* **Riesgo:** Permite reutilizar un `refresh` token ya rotado.
* **Revisión sugerida:** Confirmar en el backend que esté habilitada la rotación y la invalidación/lista negra de `refresh` tokens anteriores al refrescar.


<img width="1389"  alt="B7-400-postman" src="https://github.com/user-attachments/assets/f54dc3fd-2e45-4d0c-be66-5ab8e11c7417" />
<img width="1267"  alt="B7-429-postman" src="https://github.com/user-attachments/assets/ff929b92-939c-46c0-b65d-5847da86cf64" />
<img width="1389"  alt="B7-400-postman" src="https://github.com/user-attachments/assets/e655e834-22af-4fb5-bc1d-cb7e1c09eb01" />
<img width="355"  alt="B7-429-aplicacion" src="https://github.com/user-attachments/assets/fc5ef08a-e6c2-4a08-8dad-bf0fe71d449e" />
<img width="364"  alt="B7-401" src="https://github.com/user-attachments/assets/4365179e-5671-4421-82d9-52fbd912ce2e" />
<img width="1361"  alt="B7-429" src="https://github.com/user-attachments/assets/b452cc36-832f-4a1e-81e1-a503c41f2f1e" />
<img width="1480"  alt="B7-demasiados-intentos" src="https://github.com/user-attachments/assets/a1149e2c-6a89-4382-a369-93df59e5dfca" />
<img width="1045"  alt="newman-testing-apis" src="https://github.com/user-attachments/assets/cbdfb874-c731-4993-91e7-ee792b3031b9" />

<img width="702"  alt="newman-testing-apis-0" src="https://github.com/user-attachments/assets/e934f1de-9d43-4eeb-9531-9c75a041299a" />
<img width="1474"  alt="security_log" src="https://github.com/user-attachments/assets/608753b3-f1b6-4e32-b764-fe26e712ceb9" />


