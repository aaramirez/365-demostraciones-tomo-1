# 365 demostraciones · Tomo 1: de la lógica a la probabilidad avanzada

> Una demostración por día durante un año, en orden: cada una usa solo las anteriores. Empieza con la lógica y pasa por conjuntos, números, análisis, medida e integral hasta las leyes de los grandes números, el teorema central del límite, las martingalas y el movimiento browniano.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/365-demostraciones-tomo-1/

---

# Tabla de contenido

*Los 365 días, en 52 capítulos. Cada día dice qué demuestra y qué días anteriores usa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/365-demostraciones-tomo-1/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Lógica y primeras demostraciones

Las reglas del juego: prueba directa, contrarrecíproco, casos, absurdo y contraejemplo.

### 01. Las reglas · días 1 a 8

Teoría de apoyo: Proposición, conectivos, tabla de verdad, equivalencia, cuantificadores, reglas de inferencia, qué es una demostración.

- **Día 1. El contrarrecíproco.** (P ⇒ Q) equivale a (¬Q ⇒ ¬P).
- **Día 2. El recíproco es otra afirmación.** P ⇒ Q no equivale a Q ⇒ P; P ⇔ Q equivale a tener las dos.
- **Día 3. De Morgan para proposiciones.** ¬(P ∧ Q) equivale a ¬P ∨ ¬Q, y ¬(P ∨ Q) equivale a ¬P ∧ ¬Q.
- **Día 4. Encadenar implicaciones.** Si P ⇒ Q y Q ⇒ R, entonces P ⇒ R.
- **Día 5. Demostrar por casos.** (P ∨ Q) ⇒ R equivale a (P ⇒ R) ∧ (Q ⇒ R).
- **Día 6. La reducción al absurdo.** Si suponer ¬P lleva a una contradicción, entonces P.
- **Día 7. Negar cuantificadores.** ¬∀x P(x) equivale a ∃x ¬P(x), y ¬∃x P(x) equivale a ∀x ¬P(x). *Usa: 6.*
- **Día 8. El orden de los cuantificadores.** ∃x ∀y P(x, y) implica ∀y ∃x P(x, y), y el recíproco es falso. *Usa: 7.*

### 02. Pares, impares y divisores · días 9 a 20

Teoría de apoyo: Axiomas de los enteros y principio de inducción; par, impar, «a divide a b», número racional.

- **Día 9. Sumas de pares e impares.** La suma de dos pares es par y la suma de dos impares es par.
- **Día 10. Productos de pares e impares.** El producto de dos impares es impar; si un factor es par, el producto es par.
- **Día 11. Par o impar, nunca ambos.** Todo entero es par o es impar, y ninguno es las dos cosas. *Usa: 5, 6.*
- **Día 12. Si el cuadrado es par.** Si n² es par, entonces n es par. *Usa: 1, 10, 11.*
- **Día 13. Dos consecutivos.** n(n + 1) es par para todo entero n. *Usa: 5, 10, 11.*
- **Día 14. Dividir es transitivo.** Si a divide a b y b divide a c, entonces a divide a c.
- **Día 15. Divisores de una combinación.** Si a divide a b y a c, entonces a divide a bx + cy para todos los enteros x, y.
- **Día 16. Los cuadrados módulo 4.** Todo cuadrado es de la forma 4k o 4k + 1; por eso ningún 4k + 3 es suma de dos cuadrados. *Usa: 5, 11.*
- **Día 17. El corazón de √2.** No hay enteros p y q, no ambos pares, con p² = 2q². *Usa: 6, 12.*
- **Día 18. Racional más irracional.** La suma de un racional y un irracional es irracional. *Usa: 6.*
- **Día 19. No hay entero máximo.** Para todo entero hay otro mayor. *Usa: 6.*
- **Día 20. Un ejemplo basta para refutar.** Es falso que n² + n + 41 sea primo para todo natural n. *Usa: 7.*

## Parte 2 · Conjuntos, funciones y relaciones

El idioma en que se escriben los sucesos y las variables aleatorias.

### 03. Conjuntos · días 21 a 28

Teoría de apoyo: Pertenencia, inclusión, unión, intersección, complemento, diferencia simétrica, partes, producto cartesiano, familias.

- **Día 21. La inclusión es transitiva.** Si A ⊆ B y B ⊆ C, entonces A ⊆ C. *Usa: 4.*
- **Día 22. Absorción por doble inclusión.** A ⊆ B si y solo si A ∩ B = A, si y solo si A ∪ B = B. *Usa: 21.*
- **Día 23. Distributiva.** A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C). *Usa: 5.*
- **Día 24. De Morgan para familias.** (⋃ᵢ Aᵢ)ᶜ = ⋂ᵢ Aᵢᶜ y (⋂ᵢ Aᵢ)ᶜ = ⋃ᵢ Aᵢᶜ. *Usa: 7.*
- **Día 25. Diferencia simétrica.** A △ C ⊆ (A △ B) ∪ (B △ C). *Usa: 5, 23.*
- **Día 26. Partes de una intersección.** 𝒫(A ∩ B) = 𝒫(A) ∩ 𝒫(B), pero con la unión solo vale una inclusión. *Usa: 21.*
- **Día 27. Rectángulos.** (A × B) ∩ (C × D) = (A ∩ C) × (B ∩ D).
- **Día 28. Infinitas veces.** ω está en infinitos Aₙ si y solo si ω ∈ ⋂ₙ ⋃ₖ≥ₙ Aₖ; además lím inf Aₙ ⊆ lím sup Aₙ. *Usa: 7, 8.*

### 04. Funciones · días 29 a 34

Teoría de apoyo: Función, dominio, imagen, imagen inversa, inyectiva, sobreyectiva, biyectiva, inversa, función indicadora.

- **Día 29. Componer es asociativo.** h ∘ (g ∘ f) = (h ∘ g) ∘ f.
- **Día 30. Composición de biyecciones.** La composición de inyectivas es inyectiva, la de sobreyectivas es sobreyectiva y la de biyectivas es biyectiva.
- **Día 31. Cuándo hay inversa.** f tiene inversa si y solo si es biyectiva, y la inversa es única. *Usa: 29.*
- **Día 32. La imagen inversa lo respeta todo.** f⁻¹ conserva uniones, intersecciones y complementos. *Usa: 24.*
- **Día 33. La imagen directa no.** f(A ∪ B) = f(A) ∪ f(B); f(A ∩ B) ⊆ f(A) ∩ f(B), y puede no haber igualdad.
- **Día 34. Álgebra de indicadoras.** 1_{A∩B} = 1_A·1_B, 1_{Aᶜ} = 1 − 1_A y 1_{A∪B} = 1_A + 1_B − 1_A·1_B. *Usa: 5.*

### 05. Relaciones y tamaños · días 35 a 39

Teoría de apoyo: Relación de equivalencia, clase, partición, cociente; mismo cardinal, conjunto {0,1}ᴬ.

- **Día 35. Las clases forman una partición.** Dos clases de equivalencia son iguales o disjuntas, y juntas cubren el conjunto. *Usa: 5.*
- **Día 36. Toda partición viene de una relación.** Cada partición es el conjunto de clases de una única relación de equivalencia. *Usa: 35.*
- **Día 37. Bien definida en el cociente.** Si f es constante en cada clase, existe una única g sobre el cociente con f = g ∘ π. *Usa: 35.*
- **Día 38. Subconjuntos y sucesiones de 0 y 1.** A cada subconjunto de A le corresponde su indicadora: 𝒫(A) y {0,1}ᴬ están en biyección. *Usa: 31, 34.*
- **Día 39. Teorema de Cantor.** Ninguna función de A en 𝒫(A) es sobreyectiva. *Usa: 6.*

## Parte 3 · Inducción, enteros y lo numerable

La inducción como máquina, la aritmética y los infinitos que se pueden listar.

### 06. Inducción · días 40 a 45

Teoría de apoyo: Inducción simple y fuerte, definición por recurrencia, sumatorias y productos.

- **Día 40. La suma de 1 a n.** 1 + 2 + … + n = n(n + 1)/2.
- **Día 41. Suma geométrica.** Si r ≠ 1, 1 + r + … + rⁿ = (1 − rⁿ⁺¹)/(1 − r).
- **Día 42. Desigualdad de Bernoulli.** Si x ≥ −1, (1 + x)ⁿ ≥ 1 + nx.
- **Día 43. La potencia le gana al cuadrado.** 2ⁿ > n para todo n, y 2ⁿ ≥ n² para n ≥ 4. *Usa: 42.*
- **Día 44. Buen orden.** Todo conjunto no vacío de naturales tiene mínimo. *Usa: 1.*
- **Día 45. Volver disjunta una unión.** Con Bₙ = Aₙ \ ⋃_{k<n} Aₖ, los Bₙ son disjuntos y ⋃ Bₙ = ⋃ Aₙ. *Usa: 44.*

### 07. Aritmética · días 46 a 52

Teoría de apoyo: Cociente y resto, máximo común divisor, primo, escritura en base b.

- **Día 46. División euclidiana.** Dados a y b > 0, hay únicos q y r con a = bq + r y 0 ≤ r < b. *Usa: 44.*
- **Día 47. Identidad de Bézout.** El mcd(a, b) es de la forma ax + by con x, y enteros. *Usa: 15, 46.*
- **Día 48. Lema de Euclides.** Si p es primo y divide a ab, divide a a o a b. *Usa: 15, 47.*
- **Día 49. Factorización única.** Todo entero mayor que 1 es producto de primos de una sola manera, salvo el orden. *Usa: 44, 48.*
- **Día 50. Infinitos primos.** Hay infinitos números primos. *Usa: 15, 49.*
- **Día 51. Raíces irracionales.** Si n no es un cuadrado perfecto, ningún racional elevado al cuadrado da n. *Usa: 49.*
- **Día 52. Todos los enteros grandes.** Si S ⊆ ℕ es cerrado por sumas y su mcd es 1, contiene a todos los naturales desde uno en adelante. *Usa: 46, 47.*

