# BDD - Given, When, Then

## Escenarios BDD

### Escenario 1: Registrar jugador válido FREE
```
Given: un jugador activo, edad 20, username "gamer123", región NORTE, cuenta FREE
When:  intento registrarlo
Then:  el resultado debe ser EXITOSO
```
```java
// shouldReturnExitosoWhenPlayerIsValid
Player player = new Player("gamer123", 20, true, Region.NORTE, TipoCuenta.FREE);
assertEquals(RegistroResultado.EXITOSO, registry.registrarJugador(player));
```

---

### Escenario 2: Rechazar jugador baneado
```
Given: un jugador con activo=false
When:  intento registrarlo
Then:  el resultado debe ser BANEADO
```
```java
// shouldReturnBaneadoWhenPlayerIsNotActive
Player player = new Player("gamer456", 25, false, Region.SUR, TipoCuenta.PREMIUM);
assertEquals(RegistroResultado.BANEADO, registry.registrarJugador(player));
```

---

### Escenario 3: Rechazar jugador nulo
```
Given: player == null
When:  intento registrarlo
Then:  el resultado debe ser INVALIDO
```
```java
// shouldReturnInvalidoWhenPlayerIsNull
assertEquals(RegistroResultado.INVALIDO, registry.registrarJugador(null));
```

---

### Escenario 4: Rechazar username vacío
```
Given: un jugador activo con username=""
When:  intento registrarlo
Then:  el resultado debe ser USERNAME_INVALIDO
```
```java
// shouldReturnUsernameInvalidoWhenUsernameIsEmpty
Player player = new Player("", 20, true, Region.ESTE, TipoCuenta.FREE);
assertEquals(RegistroResultado.USERNAME_INVALIDO, registry.registrarJugador(player));
```

---

### Escenario 5: Rechazar username muy corto (valor límite 2 chars)
```
Given: un jugador activo con username="ab" (2 caracteres)
When:  intento registrarlo
Then:  el resultado debe ser USERNAME_INVALIDO
```
```java
// shouldReturnUsernameInvalidoWhenUsernameTooShort
Player player = new Player("ab", 20, true, Region.OESTE, TipoCuenta.FREE);
assertEquals(RegistroResultado.USERNAME_INVALIDO, registry.registrarJugador(player));
```

---

### Escenario 6: Rechazar username muy largo (valor límite 21 chars)
```
Given: un jugador activo con username de 21 caracteres
When:  intento registrarlo
Then:  el resultado debe ser USERNAME_INVALIDO
```
```java
// shouldReturnUsernameInvalidoWhenUsernameTooLong
Player player = new Player("abcdefghijklmnopqrstu", 20, true, Region.NORTE, TipoCuenta.FREE);
assertEquals(RegistroResultado.USERNAME_INVALIDO, registry.registrarJugador(player));
```

---

### Escenario 7: Rechazar username con espacios
```
Given: un jugador activo con username="gamer 123"
When:  intento registrarlo
Then:  el resultado debe ser USERNAME_INVALIDO
```
```java
// shouldReturnUsernameInvalidoWhenUsernameHasSpaces
Player player = new Player("gamer 123", 20, true, Region.SUR, TipoCuenta.FREE);
assertEquals(RegistroResultado.USERNAME_INVALIDO, registry.registrarJugador(player));
```

---

### Escenario 8: Rechazar región nula
```
Given: un jugador activo con region=null
When:  intento registrarlo
Then:  el resultado debe ser REGION_INVALIDA
```
```java
// shouldReturnRegionInvalidaWhenRegionIsNull
Player player = new Player("gamer789", 20, true, null, TipoCuenta.FREE);
assertEquals(RegistroResultado.REGION_INVALIDA, registry.registrarJugador(player));
```

---

### Escenario 9: Rechazar tipo de cuenta nulo
```
Given: un jugador activo con tipoCuenta=null
When:  intento registrarlo
Then:  el resultado debe ser TIPO_INVALIDO
```
```java
// shouldReturnTipoInvalidoWhenTipoCuentaIsNull
Player player = new Player("gamer999", 20, true, Region.NORTE, null);
assertEquals(RegistroResultado.TIPO_INVALIDO, registry.registrarJugador(player));
```

---

