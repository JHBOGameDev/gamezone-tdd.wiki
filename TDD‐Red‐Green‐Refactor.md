# TDD - Red → Green → Refactor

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

---

### 🔴 RED — 11 tests fallan

**Código inicial (solo devuelve EXITOSO):**

<img width="800" alt="Codigo RED" src="https://github.com/user-attachments/assets/a2e005a0-9505-4c83-8e94-93d3908a6885" />

**Resultado en terminal — 11 fallos:**

<img width="800" alt="Terminal RED" src="https://github.com/user-attachments/assets/ac35614a-ad1e-4c26-abe4-ce3cccda7b8e" />

**JaCoCo en terminal:**

<img width="800" alt="JaCoCo terminal RED" src="https://github.com/user-attachments/assets/cf0a2d2c-6581-4519-a712-f46b67110461" />

**Reporte JaCoCo HTML:**

<img width="800" alt="JaCoCo HTML RED" src="https://github.com/user-attachments/assets/4f7ef5a7-90e9-4ed3-97fd-85577a6dc36f" />

---

### 🟢 GREEN — 15 tests pasan

**Código actualizado con lógica completa:**

<img width="800" alt="Codigo GREEN" src="https://github.com/user-attachments/assets/ec016016-cf13-4b77-955f-83bc80935c52" />

**Código completo GameRegistry parte 1:**

<img width="1373" height="930" alt="image" src="https://github.com/user-attachments/assets/261f2b97-d8f2-4731-852a-e22e7802edc8" />

**Código completo GameRegistry parte 2:**

<img width="800" alt="Codigo GREEN 2" src="https://github.com/user-attachments/assets/301ad57a-56c5-4923-b843-f4471c675289" />

**Resultado en terminal — 0 fallos:**

<img width="800" alt="Terminal GREEN" src="https://github.com/user-attachments/assets/94ebf03c-5789-46be-9cc1-2e0f7f6b84d1" />

**JaCoCo en terminal:**

<img width="800" alt="JaCoCo terminal GREEN" src="https://github.com/user-attachments/assets/cf0b5d00-7f5e-4cb7-9b72-06e495cd68fe" />

**Reporte JaCoCo HTML:**

<img width="800" alt="JaCoCo HTML GREEN" src="https://github.com/user-attachments/assets/cac77e61-a402-4c34-ac6b-760aee16b098" />

---

### 🔵 REFACTOR — 15 tests pasan, código limpio

**Código refactorizado con constantes y documentación:**

<img width="800" alt="Codigo REFACTOR" src="https://github.com/user-attachments/assets/c0cdd108-b5f9-435e-a6c6-17afaeed7b9b" />

**Resultado en terminal — 0 fallos:**

<img width="800" alt="Terminal REFACTOR" src="https://github.com/user-attachments/assets/3a8dfba2-d9da-46b9-a007-d6bfaadeaec0" />

**JaCoCo en terminal:**

<img width="800" alt="JaCoCo terminal REFACTOR" src="https://github.com/user-attachments/assets/cd7e4b3b-5260-45d8-a85a-b74765a6e035" />

**Reporte JaCoCo HTML:**

<img width="800" alt="JaCoCo HTML REFACTOR" src="https://github.com/user-attachments/assets/d8c3b74c-060d-41f1-8d13-bbea8a058c30" />