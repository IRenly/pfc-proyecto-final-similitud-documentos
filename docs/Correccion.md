# Informe de Corrección — Proyecto Final: Similitud entre Documentos

Fundamentos de Programación Funcional y Concurrente — Proyecto final: detección de similitud entre documentos.

Aquí se argumenta que cada función hace lo que el enunciado pide, y se listan los casos de prueba propios. Cada sección dice quién la escribió. Las secciones de las funciones que no están aquí las completa el integrante que las implementó.

Notación: para un vector $v$, $|v|$ es su largo, $v[i, j)$ es el subvector de las posiciones $i$ a $j - 1$, y $v \mathbin{+\!+} w$ es la concatenación. Un documento tiene $t$ palabras y los fragmentos son de $k$ palabras, con $k \geq 1$.

# Parte Secuencial

## Punto 2.3: `normalizar( )` *(Dilan Yassefh García)*

### Especificación:

Dado un texto $s$, `normalizar(s)` pasa $s$ a minúsculas, convierte en separador todo carácter que no sea letra o dígito, y devuelve el vector de las palabras no vacías, en el orden en que aparecen.

Esta función no es recursiva ni iterativa: es la composición de cuatro operaciones sobre colecciones, y se argumenta una por una.

```scala
texto.toLowerCase.map(c => if (c.isLetterOrDigit) c else ' ')
  .split(' ')
  .filter(_.nonEmpty)
  .toVector
```

1. `toLowerCase` pasa el texto a minúsculas. Es la primera operación del enunciado.
2. `map(c => if (c.isLetterOrDigit) c else ' ')` produce una cadena del mismo largo en la que cada posición es una letra, un dígito o un espacio. Cada carácter que no era letra o dígito pasó a ser un separador, y los demás quedaron igual.
3. `split(' ')` corta la cadena en cada espacio. Cada pieza es una tira de caracteres sin espacios, es decir, formada solo por letras y dígitos. Las piezas salen en el orden de la cadena. Dos separadores seguidos, o uno al comienzo, dejan piezas vacías en el resultado.
4. `filter(_.nonEmpty)` elimina esas piezas vacías y conserva el orden de las demás.
5. `toVector` convierte el arreglo en `Vector`.

### Conclusión:
 Cada elemento del resultado es una tira no vacía de letras y dígitos en minúscula, delimitada por separadores o por los extremos del texto, es decir, una palabra. Las palabras salen en el orden del texto y no falta ninguna: toda tira maximal de letras y dígitos queda entre dos cortes de `split`. Así el resultado es el que pide la especificación.

### Casos límite:

- Texto vacío: no hay ninguna pieza no vacía, y el resultado es `Vector()`.
- Solo signos: el paso 2 produce solo espacios, no queda ninguna palabra, y el resultado es `Vector()`.

## Punto 2.4: `fragmentos( )` *(Dilan Yassefh García)*

### Especificación: 

Sea $ts$ un vector de $t$ palabras. `fragmentos(ts, k)` son las ventanas de $k$ palabras consecutivas, en el orden en que aparecen:

```math
F(ts, k) = \langle\, ts[i, i + k) \;\mid\; 0 \leq i \leq t - k \,\rangle
```

El vector tiene $\max(t - k + 1,\, 0)$ elementos, y es vacío si $t < k$.

```scala
def fragmentos(ts: Vector[String], k: Int): Vector[Fragmento] = {
  @scala.annotation.tailrec
  def aux(resto: Vector[String], acc: Vector[Fragmento]): Vector[Fragmento] = {
    if (resto.isEmpty || resto.length < k) acc
    else aux(resto.tail, acc :+ resto.take(k))
  }
  aux(ts, Vector())
}
```

`aux` es recursiva de cola, es decir, un proceso iterativo. Se aplica la forma de argumento para programas iterativos.

### Demostración.

**Estado.** $s = (resto, acc)$.

**Estado inicial.** $s_0 = (ts, \text{Vector}())$.

**Estado final.** $(resto, acc)$ es final si $|resto| < k$ (con $k \geq 1$,
`resto.isEmpty` implica esto, así que esa parte de la condición es redundante).

**Invariante.** Sea $d = t - |resto|$ el número de palabras que ya se dejaron atrás. Entonces:

```math
\text{Inv}(resto, acc) \equiv 0 \leq d \land resto = ts[d, t) \land acc = \langle\, ts[i, i + k) \mid 0 \leq i < d \,\rangle
```

**Transformación.** Si $|resto| \geq k$:
$\text{transformar}(resto, acc) = (resto.\text{tail},\; acc \mathbin{:+} resto.\text{take}(k))$.

**1. $\text{Inv}(s_0)$.** Con $resto = ts$ se tiene $d = 0$, $resto = ts[0, t)$, y $acc$ es vacío, que es el vector de ventanas con $0 \leq i < 0$.

**2. La transformación conserva la invariante.** Sea $(resto, acc)$ un estado no final que cumple $\text{Inv}$ con $d$, y por tanto $|resto| \geq k$.

- Como $resto = ts[d, t)$, se tiene $resto.\text{tail} = ts[d + 1, t)$. El nuevo estado tiene $d' = d + 1$, y la primera parte de la invariante se cumple.
- Como $|resto| \geq k$, `resto.take(k)` $= ts[d, d + k)$. El nuevo acumulado es $\langle ts[i, i+k) \mid 0 \leq i < d \rangle \mathbin{:+} ts[d, d+k)$, que es $\langle ts[i, i+k) \mid 0 \leq i < d + 1 \rangle$.