### 08. Contar infinitos · días 53 a 60

Teoría de apoyo: Conjunto finito, numerable, no numerable; axioma de elección numerable.

- **Día 53. Principio del palomar.** No hay función inyectiva de {1, …, n + 1} en {1, …, n}. *Usa: 30.*
- **Día 54. El tamaño está bien definido.** Un conjunto finito tiene un único número de elementos, y |A ∪ B| = |A| + |B| si son disjuntos. *Usa: 31, 53.*
- **Día 55. Subconjuntos de ℕ.** Todo subconjunto de ℕ es finito o está en biyección con ℕ. *Usa: 44.*
- **Día 56. ℕ × ℕ es numerable.** ℤ y ℕ × ℕ están en biyección con ℕ. *Usa: 49, 55.*
- **Día 57. ℚ es numerable.** Los racionales se pueden poner en una lista. *Usa: 55, 56.*
- **Día 58. Unión numerable.** La unión numerable de conjuntos numerables es numerable. *Usa: 45, 55, 56.*
- **Día 59. Infinitos lanzamientos no caben en una lista.** {0,1}^ℕ no es numerable. *Usa: 38, 39.*
- **Día 60. Cantor-Schröder-Bernstein.** Si hay inyecciones de A en B y de B en A, hay una biyección. *Usa: 30, 31.*

## Parte 4 · Contar y probabilidad finita

La primera probabilidad: contar casos, esperar y acotar.

### 09. Contar · días 61 a 70

Teoría de apoyo: Factorial, coeficiente binomial, permutación, desarreglo.

- **Día 61. Regla del producto.** |A × B| = |A|·|B| y hay |B|^|A| funciones de A en B. *Usa: 54.*
- **Día 62. Permutaciones.** Un conjunto de n elementos tiene n! ordenaciones. *Usa: 61.*
- **Día 63. Subconjuntos de tamaño k.** Hay C(n, k) = n!/(k!(n − k)!) subconjuntos de k elementos. *Usa: 61, 62.*
- **Día 64. Regla de Pascal.** C(n + 1, k) = C(n, k − 1) + C(n, k). *Usa: 63.*
- **Día 65. Identidad de Vandermonde.** Σⱼ C(m, j)C(n, k − j) = C(m + n, k); en particular, Σⱼ C(n, j)² = C(2n, n). *Usa: 63.*
- **Día 66. Coeficientes multinomiales.** Hay n!/(k₁!·…·kᵣ!) formas de repartir n objetos en grupos de tamaños k₁, …, kᵣ. *Usa: 61, 63.*
- **Día 67. Bolas y separadores.** La ecuación x₁ + … + xᵣ = n tiene C(n + r − 1, r − 1) soluciones en enteros no negativos. *Usa: 63.*
- **Día 68. Binomio de Newton.** (x + y)ⁿ = Σₖ C(n, k) xᵏ yⁿ⁻ᵏ. *Usa: 64.*
- **Día 69. Inclusión-exclusión.** |A₁ ∪ … ∪ Aₙ| es la suma alternada de los tamaños de las intersecciones. *Usa: 34, 54.*
- **Día 70. Nadie recibe su sombrero.** Hay n!·Σₖ₌₀ⁿ (−1)ᵏ/k! permutaciones sin puntos fijos. *Usa: 62, 63, 69.*

### 10. Probabilidad en espacios finitos · días 71 a 81

Teoría de apoyo: Espacio finito, suceso, probabilidad, condicional, independencia, variable, esperanza, varianza.

- **Día 71. Primeras reglas.** P(Aᶜ) = 1 − P(A); si A ⊆ B, P(A) ≤ P(B); P(A ∪ B) = P(A) + P(B) − P(A ∩ B). *Usa: 54.*
- **Día 72. Cota de la unión.** P(A₁ ∪ … ∪ Aₙ) ≤ P(A₁) + … + P(Aₙ). *Usa: 71.*
- **Día 73. Existe porque es probable.** Si C(n, k)·2^(1 − C(k, 2)) < 1, hay un coloreado de Kₙ en dos colores sin Kₖ de un solo color. *Usa: 61, 63, 72.*
- **Día 74. Probabilidad total y Bayes.** P(B) = Σ P(B | Aᵢ)P(Aᵢ) sobre una partición, y de ahí P(Aⱼ | B). *Usa: 71.*
- **Día 75. Independencia y complementos.** Si A y B son independientes, A y Bᶜ también. *Usa: 71.*
- **Día 76. De a pares no basta.** Hay tres sucesos independientes de dos en dos que no son independientes en conjunto. *Usa: 61.*
- **Día 77. La esperanza es lineal.** E(aX + bY) = aE(X) + bE(Y), sin pedir independencia. *Usa: 71.*
- **Día 78. Media y varianza de la binomial.** El número de éxitos en n ensayos independientes tiene media np y varianza np(1 − p). *Usa: 34, 77.*
- **Día 79. Un sombrero en promedio.** Una permutación al azar tiene en promedio exactamente un punto fijo. *Usa: 34, 62, 77.*
- **Día 80. Chebyshev en un espacio finito.** P(|X − E X| ≥ a) ≤ Var(X)/a². *Usa: 34, 77.*
- **Día 81. La primera ley débil.** Si Sₙ cuenta los éxitos, P(|Sₙ/n − p| ≥ ε) ≤ 1/(4nε²). *Usa: 78, 80.*

### 11. El paseo al azar finito · días 82 a 86

Teoría de apoyo: Camino con pasos ±1, primera visita, conteo de caminos.

- **Día 82. Principio de reflexión.** Si x, y > 0, hay tantos caminos de x a y que tocan el 0 como caminos de −x a y. *Usa: 44, 63.*
- **Día 83. Teorema de la votación.** Si A obtiene a votos y B obtiene b < a, la probabilidad de que A vaya siempre adelante es (a − b)/(a + b). *Usa: 63, 82.*
- **Día 84. El máximo del paseo.** Si a > 0, P(máxₖ≤ₙ Sₖ ≥ a) = P(Sₙ ≥ a) + P(Sₙ > a). *Usa: 71, 82.*
- **Día 85. No volver al origen.** P(S₁ ≠ 0, …, S₂ₙ ≠ 0) = P(S₂ₙ = 0) = C(2n, n)/4ⁿ. *Usa: 63, 82.*
- **Día 86. La última visita al cero.** La probabilidad de que la última visita al 0 antes de 2n sea en 2k es P(S₂ₖ = 0)·P(S₂ₙ₋₂ₖ = 0). *Usa: 61, 85.*

## Parte 5 · Números reales y sucesiones

El axioma del supremo y el juego de ε y N.

### 12. Orden y supremo · días 87 a 93

Teoría de apoyo: Axiomas de cuerpo ordenado completo, valor absoluto, cota, supremo, ínfimo.

- **Día 87. Consecuencias del orden.** De los axiomas: x² ≥ 0, 0 < 1, y multiplicar por un negativo invierte la desigualdad. *Usa: 5.*
- **Día 88. Desigualdad triangular.** |x + y| ≤ |x| + |y| y ||x| − |y|| ≤ |x − y|. *Usa: 87.*
- **Día 89. Propiedad arquimediana.** Para todo real x hay un natural n > x; por eso ínf 1/n = 0. *Usa: 87.*
- **Día 90. Existen las raíces.** Para a ≥ 0 y n ≥ 1 hay un único b ≥ 0 con bⁿ = a. *Usa: 42, 89.*
- **Día 91. Racionales e irracionales son densos.** Entre dos reales distintos hay un racional y un irracional. *Usa: 18, 51, 89, 90.*
- **Día 92. Supremo de una suma.** sup(A + B) = sup A + sup B. *Usa: 87.*
- **Día 93. Supremos iterados.** supₘ supₙ aₘₙ = supₙ supₘ aₘₙ. *Usa: 87.*

### 13. Límites · días 94 a 108

Teoría de apoyo: Límite de una sucesión, sucesión acotada, monótona, subsucesión, sucesión de Cauchy, lím sup y lím inf.

- **Día 94. El límite es único.** Una sucesión no puede tener dos límites. *Usa: 88.*
- **Día 95. Convergente implica acotada.** Toda sucesión convergente es acotada, y el recíproco es falso. *Usa: 88.*
- **Día 96. Álgebra de límites.** El límite respeta sumas, productos y cocientes con denominador de límite no nulo. *Usa: 88, 95.*
- **Día 97. Teorema del emparedado.** Si aₙ ≤ bₙ ≤ cₙ y aₙ, cₙ → L, entonces bₙ → L; además los límites conservan ≤. *Usa: 88.*
- **Día 98. Potencias y raíces.** Si |r| < 1, rⁿ → 0; además n^(1/n) → 1. *Usa: 42, 68, 89, 90, 97.*
- **Día 99. Convergencia monótona.** Toda sucesión creciente y acotada converge a su supremo. *Usa: 87.*
- **Día 100. Intervalos encajados.** Una sucesión decreciente de intervalos cerrados y acotados tiene un punto común. *Usa: 97, 99.*
- **Día 101. [0, 1] no es numerable.** Ninguna lista contiene a todos los números de [0, 1]. *Usa: 6, 100.*
- **Día 102. Bolzano-Weierstrass.** Toda sucesión acotada tiene una subsucesión convergente. *Usa: 98, 100.*
- **Día 103. Criterio de Cauchy.** Una sucesión de reales converge si y solo si es de Cauchy. *Usa: 88, 102.*
- **Día 104. Límite superior.** lím sup aₙ es el mayor límite de subsucesiones, y aₙ converge si y solo si lím sup = lím inf es finito. *Usa: 97, 99, 102.*
- **Día 105. Límite superior de una suma.** lím sup(aₙ + bₙ) ≤ lím sup aₙ + lím sup bₙ, con igualdad si una de las dos converge. *Usa: 92, 104.*
- **Día 106. Subsucesiones de subsucesiones.** aₙ → a si y solo si toda subsucesión tiene una subsucesión que tiende a a. *Usa: 1, 7.*
- **Día 107. Promedios de Cesàro.** Si aₙ → a, entonces (a₁ + … + aₙ)/n → a; vale también con pesos positivos de suma infinita. *Usa: 88, 96.*
- **Día 108. Subsucesión diagonal.** Dadas numerables sucesiones acotadas, hay un mismo conjunto de índices con el que todas convergen. *Usa: 102.*

