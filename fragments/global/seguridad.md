# Seguridad

- Los secretos (connection strings, passwords, tokens) NUNCA DEBEN estar en el repositorio ni en appsettings; se leen desde el archivo de secrets externo.
- Todo endpoint DEBE requerir autenticación, salvo que la spec justifique explícitamente que es público.
- Las entradas del usuario DEBEN validarse antes de llegar a la lógica de negocio.
- Los logs NO DEBEN contener datos sensibles (passwords, tokens, números de tarjeta).
- Las dependencias nuevas DEBEN tener una justificación en el plan.
- Esta linea es para probar el update
