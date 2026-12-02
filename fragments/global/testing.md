# Testing

- Cada acceptance criteria de la spec DEBE tener al menos un test que lo verifique.
- Los tests DEBEN seguir la estructura Arrange / Act / Assert y el naming Metodo_Escenario_ResultadoEsperado.
- Se mockean los puertos (repositorios, clientes HTTP, publishers); la lógica de dominio NO se mockea.
- Todo test de un caso feliz DEBERÍA tener su contraparte de caso de error.