## Parte 6 · Series

Sumar infinitos números: la herramienta diaria de la probabilidad numerable.

### 14. Convergencia · días 109 a 115

Teoría de apoyo: Serie, suma parcial, convergencia absoluta y condicional.

- **Día 109. Serie geométrica.** Si |r| < 1, Σ rⁿ = 1/(1 − r). *Usa: 41, 96, 98.*
- **Día 110. La armónica diverge.** Si Σ aₙ converge, aₙ → 0; el recíproco falla con Σ 1/n. *Usa: 20, 99, 103.*
- **Día 111. Criterio de comparación.** Si 0 ≤ aₙ ≤ bₙ y Σ bₙ converge, Σ aₙ converge. *Usa: 99.*
- **Día 112. Condensación y series p.** Si aₙ ≥ 0 decrece, Σ aₙ y Σ 2ⁿ·a_{2ⁿ} convergen a la vez; por eso Σ 1/n^p converge solo si p > 1, con p racional. *Usa: 90, 109, 111.*
- **Día 113. Absoluta implica convergente.** Si Σ |aₙ| converge, Σ aₙ converge y |Σ aₙ| ≤ Σ |aₙ|. *Usa: 88, 103.*
- **Día 114. Criterio de la razón.** Si lím sup |aₙ₊₁/aₙ| < 1, la serie converge absolutamente. *Usa: 104, 109, 111, 113.*
- **Día 115. Criterio de Leibniz.** Si aₙ decrece a 0, Σ (−1)ⁿaₙ converge y el error es menor que el primer término omitido. *Usa: 100.*

### 15. Reordenar y combinar · días 116 a 125

Teoría de apoyo: Reordenamiento, serie doble, producto de Cauchy, suma por partes.

- **Día 116. El orden no importa.** Una serie absolutamente convergente suma lo mismo en cualquier orden. *Usa: 113.*
- **Día 117. El orden sí importa.** Una serie condicionalmente convergente se puede reordenar para que sume cualquier real. *Usa: 110, 113.*
- **Día 118. Intercambiar sumas.** Σₘ Σₙ aₘₙ = Σₙ Σₘ aₘₙ si aₘₙ ≥ 0 o si la suma doble de |aₘₙ| es finita. *Usa: 93, 96, 99, 113.*
- **Día 119. Producto de series.** Si dos series convergen absolutamente, su producto es la serie de Σₖ aₖbₙ₋ₖ. *Usa: 116, 118.*
- **Día 120. Dos caras de e.** Σ 1/n! converge y su suma e es el límite de (1 + 1/n)ⁿ. *Usa: 68, 97, 99, 114.*
- **Día 121. e es irracional.** e no es un número racional. *Usa: 6, 109, 120.*
- **Día 122. Suma por partes de Abel.** Σ aₖbₖ se reescribe con las sumas parciales de aₖ y las diferencias de bₖ.
- **Día 123. Lema de Kronecker.** Si bₙ crece a ∞ y Σ aₙ/bₙ converge, entonces (a₁ + … + aₙ)/bₙ → 0. *Usa: 107, 122.*
- **Día 124. Productos infinitos.** Si 0 ≤ aₙ < 1, el producto ∏(1 − aₙ) es positivo si y solo si Σ aₙ < ∞. *Usa: 42, 99, 110.*
- **Día 125. Escritura binaria.** Todo x ∈ [0, 1) es Σ dₙ/2ⁿ con dₙ ∈ {0, 1}, de manera única si se prohíben las colas de unos. *Usa: 46, 109, 111.*

## Parte 7 · Análisis en una variable

Continuidad, derivada, integral y las funciones que usa toda la probabilidad.

### 16. Continuidad · días 126 a 131

Teoría de apoyo: Límite de una función, continuidad con ε y δ, continuidad uniforme, límites laterales.

- **Día 126. Continuidad con sucesiones.** f es continua en a si y solo si xₙ → a implica f(xₙ) → f(a). *Usa: 7, 89.*
- **Día 127. Combinar continuas.** Sumas, productos, cocientes y composiciones de continuas son continuas. *Usa: 96, 126.*
- **Día 128. Valor intermedio.** Si f es continua en [a, b] y c está entre f(a) y f(b), hay x con f(x) = c. *Usa: 100, 126.*
- **Día 129. Teorema de Weierstrass.** Una función continua en [a, b] alcanza máximo y mínimo. *Usa: 102, 126.*
- **Día 130. Continuidad uniforme.** Una función continua en [a, b] es uniformemente continua. *Usa: 7, 102, 126.*
- **Día 131. Saltos de una monótona.** Una función monótona tiene límites laterales y sus discontinuidades son numerables. *Usa: 55, 57, 91.*

### 17. Derivada · días 132 a 139

Teoría de apoyo: Derivada, máximo local, función convexa, polinomio de Taylor.

- **Día 132. Reglas de derivación.** Derivable implica continua, y valen las reglas de la suma, el producto y el cociente. *Usa: 127.*
- **Día 133. Regla de la cadena.** (g ∘ f)′(a) = g′(f(a))·f′(a). *Usa: 127, 132.*
- **Día 134. Teorema de Rolle.** Si f(a) = f(b), f es continua en [a, b] y derivable en (a, b), hay c con f′(c) = 0. *Usa: 129, 132.*
- **Día 135. Teorema del valor medio.** Hay c ∈ (a, b) con f(b) − f(a) = f′(c)(b − a). *Usa: 134.*
- **Día 136. El signo de la derivada.** f′ ≥ 0 implica f creciente, y f′ = 0 implica f constante, en un intervalo. *Usa: 135.*
- **Día 137. Derivada de la inversa.** Si f es continua, biyectiva entre intervalos y f′(a) ≠ 0, (f⁻¹)′(f(a)) = 1/f′(a). *Usa: 31, 126, 128, 132.*
- **Día 138. Convexidad y segunda derivada.** Si f″ ≥ 0 en un intervalo, f es convexa. *Usa: 135, 136.*
- **Día 139. Recta de apoyo.** Una función convexa en un intervalo abierto es continua y en cada punto tiene una recta por debajo; es supremo de numerables rectas. *Usa: 91, 92, 126.*

### 18. Integral de Riemann · días 140 a 144

Teoría de apoyo: Partición, sumas superior e inferior, integral, integral impropia.

- **Día 140. Las continuas se integran.** f es integrable si y solo si las sumas superior e inferior se acercan cuanto se quiera; toda continua en [a, b] lo es. *Usa: 129, 130.*
- **Día 141. Reglas de la integral.** La integral es lineal, monótona y aditiva en intervalos, y |∫f| ≤ ∫|f|, para f continua. *Usa: 92, 140.*
- **Día 142. Teorema fundamental del cálculo.** Si f es continua, F(x) = ∫ₐˣ f cumple F′ = f, y ∫ₐᵇ G′ = G(b) − G(a) si G′ es continua. *Usa: 136, 141.*
- **Día 143. Partes y sustitución.** Valen la integración por partes y el cambio de variable para funciones con derivada continua. *Usa: 132, 133, 142.*
- **Día 144. Fórmula de Taylor.** f(x) es su polinomio de Taylor de grado n más un resto integral, para f con n + 1 derivadas continuas. *Usa: 143.*

### 19. Sucesiones de funciones · días 145 a 147

Teoría de apoyo: Convergencia puntual y uniforme, serie de potencias, radio de convergencia.

- **Día 145. El límite uniforme es continuo.** Si fₙ continuas convergen uniformemente a f, f es continua y ∫ₐᵇ fₙ → ∫ₐᵇ f. *Usa: 88, 141.*
- **Día 146. Prueba M de Weierstrass.** Si |fₙ| ≤ Mₙ y Σ Mₙ converge, Σ fₙ converge uniformemente. *Usa: 103, 113.*
- **Día 147. Derivar término a término.** Una serie de potencias se deriva término a término dentro de su radio de convergencia. *Usa: 114, 142, 145, 146.*

### 20. Exponencial, logaritmo y ángulos · días 148 a 158

Teoría de apoyo: exp, sen y cos definidas por sus series; ln como inversa; potencia real; números complejos y su módulo.

