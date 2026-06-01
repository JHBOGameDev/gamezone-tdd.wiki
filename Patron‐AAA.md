# Patrón AAA - Arrange, Act, Assert

## Ejemplo 1 - Jugador válido FREE
```java
@Test
void shouldReturnExitosoWhenPlayerIsValid() {
    // Arrange: preparar jugador activo, edad válida, username único
    Player player = new Player("gamer123", 20, true, Region.NORTE, TipoCuenta.FREE);

    // Act: ejecutar el registro
    RegistroResultado result = registry.registrarJugador(player);

    // Assert: verificar que el resultado sea EXITOSO
    assertEquals(RegistroResultado.EXITOSO, result);
}
```

---

## Ejemplo 2 - Username duplicado
```java
@Test
void shouldReturnDuplicadoWhenUsernameAlreadyRegistered() {
    // Arrange: registrar un jugador previamente
    Player player1 = new Player("gamer123", 20, true, Region.NORTE, TipoCuenta.FREE);
    Player player2 = new Player("gamer123", 25, true, Region.SUR, TipoCuenta.PREMIUM);
    registry.registrarJugador(player1);

    // Act: intentar registrar otro jugador con el mismo username
    RegistroResultado result = registry.registrarJugador(player2);

    // Assert: verificar que el resultado sea DUPLICADO
    assertEquals(RegistroResultado.DUPLICADO, result);
}
```

---

## Ejemplo 3 - Username muy corto (valor límite)
```java
@Test
void shouldReturnUsernameInvalidoWhenUsernameTooShort() {
    // Arrange: jugador con username de solo 2 caracteres
    Player player = new Player("ab", 20, true, Region.OESTE, TipoCuenta.FREE);

    // Act: intentar registrarlo
    RegistroResultado result = registry.registrarJugador(player);

    // Assert: verificar que el resultado sea USERNAME_INVALIDO
    assertEquals(RegistroResultado.USERNAME_INVALIDO, result);
}
```

---

## Ejemplo 4 - Edad límite inferior (8 años)
```java
@Test
void shouldReturnExitosoWhenAgeIsExactly8() {
    // Arrange: jugador con edad mínima permitida
    Player player = new Player("gamer008", 8, true, Region.SUR, TipoCuenta.FREE);

    // Act: intentar registrarlo
    RegistroResultado result = registry.registrarJugador(player);

    // Assert: verificar que el resultado sea EXITOSO
    assertEquals(RegistroResultado.EXITOSO, result);
}
```

---

## Pautas aplicadas
- Cada test tiene exactamente una sección Arrange, una Act y una Assert
- Los comentarios `// Arrange`, `// Act`, `// Assert` se incluyen en todos los tests
- Cada test verifica una sola condición
- Los nombres de variables son descriptivos (`player1`, `player2`)
- Nomenclatura `shouldXxxWhenXxx()` en todos los métodos