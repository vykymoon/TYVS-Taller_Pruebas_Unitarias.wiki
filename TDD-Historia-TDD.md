# Historia TDD

Continuando desde la Iteración 2 del enunciado (regla "persona muerta", ya
resuelta en la parte guiada), se implementaron 4 reglas adicionales
siguiendo el ciclo **Red → Green → Refactor**.

## Ciclo 1 — R2: id inválido

**🔴 Rojo:** se agregó la prueba `shouldRejectWhenIdIsZeroOrNegative`,
esperando `INVALID` para `id = 0`. Falló porque `Registry` todavía no
validaba el id.

```java
@Test
public void shouldRejectWhenIdIsZeroOrNegative() {
    Person invalido = new Person("Luis", 0, 30, Gender.MALE, true);
    assertEquals(RegisterResult.INVALID, registry.registerVoter(invalido));
}
```

**🟢 Verde:** implementación mínima:
```java
if (p.getId() <= 0) {
    return RegisterResult.INVALID;
}
```

**🔵 Refactor:** ninguno necesario aún; la guarda es consistente con la de `null`.

---

## Ciclo 2 — R4: edad fuera de rango

**🔴 Rojo:** se agregó la constante `RegisterResult.INVALID_AGE` (no
existía) y la prueba `shouldRejectInvalidAgeOver120`. No compilaba hasta
agregar la constante al enum — un error de compilación también cuenta
como rojo.

**🟢 Verde:**
```java
if (p.getAge() < MIN_AGE || p.getAge() > MAX_AGE) {
    return RegisterResult.INVALID_AGE;
}
```

**🔵 Refactor:** se extrajeron las constantes `MIN_AGE = 0` y
`MAX_AGE = 120` en vez de usar números mágicos en la condición.

---

## Ciclo 3 — R5: menor de edad

**🔴 Rojo:** se agregó `RegisterResult.UNDERAGE` y la prueba
`shouldRejectUnderageAt17`, esperando `UNDERAGE` para edad 17.

**🟢 Verde:**
```java
if (p.getAge() < LEGAL_AGE) {
    return RegisterResult.UNDERAGE;
}
```

**🔵 Refactor:** se agregó la constante `LEGAL_AGE = 18` y se confirmó
el orden correcto de evaluación (edad inválida antes que menor de edad,
respetando R4 → R5 del enunciado).

---

## Ciclo 4 — R6: id duplicado

**🔴 Rojo:** se agregó `shouldRejectDuplicatedId`, registrando dos
personas con el mismo id y esperando `DUPLICATED` en el segundo intento.

**🟢 Verde:** se agregó un `Set<Integer>` de instancia para recordar
los ids ya registrados:
```java
private final Set<Integer> registrados = new HashSet<>();
```

**🔵 Refactor:** se confirmó que, gracias al `@BeforeEach` ya existente,
cada prueba recibe una instancia limpia de `Registry`. Esto es una
condición necesaria para que el `Set` funcione correctamente como
memoria por instancia y no se contamine entre pruebas — un buen
ejemplo de por qué el paso Refactor no es opcional.