Entonces $\text{Inv}$ vale con $d' = d + 1$.

**3. $\text{Inv}(s_f) \rightarrow \text{respuesta}(s_f) == F(ts, k)$.** En un estado final $|resto| < k$, es decir, $t - d < k$, de donde $d > t - k$.

- Si $t \geq k$: todos los estados anteriores tenían $|resto| \geq k$, así que el estado final es el primero con $d > t - k$, que es $d = t - k + 1$. El acumulado tiene las ventanas con $0 \leq i < t - k + 1$, es decir, $0 \leq i \leq t - k$: es $F(ts, k)$.
- Si $t < k$: el estado inicial ya es final con $d = 0$, y el acumulado es vacío, que es $F(ts, k)$.

**4. Terminación.** En cada paso $|resto|$ baja en 1, y la ejecución se detiene cuando $|resto| < k$. Esto ocurre después de $\max(t - k + 1, 0)$ pasos.

Entonces `fragmentos(ts, k)` $=$ `aux(ts, Vector())` $= F(ts, k)$.

Nota: con $k \leq 0$ la condición $|resto| < k$ nunca se cumple, y la ejecución termina solo por `resto.isEmpty`. Ese caso está fuera de la especificación, y la argumentación supone $k \geq 1$.

## Punto 2.5: `huella( )` *(Dilan Yassefh García)* y `huellas( )` *(Juan José García López)*

### Corrección de `huella( )`

La función `huella` obtiene los fragmentos de un documento y los convierte en un conjunto. De esta manera, cada fragmento aparece una sola vez en la huella.

### Especificación:

Sea un documento `d` con vector de palabras `words` y sea `k` el tamaño de los fragmentos.

La huella debe contener exactamente los fragmentos generados a partir de las palabras del documento:

$$
huella(d,k)=fragmentos(words,k).toSet
$$

### Demostración.

La función realiza una coincidencia de patrones sobre el documento para obtener su identificador y su vector de palabras.

Después llama a `fragmentos(words,k)`, que genera los fragmentos correspondientes. Finalmente, aplica `toSet`, que convierte el resultado en un conjunto y elimina los elementos repetidos.

Por tanto, si `fragmentos` genera correctamente los fragmentos según su especificación, la función devuelve la huella esperada del documento.

La corrección de esta función depende de la implementación de `fragmentos`.

### Corrección de `huellas( )`

La función genera un vector de huellas a partir de un corpus de documentos, manteniendo el orden original.

### Especificación:

Sea un corpus:

$$
C=\langle d_0,d_1,\ldots,d_{n-1}\rangle
$$

La función debe devolver:

$$
H(C,k)=\langle huella(d_0,k),\ldots,huella(d_{n-1},k)\rangle
$$

### Propiedad de la huella: no supera $t - k + 1$ fragmentos 

**Propiedad.** Para un documento de $t$ palabras, `huella(d, k)` tiene a lo sumo $\max(t - k + 1, 0)$ elementos.

**Argumento.** `huella(d, k)` es `fragmentos(palabras(d), k).toSet`. Por la sección 2, el vector tiene exactamente $\max(t - k + 1, 0)$ elementos. Un conjunto construido desde un vector tiene a lo sumo tantos elementos como el vector, porque cada elemento del conjunto sale de al menos una posición del vector y las posiciones repetidas se funden en una. Entonces:

```math
|\text{huella}(d, k)| \leq |\text{fragmentos}(ts, k)| = \max(t - k + 1,\, 0)
```

**Cuándo hay igualdad.** La igualdad se da si y solo si no hay dos ventanas iguales. Por ejemplo, `Vector("a", "b", "a", "b", "a")` con $k = 2$ tiene $t - k + 1 = 4$ ventanas, pero solo dos distintas: $[a, b]$ y $[b, a]$. El caso `huella: sin repetidos, tamaño t-k+1` de las pruebas muestra el caso de igualdad.

### Demostración.

La función recorre todos los documentos del corpus mediante una comprensión `for`.

En cada iteración ejecuta `huella(doc,k)` y utiliza `yield` para agregar el resultado al vector.

* Cada documento se procesa exactamente una vez.
* No se omite ningún documento.
* El orden de los resultados es el mismo que el orden del corpus.

Por lo tanto, si `huella` calcula correctamente la huella de cada documento, `huellas` devuelve el vector definido en la especificación.

## Punto 2.6: `jaccard( )` *(Juan José García López)*

La función calcula el índice de Jaccard de dos huellas mediante el tamaño de su intersección dividido entre el tamaño de su unión.

### Especificación:

Sean dos huellas `A` y `B`:

$$
J(A,B)=
\begin{cases}
0.0 & \text{si } A=\emptyset \text{ o } B=\emptyset\\
\frac{|A\cap B|}{|A\cup B|} & \text{en otro caso}
\end{cases}
$$

### Demostración.

La función utiliza una expresión `match` para evaluar las dos huellas y distingue 3 casos.

**Caso 1: alguna huella está vacía.**

La primera condición comprueba:

```scala
set1.isEmpty || set2.isEmpty
```

Si alguna de las dos huellas está vacía, la función devuelve `0.0`.

Esta comprobación evita acceder a `head` cuando una huella no contiene elementos. Además, como se utiliza el operador `||`, si la primera condición es verdadera, no se evalúa la segunda.

**Caso 2: ambas huellas contienen elementos.**

Si ninguna huella está vacía, se evalúa la condición adicional:

```scala
set1.head.isEmpty && set2.head.isEmpty
```