- **Día 148. La exponencial.** exp(x + y) = exp(x)exp(y), exp′ = exp, y es una biyección creciente de ℝ en (0, ∞). *Usa: 119, 120, 128, 136, 147.*
- **Día 149. El logaritmo.** ln(xy) = ln x + ln y, (ln x)′ = 1/x, y 1 + 1/2 + … + 1/n − ln n converge. *Usa: 99, 137, 142, 148.*
- **Día 150. La cota más usada.** 1 + x ≤ eˣ, y si xₙ → x entonces (1 + xₙ/n)ⁿ → eˣ. *Usa: 126, 136, 149.*
- **Día 151. Quién crece más.** xᵏe⁻ˣ → 0 y (ln x)/xᵃ → 0 cuando x → ∞, para k ≥ 0 y a > 0. *Usa: 148, 149.*
- **Día 152. El problema del cumpleaños.** Con n días y k personas, si k/√n → x, la probabilidad de que no haya coincidencias tiende a e^{−x²/2}. *Usa: 40, 61, 149, 150.*
- **Día 153. Seno y coseno sin dibujo.** De las series: sen′ = cos, cos′ = −sen, sen² + cos² = 1 y las fórmulas de la suma. *Usa: 136, 147.*
- **Día 154. Aparece π.** cos tiene un primer cero positivo; si se llama π/2, sen y cos tienen período 2π. *Usa: 115, 128, 136, 153.*
- **Día 155. La arcotangente.** arctan′(x) = 1/(1 + x²), arctan 1 = π/4 y arctan x → π/2. *Usa: 132, 137, 154.*
- **Día 156. El módulo de un complejo.** |zw| = |z||w| y |z + w| ≤ |z| + |w|. *Usa: 87, 88, 90.*
- **Día 157. Exponencial compleja.** e^{z+w} = e^z e^w, e^{iθ} = cos θ + i sen θ y |e^{iθ}| = 1. *Usa: 113, 119, 148, 153, 156.*
- **Día 158. Resto de la exponencial imaginaria.** |e^{ix} − Σₘ₌₀ⁿ (ix)ᵐ/m!| ≤ mín(|x|ⁿ⁺¹/(n + 1)!, 2|x|ⁿ/n!). *Usa: 141, 144, 157.*

### 21. Dos cumbres del análisis · días 159 a 161

Teoría de apoyo: Polinomio de Bernstein, equivalencia asintótica.

- **Día 159. Producto de Wallis.** C(2n, n)·√(πn)/4ⁿ → 1. *Usa: 97, 143, 154.*
- **Día 160. Fórmula de Stirling.** n! / (√(2πn)(n/e)ⁿ) → 1. *Usa: 99, 144, 149, 159.*
- **Día 161. Aproximar con monedas.** Toda función continua en [0, 1] es límite uniforme de polinomios. *Usa: 81, 129, 130.*

## Parte 8 · Espacios métricos, compactos y Hilbert

La geometría que necesitan la medida, la esperanza condicional y el movimiento browniano.

### 22. Métricos y compactos · días 162 a 172

Teoría de apoyo: Métrica, bola, abierto, cerrado, continuidad, completo, compacto, separable; ℝⁿ.

- **Día 162. Abiertos.** Las bolas son abiertas; las uniones y las intersecciones finitas de abiertos son abiertas. *Usa: 88.*
- **Día 163. Cerrados con sucesiones.** F es cerrado si y solo si contiene los límites de sus sucesiones. *Usa: 89, 162.*
- **Día 164. Continuidad con abiertos.** f es continua si y solo si la imagen inversa de cada abierto es abierta. *Usa: 32, 162.*
- **Día 165. Anatomía de un abierto.** Todo abierto de ℝⁿ es unión numerable de cajas (a, b] de vértices racionales. *Usa: 57, 58, 91, 162.*
- **Día 166. ℝⁿ es completo.** En ℝⁿ toda sucesión de Cauchy converge y toda acotada tiene subsucesión convergente. *Usa: 102, 103.*
- **Día 167. Dos formas de ser compacto.** En un métrico, todo cubrimiento abierto tiene subcubrimiento finito si y solo si toda sucesión tiene subsucesión convergente. *Usa: 7, 162, 163.*
- **Día 168. Heine-Borel.** En ℝⁿ, compacto equivale a cerrado y acotado. *Usa: 163, 166, 167.*
- **Día 169. Continuas en un compacto.** La imagen continua de un compacto es compacta; una función real continua en él alcanza su máximo y es uniformemente continua. *Usa: 126, 167.*
- **Día 170. Compactos encajados.** Una sucesión decreciente de compactos no vacíos tiene intersección no vacía. *Usa: 163, 167.*
- **Día 171. Aproximar un cerrado.** Si F es cerrado, x ↦ (1 − k·d(x, F))⁺ es continua y decrece a 1_F. *Usa: 88, 163.*
- **Día 172. El espacio C[0, 1].** Con la distancia uniforme, C[0, 1] es completo y separable. *Usa: 58, 145, 161.*

### 23. Producto interno y matrices · días 173 a 180

Teoría de apoyo: Espacio vectorial, base, producto interno, norma, ortogonal, matriz simétrica, valor propio, espacio de Hilbert.

- **Día 173. Cauchy-Schwarz.** |⟨x, y⟩| ≤ ‖x‖·‖y‖. *Usa: 87, 90.*
- **Día 174. Triángulo y paralelogramo.** ‖x + y‖ ≤ ‖x‖ + ‖y‖ y ‖x + y‖² + ‖x − y‖² = 2‖x‖² + 2‖y‖². *Usa: 173.*
- **Día 175. Todas las bases miden lo mismo.** Dos bases de un espacio de dimensión finita tienen el mismo número de vectores. *Usa: 54.*
- **Día 176. Gram-Schmidt.** Todo subespacio de ℝⁿ tiene una base ortonormal. *Usa: 174, 175.*
- **Día 177. Teorema espectral.** Toda matriz simétrica real tiene una base ortonormal de vectores propios. *Usa: 132, 168, 169, 176.*
- **Día 178. Raíz de una covarianza.** Una matriz simétrica Σ es A·Aᵀ para alguna A si y solo si xᵀΣx ≥ 0 para todo x. *Usa: 90, 177.*
- **Día 179. Teorema de la proyección.** En un Hilbert, cada x tiene un único punto más cercano en un subespacio cerrado M, y x − Px ⟂ M. *Usa: 103, 174.*
- **Día 180. Representación de Riesz.** Todo funcional lineal continuo en un Hilbert es x ↦ ⟨x, h⟩ para un único h. *Usa: 173, 179.*

## Parte 9 · Teoría de la medida

Qué sucesos tienen probabilidad y por qué existe la medida.

### 24. σ-álgebras y medidas · días 181 a 188

Teoría de apoyo: σ-álgebra, σ-álgebra generada, Borel, medida, espacio de medida, sistemas π y λ.

- **Día 181. La menor σ-álgebra.** La intersección de σ-álgebras es σ-álgebra; por eso existe σ(𝒞). *Usa: 24.*
- **Día 182. Generar los borelianos.** La σ-álgebra de Borel de ℝ está generada por las semirrectas (−∞, q] con q racional. *Usa: 91, 165, 181.*
- **Día 183. Generar y tomar preimagen conmutan.** X⁻¹(σ(𝒞)) = σ(X⁻¹(𝒞)). *Usa: 32, 181.*
- **Día 184. Monotonía y subaditividad.** A ⊆ B implica μ(A) ≤ μ(B), y μ(⋃ Aₙ) ≤ Σ μ(Aₙ). *Usa: 45, 111.*
- **Día 185. Continuidad de la medida.** Si Aₙ ↑ A, μ(Aₙ) ↑ μ(A); si Aₙ ↓ A y μ(A₁) < ∞, μ(Aₙ) ↓ μ(A), y sin esa hipótesis falla. *Usa: 45, 99, 184.*
- **Día 186. π más λ es σ.** Una colección que es sistema π y sistema λ es una σ-álgebra. *Usa: 24, 45.*
- **Día 187. Teorema π-λ de Dynkin.** Si un sistema λ contiene a un sistema π 𝒫, contiene a σ(𝒫). *Usa: 181, 186.*
- **Día 188. Unicidad de medidas.** Dos medidas que coinciden en un sistema π que genera, y son σ-finitas en él, son iguales. *Usa: 185, 187.*

### 25. Construir medidas · días 189 a 199

Teoría de apoyo: Semiálgebra, premedida, medida exterior, conjunto medible de Carathéodory, función de distribución.

- **Día 189. La medida exterior.** μ*(A) = ínf Σ μ₀(Aₙ) sobre cubrimientos es monótona, subaditiva y coincide con μ₀ en la semiálgebra. *Usa: 109, 118, 184.*
- **Día 190. Lema de Carathéodory.** Los conjuntos que parten bien a todos los demás forman una σ-álgebra donde μ* es medida. *Usa: 45, 189.*
- **Día 191. Teorema de extensión.** Toda premedida σ-finita en una semiálgebra se extiende de forma única a la σ-álgebra generada. *Usa: 188, 190.*
- **Día 192. La longitud es σ-aditiva.** Si F es creciente y continua por la derecha, (a, b] ↦ F(b) − F(a) es una premedida. *Usa: 109, 131, 168.*
- **Día 193. Lebesgue-Stieltjes.** Cada función de distribución F define una única probabilidad con P((−∞, x]) = F(x), y viceversa. *Usa: 182, 185, 191, 192.*
- **Día 194. Trasladar y estirar.** λ(A + c) = λ(A) y λ(cA) = |c|λ(A) para A boreliano. *Usa: 188, 193.*
- **Día 195. El conjunto de Cantor.** Tiene medida cero y no es numerable; en cambio, todo conjunto numerable tiene medida cero. *Usa: 59, 168, 184, 185, 193.*
- **Día 196. Completar una medida.** Al añadir los subconjuntos de los nulos se obtiene una σ-álgebra, y la medida se extiende a ella de forma única. *Usa: 24, 25, 184.*
- **Día 197. Un conjunto sin medida.** Existe A ⊆ [0, 1] que no es medible Lebesgue. *Usa: 35, 57, 194, 196.*
- **Día 198. Regularidad.** Para P en los borelianos de ℝⁿ, P(A) es el supremo de P(K) con K ⊆ A compacto. *Usa: 168, 171, 181, 185.*
- **Día 199. Aproximar por sucesos simples.** Si 𝒜 es un álgebra y A ∈ σ(𝒜), para todo ε hay B ∈ 𝒜 con P(A △ B) < ε. *Usa: 25, 181, 185.*

### 26. Funciones medibles · días 200 a 206

Teoría de apoyo: Función medible, variable aleatoria, σ(X), función simple, «casi en todas partes».

