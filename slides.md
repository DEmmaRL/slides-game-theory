---
theme: seriph
background: https://images.unsplash.com/photo-1550745165-9bc0b252726f?q=80&w=2070&auto=format&fit=crop
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## Teoría de Juegos
  Club de Algoritmia CUCEI
drawings:
  persist: false
transition: slide-left
title: Teoría de Juegos
---

# Teoría de Juegos
## De la intuición al Teorema de Sprague-Grundy

Club de Algoritmia CUCEI

---

# ¿Qué es un "Juego"?

En matemáticas, un juego es un modelo de interacción entre agentes racionales. Sin embargo, no todos los juegos son iguales.

### Clasificación General:
* **Juegos de Azar:** El resultado depende de la probabilidad (Dados, Ruleta).
* **Juegos de Información Imperfecta:** Hay datos ocultos para los jugadores (Poker, Uno, BAttleships).
* **Juegos Combinatorios:** El enfoque de hoy.

---

# Juegos Combinatorios

Es una rama específica de la teoría de juegos que estudia juegos con las siguientes propiedades:

* **Dos jugadores** que se alternan.
* **Información perfecta:** No hay elementos ocultos; ambos ven todo el estado.
* **Sin azar:** No hay dados ni barajas aleatorias.
* **Finitos:** El juego siempre debe terminar.
* **Sin empates:**.

---

# La Gran División: Imparcial vs Parcial

### Juegos Imparciales
Los movimientos disponibles dependen solo del estado del juego, no de quién sea el turno.

### Juegos Parciales
Los movimientos disponibles dependen de quién es el jugador.

---
layout: center
class: text-center
---

# Trivia
¿Imparcial o Parcial?

---

# Caso 1: Ajedrez

<div class="grid grid-cols-2 gap-4">

<v-click>
<div class="bg-blue-100 p-4 rounded text-blue-900">
  <h3 class="font-bold">Respuesta: PARCIAL</h3>
  <p>Cada jugador tiene piezas distintas.</p>
</div>
</v-click>
</div>

---

# Caso 2: El Gato

<div class="grid grid-cols-2 gap-4">

<v-click>
<div class="bg-blue-100 p-4 rounded text-blue-900">
  <h3 class="font-bold">Respuesta: PARCIAL</h3>
  <p>Aunque el tablero es compartido, los símbolos y objetivos son distintos.</p>
</div>
</v-click>
</div>

---

# Caso 3: Adivina Quién

<div class="grid grid-cols-2 gap-4">

<v-click>
<div class="bg-red-100 p-4 rounded text-red-900">
  <h3 class="font-bold">Respuesta: No es Combinatorio</h3>
  <p>Información imperfecta.</p>
</div>
</v-click>
</div>

---

# Caso 4: El Juego de la Resta (Contar hasta 21)

<div class="grid grid-cols-2 gap-4">
<div>
  <ul>
    <li>Dices uno o dos números siguientes.</li>
    <li>Gana quien llega a 21.</li>
  </ul>
</div>

<v-click>
<div class="bg-green-100 p-4 rounded text-green-900">
  <h3 class="font-bold">Respuesta: IMPARCIAL</h3>
  <p>Las opciones (sumar 1 o 2) son idénticas para ambos.</p>
</div>
</v-click>
</div>

---

# Caso 5: Cram (Dominó sobre cuadrícula)

<div class="grid grid-cols-2 gap-4">
<div>
  <ul>
    <li>Colocar fichas de 1x2 en un tablero.</li>
    <li>Pierde quien ya no puede poner una ficha.</li>
  </ul>
</div>

<v-click>
<div class="bg-green-100 p-4 rounded text-green-900">
  <h3 class="font-bold">Respuesta: IMPARCIAL</h3>
  <p>Cualquier jugador puede poner fichas en cualquier espacio disponible.</p>
</div>
</v-click>
</div>

---

# Por qué estudiamos los Imparciales

