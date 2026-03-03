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

En matemáticas y computación, un juego es un modelo de interacción entre agentes racionales.

Nos enfocamos en **Juegos Combinatorios**:

* **Dos jugadores** que se alternan.
* **Información perfecta:** No hay elementos ocultos ni azar.
* **Sin empates:** El modelo estándar asume que siempre hay un ganador y un perdedor.
* **Finitos:** El juego termina en un número determinado de movimientos.

---

# La Gran División: Imparcial vs Parcial

### Juegos Imparciales
Los movimientos disponibles dependen solo del estado del juego, no de quién sea el turno.
* *Ejemplo:* En un montón de piedras, cualquier jugador puede quitar la misma cantidad.

### Juegos Parciales (Partizan)
Los movimientos disponibles dependen de quién es el jugador.
* *Ejemplo:* En el Ajedrez, un jugador solo mueve blancas y el otro solo negras.

---
layout: center
class: text-center
---

# Trivia
¿Imparcial o Parcial?

---

# Caso 1: Ajedrez

<div class="grid grid-cols-2 gap-4">
<div>
  <ul>
    <li>Dos jugadores.</li>
    <li>Información perfecta.</li>
    <li>Piezas blancas vs negras.</li>
  </ul>
</div>

<v-click>
<div class="bg-blue-100 p-4 rounded text-blue-900">
  <h3 class="font-bold">Respuesta: PARCIAL</h3>
  <p>Las opciones de movimiento son distintas para cada jugador dependiendo del color de sus piezas.</p>
</div>
</v-click>
</div>

---

# Caso 2: El Gato (Tic-Tac-Toe)

<div class="grid grid-cols-2 gap-4">
<div>
  <ul>
    <li>Tablero de 3x3.</li>
    <li>Poner X o O en espacios vacíos.</li>
  </ul>
</div>

<v-click>
<div class="bg-blue-100 p-4 rounded text-blue-900">
  <h3 class="font-bold">Respuesta: PARCIAL</h3>
  <p>Aunque las reglas de colocación son similares, el estado final y el objetivo (línea de X o línea de O) son distintos para cada jugador.</p>
</div>
</v-click>
</div>

---

# Caso 3: Adivina Quién

<div class="grid grid-cols-2 gap-4">
<div>
  <ul>
    <li>Hacer preguntas sobre personajes.</li>
    <li>¿Tiene lentes? ¿Es rubio?</li>
  </ul>
</div>

<v-click>
<div class="bg-red-100 p-4 rounded text-red-900">
  <h3 class="font-bold">Respuesta: Información Imperfecta</h3>
  <p>No conoces la carta de tu oponente. La teoría de juegos combinatorios no aplica directamente aquí.</p>
</div>
</v-click>
</div>

---

# Caso 4: Nim de una pila

<div class="grid grid-cols-2 gap-4">
<div>
  <ul>
    <li>Un montón de $N$ piedras.</li>
    <li>Puedes quitar de 1 a $K$ piedras.</li>
  </ul>
</div>

<v-click>
<div class="bg-green-100 p-4 rounded text-green-900">
  <h3 class="font-bold">Respuesta: IMPARCIAL</h3>
  <p>Cualquier jugador puede realizar exactamente los mismos movimientos desde un estado $N$ dado.</p>
</div>
</v-click>
</div>

---

# Caso 5: Movimiento en un Grafo

<div class="grid grid-cols-2 gap-4">
<div>
  <ul>
    <li>Una ficha en un nodo de un DAG.</li>
    <li>Mover la ficha a un nodo adyacente.</li>
  </ul>
</div>

<v-click>
<div class="bg-green-100 p-4 rounded text-green-900">
  <h3 class="font-bold">Respuesta: IMPARCIAL</h3>
  <p>La estructura del grafo y las aristas disponibles son las mismas para ambos jugadores.</p>
</div>
</v-click>
</div>

---

# Por qué estudiamos los Imparciales

Los juegos parciales suelen resolverse mediante algoritmos de búsqueda (Minimax, Alpha-Beta).

Los **Juegos Imparciales** tienen una estructura matemática que permite soluciones mucho más eficientes:
* Se pueden modelar completamente como un Grafo Acíclico Dirigido (DAG).
* Tienen una solución exacta mediante el Teorema de Sprague-Grundy.
* Todo juego imparcial es equivalente a una pila de Nim de cierto tamaño.

---
layout: two-cols
---

# Reglas del Modelo Estándar

* **Dos jugadores** que se alternan.
* **Information perfecta**.
* **Juego finito**.
* **Imparcialidad**: Movimientos independientes del turno.

::right::

<div class="mt-20 ml-8">
  <h3>Juego Normal vs Misère</h3>
  <br>
  <p><b>Juego Normal:</b> El último jugador en mover <b>gana</b> (el que se queda sin movimientos pierde).</p>
  <br>
  <p><b>Misère:</b> El último en mover <b>pierde</b>.</p>
</div>

---
transition: fade-out
---

# Estados Ganadores (W) y Perdedores (L)

- **Estado Terminal:** Es un estado **Perdedor (L)**. No tienes movimientos, por lo tanto, pierdes.
- **Transición a L:** Si desde tu estado actual puedes mover a un estado L, tu estado es **Ganador (W)**.
- **Transición a W:** Si *todos* tus movimientos posibles llevan a estados W, tu estado es **Perdedor (L)**.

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

Si el XOR es distinto de 0, el estado es **Ganador (W)**. Siempre existe un movimiento para dejar el XOR en 0 al rival.

---

# Ejemplo: Nim con (3, 4, 5)

¿Es un estado Ganador o Perdedor?

<div class="grid grid-cols-2 gap-4 mt-10">
<div>
  <p>1. Representación binaria:</p>
  <ul>
    <li>3 = <code>011</code>₂</li>
    <li>4 = <code>100</code>₂</li>
    <li>5 = <code>101</code>₂</li>
  </ul>
</div>

<v-click>
<div>
  <p>2. Cálculo de la suma XOR:</p>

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
  <b>Estrategia:</b> Para ganar, debemos dejar el XOR en 0. Reducir el montón de 3 a 1 (puesto que $3 \oplus 2 = 1$) deja el estado (1, 4, 5), cuya suma XOR es 0.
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
3. Si el XOR resultante es mayor a 0, el primer jugador tiene una estrategia ganadora.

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