Si los primeros fragmentos de ambas huellas están vacíos, la función devuelve `0.0`.


**Caso 3: las huellas y los fragmentos no están vacíos.**

La función realiza las siguientes operaciones:

* Calcula `set1 intersect set2`, obteniendo los elementos que aparecen en ambas huellas.
* Calcula `set1 union set2`, obteniendo los elementos de ambas huellas sin repetirlos.
* Obtiene el tamaño de la intersección y lo convierte a `Double`.
* Divide ese resultado entre el tamaño de la unión.

Cuando la unión no está vacía, el resultado coincide con la definición del índice de Jaccard.

Para cumplir completamente la especificación, la comprobación del primer caso debe realizarse con `set1.isEmpty && set2.isEmpty`.

## Punto 2.7: `parejas( )` *(Juan José García López)*

La función genera todas las parejas de índices `(i,j)` donde `i` es menor que `j`.

### Especificación:

Para un entero `n` no negativo, se define el conjunto de parejas:

$$
P(n)=\{(i,j)\mid 0\leq i<j<n\}
$$

La cantidad de parejas debe ser:

$$
|P(n)|=\frac{n(n-1)}{2}
$$

### Demostración.

La función construye primero un vector con los índices desde `0` hasta `n-1`.

Después recorre cada índice `i` del vector.

Para cada índice `i`, utiliza `dropWhile(_ != i)` para eliminar los elementos anteriores y llegar hasta el índice actual. Luego utiliza `drop(1)` para eliminar el propio índice y obtener solamente los índices posteriores.

La condición `if i < j` garantiza que todas las parejas cumplan la condición establecida en la especificación.

* Cada pareja generada contiene dos índices válidos.
* El primer índice siempre es menor que el segundo.
* Ninguna pareja se repite.
* Todas las combinaciones posibles se generan.

La cantidad de parejas corresponde a:

$$
(n-1)+(n-2)+\cdots+1
$$

Por lo tanto:

$$
|P(n)|=\frac{n(n-1)}{2}
$$

Para `n = 0` o `n = 1`, no existen parejas posibles y la función devuelve un vector vacío.

En consecuencia, `parejas` genera correctamente todas las parejas de índices que cumplen la especificación.

## Punto 2.8: `similitudes( )` *(Georsuans Sebastián Giraldo)*

### Especificación
 Dados $hs = \langle H_0, \ldots, H_{n-1} \rangle$ y $ps = \langle (i_0, j_0), \ldots, (i_{m-1}, j_{m-1}) \rangle$ con $0 \leq i_r, j_r < n$:

```math
\text{similitudes}(hs, ps) = \langle\, (i_r, j_r, J(H_{i_r}, H_{j_r})) \;\mid\; 0 \leq r < m \,\rangle
```

### Demostración
`ps.map { case (i, j) => (i, j, jaccard(hs(i), hs(j))) }` aplica `Vector.map` con una función pura sobre cada elemento de $ps$. Por definición de `map`, el vector resultante tiene longitud $|ps| = m$ y en cada posición $r \in [0, m)$ contiene $(i_r, j_r, \text{jaccard}(hs(i_r), hs(j_r))) = (i_r, j_r, J(H_{i_r}, H_{j_r}))$. $\square$

## Punto 2.9: `indiceInvertido( )` *(Cristian Daniel Martínez)*

La función `indiceInvertido` construye un mapa que relaciona cada fragmento con los índices de los documentos en los que aparece.

### Especificación:

Sea `hs` un vector de huellas. El índice invertido debe cumplir que, para cada fragmento `f`:

$$
I(f)=\{i \mid 0 \leq i < hs.size
\land f \in hs(i)\}
$$

Es decir, el conjunto asociado a un fragmento contiene exactamente los índices de las huellas que incluyen ese fragmento.

### Demostración.

La función comienza utilizando `zipWithIndex`, que asocia cada huella con su posición original en el vector.

Después utiliza `foldLeft` para recorrer todas las parejas formadas por una huella y su índice. Para cada una, realiza otro `foldLeft` que recorre los fragmentos de esa huella.

Para cada fragmento se ejecuta:

```scala
mapa.updated(
  fragmento,
  mapa.getOrElse(fragmento, Set.empty[Int]) + i
)
```

Esta operación obtiene el conjunto de índices asociado al fragmento. Si todavía no existe, utiliza un conjunto vacío. Después agrega el índice actual y actualiza el mapa.

**Caso inicial:**

El mapa comienza vacío. Por tanto, no contiene índices incorrectos y satisface la especificación para los fragmentos que todavía no han sido procesados.

**Paso inductivo:**

Suponiendo que el mapa contiene correctamente los índices de todos los fragmentos procesados, al procesar una nueva huella se agrega su índice a cada uno de sus fragmentos.

Como las huellas son conjuntos, cada fragmento se procesa una sola vez dentro de cada documento. Además, los índices se obtienen de `zipWithIndex`, por lo que corresponden a las posiciones originales.

Por tanto, el mapa mantiene la propiedad durante todo el recorrido.

Al finalizar, contiene para cada fragmento exactamente los documentos en los que aparece.

## Punto 2.10: `parejasCandidatas( )` *(Cristian Daniel Martínez)*

La función `parejasCandidatas` obtiene todas las parejas de documentos que comparten al menos un fragmento.

### Especificación:

Sea `idx` el índice invertido. El resultado debe contener exactamente las parejas de índices distintos que aparecen juntos en alguno de los conjuntos del índice.

$$
P=\bigcup_{f \in idx.keys}
\{(i,j)\mid i<j,\ i\in idx(f),\ j\in idx(f)\}
$$

