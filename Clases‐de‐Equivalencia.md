# Clases de Equivalencia y Valores Límite

## ¿Qué son las clases de equivalencia?
Grupos de valores que el sistema trata de la misma forma.
Probar un representante por clase es suficiente, reforzado con valores límite
(bordes entre clases) donde suelen aparecer errores.

---

## Tabla de clases de equivalencia

| # | Clase | Entrada representativa | Resultado esperado | Test que lo cubre |
|---|-------|----------------------|--------------------|-------------------|
| 1 | Jugador válido FREE | edad=20, activo, username único, región válida, FREE | EXITOSO | `shouldReturnExitosoWhenPlayerIsValid` |
| 2 | Jugador válido PREMIUM | edad=30, activo, username único, región válida, PREMIUM | EXITOSO | `shouldReturnExitosoWhenPlayerIsPremium` |
| 3 | Jugador baneado | activo=false | BANEADO | `shouldReturnBaneadoWhenPlayerIsNotActive` |
| 4 | Jugador nulo | null | INVALIDO | `shouldReturnInvalidoWhenPlayerIsNull` |
| 5 | Username vacío | username="" | USERNAME_INVALIDO | `shouldReturnUsernameInvalidoWhenUsernameIsEmpty` |
| 6 | Username muy corto | username="ab" (2 chars) | USERNAME_INVALIDO | `shouldReturnUsernameInvalidoWhenUsernameTooShort` |
| 7 | Username muy largo | username=21 chars | USERNAME_INVALIDO | `shouldReturnUsernameInvalidoWhenUsernameTooLong` |
| 8 | Username con espacios | username="gamer 123" | USERNAME_INVALIDO | `shouldReturnUsernameInvalidoWhenUsernameHasSpaces` |
| 9 | Región nula | region=null | REGION_INVALIDA | `shouldReturnRegionInvalidaWhenRegionIsNull` |
| 10 | TipoCuenta nulo | tipoCuenta=null | TIPO_INVALIDO | `shouldReturnTipoInvalidoWhenTipoCuentaIsNull` |
| 11 | Menor de edad | edad=7 | MENOR | `shouldReturnMenorWhenAgeIsUnder8` |
| 12 | Edad límite inferior | edad=8 | EXITOSO | `shouldReturnExitosoWhenAgeIsExactly8` |
| 13 | Edad límite superior | edad=99 | EXITOSO | `shouldReturnExitosoWhenAgeIsExactly99` |
| 14 | Sobre límite edad | edad=100 | MAYOR | `shouldReturnMayorWhenAgeIsOver99` |
| 15 | Username duplicado | mismo username 2 veces | DUPLICADO | `shouldReturnDuplicadoWhenUsernameAlreadyRegistered` |

---

## Valores límite

| Límite | Valor | Resultado esperado | Test que lo cubre |
|--------|-------|--------------------|-------------------|
| Borde inferior edad válida | 7 | MENOR | `shouldReturnMenorWhenAgeIsUnder8` |
| Borde inferior edad válida | 8 | EXITOSO | `shouldReturnExitosoWhenAgeIsExactly8` |
| Borde superior edad válida | 99 | EXITOSO | `shouldReturnExitosoWhenAgeIsExactly99` |
| Borde superior edad válida | 100 | MAYOR | `shouldReturnMayorWhenAgeIsOver99` |
| Longitud mínima username | 2 chars | USERNAME_INVALIDO | `shouldReturnUsernameInvalidoWhenUsernameTooShort` |
| Longitud mínima username | 4 chars | EXITOSO | `shouldReturnExitosoWhenPlayerIsValid` |
| Longitud máxima username | 21 chars | USERNAME_INVALIDO | `shouldReturnUsernameInvalidoWhenUsernameTooLong` |
| Longitud máxima username | 20 chars | EXITOSO | `shouldReturnExitosoWhenPlayerIsPremium` |

---

## Justificación de los bordes elegidos

- **7 vs 8:** límite mínimo de edad para jugar. Un error aquí
  permitiría registrar niños menores de 8 años.
- **99 vs 100:** límite máximo razonable de edad para un jugador.
  Valores superiores indican datos incorrectos.
- **2 vs 4 chars en username:** mínimo de caracteres para que un
  username sea identificable y único.
- **20 vs 21 chars en username:** máximo para evitar usernames
  excesivamente largos que dificulten la visualización.
- **username con espacios:** los espacios rompen convenciones de
  naming en plataformas de juego.

---

## Partición del espacio de entradas

```
Edad:
  [0,   7]   → MENOR
  [8,  99]   → EXITOSO (si demás reglas pasan)
  [100, +∞]  → MAYOR

Estado:
  activo=false → BANEADO
  activo=true  → continúa evaluación

Username:
  null o vacío      → USERNAME_INVALIDO
  largo < 4         → USERNAME_INVALIDO
  largo > 20        → USERNAME_INVALIDO
  contiene espacios → USERNAME_INVALIDO
  válido y único    → continúa evaluación

Región:
  null  → REGION_INVALIDA
  válida → continúa evaluación

TipoCuenta:
  null    → TIPO_INVALIDO
  válida  → continúa evaluación

Unicidad:
  username duplicado → DUPLICADO
  username único     → EXITOSO
```