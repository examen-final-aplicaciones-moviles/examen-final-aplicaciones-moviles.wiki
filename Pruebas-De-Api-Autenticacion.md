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
<img width="1045" height="575" alt="newman-testing-apis" src="https://github.com/user-attachments/assets/098d239b-9c3a-477b-8d16-fabc6816b9da" />
<img
<img width
<img width="1377" height="669" alt="B8-prueba-access-token-postman" src="https://github.com/user-attachments/assets/d867cb1e-6767-4dbb-b81e-7b5fb5f4346e" />

<img width="1383" height="831" alt="B8-prueba-postman" src="https://github.com/user-attachments/assets/09ef60e8-bfa5-4173-ad29-908799b88118" />
="1267" height="646" alt="B7-429-postman" src="https://github.com/user-attachments/assets/d4953e31-8587-428c-aa9b-4a25c31b9c12" />
 width="702" height="437" alt="newman-testing-apis-0" src="https://github.com/user-attac
<img width="1389" height="643" alt="B7-400-postman" src="https://github.com/user-attachments/assets/662264e6-99d1-4337-9d2c-4be5033cae89" />
h
<img width="355" height="780" alt="B7-429-aplicacion" src="https://github.com/user-attachments/assets/11898900-c899-469b-b98c-b5cf78739f88" />

<img width="364" height="794" alt="B7-401" src="https://github.com/user-attachments/assets/453bee31-336b-4abe-91f0-be45a600ec5d" />
ment
<img width="1361" height="559" alt="B7-429" src="https://github.com/user-attachments/assets/51d5199b-6242-4c12-950d-199e8ab64084" />
s/assets/
<img width="1474
<img width="1480" height="623" alt="B7-demasiados-intentos" src="https://github.com/user-attachments/assets/d3df1cc2-cbe7-482d-b2e3-343d31684bc1" />
" height="632" alt="security_log" src="https://github.com/user-attachments/assets/49b7bbb3-807d-41b8-a478-50fba0dc4d33" />
ddd2ddca-4643-45fd-902a-082dc8e7ba85" />