Además, cada pareja debe aparecer una sola vez y el vector debe estar ordenado.

### Demostración.

La función recorre los valores del índice invertido mediante `idx.values`.

Cada valor es un conjunto de índices de documentos que comparten un fragmento.

Primero convierte el conjunto en un vector y lo ordena. Después utiliza `combinations(2)` para generar todas las combinaciones posibles de dos índices diferentes.

Como los índices están ordenados, cada combinación se obtiene en el orden correspondiente y se transforma en una pareja `(par(0), par(1))`.

**Cobertura de las parejas:**

Si dos documentos comparten un fragmento, sus índices pertenecen al mismo conjunto del índice invertido. Por tanto, `combinations(2)` genera la pareja correspondiente.

**Ausencia de parejas inválidas:**

Cada pareja generada proviene de un mismo conjunto del índice invertido. Por tanto, sus dos documentos comparten al menos un fragmento.

**Ausencia de duplicados:**

Una misma pareja puede generarse al recorrer distintos fragmentos compartidos. La operación `distinct` elimina esas repeticiones.

Finalmente, `sorted` ordena las parejas del resultado.

Por tanto, la función devuelve todas las parejas candidatas, sin duplicados y ordenadas.

## Punto 2.11: `ranking( )` *(Georsuans Sebastián Giraldo)*

### Especificación

Dados un vector de mediciones $ss$, un umbral $\tau \in [0, 1]$ y un tope $p \geq 1$, `ranking(ss, tau, p)` devuelve los primeros $\min(p, |S_\tau|)$ elementos de $S_\tau = \{(i, j, s) \in ss \mid s \geq \tau\}$, ordenados de mayor a menor similitud $s$ y desempatando por menor $(i, j)$.

### Demostración

1. `ss.filter { case (_, _, sim) => sim >= umbral }` retiene exactamente el subconjunto $S_\tau$.
2. `.sortBy { case (i, j, sim) => (-sim, i, j) }` ordena por orden lexicográfico sobre `Tuple3[Double, Int, Int]`: $-s_1 < -s_2 \iff s_1 > s_2$, y si $s_1 = s_2$ desempata por $i_1 < i_2$, luego $j_1 < j_2$. Sobre parejas $(i, j)$ sin duplicados esto define un orden total estricto único, independiente del orden de entrada.
3. `.take(p)` toma el prefijo de tamaño $\min(p, |S_\tau|)$. $\square$

## Punto 2.12: `detectarDirecto( )` *(Georsuans Sebastián Giraldo)* y `detectarConIndice( )` *(Cristian Daniel Martínez)*

## Corrección de `detectarDirecto( )`

Compone secuencialmente `huellas(c, k)`, `parejas(c.length)`, `similitudes(hs, ps)` y `ranking(ms, umbral, p)`. Por la corrección de cada componente, evalúa todas las $\binom{n}{2}$ parejas $(i, j)$ con $0 \leq i < j < n$ y entrega el ranking exacto.

**Propiedad de equivalencia con el índice invertido ($\tau > 0$):** Si una pareja $(i, j)$ no aparece en `parejasCandidatas(indiceInvertido(hs))`, entonces no existe ningún fragmento $g \in H_k(d_i) \cap H_k(d_j)$, luego $|H_k(d_i) \cap H_k(d_j)| = 0 \implies J(H_k(d_i), H_k(d_j)) = 0$. Para todo umbral $\tau > 0$, ninguna pareja con similitud $0$ supera `filter(sim >= tau)`, y como `sortBy((-sim, i, j))` impone un orden total único, `detectarDirecto(c, k, tau, p) == detectarConIndice(c, k, tau, p)`.

## Corrección de `detectarConIndice( )`

La función `detectarConIndice` coordina las funciones anteriores para obtener las mediciones de similitud entre documentos candidatos.

### Especificación:

Sea `c` un corpus, `k` el tamaño de los fragmentos, `umbral` el valor mínimo de similitud y `p` el parámetro utilizado por el ranking.

La función debe realizar la siguiente composición:

$$
hs=huellas(c,k)
$$

$$
idx=indiceInvertido(hs)
$$

$$
cand=parejasCandidatas(idx)
$$

$$
ms=similitudes(hs,cand)
$$

$$
resultado=ranking(ms,umbral,p)
$$

### Demostración.

La función ejecuta las operaciones en un orden secuencial.

**Primer paso:**

Calcula las huellas del corpus mediante `huellas(c,k)`. Cada posición del vector resultante corresponde al documento que ocupa esa misma posición en el corpus.

**Segundo paso:**

Construye el índice invertido con `indiceInvertido(hs)`. Este índice permite localizar los documentos que comparten fragmentos.

**Tercer paso:**

Obtiene las parejas candidatas mediante `parejasCandidatas(idx)`. Estas parejas corresponden a documentos que comparten al menos un fragmento.

**Cuarto paso:**

Calcula las similitudes de las parejas candidatas mediante `similitudes(hs,cand)`.

**Quinto paso:**

Aplica `ranking(ms,umbral,p)` para obtener el resultado final.

Como cada variable recibe el resultado de la operación anterior, la función mantiene la relación entre las huellas, los índices de los documentos, las parejas candidatas y sus mediciones.

Por tanto, la función realiza correctamente la composición del proceso, siempre que `huellas`, `similitudes` y `ranking` cumplan sus respectivas especificaciones.

La corrección de esta última función depende también de la implementación de `similitudes` y `ranking`, que no forman parte del código presentado.


# Parte Paralela

