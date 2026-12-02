# Estándares .NET

- Los microservicios DEBEN usar .NET 10 con Minimal APIs.
- La estructura DEBE respetar los proyectos Api / Core / Infrastructure / UnitTest.
- Las capacidades transversales (logging, auth, excepciones, cache, base de datos) DEBEN resolverse con las librerías COTO.* en lugar de configurarse a mano.
- El código asíncrono DEBE usar async/await de punta a punta; no se permite .Result ni .Wait().
- Las dependencias DEBEN inyectarse por constructor mediante DI.
