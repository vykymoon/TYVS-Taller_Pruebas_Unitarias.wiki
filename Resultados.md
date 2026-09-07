# Resultados

## Cobertura (JaCoCo)
*(Pendiente: Tiffany debe pegar aquí el % de cobertura global y de
dominio, con captura de `target/site/jacoco/index.html`, corriendo
`mvn clean verify`)*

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
*(Pendiente: Nicolas debe pegar aquí el mutation score global final,
con captura de `target/pit-reports/index.html`)*