## Punto 3.1: `huellasPar( )` *(Dilan Yassefh García y Juan José García)*

**Especificación.** `huellasPar(c, k)` $=$ `huellas(c, k)`, para todo corpus
$c$ y todo $k$.

```scala
def huellasPar(c: Corpus, k: Int): Vector[Huella] = {
  val (izquierda, derecha) = c.splitAt(c.length / 2)
  val (hi, hd) = parallel(huellas(izquierda, k), huellas(derecha, k))
  hi ++ hd
}
```

**Argumento.** Sea $n = |c|$ y $m = \lfloor n / 2 \rfloor$.

1. `huellas(c, k)` es `c.map(doc => huella(doc, k))`: el `for` con `yield` se
   traduce a un `map`.
2. `c.splitAt(m)` da `(izquierda, derecha)` con
   $c = izquierda \mathbin{+\!+} derecha$ y $|izquierda| = m$.
3. `map` se distribuye sobre la concatenación:

```math
(a \mathbin{+\!+} b).\text{map}(f) = a.\text{map}(f) \mathbin{+\!+} b.\text{map}(f)
```

Entonces `huellas(c, k)` $=$ `huellas(izquierda, k) ++ huellas(derecha, k)`.
4. `parallel(A, B)` calcula $A$ y $B$ en tareas distintas y devuelve la pareja
   de sus valores. `huella` es una función pura: solo lee su entrada, que es
   inmutable (`Vector`, `String`, `Set`), y no escribe en ningún estado
   compartido. Por eso el resultado de calcular $A$ y $B$ en paralelo es el
   mismo que el de calcularlos uno después del otro, y las dos tareas no
   pueden interferirse.
5. `hi ++ hd` pone la mitad izquierda antes que la derecha, y el orden queda
   igual al de $c$.

Entonces `huellasPar(c, k)` $=$ `huellas(c, k)`.

Casos límite: con $n = 0$ ambas mitades son vacías y el resultado es
`Vector()`. Con $n = 1$, $m = 0$, la mitad izquierda es vacía y la derecha
tiene el único documento; el resultado sigue siendo una huella.

## Punto 3.2: `similitudesPar( )` *(Dilan Yassefh García)*

**Especificación.** `similitudesPar(hs, ps, corte)` $=$ `similitudes(hs, ps)`
para todo vector de huellas `hs`, todo vector de parejas `ps` y todo `corte`.
En particular, el orden de las mediciones es el de `ps`.

```scala
def similitudesPar(hs: Vector[Huella], ps: Vector[Pareja],
                   corte: Int): Vector[Medicion] = {
  if (ps.length <= corte || ps.length <= 1) similitudes(hs, ps)
  else {
    val (izquierda, derecha) = ps.splitAt(ps.length / 2)
    val (mi, md) = parallel(
      similitudesPar(hs, izquierda, corte),
      similitudesPar(hs, derecha, corte))
    mi ++ md
  }
}
```

La función es recursiva en árbol: dos llamadas sobre vectores más pequeños. Se
demuestra por inducción fuerte sobre $n = |ps|$, con `hs` y `corte` fijos.

```math
\forall n \in \mathbb{N} : |ps| = n \rightarrow \text{similitudesPar}(hs, ps, corte) == \text{similitudes}(hs, ps)
```

**Caso base:** $n \leq corte$ o $n \leq 1$. La condición del `if` es verdadera
y la función devuelve `similitudes(hs, ps)`. Es igual a sí misma.

**Caso de inducción:** $n > corte$ y $n \geq 2$. La condición es falsa y se
parte `ps` en `izquierda` y `derecha` con $m = \lfloor n / 2 \rfloor$:

- $|izquierda| = m$, y como $n \geq 2$, se tiene $1 \leq m < n$.
- $|derecha| = n - m$, y como $m \geq 1$, se tiene $n - m < n$.

Los dos son más cortos que $n$. Por la hipótesis de inducción:

```math
\text{similitudesPar}(hs, izquierda, corte) == \text{similitudes}(hs, izquierda)
```

```math
\text{similitudesPar}(hs, derecha, corte) == \text{similitudes}(hs, derecha)
```

Como `similitudes(hs, ps)` es
`ps.map { case (i, j) => (i, j, jaccard(hs(i), hs(j))) }`, y `map` se
distribuye sobre la concatenación (igual que en la sección 4), con
$ps = izquierda \mathbin{+\!+} derecha$:

```math
\text{similitudes}(hs, ps) = \text{similitudes}(hs, izquierda) \mathbin{+\!+} \text{similitudes}(hs, derecha)
```

Como `jaccard` es pura y `hs` es inmutable, las dos llamadas de `parallel` no
se interfieren, y `mi ++ md` es exactamente el lado derecho de la igualdad
anterior. Entonces $\text{similitudesPar}(hs, ps, corte) == \text{similitudes}(hs, ps)$.

Concluimos por inducción que la igualdad vale para todo $n$.

**Terminación.** En cada llamada recursiva el largo de `ps` baja
estrictamente, como se vio en el caso de inducción. La condición
`ps.length <= 1` hace que la recursión pare aunque `corte` sea cero o
negativo: sin ella, con `ps` vacío y `corte` $< 0$ se llamaría una y otra vez
con otro vector vacío.

## Punto 3.3: `fusionar( )` *(Juan José García López)* e `IndiceInvertidoPar( )` *(Cristian Daniel Martínez)*

## Punto 3.4: `detectarDirectoPar( )` *(Georsuans Sebastián Giraldo)* y `detectarConIndicePar( )` *(Juan José García López)*
## 9. Corrección de `fusionar`

