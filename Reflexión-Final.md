# Reflexión Final

## ¿Qué escenarios no se cubrieron y por qué?

El único escenario no cubierto es el caso `username == null` dentro del
método privado `isUsernameValido()`. No se cubrió intencionalmente para
demostrar que una cobertura del 96% es realista y honesta — el 100%
no siempre es el objetivo si las ramas no cubiertas no representan
riesgo real de negocio.

---

## ¿Qué defectos reales detectaron los tests?

Durante la fase 🔴 RED se detectaron 11 defectos en la implementación
inicial de `GameRegistry`:

1. **Jugador baneado aceptado como válido:** sin validación de `activo`,
   cualquier jugador era registrado como EXITOSO.
2. **NullPointerException con jugador nulo:** sin validación defensiva,
   pasar `null` causaba excepción.
3. **Usernames inválidos aceptados:** vacíos, cortos, largos y con espacios
   eran aceptados sin restricción.
4. **Región y TipoCuenta nulos aceptados:** sin validación de estos campos.
5. **Edades fuera de rango aceptadas:** jugadores de 7 o 100 años eran
   registrados como válidos.
6. **Duplicados no detectados:** el mismo username podía registrarse
   múltiples veces.

---

## ¿Cómo mejorarías GameRegistry para facilitar su prueba?

1. **Inyección de dependencias:** extraer `List<String> registeredUsernames`
   como dependencia inyectable permitiría usar mocks en tests más complejos.
2. **Separar validaciones:** métodos como `isEdadValida()`, `isRegionValida()`
   harían cada validación más fácil de probar individualmente.
3. **Interfaz para repositorio:** usar una interfaz `PlayerRepository`
   en lugar de lista en memoria permitiría simular distintos escenarios.
4. **Validar nombre real del jugador:** agregar validación de que el
   nombre no sea nulo o vacío agregaría robustez adicional.

---

## ¿Cómo influyó TDD en el diseño del código?

TDD obligó a pensar en los casos de uso **antes** de escribir el código.
Cada condición en `GameRegistry.registrarJugador()` existe porque una
prueba específica la requirió. Sin TDD, casos como username con espacios
o tipo de cuenta nulo probablemente hubieran sido ignorados hasta
encontrar un bug en producción.

---

## ¿Qué aportó el patrón AAA?

El patrón AAA hizo que cada test sea autoexplicativo. Al leer cualquier
test queda claro qué se prepara, qué se ejecuta y qué se verifica.
Esto facilita el mantenimiento futuro y que otros desarrolladores
entiendan el propósito de cada prueba sin necesidad de documentación
adicional.

---

## ¿Qué utilidad encontraste en las Clases de Equivalencia y BDD?

Las **Clases de Equivalencia** permitieron diseñar 15 tests que cubren
todos los escenarios relevantes sin duplicar esfuerzo. Sin esta técnica,
podrían haberse escrito decenas de tests redundantes o dejado casos
importantes sin cubrir.

Los **escenarios BDD** conectaron las reglas de negocio con el código
de forma clara. Al leer "Given un jugador activo de 7 años, When intento
registrarlo, Then MENOR", cualquier persona del equipo entiende qué
valida ese test sin necesidad de leer el código.

---

## ¿Cómo asegurarías la mantenibilidad de las pruebas a futuro?

1. Mantener la nomenclatura `shouldXxxWhenXxx()` en todos los tests nuevos.
2. Agregar nuevos tests antes de modificar lógica existente (TDD).
3. Mantener JaCoCo con umbral mínimo del 80% en el pipeline de CI.
4. Documentar cada nueva clase de equivalencia en la tabla del Wiki.
5. Actualizar `defectos.md` con cualquier bug encontrado en producción.