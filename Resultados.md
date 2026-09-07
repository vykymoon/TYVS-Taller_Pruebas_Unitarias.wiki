# Resultados

## Cobertura (JaCoCo)
## Cobertura (JaCoCo)

Corriendo mvn clean verify se genera el reporte de cobertura.


<img width="1121" height="204" alt="Screenshot 2026-09-07 002134" src="https://github.com/user-attachments/assets/2e832c0e-3a2b-48fc-8079-2b48b72319bb" />

La cobertura total del proyecto quedó en 95%, con 100% en el paquete
domain.service, que es donde está la lógica de Registry. Las ramas
quedaron en 100%.

## Gestión de defectos

Se encontró un defecto real (no simulado) mediante análisis de
mutación con PIT. El registro completo está en
[defectos.md](https://github.com/vykymoon/TYVS-Taller_Pruebas_Unitarias/blob/master/defectos.md).

**Resumen:** el mutante `ConditionalsBoundaryMutator` cambió la
comparación `p.getAge() < MIN_AGE` por `p.getAge() <= MIN_AGE` en
`Registry.java`, y sobrevivió porque ninguna prueba cubría el valor
límite exacto `edad = 0`. Se agregó la prueba
`shouldReturnUnderageWhenAgeIsZero()`, lo que subió el mutation score
del mutador de 75% a 100%, y el score global de 88% a 92%.

## Mutación (PIT)

## Mutación (PIT)

PIT mete defectos artificiales en el código y vuelve a correr las
pruebas. Si siguen en verde, ese mutante sobrevivió y significa que
nadie estaba verificando ese comportamiento.

Se corre con:

mvn test-compile org.pitest:pitest-maven:mutationCoverage


<img width="1019" height="400" alt="pit-reporte-mutacion" src="https://github.com/user-attachments/assets/708aa015-c730-4db6-bf0c-80add940ebb0" />
<img width="657" height="149" alt="Screenshot 2026-09-06 225603" src="https://github.com/user-attachments/assets/95fb37b1-738d-4bba-8810-e8bc745183ec" />



Mutation score global: 92% (22 de 24), sobre el mínimo de 60%. El
paquete domain.service, donde están las reglas, quedó en 100%.

Ningún mutante sobrevivió. Los 2 que faltan aparecen como NO_COVERAGE:
ninguna prueba ejecuta esa línea, así que PIT no puede evaluarlos. Están
en los getters de Person, sobre todo getName, que ninguna regla usa
porque registerVoter solo mira id, edad y alive.

El 92% ya se había alcanzado con shouldReturnUnderageWhenAgeIsZero. Mis
propiedades no subieron el número porque ya no quedaban mutantes vivos.

Cobertura JaCoCo: pendiente. Mutation score: 92%.