Los juegos parciales suelen resolverse mediante algoritmos de búsqueda (Minimax, Alpha-Beta, Eurística...).

Los **Juegos Imparciales** tienen una estructura matemática que permite soluciones mucho más eficientes:
* Se pueden modelar completamente como un DAG. ¿Qué es un DAG?
* Tienen una solución exacta mediante [Censurado].
* Todo juego imparcial es equivalente a [Censurado].

---
layout: two-cols
---

# Reglas del Modelo Estándar

* **Dos jugadores** (Pueden ser más).
* **Información perfecta**.
* **Juego finito**.
* **Imparcialidad**.

::right::

<div class="mt-20 ml-8">
  <br>
  <p><b>Juego Normal:</b> El último jugador en mover <b>gana</b>.</p>
  <br>
  <p><b>Misère:</b> El último en mover <b>pierde</b>.</p>
</div>

---

# ¡A jugar! Contar hasta 21

Dos jugadores. En cada turno sumas **1** o **2** al total. Gana quien llegue a **21**.

<div class="mt-8">
  <Game21 />
</div>

---

# Analizando un juego: Contar hasta 21

Dices 1 o 2 números siguientes. Quien dice "21" gana.

<div class="grid grid-cols-2 gap-4 mt-4">
<div>
  <p>Trabajemos hacia atrás:</p>
  <ul>
    <li>Si dices <b>21</b>, ganas.</li>
    <li>Para asegurar el 21, debes decir <b>18</b>.</li>
    <li>Si tú dices 18, el rival dirá 19 o 20.</li>
    <li>En cualquier caso, tú podrás decir 21.</li>
  </ul>
</div>

<v-click>
<div>
  <p>La secuencia ganadora:</p>
  <h2 class="text-center mt-10 text-blue-600">3, 6, 9, 12, 15, 18, 21</h2>
  <p class="text-center text-sm mt-4 italic">Cualquier múltiplo de 3 es un estado donde el rival está "atrapado".</p>
</div>
</v-click>
</div>

---

# Variación: Nim de una sola pila

Tienes **15** piedras. Puedes tomar **1, 2 o 3**. Gana quien tome la última piedra.

<div class="mt-8">
  <GameNimSingle />
</div>

---

# Analizando Nim (1 pila)

Si puedes tomar **1, 2 o 3** piedras y gana quien toma la última:

<div class="grid grid-cols-2 gap-4 mt-4">
<div>
  <p>Puntos de control:</p>
  <ul>
    <li>Para ganar (0 piedras), debes dejar al rival con **4**.</li>
    <li>Si le dejas 4, él toma 1, 2 o 3...</li>
    <li>Te deja 3, 2 o 1... y tú tomas todo.</li>
  </ul>
</div>

<v-click>
<div>
  <p>Estrategia:</p>
  <h2 class="text-center mt-10 text-amber-600">4, 8, 12, 16...</h2>
  <p class="text-center text-sm mt-4 italic">Debes dejar al oponente en un múltiplo de $(K+1)$, donde $K$ es el máximo a tomar.</p>
</div>
</v-click>
</div>

---

# Diferentes enfoques de resolución

<div class="grid grid-cols-2 gap-8 mt-10">
<div class="p-4 bg-blue-50 dark:bg-blue-900/20 rounded-xl">
  <h3 class="font-bold border-b border-blue-200 mb-2">Top-Down (Juego de 21)</h3>
  <p class="text-sm">Partimos de un estado inicial (0) y buscamos alcanzar una meta (21).</p>
  <p class="text-xs mt-2 italic text-gray-500">Es común en juegos de "carrera" hacia un objetivo.</p>
</div>

<div class="p-4 bg-amber-50 dark:bg-amber-900/20 rounded-xl">
  <h3 class="font-bold border-b border-amber-200 mb-2">Bottom-Up (Nim)</h3>
  <p class="text-sm">Partimos de un estado "lleno" (15) y consumimos recursos hasta llegar al estado terminal (0).</p>
  <p class="text-xs mt-2 italic text-gray-500">Es el enfoque estándar para analizar juegos combinatorios.</p>