### Escenario 10: Rechazar menor de edad (valor límite 7)
```
Given: un jugador activo de 7 años
When:  intento registrarlo
Then:  el resultado debe ser MENOR
```
```java
// shouldReturnMenorWhenAgeIsUnder8
Player player = new Player("gamer007", 7, true, Region.NORTE, TipoCuenta.FREE);
assertEquals(RegistroResultado.MENOR, registry.registrarJugador(player));
```

---

### Escenario 11: Aceptar edad mínima (valor límite 8)
```
Given: un jugador activo de exactamente 8 años
When:  intento registrarlo
Then:  el resultado debe ser EXITOSO
```
```java
// shouldReturnExitosoWhenAgeIsExactly8
Player player = new Player("gamer008", 8, true, Region.SUR, TipoCuenta.FREE);
assertEquals(RegistroResultado.EXITOSO, registry.registrarJugador(player));
```

---

### Escenario 12: Aceptar edad máxima (valor límite 99)
```
Given: un jugador activo de exactamente 99 años
When:  intento registrarlo
Then:  el resultado debe ser EXITOSO
```
```java
// shouldReturnExitosoWhenAgeIsExactly99
Player player = new Player("gamer099", 99, true, Region.ESTE, TipoCuenta.PREMIUM);
assertEquals(RegistroResultado.EXITOSO, registry.registrarJugador(player));
```

---

### Escenario 13: Rechazar edad sobre límite (valor límite 100)
```
Given: un jugador activo de 100 años
When:  intento registrarlo
Then:  el resultado debe ser MAYOR
```
```java
// shouldReturnMayorWhenAgeIsOver99
Player player = new Player("gamer100", 100, true, Region.OESTE, TipoCuenta.FREE);
assertEquals(RegistroResultado.MAYOR, registry.registrarJugador(player));
```

---

### Escenario 14: Rechazar username duplicado
```
Given: un jugador con username "gamer123" ya registrado
When:  intento registrar otro jugador con el mismo username
Then:  el resultado debe ser DUPLICADO
```
```java
// shouldReturnDuplicadoWhenUsernameAlreadyRegistered
Player player1 = new Player("gamer123", 20, true, Region.NORTE, TipoCuenta.FREE);
Player player2 = new Player("gamer123", 25, true, Region.SUR, TipoCuenta.PREMIUM);
registry.registrarJugador(player1);
assertEquals(RegistroResultado.DUPLICADO, registry.registrarJugador(player2));
```

---

### Escenario 15: Registrar jugador PREMIUM
```
Given: un jugador activo, edad 30, username único, región válida, cuenta PREMIUM
When:  intento registrarlo
Then:  el resultado debe ser EXITOSO
```
```java
// shouldReturnExitosoWhenPlayerIsPremium
Player player = new Player("proGamer", 30, true, Region.OESTE, TipoCuenta.PREMIUM);
assertEquals(RegistroResultado.EXITOSO, registry.registrarJugador(player));
```

---

## Correspondencia BDD ↔ Tests

| Escenario BDD | Método de prueba |
|---------------|-----------------|
| Jugador válido FREE | `shouldReturnExitosoWhenPlayerIsValid` |
| Jugador baneado | `shouldReturnBaneadoWhenPlayerIsNotActive` |
| Jugador nulo | `shouldReturnInvalidoWhenPlayerIsNull` |
| Username vacío | `shouldReturnUsernameInvalidoWhenUsernameIsEmpty` |
| Username muy corto | `shouldReturnUsernameInvalidoWhenUsernameTooShort` |
| Username muy largo | `shouldReturnUsernameInvalidoWhenUsernameTooLong` |
| Username con espacios | `shouldReturnUsernameInvalidoWhenUsernameHasSpaces` |
| Región nula | `shouldReturnRegionInvalidaWhenRegionIsNull` |
| TipoCuenta nulo | `shouldReturnTipoInvalidoWhenTipoCuentaIsNull` |
| Menor de edad | `shouldReturnMenorWhenAgeIsUnder8` |
| Edad mínima 8 | `shouldReturnExitosoWhenAgeIsExactly8` |
| Edad máxima 99 | `shouldReturnExitosoWhenAgeIsExactly99` |
| Sobre límite 100 | `shouldReturnMayorWhenAgeIsOver99` |
| Username duplicado | `shouldReturnDuplicadoWhenUsernameAlreadyRegistered` |
| Jugador PREMIUM | `shouldReturnExitosoWhenPlayerIsPremium` |