**Especificación.** Sean $i_1$ e $i_2$ dos índices invertidos. Para cada
fragmento $g$, el resultado debe asociar el conjunto de documentos
$(i_1(g) \cup i_2(g))$, considerando vacío el conjunto de una clave que no
aparezca en uno de los mapas. En notación funcional:

$$
\text{fusionar}(i_1,i_2)(g)
= i_1.getOrElse(g,\varnothing) \cup i_2.getOrElse(g,\varnothing).
$$

**Demostración.** La implementación ejecuta `i2.foldLeft(i1)`. Demostramos
por inducción sobre la cantidad de entradas procesadas de `i2` que el
acumulador contiene la unión correcta de `i1` con las entradas ya recorridas.

- **Caso base:** antes de procesar entradas, el acumulador es `i1`. Por tanto,
  contiene exactamente las asociaciones del primer índice.
- **Paso inductivo:** supóngase que el acumulador `acc` contiene la unión
  correcta después de procesar las primeras $r$ entradas. Sea la siguiente
  entrada $(g,S)$ de `i2`. La expresión
  `acc.getOrElse(g, Set.empty[Int]) ++ S` obtiene la unión del conjunto que ya
  estaba asociado a $g$ con el conjunto $S$. La operación `updated` conserva
  las demás claves y actualiza únicamente $g$. Por tanto, el nuevo acumulador
  contiene la unión correcta después de procesar $r+1$ entradas.
- **Conclusión:** al terminar `foldLeft`, se han procesado todas las entradas
  de `i2`; el mapa resultante contiene todas las claves y la unión de los
  conjuntos de ambos índices.

La operación `++` sobre `Set` elimina duplicados, por lo que una posición no
aparece repetida. Además, `Map` y `Set` son inmutables: `updated` produce un
nuevo mapa y no modifica `i1` ni `i2`. En consecuencia, `fusionar` satisface
la especificación. $\square$

**Propiedades derivadas.** La unión de conjuntos es asociativa y conmutativa,
por lo que la fusión no depende del orden de los dos índices:

$$
\text{fusionar}(i_1,i_2)=\text{fusionar}(i_2,i_1).
$$

El mapa vacío es elemento neutro:

$$
\text{fusionar}(i,\varnothing)=i
\quad\text{y}\quad
\text{fusionar}(\varnothing,i)=i.
$$

Estas propiedades se verifican también en los casos propios de `fusionar` de
`SimilitudParTest.scala`.

---

## 10. Corrección de `indiceInvertidoPar`

**Especificación.** Para cualquier vector de huellas `hs`,

$$
\text{indiceInvertidoPar}(hs)=\text{indiceInvertido}(hs).
$$

La igualdad exige que cada fragmento quede asociado exactamente al conjunto
de posiciones globales de las huellas en las que aparece.

**Demostración.** Sea $s=|hs|$ y $m=\lfloor s/2\rfloor$.

**Caso base: $s\leq 1$.** La función devuelve directamente
`indiceInvertido(hs)`. La igualdad se cumple por definición. Esto incluye el
vector vacío y el vector con una sola huella.

**Caso inductivo: $s>1$.** La operación `splitAt(m)` produce dos vectores
`izq` y `der` tales que:

$$
hs = izq \mathbin{++} der,
\qquad |izq|=m,
\qquad |der|=s-m.
$$

Por la definición de `indiceInvertido`, el índice de `izq` utiliza posiciones
locales $0,\ldots,m-1$. El índice de `der` también comienza en cero, pero sus
posiciones deben corresponder globalmente a $m,\ldots,s-1$. La transformación

```scala
doc.map(_ + s / 2)
```

suma $m$ a cada posición del índice derecho, por lo que convierte cada
posición local $r$ en la posición global $r+m$.

Así, `i1` contiene las asociaciones correctas para la mitad izquierda y
`fixi2` contiene las asociaciones correctas para la mitad derecha. Como las
mitades son disjuntas y cubren todo `hs`, la unión de ambos índices contiene
exactamente las posiciones globales en las que aparece cada fragmento.

Finalmente, `fusionar(i1, fixi2)` une los conjuntos de posiciones de las claves
que aparecen en ambas mitades y conserva las claves que aparecen en una sola.
Por la corrección de `fusionar`, el resultado es exactamente el índice
invertido de `hs`. Por tanto,

$$
\text{indiceInvertidoPar}(hs)=\text{indiceInvertido}(hs).
$$

$\square$

**Por qué es necesario desplazar los índices.** Si no se sumara $m$ a las
posiciones de `i2`, la posición local cero de la mitad derecha se confundiría
con la posición cero del corpus completo. El índice podría entonces asociar
un fragmento al documento equivocado. El desplazamiento evita ese error,
incluidos los vectores de tamaño impar, porque `splitAt(s / 2)` utiliza la
misma división entera que el desplazamiento.

**Paralelismo y pureza.** Las dos llamadas a `indiceInvertido` reciben mitades
inmutables y trabajan de forma independiente. No comparten estado mutable; por
ello pueden ejecutarse con `parallel` sin alterar el resultado. La
paralelización cambia el orden temporal de ejecución, pero no las asociaciones
que construye cada cálculo.

---
### Corrección de `detectarConIndicePar`

La función `detectarConIndicePar` implementa la detección de similitud entre documentos utilizando un índice invertido y operaciones paralelas. Su objetivo es obtener las parejas de documentos que comparten fragmentos, calcular sus similitudes y devolver un ranking con los resultados que cumplen el umbral establecido.

