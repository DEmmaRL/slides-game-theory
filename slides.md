---
theme: seriph
background: https://images.unsplash.com/photo-1550745165-9bc0b252726f?q=80&w=2070&auto=format&fit=crop
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## Teoría de Juegos para Programación Competitiva
  Club de Algoritmia CUCEI
drawings:
  persist: false
transition: slide-left
title: Teoría de Juegos - ICPC
---

# Teoría de Juegos en CP
## De la intuición al Teorema de Sprague-Grundy

Preparado para el Club de Algoritmia CUCEI

---

# ¿Qué es un "Juego"?

En matemáticas y computación, un juego no es solo diversión. Es un modelo de interacción entre agentes racionales.

Para nuestros fines (CP), nos interesan los **Juegos Combinatorios**:

* **Dos jugadores** que se alternan (usualmente llamados Alice y Bob).
* **Información perfecta:** No hay cartas ocultas ni dados (adiós Poker, adiós Catan).
* **Sin empates:** (En la mayoría de los modelos básicos, aunque existen extensiones).
* **Finitos:** El juego debe terminar en un número finito de movimientos.

---

# La Gran División: Imparcial vs Parcial

### Juegos Imparciales
Los movimientos disponibles dependen **solo del estado del juego**, no de quién sea el turno.
* *Ejemplo:* Si hay un montón de piedras, Alice puede quitar 1, y Bob también puede quitar 1.

### Juegos Parciales (Partizan)
Los movimientos disponibles dependen de **quién es el jugador**.
* *Ejemplo:* En el Ajedrez, Alice solo puede mover las piezas blancas y Bob las negras.

---
layout: center
class: text-center
---

# ¡Trivia Rápida!
¿Imparcial o Parcial?

---

# Caso 1: Ajedrez ♟️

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
  <h3 class="font-bold">Respuesta: PARCIAL (Partizan)</h3>
  <p>Alice no puede mover el caballo de Bob. Las opciones de movimiento son distintas para cada jugador.</p>
</div>
</v-click>
</div>

---

# Caso 2: El Gato (Tic-Tac-Toe) ❌⭕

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
  <p>Aunque ambos eligen coordenadas, el <b>resultado</b> de la jugada es distinto (uno pone X, otro O) y el objetivo de victoria es distinto para cada uno.</p>
</div>
</v-click>
</div>

---

# Caso 3: Adivina Quién (Guess Who?) 👤

<div class="grid grid-cols-2 gap-4">
<div>
  <ul>
    <li>Hacer preguntas sobre personajes.</li>
    <li>¿Tiene lentes? ¿Es rubio?</li>
  </ul>
</div>

<v-click>
<div class="bg-red-100 p-4 rounded text-red-900">
  <h3 class="font-bold">Respuesta: ¡Ni siquiera es Combinatorio!</h3>
  <p>Es un juego de <b>Información Imperfecta</b>. Tú no sabes qué carta tiene tu oponente. La teoría que veremos hoy (Sprague-Grundy) <b>no aplica</b> aquí.</p>
</div>
</v-click>
</div>

---

# ¿Por qué solo Imparciales?

En el mundo del CP, los juegos **Parciales** (Ajedrez, Gato) son extremadamente difíciles de resolver de forma general. Requieren algoritmos de búsqueda como **Minimax** con podas Alpha-Beta o Heurísticas.

Sin embargo, los **Juegos Imparciales** tienen una estructura matemática hermosa:
* Se pueden modelar como un **DAG**.
* Tienen una solución exacta y eficiente (O(N) o incluso O(1)).
* ¡Cualquier juego imparcial es equivalente a una pila de Nim!

---
layout: two-cols
---

# Juegos Combinatorios Imparciales

En programación competitiva (ICPC/OMI), casi no vemos matrices de pagos. Nos enfocamos en juegos con estas reglas:

* **Dos jugadores** que se alternan.
* **Información perfecta** (sin azar ni cartas ocultas).
* **Juego finito** (siempre termina).
* **Imparcial:** Los movimientos dependen del estado del juego, no de quién es el turno.

::right::

<div class="mt-20 ml-8">
  <h3>Juego Normal vs Misère</h3>
  <br>
  <p><b>Juego Normal:</b> El último jugador que puede hacer un movimiento válido <b>gana</b>.</p>
  <br>
  <p><b>Misère:</b> El último en mover <b>pierde</b> (¡La trampa clásica en los problemas!).</p>
</div>

---
transition: fade-out
---

# Estados Ganadores (W) y Perdedores (L)
Todo se reduce a un Grafo Acíclico Dirigido (DAG).

- **Estado Terminal:** Es un estado **Perdedor (L)**. No tienes movimientos, por ende, pierdes.
- **Transición a L:** Si desde tu estado actual puedes forzar al rival a un estado L, tu estado es **Ganador (W)**.
- **Transición a W:** Si *todos* tus movimientos posibles dejan al rival en un estado W, tu estado es **Perdedor (L)**.

<br>
<div class="flex justify-center">
  <blockquote>El objetivo es siempre pasarle un estado Perdedor (L) a tu oponente.</blockquote>
</div>

---
layout: center
---

# El Pilar de Todo: El Juego de Nim

Tienes N montones de piedras. En tu turno, tomas cualquier cantidad (>0) de un solo montón.

### La Magia del Teorema de Bouton:
No necesitamos una DP gigante. El estado es **Perdedor (L)** si y solo si la suma XOR de todos los montones es igual a 0.

**p1 ^ p2 ^ ... ^ pn = 0**

Si el XOR es diferente de 0, estás en un estado **Ganador (W)** y siempre existe un movimiento para dejarle un XOR de 0 a tu rival.

---

# Ejemplo Práctico de Nim

Montones: **3, 4, 5** stones. ¿Es un estado Ganador o Perdedor?

<div class="grid grid-cols-2 gap-4 mt-10">
<div>
  <p>1. Convertir a binario:</p>
  <ul>
    <li>3 = <code>011</code>₂</li>
    <li>4 = <code>100</code>₂</li>
    <li>5 = <code>101</code>₂</li>
  </ul>
</div>

<v-click>
<div>
  <p>2. Calcular XOR Sum:</p>
  <pre>
  0 1 1 (3)
  1 0 0 (4)
^ 1 0 1 (5)
----------
  0 1 0 (2)
  </pre>
  <p class="text-green-500 font-bold">¡XOR = 2! Estado GANADOR (W).</p>
</div>
</v-click>
</div>

<v-click>
<div class="mt-8 p-4 bg-yellow-50 border-l-4 border-yellow-400 text-yellow-800">
  <b>Estrategia:</b> Debes cambiar el 3 por un 1 (3^2=1). Si dejas los montones en (1, 4, 5), el XOR será 0 y Bob estará en un estado L.
</div>
</v-click>

---
layout: two-cols
---

# Teorema de Sprague-Grundy

Cualquier juego combinatorio imparcial finito equivale a jugar Nim.

**La función MEX (Minimum Excluded):**
El menor entero no negativo que *no* está en un conjunto.
Ejemplo: MEX({0, 1, 3}) = 2.

**Números de Grundy (G):**
* Estado terminal: G = 0.
* Cualquier otro estado: G = MEX de los valores Grundy de sus transiciones.

::right::

<br><br>
### Combinando Juegos

¿Tienes varios tableros o pilas independientes?
1. Calcula el número de Grundy (G) de cada sub-juego.
2. Hazles XOR a todos los resultados.
3. Si XOR > 0, el primer jugador gana.

---
layout: default
---

# Implementación en C++ (Función MEX)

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
---