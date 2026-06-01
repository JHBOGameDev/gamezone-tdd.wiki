# GameZone TDD - Sistema de Registro de Jugadores

## Descripción del dominio
Sistema de registro de jugadores para la plataforma GameZone.
Valida que solo se registren jugadores activos, con username válido,
región y tipo de cuenta definidos, y dentro del rango de edad permitido.

## Regla principal
Solo se registran jugadores que cumplan todas las condiciones:
- No estar baneados
- Username entre 4 y 20 caracteres, sin espacios
- Región válida (NORTE, SUR, ESTE, OESTE)
- Tipo de cuenta definido (FREE o PREMIUM)
- Edad entre 8 y 99 años
- Username no duplicado

## Integrantes
- Jose Haider Barreto Oliveros

## Tecnologías
- Java 21
- JUnit 5.10.2
- JaCoCo 0.8.12
- Maven 3.9.11

## Ejecución
```bash
mvn clean test
mvn jacoco:report
```
El reporte de cobertura se genera en `target/site/jacoco/index.html`
