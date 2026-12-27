---
titulo: "Las reglas · días 1 a 8"
curso: "365 demostraciones · Tomo 1: de la lógica a la probabilidad avanzada"
posicion: "Capítulo 01 de 52"
url: https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Las reglas · días 1 a 8

*Antes de demostrar algo hay que saber qué cuenta como demostración. Este capítulo fija las reglas del juego (proposiciones, conectivos, cuantificadores, reglas de inferencia) y con ellas resuelve los días 1 a 8, del contrarrecíproco al orden de los cuantificadores. Cada solución viene en cuatro capas: una figura, un laboratorio, la lista formal y la versión en Lean, que comprueba una computadora.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una alarma de casa promete: «si alguien abre la puerta, la alarma suena». Una noche la alarma no sonó. ¿Alguien abrió la puerta? Casi todo el mundo responde enseguida que no, y tiene razón. Pero ¿por qué tiene razón? Y si la alarma sí sonó, ¿podemos concluir que alguien abrió la puerta? Aquí ya no hay acuerdo: puede haberla disparado un gato.

Este capítulo convierte esas intuiciones en las reglas con que se juzgan los 365 días del libro.

**Cómo se usa el capítulo.** Primero viene la **teoría de apoyo**: las definiciones y las reglas, que no cuentan como día. Después vienen los **problemas**: el enunciado de cada día, su nivel, los días anteriores que puede usar y la técnica, que se ve solo si la pides. Intenta cada uno en papel antes de seguir. Al final están las **soluciones**, siempre disponibles, cada una en cuatro capas:

