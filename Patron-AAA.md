# Patrón AAA (Arrange – Act – Assert)

Todas las pruebas del proyecto siguen esta estructura de tres pasos.

## Ejemplo real del proyecto

```java
@Test
public void shouldRejectUnderageAt17() {
    // Arrange: preparar los datos
    Person menor = new Person("Sofia", 10, 17, Gender.FEMALE, true);

    // Act: ejecutar la acción que queremos probar
    RegisterResult result = registry.registerVoter(menor);

    // Assert: verificar el resultado esperado
    assertEquals(RegisterResult.UNDERAGE, result);
}
```

- **Arrange:** se crea una `Person` de 17 años, viva y con id válido.
- **Act:** se invoca `registry.registerVoter(menor)`.
- **Assert:** se verifica que el resultado sea exactamente `UNDERAGE`,
  descartando `VALID` o `INVALID`.

## Por qué importa

Separar claramente estas tres fases facilita identificar qué se está
probando sin tener que leer la implementación de `Registry`. También
hace evidente cuándo una prueba mezcla varias responsabilidades (por
ejemplo, si el Arrange contiene lógica condicional, es una señal de
que la prueba está haciendo demasiado).