### Especificación

Sean:

- \(c\): corpus de documentos.
- \(k\): tamaño de los fragmentos.
- \(\tau\): umbral mínimo de similitud.
- \(p\): cantidad máxima de resultados.
- \(corte\): límite utilizado para dividir el trabajo paralelo.

La función debe devolver el mismo resultado que la versión secuencial `detectarConIndice`, conservando el orden y los valores de las mediciones.

Su implementación realiza las siguientes operaciones:

\[
hs=huellasPar(c,k)
\]

\[
idx=indiceInvertidoPar(hs)
\]

\[
cand=parejasCandidatas(idx)
\]

\[
ms=similitudesPar(hs,cand,corte)
\]

\[
resultado=ranking(ms,\tau,p)
\]

### Demostración de corrección

La función se considera correcta si cada una de sus etapas conserva los resultados esperados y la composición produce el mismo ranking que la solución secuencial.

**1. Cálculo de las huellas**

La función `huellasPar` calcula la huella de cada documento de manera paralela. Como las huellas se calculan independientemente, dividir el corpus no modifica el resultado individual de cada documento.

Además, la concatenación de las dos mitades conserva el orden original del corpus. Por tanto, cada huella mantiene el índice correspondiente a su documento.

**2. Construcción del índice invertido**

La función `indiceInvertidoPar` divide las huellas en dos partes y construye ambos índices en paralelo.

Las posiciones de la mitad derecha se corrigen sumando el desplazamiento correspondiente a su posición dentro del vector original. Después, `fusionar` combina los dos índices y une los conjuntos de documentos asociados a cada fragmento.

Por tanto, el índice resultante conserva correctamente las posiciones originales de los documentos.

**3. Obtención de parejas candidatas**

La función `parejasCandidatas` obtiene las parejas de documentos que comparten al menos un fragmento.

Si dos documentos comparten un fragmento, ambos aparecen en el conjunto de índices asociado a ese fragmento. Por consiguiente, la pareja será incluida entre las candidatas.

Las parejas que no comparten ningún fragmento no se incluyen. Esto es válido porque su intersección de huellas es vacía y, por tanto, su similitud de Jaccard es cero.

**4. Cálculo paralelo de similitudes**

La función `similitudesPar` divide el vector de parejas candidatas en partes más pequeñas y calcula sus similitudes en paralelo.

La división no modifica las parejas ni las huellas utilizadas para calcular cada medición. Además, la concatenación de los resultados conserva el orden de las parejas originales.

Por tanto, las mediciones obtenidas corresponden a las mismas que produciría `similitudes`.

**5. Construcción del ranking**

Finalmente, `ranking` filtra las mediciones que cumplen el umbral \(\tau\), ordena los resultados de mayor a menor similitud y conserva como máximo \(p\) elementos.

Como las etapas anteriores producen las mismas huellas, parejas y mediciones que la versión secuencial, el ranking final también coincide.

En consecuencia, `detectarConIndicePar` es correcta siempre que las funciones auxiliares cumplan sus respectivas especificaciones.

### Casos de prueba propios

Se agregaron cinco pruebas para comprobar el comportamiento de `detectarConIndicePar` en diferentes situaciones.

**Caso 1: corpus vacío**

Se utiliza un corpus sin documentos.

- Entrada: `Corpus = Vector.empty`.
- Parámetros: \(k=2\), umbral \(0.2\), \(p=5\), corte \(2\).
- Resultado esperado: vector vacío.

La prueba verifica que la función pueda procesar un corpus vacío sin generar errores ni mediciones.

**Caso 2: documentos sin fragmentos compartidos**

Se utilizan tres documentos con palabras diferentes:

- A: `rojo, azul, verde`.
- B: `perro, gato, pez`.
- C: `casa, calle, parque`.

Con \(k=2\), ningún documento comparte fragmentos con los demás.

- Resultado esperado: vector vacío.

La prueba verifica que el índice descarte correctamente las parejas que no tienen fragmentos en común.

**Caso 3: documentos idénticos y límite de resultados**

Se utilizan tres documentos con exactamente las mismas palabras:

- A: `sol, luna, estrella, cielo`.
- B: `sol, luna, estrella, cielo`.
- C: `sol, luna, estrella, cielo`.

Con \(k=2\), todas las parejas tienen similitud igual a \(1.0\). Se establece \(p=2\).

- Resultado esperado:

\[
[(0,1,1.0),(0,2,1.0)]
\]

La prueba verifica que los documentos idénticos obtengan similitud máxima y que el ranking respete el límite de resultados y el desempate por índices.

**Caso 4: cumplimiento del umbral mínimo**

Se utilizan los siguientes documentos:

- A: `a, b, c`.
- B: `a, b, x`.
- C: `u, v, w`.

Con \(k=2\), los documentos A y B comparten un fragmento. Su similitud es:

\[
J(A,B)=\frac{1}{3}
\]

Se realizan dos comprobaciones:

- Con umbral \(1/3\), el resultado esperado es `Vector((0, 1, 1.0 / 3.0))`.
- Con umbral \(0.34\), el resultado esperado es un vector vacío.

La prueba verifica que el ranking incluya únicamente las mediciones que alcanzan el umbral establecido.

**Caso 5: equivalencia con la versión secuencial**

Se utiliza un corpus generado mediante `corpusFijo(10, 20, 7)`.

Se calcula el resultado esperado con `detectarConIndice` y se compara con `detectarConIndicePar`, utilizando los cortes:

\[
corte \in \{1,2,4,16,100\}
\]