- **Día 200. Basta con los generadores.** X es medible si X⁻¹(C) es medible para C en una clase generadora; así, toda continua es boreliana. *Usa: 164, 182, 183.*
- **Día 201. Operar con medibles.** Composiciones, sumas, productos y máximos de funciones medibles son medibles. *Usa: 127, 165, 200.*
- **Día 202. Límites de medibles.** sup, ínf, lím sup y lím inf de medibles son medibles, y el conjunto donde fₙ converge es medible. *Usa: 104, 200, 201.*
- **Día 203. Aproximar por escalones.** Toda f ≥ 0 medible es límite creciente de funciones simples. *Usa: 125, 200.*
- **Día 204. Teorema de Egorov.** En medida finita, si fₙ → f c.t.p., la convergencia es uniforme fuera de un conjunto de medida menor que ε. *Usa: 109, 185, 202.*
- **Día 205. Clase monótona.** Un espacio de funciones acotadas, cerrado por límites crecientes acotados y con 1_A para A en un sistema π, contiene a toda función acotada σ(π)-medible. *Usa: 34, 187, 203.*
- **Día 206. Saber X es saber una función de X.** Y es σ(X)-medible si y solo si Y = g(X) con g boreliana. *Usa: 183, 201, 202, 203.*

## Parte 10 · La integral de Lebesgue

La esperanza, los teoremas de paso al límite, Lᵖ, producto y densidades.

### 27. Integral y límites · días 207 a 219

Teoría de apoyo: Integral de una simple, de una no negativa y de una integrable; esperanza; medida imagen.

- **Día 207. La integral de una simple.** Σ aᵢμ(Aᵢ) no depende de cómo se escriba la función, y es lineal y monótona. *Usa: 34, 184.*
- **Día 208. Convergencia monótona.** Si 0 ≤ fₙ ↑ f, entonces ∫fₙ ↑ ∫f. *Usa: 185, 203, 207.*
- **Día 209. La integral es lineal.** ∫(af + bg) = a∫f + b∫g y |∫f| ≤ ∫|f| para funciones integrables. *Usa: 201, 203, 208.*
- **Día 210. Integral cero.** Si f ≥ 0, ∫f = 0 si y solo si f = 0 c.t.p.; si ∫f < ∞, f es finita c.t.p. *Usa: 184, 185, 209.*
- **Día 211. Lema de Fatou.** Si fₙ ≥ 0, ∫ lím inf fₙ ≤ lím inf ∫fₙ. *Usa: 104, 202, 208.*
- **Día 212. Convergencia dominada.** Si fₙ → f c.t.p. y |fₙ| ≤ g integrable, ∫fₙ → ∫f. *Usa: 105, 209, 210, 211.*
- **Día 213. La masa que se escapa.** Hay fₙ → 0 en todo punto con ∫fₙ = 1, y la desigualdad de Fatou puede ser estricta. *Usa: 89, 207.*
- **Día 214. Lema de Scheffé.** Si las densidades fₙ → f c.t.p. y f es densidad, ∫|fₙ − f| → 0. *Usa: 212.*
- **Día 215. Integrar una serie.** ∫Σfₙ = Σ∫fₙ si fₙ ≥ 0 o si Σ∫|fₙ| < ∞. *Usa: 113, 208, 209, 212.*
- **Día 216. Riemann coincide con Lebesgue.** Si f es continua en [a, b], las dos integrales son iguales; en ℝ vale para las impropias de f ≥ 0. *Usa: 140, 193, 200, 208, 212.*
- **Día 217. Derivar bajo la integral.** d/dt ∫f(x, t)dμ = ∫∂ₜf(x, t)dμ si ∂ₜf está dominada por una función integrable. *Usa: 126, 135, 212.*
- **Día 218. Cambio de variable.** E g(X) = ∫g dP_X, donde P_X es la ley de X. *Usa: 203, 208, 209.*
- **Día 219. Integrar con densidad.** ν(A) = ∫_A f dμ es una medida y ∫g dν = ∫gf dμ. *Usa: 203, 208, 215.*

### 28. Desigualdades y espacios Lᵖ · días 220 a 225

Teoría de apoyo: Norma Lᵖ, exponentes conjugados, L² como Hilbert.

- **Día 220. Markov y Chebyshev.** P(X ≥ a) ≤ E(X)/a si X ≥ 0; P(|X − EX| ≥ a) ≤ Var(X)/a². *Usa: 34, 209.*
- **Día 221. Desigualdad de Jensen.** Si φ es convexa, φ(E X) ≤ E φ(X). *Usa: 139, 209.*
- **Día 222. Desigualdad de Hölder.** E|XY| ≤ ‖X‖ₚ‖Y‖_q si 1/p + 1/q = 1. *Usa: 138, 148, 149, 209, 210.*
- **Día 223. Minkowski e inclusiones.** ‖X + Y‖ₚ ≤ ‖X‖ₚ + ‖Y‖ₚ; en probabilidad, ‖X‖ₚ ≤ ‖X‖_q si p ≤ q. *Usa: 221, 222.*
- **Día 224. Riesz-Fischer.** Lᵖ es completo, y toda sucesión convergente en Lᵖ tiene una subsucesión que converge c.t.p. *Usa: 109, 211, 215, 223.*
- **Día 225. Aproximar por continuas.** En Lᵖ de una probabilidad en ℝⁿ, las funciones simples y las continuas acotadas son densas. *Usa: 171, 198, 203, 212, 223.*

### 29. Medida producto y cálculos · días 226 a 234

Teoría de apoyo: σ-álgebra producto, sección, convolución, normal, función gamma, integral impropia.

- **Día 226. Existe la medida producto.** Hay una única medida en 𝓕 ⊗ 𝓖 con (μ × ν)(A × B) = μ(A)ν(B), si μ y ν son σ-finitas. *Usa: 27, 187, 188, 202, 215.*
- **Día 227. Teorema de Tonelli.** Si f ≥ 0 es medible, las dos integrales iteradas y la doble coinciden. *Usa: 203, 208, 226.*
- **Día 228. Teorema de Fubini.** Lo mismo si f es integrable; sin esa hipótesis las iteradas pueden ser distintas. *Usa: 209, 210, 227.*
- **Día 229. La esperanza por capas.** Si X ≥ 0, E(Xᵖ) = ∫₀^∞ p t^{p−1} P(X > t) dt; E X < ∞ si y solo si Σ P(X > n) < ∞. *Usa: 111, 142, 216, 227.*
- **Día 230. La integral de Gauss.** ∫e^{−x²/2}dx = √(2π), y la normal estándar tiene media 0 y varianza 1. *Usa: 143, 151, 155, 194, 216, 227.*
- **Día 231. La cola de la normal.** (1/x − 1/x³)e^{−x²/2} ≤ ∫ₓ^∞ e^{−y²/2}dy ≤ (1/x)e^{−x²/2} para x > 0. *Usa: 136, 142, 230.*
- **Día 232. La función gamma.** Γ(a + 1) = aΓ(a), Γ(n + 1) = n! y Γ(1/2) = √π. *Usa: 143, 151, 216, 230.*
- **Día 233. La densidad de g(X).** Si X tiene densidad f y g es creciente con derivada continua positiva, g(X) tiene densidad f(g⁻¹(y))/g′(g⁻¹(y)). *Usa: 137, 143, 188, 216, 218.*
- **Día 234. Integral de Dirichlet.** ∫₀ᵀ (sen x)/x dx → π/2 y está acotada para todo T. *Usa: 151, 155, 212, 228.*

### 30. Densidades · días 235 a 237

Teoría de apoyo: Continuidad absoluta, medidas singulares, derivada de Radon-Nikodym.

- **Día 235. Teorema de Radon-Nikodym.** Si ν ≪ μ son σ-finitas, hay f ≥ 0, única c.t.p., con ν(A) = ∫_A f dμ. *Usa: 180, 208, 210, 219, 222, 224.*
- **Día 236. Descomposición de Lebesgue.** ν se parte de forma única en una parte con densidad respecto de μ y otra singular. *Usa: 235.*
- **Día 237. Regla de la cadena para densidades.** Si ν ≪ μ ≪ λ, dν/dλ = (dν/dμ)(dμ/dλ) c.t.p. *Usa: 219, 235.*

### 31. La distribución que no tiene densidad · día 238

Teoría de apoyo: Función de Cantor, ley singular continua.

- **Día 238. La escalera del diablo.** La función de Cantor es una función de distribución continua cuya ley es singular respecto de la medida de Lebesgue. *Usa: 145, 146, 193, 195.*

## Parte 11 · Independencia y leyes de los grandes números

El promedio se estabiliza: de Borel-Cantelli a la ley fuerte.

### 32. Variables e independencia · días 239 a 247

Teoría de apoyo: Espacio de probabilidad, ley, función de distribución, independencia de sucesos, σ-álgebras y variables.

- **Día 239. Fabricar cualquier ley.** Si U es uniforme en (0, 1), F⁻¹(U) tiene función de distribución F. *Usa: 193, 194.*
- **Día 240. Independencia con sistemas π.** Si varios sistemas π son independientes, sus σ-álgebras también. *Usa: 185, 187.*
- **Día 241. Agrupar conserva la independencia.** Funciones de grupos disjuntos de variables independientes son independientes. *Usa: 201, 240.*
- **Día 242. Independencia es producto.** X e Y son independientes si y solo si su ley conjunta es el producto; entonces E(XY) = E(X)E(Y). *Usa: 188, 218, 228, 240.*
- **Día 243. Varianza de una suma.** Si las variables no están correlacionadas, la varianza de la suma es la suma de las varianzas. *Usa: 209, 223, 242.*
- **Día 244. Sumar es convolucionar.** Si X e Y son independientes y X tiene densidad f, X + Y tiene densidad E f(z − Y); con densidades, es f * g. *Usa: 194, 227, 242.*
- **Día 245. La moneda dentro de [0, 1].** Los dígitos binarios de una uniforme son monedas justas independientes, y al revés, esas monedas forman una uniforme. *Usa: 125, 188, 193, 240.*
- **Día 246. Existen infinitas variables independientes.** Dada una sucesión de leyes en ℝ, hay variables independientes con esas leyes. *Usa: 56, 239, 241, 245.*
- **Día 247. Extensión de Kolmogorov.** Una familia consistente de leyes en ℝⁿ define una única probabilidad en ℝ^ℕ. *Usa: 108, 170, 185, 191, 198.*

