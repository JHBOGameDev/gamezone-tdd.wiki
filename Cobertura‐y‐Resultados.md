# Cobertura y Resultados

## Resultados de ejecución

### Comando ejecutado
```bash
mvn clean test
mvn jacoco:report
```

### Resultado final
```
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

---

## Reporte JaCoCo

### Cobertura global

| Paquete | Cobertura Instrucciones | Cobertura Ramas |
|---------|------------------------|-----------------|
| `edu.unisabana.gamezone.domain.model` | 100% | n/a |
| `edu.unisabana.gamezone.domain.service` | 100% | 96% |
| **Total** | **100%** | **96%** |

> ✅ Supera ampliamente el requisito mínimo de 80% global y 80% en dominio.

---

## Captura del reporte JaCoCo

<img width="1153" height="285" alt="image" src="https://github.com/user-attachments/assets/d010b226-585a-4ac6-8dd5-c8492992f0bf" />

---

## Líneas no cubiertas

El 4% no cubierto en ramas corresponde a:
- El caso `username == null` dentro del método privado `isUsernameValido()`
  en `GameRegistry.java`.
- Esta rama no se cubrió intencionalmente porque en la práctica
  el constructor de `Player` acepta null como username, pero el flujo
  normal de la aplicación siempre envía un valor.
- Agregar este test aumentaría la cobertura a 100%, pero se decidió
  dejarlo como ejemplo real de línea no cubierta para documentar
  en el Wiki.

---

## Evolución de la cobertura por fase TDD

| Fase | Tests ejecutados | Fallos | Cobertura instrucciones | Cobertura ramas |
|------|-----------------|--------|------------------------|-----------------|
| 🔴 RED | 15 | 11 | Baja (solo EXITOSO) | Baja |
| 🟢 GREEN | 15 | 0 | 100% | 96% |
| 🔵 REFACTOR | 15 | 0 | 100% | 96% |

---

## Conclusiones técnicas

- El paquete `domain.service` alcanzó **100% de cobertura de instrucciones**,
  validando completamente la lógica de negocio de `GameRegistry`.
- Los 15 tests cubren todas las clases de equivalencia y valores límite definidos.
- TDD garantizó que cada línea de código en `GameRegistry.java` existe
  porque una prueba la requirió.
- La rama no cubierta (username null) representa un caso de borde real
  que podría agregarse en una iteración futura.