El resultado esperado es que todas las ejecuciones paralelas produzcan exactamente el mismo vector que la versión secuencial.

Esta prueba permite comprobar que cambiar el tamaño de las divisiones paralelas no modifica el resultado final.

### Conclusión

Los cinco casos de prueba permiten verificar el comportamiento de `detectarConIndicePar` con corpus vacío, documentos sin similitud, documentos idénticos, diferentes umbrales y distintos valores de corte.

En conjunto, permiten comprobar que la versión paralela conserva la funcionalidad de la versión secuencial y que el paralelismo no altera el resultado del proceso de detección.
### Corrección de `detectarDirectoPar()`

Por los puntos 3.1 y 3.2, `huellasPar(c, k) == huellas(c, k)` y `similitudesPar(hs, ps, corte) == similitudes(hs, ps)` para cualquier `corte`. Por transparencia referencial (modelo de sustitución), sustituir ambas funciones en `detectarDirectoPar` produce exactamente el mismo vector de salida que `detectarDirecto`. $\square$


# Casos de prueba propios

Las pruebas de contrato de `SimilitudTest` y `SimilitudParTest` no se modificaron; los casos que siguen son distintos de ellas. Son cinco por función.
Los casos de la parte secuencial están en `SimilitudTest.scala`, y los de la parte paralela están al final de `SimilitudParTest.scala`.

## Similitud - Secuencial

Se incluyen 5 pruebas propias para `similitudes`, 5 para `ranking` y 5 para `detectarDirecto` (además de 5 de contraste con `detectarConIndice`).

### `normalizar`

| Caso | Entrada | Resultado esperado |
|---|---|---|
| Puntuación | `"El gato, duerme!"` | `Vector("el", "gato", "duerme")` |
| Espacios múltiples | `"a   b"` | `Vector("a", "b")` |
| Texto vacío | `""` | `Vector()` |
| Solo signos | `"...,;!"` | `Vector()` |
| Dígitos | `"Punto 3: ok"` | `Vector("punto", "3", "ok")` |

### `fragmentos`

| Caso | Entrada | Resultado esperado |
|---|---|---|
| Ejemplo del enunciado | `el gato duerme en el sofa`, $k = 3$ | 4 fragmentos, el primero `[el, gato, duerme]` |
| Menos de $k$ palabras | `a b`, $k = 3$ | `Vector()` |
| Exactamente $k$ palabras | `a b c`, $k = 3$ | `Vector([a, b, c])` |
| $k = 1$ | `a b`, $k = 1$ | `Vector([a], [b])` |
| Vector vacío | `Vector()`, $k = 2$ | `Vector()` |

### `huella`

| Caso | Entrada | Resultado esperado |
|---|---|---|
| Repetidos cuentan una vez | `a b a b a`, $k = 2$ | `Set([a,b], [b,a])` |
| Documento corto | `a`, $k = 3$ | `Set()` |
| Sin repetidos | 5 palabras distintas, $k = 2$ | 4 fragmentos ($t - k + 1$) |
| $k = 1$ | `a b a`, $k = 1$ | `Set([a], [b])` |
| El orden y las repeticiones no cambian el conjunto | `a b c a b c` y `a b c a b c a b`, $k = 2$ | el mismo conjunto de tres fragmentos |

## Similitud - Paralela

### `huellasPar`

| Caso | Qué comprueba |
|---|---|
| 1. Corpus vacío | `huellasPar(Vector(), 3) == Vector()` y es igual a `huellas` |
| 2. Un solo documento | una mitad queda vacía; da lo mismo que `huellas` y tiene un único elemento igual a `huella(e0, 3)` |
| 3. Número impar de documentos | con 7 documentos no se pierde ninguno y da lo mismo que `huellas` |
| 4. Orden | la huella de la posición $i$ es la de `c(i)`, para los 9 documentos |
| 5. $k$ mayor que el documento | todas las huellas son vacías, hay una por documento y da lo mismo que `huellas` |

### `similitudesPar`

| Caso | Qué comprueba |
|---|---|
| 1. Sin parejas | con `corte` 1, 0 y 100 el resultado es `Vector()` |
| 2. Corte cero o negativo | con `corte` 0 y $-5$ la función termina y da lo mismo que `similitudes` |
| 3. Todos los cortes | con 8 documentos (28 parejas), los cortes de 1 a 29 dan lo mismo que `similitudes` |
| 4. Valores del ejemplo 2 | las 6 parejas, en orden; la `(0,1)` da 0.75, la `(2,3)` da 0.5 y las otras cuatro dan 0.0 |
| 5. Orden de `ps` | con `ps` desordenado, `(2,3) (0,1) (1,3) (0,3) (1,2)`, las mediciones salen en ese mismo orden |

---

### `detectarDirectoPar`

| Caso (`detectarDirectoPar`) | Qué comprueba |
|---|---|
| 1. Corpus vacío o unitario | Con 0 o 1 documento no hay parejas y retorna `Vector()` |
| 2. Múltiples valores de `corte` | Coincide con `detectarDirecto` para cortes `1, 2, 4, 16, 100` en `corpusFijo(10, 18, 6)` |
| 3. Desempate y tope `p` | Ante 4 copias idénticas, desempata por `(0,1), (0,2), (0,3)` y trunca a `p = 3` |
| 4. Umbral estricto `1.0` | Solo conserva documentos con huellas idénticas ($J = 1.0$) |
| 5. Copia parcial en primer lugar | Ubica la pareja copiada `(0, 6)` en cabeza del ranking y coincide con `detectarDirecto` |