1. **Visual**: una figura con la idea y un párrafo que la explica.
2. **Interactiva**: un laboratorio. *La tabla* deja quitar hipótesis para ver qué falla; *Paso a paso* recorre la demostración línea por línea.
3. **Formal**: una lista numerada en la que cada línea tiene su justificación.
4. **En Lean**: la misma demostración escrita para **Lean** (un *proof assistant*, asistente de demostración), un programa que la revisa y no acepta ningún paso sin justificar. Para aprenderlo desde cero está el curso [Lean: demostraciones que se compilan](https://aaramirez.github.io/lean/01-primer-contacto.html); aquí basta con leer el código al lado de la lista formal.

## Teoría de apoyo

### Proposiciones y conectivos

**Definición 1.1** (proposición). Una **proposición** (*proposition*) es una afirmación que es verdadera o falsa, sin término medio. Sus dos **valores de verdad** (*truth values*) se escriben V y F.

«7 es primo» es una proposición (verdadera), y «2 + 2 = 5» también (falsa). En cambio, «¿llueve?» no lo es, porque es una pregunta, y «x > 3» tampoco mientras no se diga quién es x.

Las letras P, Q y R representan proposiciones cualesquiera. Con ellas se arman proposiciones más grandes mediante cinco **conectivos** (*connectives*):

**Definición 1.2** (conectivos). Para proposiciones P y Q:

- **negación** (*negation*) ¬P, «no P»: es V cuando P es F;
- **conjunción** (*conjunction*) P ∧ Q, «P y Q»: es V solo cuando las dos son V;
- **disyunción** (*disjunction*) P ∨ Q, «P o Q»: es V cuando al menos una es V (el «o» incluyente);
- **implicación** (*implication*) P ⇒ Q, «si P, entonces Q»: es F solo cuando P es V y Q es F. A P se le llama **antecedente** y a Q **consecuente**;
- **bicondicional** (*biconditional*) P ⇔ Q, «P si y solo si Q»: es V cuando P y Q tienen el mismo valor.

La **tabla de verdad** (*truth table*) de una fórmula tiene una fila por cada forma de dar valores a sus letras: 4 filas con dos letras, 8 con tres. Estas son las de los conectivos:

| P | Q | ¬P | P ∧ Q | P ∨ Q | P ⇒ Q | P ⇔ Q |
|---|---|---|---|---|---|---|
| V | V | F | V | V | V | V |
| V | F | F | F | V | F | F |
| F | V | V | F | V | V | F |
| F | F | V | F | F | V | V |

**Ejemplo 1.3**. La alarma: P es «alguien abre la puerta» y Q es «la alarma suena». La promesa P ⇒ Q solo se rompe en la segunda fila: alguien abrió y la alarma calló. Si nadie abrió (filas 3 y 4), la promesa no se rompe, suene o no suene la alarma.

**Observación 1.4**. La implicación no habla de causas. «Si 2 + 2 = 5, entonces la Luna es de queso» es verdadera, porque el antecedente es falso: una implicación solo promete algo cuando el antecedente se cumple.

### Equivalencia, tautología y contradicción

**Definición 1.5** (equivalencia lógica). Dos fórmulas A y B son **equivalentes** (*logically equivalent*) si tienen el mismo valor en todas las filas de su tabla de verdad. Una **tautología** (*tautology*) es una fórmula que vale V en todas las filas, y una **contradicción** (*contradiction*) es una que vale F en todas.

Por ejemplo, P ∨ ¬P es una tautología y P ∧ ¬P es una contradicción. En cambio, P ∧ Q y P no son equivalentes: en la fila P = V, Q = F, la primera es F y la segunda es V.

A y B son equivalentes justo cuando A ⇔ B es una tautología, y también cuando A ⇔ B se demuestra sin hipótesis con las reglas de abajo. Por eso un «A equivale a B» se resuelve de dos maneras: con la tabla, como la figura y el laboratorio de cada día, o con las reglas, como la capa formal y Lean.

En una demostración se llama **contradicción** a tener al mismo tiempo una proposición R y su negación ¬R.

### Cuantificadores

**Definición 1.6** (cuantificadores). Sea P(x) una afirmación sobre un elemento x de un conjunto fijo, el **universo** (*domain of discourse*). El **cuantificador universal** (*universal quantifier*) ∀x P(x), «para todo x, P(x)», es V si P(x) vale para cada elemento. El **cuantificador existencial** (*existential quantifier*) ∃x P(x), «existe x con P(x)», es V si P(x) vale para al menos uno. Ese elemento es un **testigo** (*witness*).

En el universo {1, 2, 3, 4}, «∃x, x > 3» es V, con testigo 4, y «∀x, x es par» es F: el 1 falla. Un ∀ sobre un universo infinito no se puede revisar caso por caso, y por eso los cuantificadores tienen reglas propias.

### Reglas de inferencia

Una **regla de inferencia** (*rule of inference*) autoriza a escribir una línea nueva a partir de otras ya escritas. Este libro admite sin demostrar las reglas de la lógica **clásica** (*classical logic*) de primer orden. Son estas:

*Diagrama: **Las reglas de inferencia en fichas.** Encima de la raya está lo que hace falta y debajo lo que se obtiene. Hay una regla para introducir y otra para eliminar cada conectivo. La doble negación lleva la marca «clásica» porque es la única que no viene de leer un conectivo.* ([ver el diagrama](https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-diagrama-2))

- **Modus ponens**: de P ⇒ Q y P sale Q.
- **Introducción y eliminación de ∧**: de P y Q sale P ∧ Q; de P ∧ Q sale P, y también Q.
- **Introducción de ∨**: de P sale P ∨ Q.
- **Eliminación de ∨, o por casos**: de P ∨ Q, si suponiendo P se llega a R y suponiendo Q también, sale R.
- **Introducción de ⇒**: si suponiendo P se llega a Q, sale P ⇒ Q. La suposición se **descarga** (*discharged*): deja de valer.
- **Introducción de ¬**: si suponiendo P se llega a una contradicción, sale ¬P, y P se descarga.
- **Doble negación** (clásica): de ¬¬P sale P. Equivale al **tercero excluido** (*law of excluded middle*), P ∨ ¬P, que también se usa.
- **Introducción de ⇔**: de P ⇒ Q y Q ⇒ P sale P ⇔ Q.
- **Eliminación de ∀**: de ∀x P(x) sale P(a) para cualquier a.
- **Generalización**: si se demuestra P(a) para un a **cualquiera**, del que ninguna hipótesis dice nada, sale ∀x P(x).
- **Introducción de ∃**: de P(a) sale ∃x P(x), con testigo a.
- **Eliminación de ∃**: de ∃x P(x) se dice «sea a tal que P(a)», con un nombre nuevo, y se sigue con ese a.

### Qué es una demostración

**Definición 1.7** (demostración). Una **demostración** (*proof*) es una lista numerada de afirmaciones en la que cada línea se justifica con una hipótesis, una definición, un axioma, una regla de inferencia, una línea anterior o un día anterior. La última línea es lo que se quería demostrar.

*Diagrama: **Una demostración, línea por línea.** Cada afirmación lleva su justificación, y el color de la etiqueta dice de qué tipo es. «Es claro» no está entre los seis tipos de justificación, así que esa línea no cuenta, aunque lo que dice sea cierto.* ([ver el diagrama](https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-diagrama-1))

En las tablas de las soluciones, cada suposición abre una **caja** que se marca con una barra │ a la izquierda. Todo lo que está dentro de la caja depende de esa suposición. Cuando se descarga (con la introducción de ⇒, la de ¬ o al terminar un caso), la caja se cierra y la barra desaparece. Nada de lo que estaba dentro se puede usar afuera, salvo la línea que la cierra.

## Problemas

El nivel va del 1 (sale de las definiciones) al 5 (demostración larga). «Usa» dice qué días puedes citar, además de la teoría de apoyo, y «Abre», qué días lo usarán.

### Día 1. El contrarrecíproco

**Enunciado**

(P ⇒ Q) equivale a (¬Q ⇒ ¬P).

**Nivel** 1 · **Usa:** ningún día; solo la teoría de apoyo · **Abre:** días 12, 44 y 106.

**Pista.** Técnica: tabla de verdad. ¿En qué fila es falsa cada lado? Para la versión con reglas, demuestra las dos implicaciones; la vuelta necesita la doble negación.

### Día 2. El recíproco es otra afirmación

**Enunciado**

P ⇒ Q no equivale a Q ⇒ P; P ⇔ Q equivale a tener las dos.

**Nivel** 1 · **Usa:** ningún día · **Abre:** ninguno todavía; es la vacuna contra el error más común al leer un «si… entonces».

**Pista.** Técnica: tabla de verdad. Para «no equivale» basta una fila en que difieran. Para la segunda parte, revisa las cuatro filas.

### Día 3. De Morgan para proposiciones

**Enunciado**

¬(P ∧ Q) equivale a ¬P ∨ ¬Q, y ¬(P ∨ Q) equivale a ¬P ∧ ¬Q.

**Nivel** 1 · **Usa:** ningún día · **Abre:** ningún día lo cita directamente; su versión para conjuntos es el día 24, De Morgan para familias.

**Pista.** Técnica: tabla de verdad. Con reglas, la ida de la primera ley pide distinguir si P vale o no (tercero excluido).

### Día 4. Encadenar implicaciones

**Enunciado**

Si P ⇒ Q y Q ⇒ R, entonces P ⇒ R.

**Nivel** 1 · **Usa:** ningún día · **Abre:** día 21.

**Pista.** Técnica: prueba directa. Supón P y avanza.

### Día 5. Demostrar por casos

**Enunciado**

(P ∨ Q) ⇒ R equivale a (P ⇒ R) ∧ (Q ⇒ R).

**Nivel** 1 · **Usa:** ningún día · **Abre:** días 11, 13, 16, 23, 25, 34, 35 y 87.

**Pista.** Técnica: doble implicación. Demuestra cada dirección por separado; la vuelta es la eliminación de ∨.

### Día 6. La reducción al absurdo

**Enunciado**

Si suponer ¬P lleva a una contradicción, entonces P.

**Nivel** 1 · **Usa:** ningún día · **Abre:** días 7, 11, 17, 18, 19, 39, 101 y 121.

**Pista.** Técnica: tabla de verdad. Escribe la hipótesis como ¬P ⇒ (R ∧ ¬R). Con reglas: introducción de ¬ y doble negación.

### Día 7. Negar cuantificadores

**Enunciado**

¬∀x P(x) equivale a ∃x ¬P(x), y ¬∃x P(x) equivale a ∀x ¬P(x).

**Nivel** 2 · **Usa:** día 6 · **Abre:** días 8, 20, 24, 28, 106, 126, 130, 167 y 285.

**Pista.** Técnica: absurdo. Aquí ya no hay tabla de verdad: el universo puede ser infinito. Para la ida de la primera ley, supón que no existe ningún x con ¬P(x) y demuestra ∀x P(x).

### Día 8. El orden de los cuantificadores

**Enunciado**

∃x ∀y P(x, y) implica ∀y ∃x P(x, y), y el recíproco es falso.

**Nivel** 2 · **Usa:** día 7 · **Abre:** día 28.

**Pista.** Técnica: directa y contraejemplo. Para el recíproco, piensa en «toda persona tiene una madre» contra «hay alguien que es madre de todos».

## Soluciones

### Día 1. El contrarrecíproco

**Visual.**

*Diagrama: **Misma columna, misma afirmación.** P ⇒ Q y ¬Q ⇒ ¬P son falsas en una sola fila, y es la misma: P verdadera y Q falsa. Las dos prohíben exactamente lo mismo, «P sin Q».* ([ver el diagrama](https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-dia-1))

Una implicación es una prohibición: P ⇒ Q prohíbe que pase P sin Q. ¿Qué prohíbe ¬Q ⇒ ¬P? Que pase ¬Q sin ¬P, es decir, que Q falle y P se cumpla: otra vez «P sin Q». Las dos frases prohíben la misma fila, así que dicen lo mismo. En la alarma, «si abren, suena» es lo mismo que «si no sonó, nadie abrió». El recíproco «si suena, abrieron» prohíbe otra cosa, y de él se ocupa el día 2.

**Interactiva.**

> **Laboratorio interactivo: El contrarrecíproco, en tabla y paso a paso**
>
> En *La tabla*, compara P ⇒ Q con su contrarrecíproco, con su recíproco y con su inverso. En *Paso a paso*, avanza por las 18 líneas y mira cómo se abren y se cierran las cajas.
>
> Cada fila es una forma de dar valores a las letras. Las filas en que las dos fórmulas difieren se marcan.
>
> Se usa en la página: https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-lab-1

**Formal.**

**(P ⇒ Q) ⇔ (¬Q ⇒ ¬P)**

| Línea | Afirmación | Justificación |
|---|---|---|
| 1 | │ P ⇒ Q | Hipótesis de la ida |
| 2 | │ │ ¬Q | Hipótesis para la implicación |
| 3 | │ │ │ P | Hipótesis para la negación |
| 4 | │ │ │ Q | Modus ponens, líneas 1 y 3 |
| 5 | │ │ │ Contradicción: Q y ¬Q | Líneas 2 y 4 |
| 6 | │ │ ¬P | Introducción de ¬, líneas 3 a 5 |
| 7 | │ ¬Q ⇒ ¬P | Introducción de ⇒, líneas 2 a 6 |
| 8 | (P ⇒ Q) ⇒ (¬Q ⇒ ¬P) | Introducción de ⇒, líneas 1 a 7 |
| 9 | │ ¬Q ⇒ ¬P | Hipótesis de la vuelta |
| 10 | │ │ P | Hipótesis para la implicación |
| 11 | │ │ │ ¬Q | Hipótesis para la negación |
| 12 | │ │ │ ¬P | Modus ponens, líneas 9 y 11 |
| 13 | │ │ │ Contradicción: P y ¬P | Líneas 10 y 12 |
| 14 | │ │ ¬¬Q | Introducción de ¬, líneas 11 a 13 |
| 15 | │ │ Q | Doble negación, línea 14 |
| 16 | │ P ⇒ Q | Introducción de ⇒, líneas 10 a 15 |
| 17 | (¬Q ⇒ ¬P) ⇒ (P ⇒ Q) | Introducción de ⇒, líneas 9 a 16 |
| 18 | (P ⇒ Q) ⇔ (¬Q ⇒ ¬P) | Introducción de ⇔, líneas 8 y 17 |

La ida (líneas 1 a 8) no usa nada clásico; la vuelta necesita la doble negación (línea 15).

**En Lean.**

```
theorem dia001_contrarreciproco (P Q : Prop) : (P → Q) → ¬Q → ¬P := by
  intro hpq hnq hp
  exact hnq (hpq hp)

theorem dia001_equivalencia (P Q : Prop) : (P → Q) ↔ (¬Q → ¬P) := by
  constructor
  · exact dia001_contrarreciproco P Q
  · intro h hp
    apply Classical.byContradiction
    intro hnq
    exact h hnq hp
```

En Lean, `→` es ⇒, `↔` es ⇔ y `¬Q` es, por definición, «Q lleva a algo falso». El primer teorema es la ida, y con este nombre lo usa el curso de Lean. `intro hpq hnq hp` abre las tres suposiciones de las líneas 1 a 3 y les da nombre, y `exact hnq (hpq hp)` hace las líneas 4 y 5: `hpq hp` es el modus ponens que da Q, y `hnq` aplicado a Q es la contradicción. El segundo teorema empieza por la línea 18: `constructor` parte el ⇔ en sus dos direcciones. La ida se resuelve citando el primer teorema, como un día anterior. En la vuelta, `Classical.byContradiction` es la doble negación de la línea 15: pide demostrar que ¬Q lleva a una contradicción.

### Día 2. El recíproco es otra afirmación

**Visual.**

*Diagrama: **Cada implicación prohíbe una casilla.** P ⇒ Q prohíbe la casilla «P sin Q», y su recíproco Q ⇒ P prohíbe otra, «Q sin P». P ⇔ Q prohíbe las dos a la vez, y por eso es lo mismo que pedir las dos implicaciones.* ([ver el diagrama](https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-dia-2))

P ⇒ Q y Q ⇒ P prohíben casillas distintas, así que no dicen lo mismo: en la casilla «Q sin P» la primera se cumple y la segunda no. Con la alarma: «si abren, suena» no impide que suene sin que nadie abra, que es justo lo que prohíbe «si suena, abrieron». Pedir las dos implicaciones es prohibir las dos casillas, y eso hace P ⇔ Q: solo deja las casillas donde P y Q coinciden.

**Interactiva.**

> **Laboratorio interactivo: Recíproco y bicondicional**
>
> Compara P ⇒ Q con su recíproco y busca la fila que los separa; después compara P ⇔ Q con las dos implicaciones juntas y con una sola.
>
> Cada fila es una forma de dar valores a las letras. Las filas en que las dos fórmulas difieren se marcan.
>
> Se usa en la página: https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-lab-2

**Formal.**

**El recíproco es otra afirmación**

| Línea | Afirmación | Justificación |
|---|---|---|
| 1 | Sea P una proposición falsa y Q una verdadera; por ejemplo, P: «2 + 2 = 5» y Q: «2 + 2 = 4». | Se elige un caso particular (un contraejemplo) |
| 2 | P ⇒ Q es verdadera. | Definición de ⇒ (tabla de verdad): el antecedente P es falso, línea 1 |
| 3 | Q ⇒ P es falsa. | Definición de ⇒: Q es verdadera y P es falsa, línea 1 |
| 4 | P ⇒ Q y Q ⇒ P tienen distinto valor en este caso. | Líneas 2 y 3 |
| 5 | P ⇒ Q no equivale a Q ⇒ P. | Definición de equivalencia (mismo valor en todos los casos), línea 4 |

**P ⇔ Q equivale a tener las dos**

| Línea | Afirmación | Justificación |
|---|---|---|
| 6 | P = V, Q = V: P ⇔ Q es V, y (P ⇒ Q) ∧ (Q ⇒ P) es V. | Definiciones de ⇔, ⇒ y ∧ |
| 7 | P = V, Q = F: P ⇔ Q es F, y P ⇒ Q es F, así que la conjunción es F. | Definiciones de ⇔, ⇒ y ∧ |
| 8 | P = F, Q = V: P ⇔ Q es F, y Q ⇒ P es F, así que la conjunción es F. | Definiciones de ⇔, ⇒ y ∧ |
| 9 | P = F, Q = F: P ⇔ Q es V, y (P ⇒ Q) ∧ (Q ⇒ P) es V. | Definiciones de ⇔, ⇒ y ∧ |
| 10 | Las dos fórmulas tienen el mismo valor en los cuatro casos. | Líneas 6 a 9 |
| 11 | (P ⇔ Q) equivale a (P ⇒ Q) ∧ (Q ⇒ P). | Definición de equivalencia, línea 10: no hay otros casos |

La primera parte es un **contraejemplo** (*counterexample*): basta un caso en que difieren. La segunda revisa los cuatro casos, que son todos.

**En Lean.**

```
theorem dia002_iff (P Q : Prop) : (P ↔ Q) ↔ (P → Q) ∧ (Q → P) := by
  constructor
  · intro h
    exact ⟨h.mp, h.mpr⟩
  · intro h
    exact ⟨h.1, h.2⟩

theorem dia002_reciproco : ¬ ∀ P Q : Prop, (P → Q) → (Q → P) := by
  intro h
  have hpq : False → True := fun _ => trivial
  exact h False True hpq trivial
```

En Lean, `P ↔ Q` está hecho de dos piezas, `h.mp : P → Q` y `h.mpr : Q → P`, así que `dia002_iff` solo desarma y vuelve a armar el par: Lean no revisa tablas, y las líneas 6 a 11 las hace la definición de `↔`. `dia002_reciproco` dice que no **toda** implicación vale al revés, con el contraejemplo de la línea 1: P := `False`, Q := `True`. `False → True` se cumple (línea 2), y si el recíproco valiera siempre, de `True` saldría `False` (líneas 3 a 5).

### Día 3. De Morgan para proposiciones

**Visual.**

*Diagrama: **Negar intercambia «y» con «o».** Fuera de la zona común de P y Q quedan los puntos que están fuera de P o fuera de Q (primera ley). Fuera de la unión quedan los que están fuera de P y también fuera de Q (segunda ley).* ([ver el diagrama](https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-dia-3))

Piensa en cada proposición como la región donde es verdadera. «No (P y Q)» es lo que queda fuera de la zona común, y para estar ahí basta faltar a uno: fuera de P **o** fuera de Q. «No (P o Q)» es lo que queda fuera de los dos a la vez: fuera de P **y** fuera de Q. Si la alarma promete «sonar y encender la luz», falla cuando no suena o cuando no enciende la luz; no hace falta que fallen las dos.

**Interactiva.**

> **Laboratorio interactivo: Las dos leyes de De Morgan**
>
> Compara cada lado de las dos leyes y prueba también el error frecuente, negar «P y Q» como «no P y no Q». En *Paso a paso*, elige la ley.
>
> Cada fila es una forma de dar valores a las letras. Las filas en que las dos fórmulas difieren se marcan.
>
> Se usa en la página: https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-lab-3

**Formal.**

**¬(P ∧ Q) ⇔ ¬P ∨ ¬Q**

| Línea | Afirmación | Justificación |
|---|---|---|
| 1 | │ ¬(P ∧ Q) | Hipótesis de la ida |
| 2 | │ P ∨ ¬P | Tercero excluido |
| 3 | │ │ P | Hipótesis del primer caso |
| 4 | │ │ │ Q | Hipótesis para la negación |
| 5 | │ │ │ P ∧ Q | Introducción de ∧, líneas 3 y 4 |
| 6 | │ │ │ Contradicción: P ∧ Q y ¬(P ∧ Q) | Líneas 1 y 5 |
| 7 | │ │ ¬Q | Introducción de ¬, líneas 4 a 6 |
| 8 | │ │ ¬P ∨ ¬Q | Introducción de ∨, línea 7 |
| 9 | │ │ ¬P | Hipótesis del segundo caso |
| 10 | │ │ ¬P ∨ ¬Q | Introducción de ∨, línea 9 |
| 11 | │ ¬P ∨ ¬Q | Eliminación de ∨ (por casos): línea 2, casos 3 a 8 y 9 a 10 |
| 12 | │ ¬P ∨ ¬Q | Hipótesis de la vuelta |
| 13 | │ │ P ∧ Q | Hipótesis para la negación |
| 14 | │ │ │ ¬P | Hipótesis del primer caso (línea 12) |
| 15 | │ │ │ Contradicción: P (eliminación de ∧, línea 13) y ¬P | Eliminación de ∧, líneas 13 y 14 |
| 16 | │ │ │ ¬Q | Hipótesis del segundo caso (línea 12) |
| 17 | │ │ │ Contradicción: Q (eliminación de ∧, línea 13) y ¬Q | Eliminación de ∧, líneas 13 y 16 |
| 18 | │ │ Contradicción | Eliminación de ∨: línea 12, casos 14 a 15 y 16 a 17 |
| 19 | │ ¬(P ∧ Q) | Introducción de ¬, líneas 13 a 18 |
| 20 | ¬(P ∧ Q) ⇔ ¬P ∨ ¬Q | Introducción de ⇔: ida en 1 a 11, vuelta en 12 a 19 |

**¬(P ∨ Q) ⇔ ¬P ∧ ¬Q**

| Línea | Afirmación | Justificación |
|---|---|---|
| 21 | │ ¬(P ∨ Q) | Hipótesis de la ida |
| 22 | │ │ P | Hipótesis para la negación |
| 23 | │ │ P ∨ Q | Introducción de ∨, línea 22 |
| 24 | │ │ Contradicción: P ∨ Q y ¬(P ∨ Q) | Líneas 21 y 23 |
| 25 | │ ¬P | Introducción de ¬, líneas 22 a 24 |
| 26 | │ │ Q | Hipótesis para la negación |
| 27 | │ │ P ∨ Q | Introducción de ∨, línea 26 |
| 28 | │ │ Contradicción: P ∨ Q y ¬(P ∨ Q) | Líneas 21 y 27 |
| 29 | │ ¬Q | Introducción de ¬, líneas 26 a 28 |
| 30 | │ ¬P ∧ ¬Q | Introducción de ∧, líneas 25 y 29 |
| 31 | │ ¬P ∧ ¬Q | Hipótesis de la vuelta |
| 32 | │ │ P ∨ Q | Hipótesis para la negación |
| 33 | │ │ │ P | Hipótesis del primer caso (línea 32) |
| 34 | │ │ │ Contradicción: P y ¬P (eliminación de ∧, línea 31) | Eliminación de ∧, líneas 31 y 33 |
| 35 | │ │ │ Q | Hipótesis del segundo caso (línea 32) |
| 36 | │ │ │ Contradicción: Q y ¬Q (eliminación de ∧, línea 31) | Eliminación de ∧, líneas 31 y 35 |
| 37 | │ │ Contradicción | Eliminación de ∨: línea 32, casos 33 a 34 y 35 a 36 |
| 38 | │ ¬(P ∨ Q) | Introducción de ¬, líneas 32 a 37 |
| 39 | ¬(P ∨ Q) ⇔ ¬P ∧ ¬Q | Introducción de ⇔: ida en 21 a 30, vuelta en 31 a 38 |

La ida de la primera ley (líneas 1 a 11) es la única parte que necesita algo clásico: para elegir cuál de ¬P o ¬Q vale, se usa el tercero excluido en la línea 2. Las otras tres direcciones salen solo de las reglas de los conectivos.

**En Lean.**

```
theorem dia003_de_morgan_y (P Q : Prop) : ¬(P ∧ Q) ↔ ¬P ∨ ¬Q := by
  constructor
  · intro h
    cases Classical.em P with
    | inl hp =>
      right
      intro hq
      exact h ⟨hp, hq⟩
    | inr hnp =>
      left
      exact hnp
  · intro h hpq
    cases h with
    | inl hnp => exact hnp hpq.1
    | inr hnq => exact hnq hpq.2

theorem dia003_de_morgan_o (P Q : Prop) : ¬(P ∨ Q) ↔ ¬P ∧ ¬Q := by
  constructor
  · intro h
    constructor
    · intro hp
      exact h (Or.inl hp)
    · intro hq
      exact h (Or.inr hq)
  · intro h hpq
    cases hpq with
    | inl hp => exact h.1 hp
    | inr hq => exact h.2 hq
```

`Classical.em P` es el tercero excluido de la línea 2, y `cases … with | inl … | inr …` abre los casos (líneas 3 y 9). `right` y `left` eligen qué lado del ∨ demostrar (líneas 8 y 10). `⟨hp, hq⟩` arma la conjunción (línea 5) y `hpq.1`, `hpq.2` la desarman (líneas 15 y 17).

### Día 4. Encadenar implicaciones

**Visual.**

*Diagrama: **Implicar es estar dentro.** Si los casos donde vale P están dentro de los casos donde vale Q, y estos dentro de los de R, todo punto de P está en R. P ⇒ Q y Q ⇒ R se encadenan en P ⇒ R.* ([ver el diagrama](https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-dia-4))

P ⇒ Q dice que la región de P está dentro de la de Q: no hay casos de P sin Q. Si además Q está dentro de R, P queda dentro de R. Con la alarma: «si abren, suena» y «si suena, llega el vigilante» dan «si abren, llega el vigilante». Este encadenamiento es el que hace posibles las demostraciones largas, y vuelve en el día 21 como la transitividad de la inclusión.

**Interactiva.**

> **Laboratorio interactivo: La cadena y el eslabón que falta**
>
> Quita una de las dos hipótesis y busca la fila en que P ⇒ R falla.
>
> Hipótesis (quita una para ver qué pasa):
>
> Se resaltan las filas donde valen todas las hipótesis activas; en rojo, las que además hacen falsa la conclusión.
>
> Se usa en la página: https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-lab-4

**Formal.**

**Si P ⇒ Q y Q ⇒ R, entonces P ⇒ R**

| Línea | Afirmación | Justificación |
|---|---|---|
| 1 | │ P ⇒ Q | Hipótesis |
| 2 | │ │ Q ⇒ R | Hipótesis |
| 3 | │ │ │ P | Hipótesis para la implicación |
| 4 | │ │ │ Q | Modus ponens, líneas 1 y 3 |
| 5 | │ │ │ R | Modus ponens, líneas 2 y 4 |
| 6 | │ │ P ⇒ R | Introducción de ⇒, líneas 3 a 5 |

**En Lean.**

```
theorem dia004_silogismo (P Q R : Prop) : (P → Q) → (Q → R) → P → R := by
  intro hpq hqr hp
  have hq : Q := hpq hp
  exact hqr hq
```

`intro hpq hqr hp` son las líneas 1 a 3. `have hq : Q := hpq hp` escribe una línea intermedia con nombre: la línea 4, el modus ponens. `exact hqr hq` es la línea 5 y cierra la meta. La línea 6 no tiene táctica: Lean descarga P solo, al ver que la meta era una implicación y que se introdujo su antecedente.

### Día 5. Demostrar por casos

**Visual.**

*Diagrama: **Dos caminos, el mismo destino.** De P ∨ Q salen dos caminos, el caso P y el caso Q, y los dos llegan a R. Entonces R vale, aunque no se sepa cuál camino se tomó.* ([ver el diagrama](https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-dia-5))

Saber P ∨ Q no dice cuál vale. Para llegar a R hay que llegar por los dos caminos, y eso pide (P ⇒ R) ∧ (Q ⇒ R). Al revés: si P ∨ Q basta para R, P sola basta (porque da P ∨ Q), y Q sola también. Con la alarma: «si abren la puerta o la ventana, suena» es lo mismo que «si abren la puerta, suena, y si abren la ventana, suena». Una trampa común es cambiar el «o» por un «y»: el laboratorio muestra que entonces la equivalencia se rompe.

**Interactiva.**

> **Laboratorio interactivo: Por casos, con tres letras**
>
> Compara (P ∨ Q) ⇒ R con (P ⇒ R) ∧ (Q ⇒ R) en las 8 filas; después prueba el error de cambiar ∨ por ∧, y el de revisar un solo caso.
>
> Cada fila es una forma de dar valores a las letras. Las filas en que las dos fórmulas difieren se marcan.
>
> Se usa en la página: https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-lab-5

**Formal.**

**(P ∨ Q ⇒ R) ⇔ (P ⇒ R) ∧ (Q ⇒ R)**

| Línea | Afirmación | Justificación |
|---|---|---|
| 1 | │ P ∨ Q ⇒ R | Hipótesis de la ida |
| 2 | │ │ P | Hipótesis para la implicación |
| 3 | │ │ P ∨ Q | Introducción de ∨, línea 2 |
| 4 | │ │ R | Modus ponens, líneas 1 y 3 |
| 5 | │ P ⇒ R | Introducción de ⇒, líneas 2 a 4 |
| 6 | │ │ Q | Hipótesis para la implicación |
| 7 | │ │ P ∨ Q | Introducción de ∨, línea 6 |
| 8 | │ │ R | Modus ponens, líneas 1 y 7 |
| 9 | │ Q ⇒ R | Introducción de ⇒, líneas 6 a 8 |
| 10 | │ (P ⇒ R) ∧ (Q ⇒ R) | Introducción de ∧, líneas 5 y 9 |
| 11 | │ (P ⇒ R) ∧ (Q ⇒ R) | Hipótesis de la vuelta |
| 12 | │ │ P ∨ Q | Hipótesis para la implicación |
| 13 | │ │ │ P | Hipótesis del primer caso (línea 12) |
| 14 | │ │ │ R | Eliminación de ∧ en la línea 11 (P ⇒ R) y modus ponens con la línea 13 |
| 15 | │ │ │ Q | Hipótesis del segundo caso (línea 12) |
| 16 | │ │ │ R | Eliminación de ∧ en la línea 11 (Q ⇒ R) y modus ponens con la línea 15 |
| 17 | │ │ R | Eliminación de ∨: línea 12, casos 13 a 14 y 15 a 16 |
| 18 | │ P ∨ Q ⇒ R | Introducción de ⇒, líneas 12 a 17 |
| 19 | (P ∨ Q ⇒ R) ⇔ (P ⇒ R) ∧ (Q ⇒ R) | Introducción de ⇔: ida en 1 a 10, vuelta en 11 a 18 |

**En Lean.**

```
theorem dia005_casos (P Q R : Prop) : (P ∨ Q → R) ↔ (P → R) ∧ (Q → R) := by
  constructor
  · intro h
    constructor
    · intro hp
      exact h (Or.inl hp)
    · intro hq
      exact h (Or.inr hq)
  · intro h hpq
    cases hpq with
    | inl hp => exact h.1 hp
    | inr hq => exact h.2 hq
```

El segundo `constructor` parte la meta (P ⇒ R) ∧ (Q ⇒ R) en sus dos mitades: es la introducción de ∧ de la línea 10, que Lean hace antes que las mitades. `exact h (Or.inl hp)` junta las líneas 3 y 4. En la vuelta, `cases hpq with` es la eliminación de ∨ de la línea 17: cada rama recibe su caso y lo resuelve con `h.1` o `h.2`.

### Día 6. La reducción al absurdo

**Visual.**

*Diagrama: **Una rama que se cierra sola.** Se supone ¬P y se razona hasta chocar con R y ¬R al mismo tiempo. Esa rama queda cerrada, así que ¬P no puede valer, y entonces vale P.* ([ver el diagrama](https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-dia-6))

Para demostrar P, a veces conviene explorar el mundo en que P es falsa. Si ahí se llega a decir algo y lo contrario, ese mundo es imposible, y la lógica clásica concluye que P es verdadera: no hay una tercera opción. La tabla lo confirma: ¬P ⇒ (R ∧ ¬R) solo es verdadera en las filas en que P vale. Este día se usa muchísimo: con él se demostrará que √2 es irracional (día 17) y que hay más subconjuntos que elementos (día 39).

**Interactiva.**

> **Laboratorio interactivo: El absurdo, en tabla y paso a paso**
>
> Con la hipótesis activa, solo quedan las filas en que P vale. Quítala y mira qué fila aparece.
>
> Hipótesis (quita una para ver qué pasa):
>
> Se resaltan las filas donde valen todas las hipótesis activas; en rojo, las que además hacen falsa la conclusión.
>
> Se usa en la página: https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-lab-6

**Formal.**

**Si ¬P lleva a una contradicción, entonces P**

| Línea | Afirmación | Justificación |
|---|---|---|
| 1 | │ ¬P ⇒ (R ∧ ¬R) | Hipótesis |
| 2 | │ │ ¬P | Hipótesis para la negación |
| 3 | │ │ R ∧ ¬R | Modus ponens, líneas 1 y 2 |
| 4 | │ │ R | Eliminación de ∧, línea 3 |
| 5 | │ │ ¬R | Eliminación de ∧, línea 3 |
| 6 | │ │ Contradicción: R y ¬R | Líneas 4 y 5 |
| 7 | │ ¬¬P | Introducción de ¬, líneas 2 a 6 |
| 8 | │ P | Doble negación, línea 7 |

La línea 7 sale de las reglas de los conectivos, y solo dice que ¬P es imposible. El paso de ¬¬P a P (línea 8) es la doble negación, la regla clásica: sin ella, el absurdo demostraría ¬¬P pero no P.

**En Lean.**

```
theorem dia006_absurdo (P : Prop) : (¬P → False) → P := by
  intro h
  apply Classical.byContradiction
  intro hnp
  exact h hnp

theorem dia006_contradiccion (P R : Prop) : (¬P → R ∧ ¬R) → P := by
  intro h
  apply dia006_absurdo
  intro hnp
  have hr : R ∧ ¬R := h hnp
  exact hr.2 hr.1
```

En Lean, `False` es la proposición que nunca vale, y una contradicción es llegar a ella. Por eso `dia006_absurdo`, el nombre que usa el curso de Lean, escribe la hipótesis como `¬P → False`. `Classical.byContradiction` cambia la meta P por «de ¬P sale `False`»: es la doble negación de la línea 8. `dia006_contradiccion` es el enunciado tal como está en la tabla. Usa el teorema anterior (`apply dia006_absurdo`), saca R ∧ ¬R con la línea 3 y la convierte en `False` aplicando `hr.2 : ¬R` a `hr.1 : R` (líneas 4 a 6).

### Día 7. Negar cuantificadores

**Visual.**

*Diagrama: **Negar un «para todo» es encontrar a alguien que falla.** Arriba, no todos cumplen P porque x₃ falla, y x₃ es el testigo de ∃x ¬P(x). Abajo, nadie cumple P, que es lo mismo que decir que todos fallan.* ([ver el diagrama](https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-dia-7))

«No todos los vecinos pagaron» dice exactamente que **alguno** no pagó, y para comprobarlo basta señalar a uno. «Nadie pagó» dice que **cada** vecino no pagó. Al pasar la negación a través de un cuantificador, ∀ se vuelve ∃ y ∃ se vuelve ∀. En un universo finito se puede revisar caso por caso, y el laboratorio lo hace con hasta seis elementos. En un universo infinito ya no hay tabla, y la demostración necesita el día 6.

**Interactiva.**

> **Laboratorio interactivo: Un universo pequeño**
>
> Marca qué elementos cumplen P y mira el testigo. Prueba con el universo vacío. El laboratorio revisa además todas las formas de marcar los elementos.
>
> Toca un elemento para cambiar si cumple P (✓) o no (✗).
>
> Las dos leyes del día 7, evaluadas en el universo que armaste.
>
> Se usa en la página: https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-lab-7

**Formal.**

**¬∀x P(x) ⇔ ∃x ¬P(x)**

| Línea | Afirmación | Justificación |
|---|---|---|
| 1 | │ ¬∀x P(x) | Hipótesis de la ida |
| 2 | │ │ ¬∃x ¬P(x) | Hipótesis para el absurdo |
| 3 | │ │ │ Sea a un elemento cualquiera. | Generalización: a no aparece en ninguna hipótesis |
| 4 | │ │ │ │ ¬P(a) | Hipótesis para el absurdo |
| 5 | │ │ │ │ ∃x ¬P(x) | Introducción de ∃, línea 4, con testigo a |
| 6 | │ │ │ │ Contradicción: ∃x ¬P(x) y ¬∃x ¬P(x) | Líneas 2 y 5 |
| 7 | │ │ │ P(a) | «La reducción al absurdo» (día 6), líneas 4 a 6 |
| 8 | │ │ ∀x P(x) | Generalización, líneas 3 a 7 |
| 9 | │ │ Contradicción: ∀x P(x) y ¬∀x P(x) | Líneas 1 y 8 |
| 10 | │ ∃x ¬P(x) | «La reducción al absurdo» (día 6), líneas 2 a 9 |
| 11 | │ ∃x ¬P(x) | Hipótesis de la vuelta |
| 12 | │ │ ∀x P(x) | Hipótesis para la negación |
| 13 | │ │ │ Sea a con ¬P(a). | Eliminación de ∃, línea 11 |
| 14 | │ │ │ P(a) | Eliminación de ∀, línea 12 |
| 15 | │ │ │ Contradicción: P(a) y ¬P(a) | Líneas 13 y 14 |
| 16 | │ ¬∀x P(x) | Introducción de ¬, líneas 12 a 15 |
| 17 | ¬∀x P(x) ⇔ ∃x ¬P(x) | Introducción de ⇔: ida en 1 a 10, vuelta en 11 a 16 |

**¬∃x P(x) ⇔ ∀x ¬P(x)**

| Línea | Afirmación | Justificación |
|---|---|---|
| 18 | │ ¬∃x P(x) | Hipótesis de la ida |
| 19 | │ │ Sea a un elemento cualquiera. | Generalización: a no aparece en ninguna hipótesis |
| 20 | │ │ │ P(a) | Hipótesis para la negación |
| 21 | │ │ │ ∃x P(x) | Introducción de ∃, línea 20, con testigo a |
| 22 | │ │ │ Contradicción: ∃x P(x) y ¬∃x P(x) | Líneas 18 y 21 |
| 23 | │ │ ¬P(a) | Introducción de ¬, líneas 20 a 22 |
| 24 | │ ∀x ¬P(x) | Generalización, líneas 19 a 23 |
| 25 | │ ∀x ¬P(x) | Hipótesis de la vuelta |
| 26 | │ │ ∃x P(x) | Hipótesis para la negación |
| 27 | │ │ │ Sea a con P(a). | Eliminación de ∃, línea 26 |
| 28 | │ │ │ ¬P(a) | Eliminación de ∀, línea 25 |
| 29 | │ │ │ Contradicción: P(a) y ¬P(a) | Líneas 27 y 28 |
| 30 | │ ¬∃x P(x) | Introducción de ¬, líneas 26 a 29 |
| 31 | ¬∃x P(x) ⇔ ∀x ¬P(x) | Introducción de ⇔: ida en 18 a 24, vuelta en 25 a 30 |

Solo la ida de la primera ley (líneas 1 a 10) usa el absurdo, dos veces: para conseguir P(a) y para conseguir el testigo. En las líneas 3 y 19, «sea a un elemento cualquiera» abre la caja de la generalización: ninguna hipótesis habla de a, y por eso lo que vale para a vale para todos.

**En Lean.**

```
theorem dia007_no_para_todo {α : Type} (P : α → Prop) : (¬∀ x, P x) ↔ ∃ x, ¬P x := by
  constructor
  · intro h
    apply Classical.byContradiction
    intro hn
    apply h
    intro x
    apply Classical.byContradiction
    intro hx
    exact hn ⟨x, hx⟩
  · intro h hall
    cases h with
    | intro x hx => exact hx (hall x)

theorem dia007_no_existe {α : Type} (P : α → Prop) : (¬∃ x, P x) ↔ ∀ x, ¬P x := by
  constructor
  · intro h x hx
    exact h ⟨x, hx⟩
  · intro h hex
    cases hex with
    | intro x hx => exact h x hx
```

`{α : Type}` es el universo y `P : α → Prop` da una proposición por elemento. Los dos `Classical.byContradiction` son los absurdos de las líneas 2 y 4. `apply h` vale la pena mirarlo: si la meta es `False` y `h` dice «∀x P(x) lleva a `False`», basta demostrar ∀x P(x). Es la contradicción de la línea 9, puesta al principio. `intro x` es la generalización: introduce un elemento sin decir nada de él (líneas 3 y 19). `⟨x, hx⟩` arma un ∃ con su testigo (líneas 5 y 21) y `cases h with | intro x hx` lo desarma (líneas 13 y 27).

### Día 8. El orden de los cuantificadores

**Visual.**

*Diagrama: **Una fila llena contra una marca por columna.** Cada casilla dice si vale P(x, y). A la izquierda, la fila de x2 está llena: ese x sirve para todos los y, y por eso cada columna tiene su marca. A la derecha, con la diagonal «x = y», cada columna tiene su marca, pero ninguna fila está llena: el recíproco falla.* ([ver el diagrama](https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-dia-8))

Escribe P(x, y) en una cuadrícula: filas para los x, columnas para los y, y una marca donde P vale. ∃x ∀y P(x, y) dice que **una fila está llena**: hay un x que sirve para todos los y a la vez. ∀y ∃x P(x, y) dice algo más débil, que **cada columna tiene alguna marca**: para cada y hay un x, que puede cambiar de una columna a otra. Una fila llena pone una marca en cada columna, así que la primera implica la segunda. Al revés no: «toda persona tiene una madre» (cada columna tiene su marca) no dice que «hay alguien que es madre de todos» (una fila llena). En la cuadrícula, la diagonal es el contraejemplo. El orden de los cuantificadores importa, y vuelve con fuerza en el análisis: la continuidad uniforme se distingue de la continuidad solo en que pone el ∃δ antes del ∀x.

**Interactiva.**

> **Laboratorio interactivo: Filas llenas y columnas con marca**
>
> Toca casillas para cambiar P(x, y). Llena una fila y mira las columnas; después arma la diagonal y busca otra cuadrícula que también sea un contraejemplo.
>
> Toca una casilla para cambiar si P(x, y) vale (✓) o no (·).
>
> Las filas son los x y las columnas los y. Al empezar, la fila de x2 está llena.
>
> Se usa en la página: https://aaramirez.github.io/365-demostraciones-tomo-1/01-las-reglas.html#01-lab-8

**Formal.**

**∃x ∀y P(x, y) ⇒ ∀y ∃x P(x, y)**

| Línea | Afirmación | Justificación |
|---|---|---|
| 1 | │ ∃x ∀y P(x, y) | Hipótesis |
| 2 | │ │ Sea b un elemento cualquiera. | Generalización: b no aparece en la hipótesis |
| 3 | │ │ │ Sea a tal que ∀y P(a, y). | Eliminación de ∃, línea 1 |
| 4 | │ │ │ P(a, b) | Eliminación de ∀, línea 3 |
| 5 | │ │ │ ∃x P(x, b) | Introducción de ∃, línea 4, con testigo a |
| 6 | │ │ ∃x P(x, b) | Eliminación de ∃, líneas 3 a 5: la conclusión no menciona a |
| 7 | │ ∀y ∃x P(x, y) | Generalización, líneas 2 a 6 |
| 8 | ∃x ∀y P(x, y) ⇒ ∀y ∃x P(x, y) | Introducción de ⇒, líneas 1 a 7 |

**El recíproco es falso**

| Línea | Afirmación | Justificación |
|---|---|---|
| 9 | Sea el universo {1, 2} y P(x, y) la afirmación «x = y». | Se elige un caso particular (un contraejemplo) |
| 10 | Para cada y vale P(y, y), así que ∀y ∃x P(x, y) es verdadera. | Introducción de ∃ con testigo y, y generalización |
| 11 | P(1, 2) es falsa y P(2, 1) es falsa. | Definición de P en la línea 9 |
| 12 | Para todo x existe y con ¬P(x, y): ningún x cumple ∀y P(x, y). | Línea 11, revisando los dos elementos del universo |
| 13 | ∃x ∀y P(x, y) es falsa. | «Negar cuantificadores» (día 7) dos veces, línea 12 |
| 14 | En este caso ∀y ∃x P(x, y) es verdadera y ∃x ∀y P(x, y) es falsa: el recíproco falla. | Líneas 10 y 13, definición de ⇒ |

La primera parte no usa nada clásico. En la línea 6, la eliminación de ∃ deja salir ∃x P(x, b) de la caja porque esa conclusión no menciona a. En la segunda parte, el día 7 convierte «no existe x que cumpla para todo y» en «para todo x existe un y que falla», que es lo que se revisa en la línea 12.

**En Lean.**

```
theorem dia008_orden {α β : Type} (P : α → β → Prop) :
    (∃ x, ∀ y, P x y) → ∀ y, ∃ x, P x y := by
  intro h y
  cases h with
  | intro x hx => exact ⟨x, hx y⟩

theorem dia008_reciproco :
    ¬ ∀ P : Bool → Bool → Prop, (∀ y, ∃ x, P x y) → ∃ x, ∀ y, P x y := by
  intro h
  have hcol : ∀ y : Bool, ∃ x : Bool, x = y := fun y => ⟨y, rfl⟩
  cases h (fun x y => x = y) hcol with
  | intro x hx =>
    cases x with
    | false => exact absurd (hx true) (by decide)
    | true => exact absurd (hx false) (by decide)
```

`dia008_orden` es el nombre que usa el curso de Lean. `intro h y` hace las líneas 1 y 2, `cases h with | intro x hx` es la eliminación de ∃ de la línea 3, y `⟨x, hx y⟩` junta las líneas 4 y 5: `hx y` es P(a, b) y el par lo convierte en un ∃ con testigo `x`. En `dia008_reciproco`, el universo de dos elementos es `Bool`, con `false` y `true` en lugar de 1 y 2, y P es la igualdad. `hcol` es la línea 10: cada `y` tiene su `x`, el mismo `y`. Si el recíproco valiera, daría un `x` igual a todos los `y`. `cases x` revisa los dos posibles `x` (línea 12), y en cada uno `by decide` comprueba que `false = true` es falso (línea 11).

## Para practicar

### Práctica (en el navegador): Los ocho días en Lean, sin instalar nada

1. Abre [live.lean-lang.org](https://live.lean-lang.org/), el editor de Lean en el navegador. No pide registro.
2. Borra el ejemplo, copia el bloque Lean del día 1 con el botón «Copiar» y pégalo. A la derecha, el panel *Lean Infoview* debe quedar sin errores.
3. Pon el cursor al final de cada línea de `dia001_equivalencia` y mira el panel: muestra las suposiciones con su nombre y, después de `⊢`, lo que falta demostrar. Compáralo con *Paso a paso* en el laboratorio del día 1.
4. Borra la línea `apply Classical.byContradiction` y mira el error.
5. Repite con los días 3 y 7. Agrega al final `#print axioms dia003_de_morgan_o` y `#print axioms dia003_de_morgan_y`.

Qué observar: el panel de Lean es el mismo que el recuadro «Falta demostrar» del laboratorio. `#print axioms` dice que `dia003_de_morgan_o` no usa ningún axioma, mientras que `dia003_de_morgan_y` usa `Classical.choice`, que es lo clásico de la línea 2. Sin `Classical.byContradiction`, la vuelta del día 1 no cierra.

## Con la IA

### Prompt para la IA: Revisa mi demostración

```
Te doy una demostración escrita como tabla de líneas (afirmación | justificación). Las únicas justificaciones válidas son: hipótesis, definición, regla de inferencia (modus ponens, introducción y eliminación de ∧, ∨, ⇒, ¬, ⇔, ∀, ∃, doble negación, tercero excluido) o línea anterior. Revisa línea por línea: dime si alguna justificación no corresponde, si se usa una línea que está dentro de una caja ya cerrada o si falta un paso. No me des la demostración corregida; solo señala el primer error y por qué.
[pega aquí tu tabla]
```

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué hay matemáticos, los intuicionistas, que no aceptan la doble negación ni el tercero excluido, y qué partes de las soluciones de los días 1, 3, 6 y 7 dejarían de valer para ellos?
   Pista: busca «lógica intuicionista» y «Brouwer».
2. ¿Quién fue Augusto De Morgan y en qué contexto publicó las leyes que llevan su nombre?
   Pista: siglo XIX, Londres, «Formal Logic».
3. ¿Qué es la deducción natural y quién la propuso? ¿En qué se parece a las cajas de las tablas formales de este capítulo?
   Pista: Gentzen y Jaśkowski, 1934; busca también «notación de Fitch».
4. ¿Qué significa en Lean `Classical.choice`, el axioma que aparece con `#print axioms`, y por qué de él sale el tercero excluido?
   Pista: busca «Diaconescu».

### Pruébate

- **¿En cuántas filas de su tabla es falsa una implicación P ⇒ Q?**
  Respuesta: En una sola: P verdadera y Q falsa.
- **«Si llueve, la calle se moja.» ¿Cuál es su contrarrecíproco?**
  Respuesta: «Si la calle no está mojada, no llovió.»
- **Niega «todos los cursos tienen laboratorio» sin empezar con «no».**
  Respuesta: «Algún curso no tiene laboratorio.»
- **¿Qué regla se usa al pasar de ¬¬P a P, y en qué días aparece?**
  Respuesta: La doble negación, la regla clásica: en la vuelta del día 1, en el día 6 y, a través del día 6, en el día 7.
