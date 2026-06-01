# TDD - Red → Green → Refactor

## ¿Qué es TDD?
Ciclo de desarrollo donde primero se escribe una prueba que falla, luego se implementa
el código mínimo para que pase, y finalmente se mejora el código sin romper las pruebas.

---

## Iteración 1 - Jugador válido

### 🔴 RED
Se escribe la prueba antes de implementar la lógica:
```java
@Test
void shouldReturnExitosoWhenPlayerIsValid() {
    Player player = new Player("gamer123", 20, true, Region.NORTE, TipoCuenta.FREE);
    RegistroResultado result = registry.registrarJugador(player);
    assertEquals(RegistroResultado.EXITOSO, result);
}
```
**Resultado:** ✅ Pasa (GameRegistry devuelve EXITOSO por defecto)

---

## Iteración 2 - Jugador baneado

### 🔴 RED
```java
@Test
void shouldReturnBaneadoWhenPlayerIsNotActive() {
    Player player = new Player("gamer456", 25, false, Region.SUR, TipoCuenta.PREMIUM);
    RegistroResultado result = registry.registrarJugador(player);
    assertEquals(RegistroResultado.BANEADO, result);
}
```
**Resultado:** ❌ Falla — GameRegistry devuelve EXITOSO en lugar de BANEADO

### 🟢 GREEN
Se agrega validación mínima en GameRegistry:
```java
if (!player.isActivo()) return RegistroResultado.BANEADO;
```
**Resultado:** ✅ Pasa

---

## Iteración 3 - Jugador nulo

### 🔴 RED
```java
@Test
void shouldReturnInvalidoWhenPlayerIsNull() {
    RegistroResultado result = registry.registrarJugador(null);
    assertEquals(RegistroResultado.INVALIDO, result);
}
```
**Resultado:** ❌ Falla — GameRegistry lanza NullPointerException

### 🟢 GREEN
```java
if (player == null) return RegistroResultado.INVALIDO;
```
**Resultado:** ✅ Pasa

---

## 🔵 REFACTOR - Código final limpio

Se extraen constantes, se agrega método privado y documentación:
```java
private static final int MIN_AGE = 8;
private static final int MAX_AGE = 99;
private static final int MIN_USERNAME_LENGTH = 4;
private static final int MAX_USERNAME_LENGTH = 20;

/**
 * Servicio de registro de jugadores para GameZone.
 * Valida: nulidad, estado de ban, username, región,
 * tipo de cuenta, rango de edad y duplicados.
 */
public RegistroResultado registrarJugador(Player player) {
    if (player == null)                          return RegistroResultado.INVALIDO;
    if (!player.isActivo())                      return RegistroResultado.BANEADO;
    if (!isUsernameValido(player.getUsername())) return RegistroResultado.USERNAME_INVALIDO;
    if (player.getRegion() == null)              return RegistroResultado.REGION_INVALIDA;
    if (player.getTipoCuenta() == null)          return RegistroResultado.TIPO_INVALIDO;
    if (player.getEdad() < MIN_AGE)              return RegistroResultado.MENOR;
    if (player.getEdad() > MAX_AGE)              return RegistroResultado.MAYOR;
    if (registeredUsernames.contains(player.getUsername())) return RegistroResultado.DUPLICADO;
    registeredUsernames.add(player.getUsername());
    return RegistroResultado.EXITOSO;
}
```
**Resultado:** ✅ 15/15 tests pasan, código limpio y mantenible

---

## Evidencia final

### 🔴 RED — 11 tests fallan

**[Agrega aquí tu captura del log RED]**

**[Agrega aquí tu captura del reporte JaCoCo RED]**

---

### 🟢 GREEN — 15 tests pasan

**[Agrega aquí tu captura del log GREEN]**

**[Agrega aquí tu captura del reporte JaCoCo GREEN]**

---

### 🔵 REFACTOR — 15 tests pasan, código limpio

**[Agrega aquí tu captura del log REFACTOR]**

**[Agrega aquí tu captura del reporte JaCoCo REFACTOR]**