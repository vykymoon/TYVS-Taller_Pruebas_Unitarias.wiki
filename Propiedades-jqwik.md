# Pruebas basadas en propiedades (jqwik)

En vez de probar un caso concreto (edad 17 -> UNDERAGE), una propiedad
prueba todo un rango: "para toda edad entre 0 y 17 debe dar UNDERAGE".
jqwik genera cientos de combinaciones tratando de romperla.

Están en RegistryPropertiesTest.java. Las tres primeras venían con el
enunciado, las cuatro últimas las agregué yo.

| Propiedad | Qué prueba |
|---|---|
| unaPersonaNoVivaSiempreEsRechazada | R3: no viva -> DEAD |
| elResultadoNoDependeDeLaInstancia | Dos Registry nuevos dan el mismo resultado |
| nuncaDevuelveNullNiLanzaExcepcion | Nunca devuelve null ni lanza excepción |
| todoMenorDeEdadEsRechazado | R5: edad 0-17 -> UNDERAGE |
| todoAdultoValidoSeRegistra | R7: edad 18-120 con id válido -> VALID |
| unIdNoPositivoSiempreEsInvalido | R2: id <= 0 -> INVALID |
| unaPersonaRechazadaNuncaQuedaRegistrada | Una persona rechazada no queda en el Set de ids |

En las de edad el id se genera desde 1 y no desde 0, porque R2 se evalúa
antes y daría INVALID.

## Shrinking

Cuando una propiedad falla, jqwik reporta la entrada más simple que la
rompe, no la aleatoria que generó.

Como el Registry ya está completo, todo pasa en verde. Para ver el
shrinking comenté las tres líneas de R5 en Registry.java, corrí
todoMenorDeEdadEsRechazado, y después restauré el código.


<img width="373" height="340" alt="Screenshot 2026-09-06 231134" src="https://github.com/user-attachments/assets/6db25dda-0978-4841-9d14-f73381a17f24" />

La entrada original era nombre "iUEDEKNWh", id 696, edad 2, FEMALE. La
redujo a nombre vacío, id 1, edad 0, MALE.

Sirve más la reducida porque descarta sospechosos: si falla igual con el
nombre vacío, el nombre no era el problema. Lo que queda es "cualquier
menor de edad da VALID", que apunta directo a la guarda de LEGAL_AGE.