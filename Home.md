# Taller de Pruebas Unitarias — Registraduría

Proyecto de TDD (Test-Driven Development) sobre el servicio `Registry.registerVoter()`,
que valida el registro de votantes según 7 reglas de negocio (R1–R7), aplicando
Arquitectura Limpia (Clean Architecture).

## Equipo
- **Victor Luna** — Núcleo TDD y reglas de negocio (dominio)
- **Tiffany Cardona** — Pruebas por ejemplo, clases de equivalencia y BDD
- **Nicolas Salazar** — Mutación (PIT) y pruebas basadas en propiedades (jqwik)

## Dominio del problema

`Registry` recibe un objeto `Person` (nombre, id, edad, género, si está vivo)
y determina si puede registrarse como votante. El método `registerVoter(Person)`
evalúa las reglas en orden **R1 → R7**, y la primera que falle determina el
resultado:

| # | Regla de negocio | Resultado |
|---|---|---|
| R1 | La persona no puede ser nula | `INVALID` |
| R2 | El id debe ser positivo (`id > 0`) | `INVALID` |
| R3 | La persona debe estar viva | `DEAD` |
| R4 | Edad biológicamente posible (`0 ≤ edad ≤ 120`) | `INVALID_AGE` |
| R5 | Mayor de edad (`edad ≥ 18`) | `UNDERAGE` |
| R6 | Solo una inscripción por id | `DUPLICATED` |
| R7 | Si cumple todo lo anterior | `VALID` |

## Secciones del Wiki
- [TDD - Historia TDD](TDD-Historia-TDD)
- [Patrón AAA](Patron-AAA)
- [Clases de Equivalencia y BDD](Clases-Equivalencia-BDD)
- [Resultados (JaCoCo y PIT)](Resultados)
- [Pruebas basadas en propiedades (jqwik)](Propiedades-jqwik)
- [Reflexión Final](Reflexion-Final)