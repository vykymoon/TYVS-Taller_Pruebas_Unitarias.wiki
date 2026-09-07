# Clases de Equivalencia y Escenarios BDD

*(Tiffany: puedes copiar directamente las tablas del README del
profesor, sección "Clases de equivalencia" y "4. Clases de equivalencia
y escenarios BDD")*

## Matriz de clases de equivalencia

| Caso | Entrada | Resultado esperado |
|---|---|---|
| Persona viva, edad 30, id único | (edad=30, vivo=true, id=1) | VALID |
| Persona muerta | (edad=45, vivo=false) | DEAD |
| Edad 17 | (edad=17, vivo=true) | UNDERAGE |
| Edad -1 | (edad=-1, vivo=true) | INVALID_AGE |
| Persona duplicada | (edad=25, id=777 dos veces) | DUPLICATED |

## Escenarios BDD (Given–When–Then)

| Test (JUnit) | Escenario BDD |
|---|---|
| shouldReturnInvalidWhenPersonIsNull | Given persona null; When registro; Then INVALID |
| shouldRejectWhenIdIsZeroOrNegative | Given id=0, viva; When registro; Then INVALID |
| shouldRejectUnderageAt17 | Given 17 años, viva, id válido; When registro; Then UNDERAGE |
| shouldAcceptAdultAt18 | Given 18 años, viva, id válido; When registro; Then VALID |
| shouldAcceptMaxAge120 | Given 120 años, viva, id válido; When registro; Then VALID |
| shouldRejectInvalidAgeOver120 | Given 121 años, viva, id válido; When registro; Then INVALID_AGE |