</div>
</div>

<v-click>
<div class="mt-8 p-4 border-2 border-dashed border-gray-300 rounded-lg text-center">
  <p><b>¿Hay diferencia?</b> Matemáticamente son **isomorfos**. Sumar hasta 21 es idéntico a restar de una pila de 21 hasta llegar a 0. El análisis de Sprague-Grundy siempre prefiere mirar hacia el <b>estado terminal</b>.</p>
</div>
</v-click>

---
transition: fade-out
---

# Estados Ganadores (W) y Perdedores (L)

- **Estado Terminal:** Es un estado **Perdedor (L)**.
- **Transición a L:** Si puedes mover a un estado L, tu estado es **Ganador (W)**.
- **Transición a W:** Si *todos* tus movimientos llevan a estados W, tu estado es **Perdedor (L)**.

<br>
<div class="flex justify-center">
  <blockquote>El objetivo es siempre dejar al oponente en un estado Perdedor (L).</blockquote>
</div>

---
layout: center
---

# El Pilar: El Juego de Nim

Tienes $N$ montones de piedras. En tu turno, tomas cualquier cantidad ($>0$) de un solo montón.

### Teorema de Bouton
Un estado es **Perdedor (L)** si y solo si la suma XOR de todos los montones es igual a 0.

$$p_1 \oplus p_2 \oplus \dots \oplus p_n = 0$$

Si el XOR es distinto de 0, el estado es **Ganador (W)**.

---

# Ejemplo: Nim con (3, 4, 5)

<div class="grid grid-cols-2 gap-4 mt-10">
<div>
  <p>1. Binario:</p>
  <ul>
    <li>3 = <code>011</code>₂</li>
    <li>4 = <code>100</code>₂</li>
    <li>5 = <code>101</code>₂</li>
  </ul>
</div>

<v-click>
<div>
  <p>2. Suma XOR:</p>

```text
  0 1 1 (3)
  1 0 0 (4)
^ 1 0 1 (5)
----------
  0 1 0 (2)
```

  <p class="text-green-500 font-bold">XOR = 2. Estado GANADOR (W).</p>
</div>
</v-click>
</div>

<v-click>
<div class="mt-8 p-4 bg-yellow-50 border-l-4 border-yellow-400 text-yellow-800">
  <b>Estrategia:</b> Dejar el XOR en 0. Si cambias el 3 por un 1, dejas (1, 4, 5) cuyo XOR es 0.
</div>
</v-click>

---
layout: two-cols
---

# Teorema de Sprague-Grundy

Cualquier juego combinatorio imparcial finito equivale a jugar Nim.

**La función MEX (Minimum Excluded):**
El menor entero no negativo que no está en un conjunto.
Ejemplo: MEX({0, 1, 3}) = 2.

**Números de Grundy (G):**
* Estado terminal: G = 0.
* Cualquier otro estado: G = MEX de los valores Grundy de sus transiciones.

::right::

<br><br>
### Combinando Juegos

Si el juego se compone de varios sub-juegos independientes:
1. Calcular el número de Grundy ($G$) de cada sub-juego.
2. Aplicar XOR a todos los resultados.

---
layout: default
---

# Implementación (Función MEX)

```cpp {all|12-17|20-24|all}
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 1005;
vector<int> adj[MAXN]; 
int memo[MAXN]; // Inicializar con -1

int grundy(int u) {
    if (memo[u] != -1) return memo[u];
    
    set<int> transition_grundys; 
    
    // Iterar sobre movimientos posibles
    for (int v : adj[u]) {
        transition_grundys.insert(grundy(v));
    }
    
    // Calcular MEX
    int mex = 0;
    while (transition_grundys.count(mex)) mex++;
    
    return memo[u] = mex;
}
```