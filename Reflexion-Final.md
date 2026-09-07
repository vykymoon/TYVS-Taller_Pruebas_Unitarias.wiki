# Reflexión Final

## Victor

Hacer TDD "de verdad" (no solo escribir tests después del código) me
cambió la forma de pensar el problema. Cuando implementé la regla de
duplicados (R6) me di cuenta de que `Registry` tenía que dejar de ser
un objeto sin memoria y empezar a guardar los ids ya registrados en un
`Set`. Eso no lo planeé de antes, fue la prueba la que me llevó ahí —
justo el punto del ciclo Rojo → Verde → Refactor: uno no diseña todo de
una vez, va construyendo a medida que las pruebas se lo piden.

Algo que casi paso por alto pero que resultó clave: el `@BeforeEach`
que ya venía de la iteración 2 (el que crea un `Registry` nuevo en cada
test) terminó siendo la razón por la que la regla de duplicados
funcionó bien. Si todas las pruebas compartieran la misma instancia, el
`Set` de ids se iría llenando entre pruebas y el resultado dependería
del orden en que corrieran — un bug clásico y horrible de detectar.
Ahí entendí por qué el refactor no es "opcional" ni solo cuestión de
que se vea bonito el código.

Si tuviera que mejorar algo, metería el `Set` de ids como un parámetro
del constructor en vez de crearlo adentro de `Registry`, para poder
simular fácilmente un historial de registros previos en las pruebas.

## Tiffany

Antes de este taller pensaba que una buena prueba era simplemente una
que pasara. Con las pruebas de mutación (PIT) me di cuenta de que eso
no basta: la cobertura de JaCoCo se veía bien, pero PIT encontró un
mutante que sobrevivió — cambió `p.getAge() < MIN_AGE` por
`p.getAge() <= MIN_AGE` en el código, y ninguna de mis pruebas se dio
cuenta, porque ninguna probaba exactamente el caso `edad = 0`.

O sea, tenía código "cubierto" pero no realmente verificado. Lo
documenté como defecto real en `defectos.md` y agregué la prueba que
faltaba (`shouldReturnUnderageWhenAgeIsZero`), y ahí sí el mutante
murió. Fue un caso concreto de "cobertura alta no significa pruebas
buenas", que hasta ahora solo había leído en teoría.

La lección que me llevo es que las clases de equivalencia sirven, pero
solo si uno de verdad prueba los bordes exactos, no solo "un caso de
cada grupo" elegido a la ligera.

## Nicolas

Trabajar con jqwik fue raro al principio porque uno no elige el caso a
probar, sino que describe una regla general ("para toda edad entre 0 y
17, el resultado debe ser UNDERAGE") y la herramienta se encarga de
generar cientos de combinaciones tratando de romperla. Es un cambio de
mentalidad: en vez de "yo elijo el ejemplo", es "yo defino la regla y
dejo que intenten tumbarla".

Lo que más me gustó fue el shrinking: cuando una propiedad fallaba,
jqwik no me tiraba el caso random feo que generó (edad rara, nombre sin
sentido, id gigante), sino que lo reducía al caso más simple posible
que seguía rompiendo la regla. Eso me ahorró bastante tiempo tratando
de entender por qué había fallado.

También me quedó claro por qué la cobertura y el mutation score son
cosas distintas: se puede ejecutar una línea de código sin que ninguna
prueba realmente verifique lo que hace esa línea. Las pruebas de
mutación te obligan a preguntarte no "¿pasó por aquí mi código?" sino
"¿si esto cambiara, alguna prueba se daría cuenta?".