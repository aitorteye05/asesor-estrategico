# App "Mis cuentas"

- Publicada como artifact privado: https://claude.ai/artifact/G5t8XjJxUWCrpHgs4AM9xi (slug `7a27909a-40f9-4a2b-8e58-b720703fab4f`).
- Base de datos (solo el propietario lee y escribe):
  - `movimientos/{id}`: `{id, tipo: gasto|bizum_env|bizum_rec|ingreso|ahorro|retirada, importe, categoria, cuenta, fecha (AAAA-MM-DD), mes (AAAA-MM), concepto, nota, creado}`
  - `cierres/{AAAA-MM}`: `{mes, neto, bruto, irpf, ss, nota, actualizado}`
- Presupuesto fijado en el código (CATS), igual que `herramientas/presupuesto-2027.xlsx`.
- Informe mensual: leer con `db_query` (collection `movimientos`, where `mes == AAAA-MM`) y `db_get cierres/AAAA-MM`; rellenar el Excel y escribir `informes/AAAA-MM.md`.