### 33. Borel-Cantelli y convergencia · días 248 a 255

Teoría de apoyo: Convergencia casi segura, en probabilidad y en Lᵖ; «infinitas veces».

- **Día 248. Primer lema de Borel-Cantelli.** Si Σ P(Aₙ) < ∞, casi seguramente ocurren solo finitos Aₙ. *Usa: 28, 184, 185.*
- **Día 249. Segundo lema de Borel-Cantelli.** Si los Aₙ son independientes y Σ P(Aₙ) = ∞, casi seguramente ocurren infinitos. *Usa: 24, 28, 124, 185.*
- **Día 250. El mono que escribe.** Tecleando al azar, casi seguramente aparece infinitas veces cualquier texto finito. *Usa: 241, 249.*
- **Día 251. La racha más larga.** Si Lₙ es la racha de caras más larga en n lanzamientos, Lₙ/log₂ n → 1 c.s. *Usa: 112, 149, 150, 241, 248, 249.*
- **Día 252. Casi segura implica en probabilidad.** Si Xₙ → X c.s., Xₙ → X en probabilidad; la «máquina de escribir» muestra que no al revés. *Usa: 28, 185, 193.*
- **Día 253. Subsucesiones casi seguras.** Xₙ → X en probabilidad si y solo si toda subsucesión tiene otra que converge c.s.; por eso basta esa convergencia en la dominada. *Usa: 106, 212, 248, 252.*
- **Día 254. Continuidad y convergencia en probabilidad.** Si Xₙ → X en probabilidad y g es continua, g(Xₙ) → g(X) en probabilidad. *Usa: 126, 253.*
- **Día 255. Una distancia para la convergencia.** d(X, Y) = E mín(1, |X − Y|) mide la convergencia en probabilidad, y ese espacio es completo. *Usa: 103, 220, 248, 253.*

### 34. Leyes débiles · días 256 a 261

Teoría de apoyo: Arreglo triangular, truncamiento.

- **Día 256. Ley débil en L².** Si las Xᵢ no están correlacionadas y tienen varianzas acotadas y media μ, Sₙ/n → μ en L² y en probabilidad. *Usa: 220, 243.*
- **Día 257. El coleccionista.** Si Tₙ es el tiempo para juntar n cromos distintos, Tₙ/(n ln n) → 1 en probabilidad. *Usa: 112, 147, 149, 220, 243.*
- **Día 258. Los récords son escasos.** Si las Xᵢ son IID con F continua, hay un récord en el día k con probabilidad 1/k, de forma independiente, y el número de récords cumple Rₙ/ln n → 1 c.s. *Usa: 62, 149, 220, 242, 243, 248.*
- **Día 259. Ley débil para arreglos.** Si las variables de la fila n son independientes, ninguna supera bₙ salvo con probabilidad que tiende a 0, y las varianzas truncadas suman o(bₙ²), entonces (Sₙ − aₙ)/bₙ → 0 en probabilidad, con aₙ la suma de las medias truncadas. *Usa: 72, 184, 220, 243.*
- **Día 260. Ley débil con truncamiento.** Si las Xᵢ son IID y xP(|X₁| > x) → 0, Sₙ/n − E(X₁; |X₁| ≤ n) → 0 en probabilidad; con E|X₁| < ∞, Sₙ/n → E X₁. *Usa: 107, 212, 229, 259.*
- **Día 261. La paradoja de San Petersburgo.** Si P(X = 2ʲ) = 2⁻ʲ, entonces Sₙ/(n log₂ n) → 1 en probabilidad. *Usa: 109, 149, 259.*

### 35. La ley fuerte · días 262 a 272

Teoría de apoyo: Sₙ/n, función de distribución empírica, σ-álgebra cola, σ-álgebra intercambiable.

- **Día 262. Ley fuerte con cuarto momento.** Si las Xᵢ son IID con E X₁⁴ < ∞, Sₙ/n → E X₁ c.s. *Usa: 112, 220, 223, 242, 248.*
- **Día 263. Números normales de Borel.** Casi todo número de [0, 1] tiene todos los dígitos con igual frecuencia en toda base. *Usa: 184, 245, 262.*
- **Día 264. Truncar no cambia el promedio.** Si E|X₁| < ∞ e Yₖ = Xₖ·1(|Xₖ| ≤ k), casi seguramente Xₖ = Yₖ salvo finitas veces. *Usa: 229, 248.*
- **Día 265. La varianza de las truncadas.** Σ Var(Yₖ)/k² ≤ 4E|X₁|. *Usa: 111, 112, 227, 229, 243.*
- **Día 266. Ley fuerte de los grandes números.** Si las Xᵢ son IID con E|X₁| < ∞, Sₙ/n → E X₁ c.s. *Usa: 107, 109, 111, 208, 220, 243, 248, 264, 265.*
- **Día 267. Sin media no hay ley.** Si E|X₁| = ∞, casi seguramente Sₙ/n no converge a un número. *Usa: 96, 229, 249.*
- **Día 268. Glivenko-Cantelli.** La función de distribución empírica converge uniformemente a F, c.s. *Usa: 131, 193, 266.*
- **Día 269. Cuántos recambios por año.** Si las duraciones son IID positivas de media μ, el número de renovaciones cumple N(t)/t → 1/μ c.s. *Usa: 97, 266.*
- **Día 270. Teorema de Shannon.** Si las Xᵢ son IID en un alfabeto finito, −(1/n) ln p(X₁, …, Xₙ) → H c.s. *Usa: 149, 266.*
- **Día 271. Ley cero-uno de Kolmogorov.** Un suceso de la σ-álgebra cola de variables independientes tiene probabilidad 0 o 1. *Usa: 240, 241.*
- **Día 272. Ley cero-uno de Hewitt-Savage.** Si las Xᵢ son IID, todo suceso que no cambia al permutar finitas de ellas tiene probabilidad 0 o 1. *Usa: 25, 188, 199, 242.*

### 36. Series aleatorias · días 273 a 276

Teoría de apoyo: Desigualdad maximal, convergencia de Σ Xₙ.

- **Día 273. Desigualdad maximal de Kolmogorov.** Si las Xᵢ son independientes de media 0, P(máxₖ≤ₙ |Sₖ| ≥ a) ≤ Var(Sₙ)/a². *Usa: 44, 209, 241, 242.*
- **Día 274. Series de variables independientes.** Si además Σ Var(Xₙ) < ∞, Σ Xₙ converge c.s.; por ejemplo, Σ ±1/n con signos al azar. *Usa: 103, 112, 185, 273.*
- **Día 275. Qué tan rápido.** Si las Xᵢ son IID de media 0 y varianza finita, Sₙ/n^{1/2+ε} → 0 c.s. *Usa: 112, 123, 274.*
- **Día 276. Desigualdad de Hoeffding.** Si las Xᵢ son independientes, de media 0 y |Xᵢ| ≤ cᵢ, P(Sₙ ≥ t) ≤ exp(−t²/(2Σcᵢ²)). *Usa: 114, 138, 148, 220, 242.*

## Parte 12 · Convergencia en distribución y teorema central del límite

Por qué aparece la campana, y cuándo aparece otra ley.

### 37. La campana a mano · días 277 a 279

Teoría de apoyo: Convergencia en distribución, continuidad de F.

- **Día 277. De Moivre-Laplace local.** Si 2k/√(2n) → x, P(S₂ₙ = 2k)·√(πn) → e^{−x²/2} para la moneda justa ±1. *Usa: 63, 150, 160.*
- **Día 278. De Moivre-Laplace.** P(a < S₂ₙ/√(2n) ≤ b) → ∫ₐᵇ e^{−x²/2}dx/√(2π). *Usa: 140, 212, 230, 277.*
- **Día 279. Ley del arcoseno.** La fracción de tiempo hasta la última visita al 0 converge a la ley de densidad 1/(π√(x(1 − x))) en (0, 1). *Usa: 86, 140, 159, 212.*

### 38. Convergencia en distribución · días 280 a 285

Teoría de apoyo: Convergencia débil, tensión, límite vago.

- **Día 280. Representación de Skorokhod.** Si Fₙ ⇒ F, hay variables Yₙ → Y c.s. con esas distribuciones. *Usa: 131, 239.*
- **Día 281. De probabilidad a distribución.** Xₙ → X en probabilidad implica Xₙ ⇒ X; el recíproco vale si X es constante. *Usa: 97, 185, 252.*
- **Día 282. Teorema de Portmanteau.** Xₙ ⇒ X equivale a E g(Xₙ) → E g(X) para g continua acotada, y a lím sup P(Xₙ ∈ F) ≤ P(X ∈ F) para F cerrado. *Usa: 131, 171, 185, 212, 280.*
- **Día 283. Función continua y Slutsky.** Si Xₙ ⇒ X, g(Xₙ) ⇒ g(X) con g continua; si además Yₙ → c en probabilidad, Xₙ + Yₙ ⇒ X + c y XₙYₙ ⇒ cX. *Usa: 252, 280, 281, 282.*
- **Día 284. Selección de Helly.** Toda sucesión de funciones de distribución tiene una subsucesión que converge a una función creciente en sus puntos de continuidad. *Usa: 57, 108, 131.*
- **Día 285. Tensión.** Todos los límites de subsucesiones son distribuciones si y solo si la sucesión es tensa. *Usa: 7, 193, 284.*

### 39. Funciones características · días 286 a 294

Teoría de apoyo: φ(t) = E e^{itX}, integral de una función compleja.

- **Día 286. Propiedades de φ.** |φ| ≤ 1, φ es uniformemente continua, y la de una suma de independientes es el producto. *Usa: 157, 209, 212, 242.*
- **Día 287. La característica de la normal.** Para la normal estándar, φ(t) = e^{−t²/2}. *Usa: 136, 143, 217, 230, 286.*
- **Día 288. Una tabla de características.** Las de la moneda, la Poisson, la uniforme y la exponencial, calculadas. *Usa: 143, 157, 216, 286.*
- **Día 289. Fórmula de inversión.** φ determina P(a < X < b) + ½P(X = a) + ½P(X = b); por eso determina la ley. *Usa: 188, 212, 228, 234, 286.*
- **Día 290. φ real y simetría.** X y −X tienen la misma ley si y solo si φ es real. *Usa: 157, 289.*
- **Día 291. Suma de normales.** La suma de normales independientes es normal, y se suman medias y varianzas. *Usa: 286, 287, 289.*
- **Día 292. Cuando φ es integrable.** Si ∫|φ| < ∞, X tiene densidad continua (1/2π)∫e^{−itx}φ(t)dt; así, la de la Cauchy es e^{−|t|}. *Usa: 212, 228, 288, 289.*
- **Día 293. φ cerca de cero.** Si E X² < ∞, φ(t) = 1 + itE X − t²E X²/2 + o(t²). *Usa: 158, 212.*
- **Día 294. Teorema de continuidad de Lévy.** Si φₙ → φ en todo punto y φ es continua en 0, φ es la característica de una ley y Xₙ ⇒ X. *Usa: 106, 228, 282, 285, 286, 289.*

### 40. El teorema central · días 295 a 304

Teoría de apoyo: Condición de Lindeberg, varianza total.

- **Día 295. Comparar productos.** Si |zₖ|, |wₖ| ≤ 1, |∏zₖ − ∏wₖ| ≤ Σ|zₖ − wₖ|. *Usa: 156.*
- **Día 296. Teorema central del límite.** Si las Xᵢ son IID de media μ y varianza σ² > 0, (Sₙ − nμ)/(σ√n) ⇒ N(0, 1). *Usa: 150, 287, 293, 294, 295.*
- **Día 297. Teorema de Lindeberg.** En un arreglo triangular de media 0, varianza total → 1 y sin términos dominantes, la suma ⇒ N(0, 1). *Usa: 158, 287, 294, 295.*
- **Día 298. Ciclos de una permutación.** El número de ciclos de una permutación al azar, menos ln n y dividido por √(ln n), ⇒ N(0, 1). *Usa: 62, 112, 149, 283, 297.*
- **Día 299. Teorema de las tres series.** Con independencia, Σ Xₙ converge c.s. si y solo si convergen Σ P(|Xₙ| > A) y las series de medias y varianzas de las truncadas. *Usa: 248, 249, 274, 283, 297.*
- **Día 300. Estimar también σ.** En el TCL se puede cambiar σ por la desviación estándar muestral. *Usa: 266, 283, 296.*
- **Día 301. Método delta.** Si √n(Tₙ − θ) ⇒ N(0, σ²) y g′(θ) existe, √n(g(Tₙ) − g(θ)) ⇒ N(0, g′(θ)²σ²). *Usa: 132, 280, 283.*
- **Día 302. Teorema local.** Para pasos enteros IID, de período 1, media 0 y varianza σ², √n·P(Sₙ = k) − e^{−k²/(2nσ²)}/(σ√(2π)) → 0 uniformemente en k. *Usa: 169, 212, 292, 293, 296.*
- **Día 303. Desigualdad de suavizado.** Si G tiene derivada acotada por λ, sup|F − G| ≤ (1/π)∫₋ₗᴸ |φ_F(t) − φ_G(t)|/|t| dt + 24λ/(πL). *Usa: 228, 244, 289, 292.*
- **Día 304. Berry-Esseen.** El error del TCL es a lo sumo 3E|X₁|³/(σ³√n), para media 0 y tercer momento finito. *Usa: 150, 158, 223, 287, 295, 303.*

### 41. Otras leyes límite · días 305 a 309

Teoría de apoyo: Poisson, variación total, proceso de Poisson, ley estable.

- **Día 305. Un promedio que no mejora.** Si las Xᵢ son Cauchy independientes, Sₙ/n tiene la misma ley que X₁. *Usa: 286, 289, 292.*
- **Día 306. Ley de los sucesos raros.** La suma de muchas indicadoras independientes de probabilidad pequeña, con suma de probabilidades → λ, ⇒ Poisson(λ). *Usa: 158, 288, 294, 295.*
- **Día 307. El error de Poisson.** La distancia en variación total entre la suma de indicadoras de probabilidades pᵢ y la Poisson de media Σpᵢ es a lo sumo Σpᵢ². *Usa: 72, 150, 246, 288, 289.*
- **Día 308. Los sombreros, en el límite.** El número de puntos fijos de una permutación al azar de n elementos ⇒ Poisson(1). *Usa: 63, 70, 148, 214, 282.*
- **Día 309. El proceso de Poisson.** Si los tiempos entre llegadas son exponenciales independientes de tasa λ, el número de llegadas hasta t es Poisson(λt). *Usa: 143, 232, 244, 246.*

### 42. Varias dimensiones · días 310 a 311

Teoría de apoyo: Vector aleatorio, matriz de covarianza, normal multivariante.

- **Día 310. Cramér-Wold.** Xₙ ⇒ X en ℝᵈ si y solo si θ·Xₙ ⇒ θ·X para todo θ; en particular, φ determina la ley en ℝᵈ. *Usa: 166, 225, 282, 285, 289, 294.*
- **Día 311. TCL en varias dimensiones.** Sumas normalizadas de vectores IID con covarianza Σ ⇒ N(0, Σ); componentes conjuntamente normales y no correlacionadas son independientes. *Usa: 178, 242, 291, 296, 310.*

## Parte 13 · Esperanza condicional y martingalas

Predecir con información parcial, y el juego justo que siempre se estabiliza.

### 43. Esperanza condicional · días 312 a 318

Teoría de apoyo: E(X | 𝓖), versión, distribución condicional regular.

- **Día 312. Existe y es única.** Si E|X| < ∞, hay una única variable 𝓖-medible, salvo sucesos nulos, con la misma integral que X en cada suceso de 𝓖. *Usa: 210, 235.*
- **Día 313. Promediar por bloques.** Si 𝓖 viene de una partición numerable, E(X | 𝓖) es el promedio de X en cada bloque. *Usa: 74, 312.*
- **Día 314. Lineal, monótona y con límites.** E(· | 𝓖) es lineal y monótona, y cumple la convergencia monótona condicional. *Usa: 208, 312.*
- **Día 315. Torre, conocido e independiente.** E(E(X | 𝓖) | 𝓗) = E(X | 𝓗) si 𝓗 ⊆ 𝓖; E(XY | 𝓖) = X·E(Y | 𝓖) si X es 𝓖-medible; E(X | 𝓖) = E X si X es independiente de 𝓖. *Usa: 203, 242, 314.*
- **Día 316. La mejor predicción.** Si E X² < ∞, E(X | 𝓖) es la proyección de X sobre L²(𝓖). *Usa: 179, 222, 224, 315.*
- **Día 317. Jensen condicional.** φ(E(X | 𝓖)) ≤ E(φ(X) | 𝓖) si φ es convexa. *Usa: 139, 184, 314.*
- **Día 318. Distribución condicional regular.** Si X es real, hay una versión de P(X ∈ · | 𝓖) que es una probabilidad para cada ω. *Usa: 57, 193, 205, 314.*

### 44. Martingalas · días 319 a 328

Teoría de apoyo: Filtración, martingala, sub y supermartingala, proceso predecible, tiempo de parada.

- **Día 319. No hay sistema para ganar.** Apostar de forma predecible y acotada en una martingala da otra martingala; detenerla también. *Usa: 315.*
- **Día 320. Descomposición de Doob.** Toda submartingala es, de forma única, una martingala más un proceso predecible creciente que empieza en 0. *Usa: 314, 315.*
- **Día 321. Desigualdad de los cruces.** Si X es submartingala, (b − a)·E Uₙ ≤ E(Xₙ − a)⁺ − E(X₀ − a)⁺. *Usa: 317, 319.*
- **Día 322. Convergencia de martingalas.** Una submartingala con sup E Xₙ⁺ < ∞ converge c.s. a un límite integrable. *Usa: 91, 104, 184, 208, 211, 321.*
- **Día 323. Converge, pero no en promedio.** El paseo simétrico detenido al llegar a 1 converge c.s. a 1 y no converge en L¹. *Usa: 319, 322.*
- **Día 324. Borel-Cantelli condicional.** Aₙ ocurre infinitas veces si y solo si Σ P(Aₙ | 𝓕ₙ₋₁) = ∞, salvo un suceso nulo. *Usa: 314, 319, 320, 322.*
- **Día 325. La urna de Pólya.** Con una bola de cada color, la proporción converge c.s. a una variable uniforme en [0, 1]. *Usa: 62, 63, 67, 252, 282, 322.*
- **Día 326. Extinción de una familia.** En un proceso de ramificación en que el número de hijos no es siempre 1, la extinción es segura si y solo si la media de hijos es ≤ 1. *Usa: 128, 138, 147, 220, 322.*
- **Día 327. Desigualdades maximales de Doob.** Para X ≥ 0 submartingala, a·P(máxₖ≤ₙ Xₖ ≥ a) ≤ E Xₙ, y ‖máxₖ≤ₙ Xₖ‖₂ ≤ 2‖Xₙ‖₂. *Usa: 44, 222, 227, 229, 315.*
- **Día 328. Martingalas en L².** Una martingala con sup E Xₙ² < ∞ converge c.s. y en L². *Usa: 208, 212, 322, 327.*

### 45. Integrabilidad uniforme · días 329 a 334

Teoría de apoyo: Familia uniformemente integrable, σ-álgebra límite, martingala hacia atrás.

- **Día 329. Teorema de Vitali.** Si Xₙ → X en probabilidad, Xₙ → X en L¹ si y solo si la familia es uniformemente integrable. *Usa: 211, 212, 220, 253.*
- **Día 330. Predicciones de una misma variable.** Si E|X| < ∞, la familia de todas las E(X | 𝓖) es uniformemente integrable. *Usa: 212, 220, 315, 317.*
- **Día 331. Aprender hasta saber.** Si 𝓕ₙ ↑ 𝓕∞, E(X | 𝓕ₙ) → E(X | 𝓕∞) c.s. y en L¹; de ahí la ley cero-uno de Lévy. *Usa: 187, 322, 329, 330.*
- **Día 332. Dicotomía de Kakutani.** Dos productos infinitos de probabilidades equivalentes son equivalentes o singulares, según si ∏∫√(fₙgₙ) es positivo o cero. *Usa: 124, 222, 235, 236, 271, 322, 328.*
- **Día 333. La ley fuerte, otra vez.** Toda martingala hacia atrás converge c.s. y en L¹; aplicada a Sₙ/n da la ley fuerte. *Usa: 206, 272, 315, 321, 329, 330.*
- **Día 334. Teorema de de Finetti.** Una sucesión infinita de ceros y unos intercambiable es una mezcla de monedas independientes. *Usa: 315, 318, 333.*

### 46. Parar a tiempo · días 335 a 340

Teoría de apoyo: Parada opcional, identidades de Wald.

- **Día 335. Parada opcional.** Si X es una martingala uniformemente integrable y T un tiempo de parada, E X_T = E X₀. *Usa: 319, 329, 331.*
- **Día 336. La ruina del jugador.** El paseo simétrico que empieza en 0 llega a b antes que a −a con probabilidad a/(a + b), y tarda ab pasos en promedio. *Usa: 208, 212, 319, 322.*
- **Día 337. La ruina con ventaja de la casa.** Si p ≠ 1/2, el paseo que empieza en 0 llega a b antes que a −a con probabilidad (1 − r^a)/(1 − r^{a+b}), con r = (1 − p)/p. *Usa: 212, 242, 249, 319.*
- **Día 338. Cuánto esperar una palabra.** Tecleando 26 letras al azar, ABRACADABRA tarda en promedio 26¹¹ + 26⁴ + 26 letras. *Usa: 212, 319, 336.*
- **Día 339. Identidades de Wald.** Si E T < ∞ y T es de parada, E S_T = E X₁·E T; con media 0 y varianza σ², E S_T² = σ²E T. *Usa: 208, 212, 224, 319, 328.*
- **Día 340. Desigualdad de Azuma.** Una martingala con saltos |Xₖ − Xₖ₋₁| ≤ cₖ cumple P(Xₙ − X₀ ≥ t) ≤ exp(−t²/(2Σcₖ²)). *Usa: 276, 314, 315.*

## Parte 14 · Cadenas de Markov y teorema ergódico

Azar con memoria de un paso y promedios en el tiempo.

### 47. Cadenas y recurrencia · días 341 a 344

Teoría de apoyo: Matriz de transición, propiedad de Markov, tiempo de regreso, estado recurrente, clase, período.

- **Día 341. Markov fuerte.** Dada una matriz de transición hay una cadena que la sigue, y desde un tiempo de parada finito vuelve a empezar. *Usa: 205, 241, 246, 315.*
- **Día 342. Volver siempre o casi nunca.** x es recurrente si y solo si Σₙ pⁿ(x, x) = ∞, y la recurrencia se contagia a los estados que x alcanza. *Usa: 109, 215, 248, 341.*
- **Día 343. El paseo vuelve a casa.** El paseo simple simétrico en ℤ y en ℤ² es recurrente. *Usa: 63, 65, 66, 112, 159, 342.*
- **Día 344. En tres dimensiones se pierde.** El paseo simple simétrico en ℤ³ es transitorio. *Usa: 66, 112, 159, 160, 342.*

### 48. Equilibrio · días 345 a 348

Teoría de apoyo: Medida estacionaria, recurrencia positiva, acoplamiento, variación total.

- **Día 345. El equilibrio y el regreso.** Una cadena irreducible y recurrente tiene una medida estacionaria, única salvo un factor; si el regreso medio es finito, π(x) = 1/Eₓ(Tₓ). *Usa: 118, 227, 341, 342.*
- **Día 346. La cadena olvida su inicio.** Si es irreducible, aperiódica y con distribución estacionaria π, pⁿ(x, y) → π(y). *Usa: 52, 341, 342, 345.*
- **Día 347. Balance detallado.** Si π(x)p(x, y) = π(y)p(y, x), π es estacionaria; así, la urna de Ehrenfest tiene equilibrio binomial. *Usa: 68, 118.*
- **Día 348. La ley fuerte de una cadena.** En una cadena irreducible con regreso medio finito, la fracción de tiempo en y tiende a π(y) c.s. *Usa: 266, 269, 341, 345.*

### 49. Promedios en el tiempo · días 349 a 352

Teoría de apoyo: Transformación que conserva la medida, suceso invariante, ergódica.

- **Día 349. Lema ergódico maximal.** Si T conserva P y Mₖ = máx(0, S₁, …, Sₖ), E(X; Mₖ > 0) ≥ 0. *Usa: 209, 218.*
- **Día 350. Teorema ergódico de Birkhoff.** Si T conserva P y E|X| < ∞, los promedios de X ∘ Tᵏ convergen c.s. y en L¹ a E(X | 𝓘). *Usa: 212, 314, 315, 329, 349.*
- **Día 351. Girar un ángulo irracional.** La rotación x ↦ x + θ (mód 1) con θ irracional es ergódica: cada intervalo recibe la fracción de tiempo de su longitud. *Usa: 53, 130, 194, 225, 350.*
- **Día 352. La ley fuerte, por última vez.** El desplazamiento de una sucesión IID es ergódico, y Birkhoff da la ley fuerte. *Usa: 271, 350.*

## Parte 15 · Movimiento browniano y principio de invariancia

La cumbre: el paseo al azar visto de lejos.

### 50. Construir el browniano · días 353 a 356

Teoría de apoyo: Proceso gaussiano, incrementos independientes, trayectoria continua, interpolación diádica.

- **Día 353. Existe el movimiento browniano.** Hay un proceso con incrementos normales independientes y trayectorias continuas. *Usa: 146, 172, 231, 241, 246, 248, 291, 311.*
- **Día 354. Simetrías del browniano.** B(ct)/√c y t·B(1/t), con valor 0 en t = 0, son también movimientos brownianos. *Usa: 185, 188, 311, 353.*
- **Día 355. Continuo y sin tangente.** Casi seguramente la trayectoria no es derivable en ningún punto. *Usa: 135, 184, 241, 353.*
- **Día 356. Variación cuadrática.** La suma de los cuadrados de los incrementos en los diádicos de [0, t] tiende a t c.s. *Usa: 109, 220, 230, 243, 248, 353.*

### 51. Propiedad fuerte de Markov · días 357 a 362

Teoría de apoyo: Filtración continua por la derecha, tiempo de parada en tiempo continuo.

- **Día 357. El browniano vuelve a empezar.** Desde un tiempo de parada T finito, B(T + t) − B(T) es un browniano independiente del pasado. *Usa: 205, 212, 240, 353.*
- **Día 358. Ley cero-uno de Blumenthal.** Todo suceso que depende solo del instante inicial tiene probabilidad 0 o 1; por eso el browniano cambia de signo de inmediato. *Usa: 185, 354, 357.*
- **Día 359. Martingalas del browniano.** B(t), B(t)² − t y exp(θB(t) − θ²t/2) son martingalas, y vale la parada opcional en tiempos acotados. *Usa: 148, 230, 315, 329, 330, 335, 357.*
- **Día 360. Reflexión en el browniano.** P(máxₛ≤ₜ B(s) ≥ a) = 2P(B(t) ≥ a). *Usa: 82, 185, 228, 357.*
- **Día 361. Ley del logaritmo iterado.** lím sup B(t)/√(2t ln ln t) = 1 c.s. cuando t → ∞. *Usa: 112, 149, 231, 248, 249, 354, 360.*
- **Día 362. Salir de un intervalo.** Desde 0, el browniano sale de (−a, b) por b con probabilidad a/(a + b), y tarda ab en promedio. *Usa: 208, 212, 336, 357, 359.*

### 52. La invariancia · días 363 a 365

Teoría de apoyo: Encaje de Skorokhod, paseo interpolado, convergencia débil en C[0, 1].

- **Día 363. Encaje de Skorokhod.** Si E X = 0 y E X² < ∞, hay un tiempo de parada T con B(T) ~ X y E T = E X². *Usa: 219, 227, 246, 357, 362.*
- **Día 364. Teorema de Donsker.** El paseo de pasos IID de media 0 y varianza 1, interpolado y dividido por √n, converge en distribución al browniano en C[0, 1]. *Usa: 169, 172, 260, 266, 282, 354, 363.*
- **Día 365. El máximo de cualquier paseo.** Si los pasos son IID de media 0 y varianza 1, P(máxₖ≤ₙ Sₖ ≤ x√n) → √(2/π)·∫₀ˣ e^{−y²/2}dy para x ≥ 0. *Usa: 282, 283, 360, 364.*
