---
theme: seriph
background: https://images.unsplash.com/photo-1550745165-9bc0b252726f?q=80&w=2070&auto=format&fit=crop
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## Teoría de Juegos
drawings:
  persist: false
transition: slide-left
title: Teoría de Juegos
---

# <span class="text-primary">Teoría de Juegos</span>
## De la intuición al Teorema de Sprague-Grundy

Club de Algoritmia CUCEI

---

# ¿Qué es un "Juego"?

En matemáticas, un juego es un modelo de interacción entre agentes racionales.

### Clasificación General:
* **Juegos de Azar:** Basados en la <span class="text-amber-600 font-bold underline">probabilidad</span> (Dados, Ruleta).
* **Juegos de Información Imperfecta:** Tienen <span class="text-red-600 font-bold underline">datos ocultos</span> (Poker, Uno, Battleships).
* <span class="text-primary font-black text-2xl">Juegos Combinatorios:</span> El enfoque de hoy.

---

# Juegos Combinatorios

Estudiaremos juegos que involucran a **Alice** y **Bob** con estas reglas:

* **Dos jugadores** que se alternan.
* <span class="text-primary font-bold italic">Información perfecta:</span> No hay secretos en el tablero.
* <span class="text-primary font-bold italic">Sin azar:</span> Todo es estrategia pura.
* <span class="text-primary font-bold italic">Finitos:</span> No duran para siempre.
* <span class="text-primary font-bold italic">Condición de Victoria:</span> Usualmente **Normal Play** (el último en mover gana).

---

# La Gran División: <span class="text-green-600">Imparcial</span> vs <span class="text-red-600">Parcial</span>

### <span class="text-green-600">Juegos Imparciales</span>
Los movimientos dependen **solo del estado**. Alice y Bob tienen las mismas opciones desde una posición dada.

### <span class="text-red-600">Juegos Parciales (Partizan)</span>
Los movimientos dependen de **quién es el jugador** (Alice solo mueve blancas, Bob solo negras).

---
layout: center
class: text-center
---

# <span class="text-primary text-5xl font-black">Trivia</span>
¿Imparcial o Parcial?

---

# Caso 1: Ajedrez

<div class="grid grid-cols-2 gap-4">
<div class="text-left space-y-2">
  <p><b>Jugadores:</b> Alice (Blancas), Bob (Negras).</p>
  <p><b>Movimiento:</b> Mover pieza propia según reglas.</p>
</div>

<v-click>
<div class="bg-red-50 p-6 rounded-2xl border-2 border-red-200 text-red-900 shadow-xl">
  <h3 class="font-black text-3xl mb-2 italic text-left">PARCIAL</h3>
  <p class="font-bold text-left">Alice no puede mover las piezas de Bob.</p>
</div>
</v-click>
</div>

---

# Caso 2: El Gato

<div class="grid grid-cols-2 gap-4">
<div class="text-left space-y-2">
  <p><b>Jugadores:</b> Alice (X), Bob (O).</p>
  <p><b>Movimiento:</b> Poner símbolo en casilla vacía.</p>
</div>

<v-click>
<div class="bg-red-50 p-6 rounded-2xl border-2 border-red-200 text-red-900 shadow-xl">
  <h3 class="font-black text-3xl mb-2 italic text-left">PARCIAL</h3>
  <p class="font-bold text-left">Los objetivos y símbolos son distintos.</p>
</div>
</v-click>
</div>

---

# Caso 3: Adivina Quién

<div class="grid grid-cols-2 gap-4">
<div class="text-left space-y-2 font-bold">
  <p>Alice y Bob tienen una carta oculta.</p>
  <p>Hacen preguntas por turnos.</p>
</div>

<v-click>
<div class="bg-gray-100 p-6 rounded-2xl border-2 border-gray-300 text-gray-900 shadow-xl">
  <h3 class="font-black text-2xl mb-2 italic uppercase tracking-tighter text-gray-500 text-left">No es Combinatorio</h3>
  <p class="font-bold text-left">Hay <span class="text-red-600">información oculta</span>.</p>
</div>
</v-click>
</div>

---

# Caso 4: El Juego de la Resta (21)

<div class="grid grid-cols-2 gap-4">
<div class="text-left space-y-2">
  <p><b>Alice y Bob</b> empiezan en 0.</p>
  <p><b>Movimiento:</b> Sumar 1 o 2 al total.</p>
  <p><b>Victoria:</b> Quien llegue exactamente a 21.</p>
</div>

<v-click>
<div class="bg-green-50 p-6 rounded-2xl border-2 border-green-200 text-green-900 shadow-xl">
  <h3 class="font-black text-3xl mb-2 italic text-left">IMPARCIAL</h3>
  <p class="font-bold text-left underline italic">Ambos tienen las mismas opciones de suma.</p>
</div>
</v-click>
</div>

---

# Caso 5: Cram (Dominó)

<div class="grid grid-cols-2 gap-4">
<div class="text-left space-y-2 font-bold">
  <p><b>Alice y Bob</b> en un tablero de rejilla.</p>
  <p><b>Movimiento:</b> Colocar ficha de 1x2 (horizontal o vertical).</p>
  <p><b>Victoria:</b> El último en mover gana.</p>
</div>

<v-click>
<div class="bg-green-50 p-6 rounded-2xl border-2 border-green-200 text-green-900 shadow-xl">
  <h3 class="font-black text-3xl mb-2 italic text-left">IMPARCIAL</h3>
  <p class="font-bold text-left italic">Cualquier espacio libre sirve para ambos.</p>
</div>
</v-click>
</div>

---

# ¿Por qué estudiamos los <span class="text-primary font-black">Imparciales</span>?

Los juegos parciales suelen resolverse mediante búsquedas pesadas (<span class="text-red-600 font-bold">Minimax</span>, Alpha-Beta).

Los <span class="text-green-600 font-bold underline">Juegos Imparciales</span> tienen una estructura matemática elegante:
* Se pueden modelar completamente como un <span class="text-primary font-black">DAG</span>.
* Tienen una solución exacta mediante el <span class="text-primary font-black">Teorema de Sprague-Grundy</span>.
* Todo juego imparcial es equivalente a una <span class="text-primary font-black underline">pila de Nim</span>.

---
layout: two-cols
---

# Reglas del Modelo Estándar

* **Alice y Bob** juegan por turnos.
* **Información perfecta** (sin cartas bajo la mesa).
* **Juego finito** (debe terminar pronto).
* **Imparcialidad** (mismas reglas para ambos).

::right::

<div class="mt-20 ml-8 space-y-6">
  <div class="p-4 bg-blue-50 rounded-xl border-l-8 border-blue-500 shadow-md">
    <p class="font-black text-blue-900 uppercase tracking-widest mb-1 text-left">Juego Normal</p>
    <p class="text-sm text-left">Quien hace el último movimiento legal <span class="text-green-600 font-black underline italic">GANA</span>.</p>
  </div>
  
  <div class="p-4 bg-red-50 rounded-xl border-l-8 border-red-500 shadow-md">
    <p class="font-black text-red-900 uppercase tracking-widest mb-1 text-left">Misère</p>
    <p class="text-sm text-left">Quien hace el último movimiento <span class="text-red-600 font-black underline italic">PIERDE</span>.</p>
  </div>
</div>

---

# ¡A jugar! <span class="text-primary">Contar hasta 21</span>

Alice vs Bob. Empiezan en 0. Sumas **1** o **2**. Gana quien llegue a **21**.

<div class="mt-8">
  <Game21 />
</div>

---

# Analizando un juego: <span class="text-primary">Contar hasta 21</span>

Alice quiere decir "21". Trabajemos <span class="text-primary font-bold italic underline">hacia atrás</span>:

<div class="grid grid-cols-2 gap-4 mt-4">
<div>
  <ul class="space-y-4 text-left font-bold">
    <li>Si Alice dice <span class="text-green-600 text-2xl">21</span>, gana.</li>
    <li>Para asegurar el 21, debe decir <span class="text-green-600 text-2xl">18</span>.</li>
    <li>Si ella dice 18, Bob solo puede decir 19 o 20...</li>
    <li>En cualquier caso, Alice siempre podrá decir 21.</li>
  </ul>
</div>

<v-click>
<div class="flex flex-col items-center justify-center p-6 bg-blue-50 rounded-3xl border-4 border-blue-200">
  <p class="uppercase font-black text-blue-800 tracking-tighter mb-4">Secuencia Ganadora:</p>
  <h2 class="text-4xl font-black text-blue-600 tabular-nums">3, 6, 9, 12, 15, 18, 21</h2>
  <div class="mt-6 px-4 py-2 bg-white rounded-full text-xs font-black text-blue-500 shadow-sm uppercase italic">
    ¡Múltiplos de 3 son trampas para Bob!
  </div>
</div>
</v-click>
</div>

---

# Variación: <span class="text-primary">Nim de una pila</span>

Alice y Bob tienen **15** piedras. Pueden tomar **1, 2 o 3**. Gana quien tome la última.

<div class="mt-8">
  <GameNimSingle />
</div>

---

# Enfoques de Resolución

<div class="grid grid-cols-2 gap-8 mt-10">
<div class="p-6 bg-blue-50 dark:bg-blue-900/20 rounded-3xl border-2 border-blue-200">
  <h3 class="font-black text-blue-800 dark:text-blue-300 border-b-2 border-blue-200 mb-4 uppercase text-left">Top-Down</h3>
  <p class="text-sm font-bold text-left">De 0 hacia 21.</p>
  <p class="text-[10px] mt-4 uppercase font-black text-blue-400 italic text-left">"CARRERA AL OBJETIVO"</p>
</div>

<div class="p-6 bg-amber-50 dark:bg-amber-900/20 rounded-3xl border-2 border-amber-200">
  <h3 class="font-black text-amber-800 dark:text-amber-300 border-b-2 border-amber-200 mb-4 uppercase text-left">Bottom-Up</h3>
  <p class="text-sm font-bold text-left">De 15 hacia 0.</p>
  <p class="text-[10px] mt-4 uppercase font-black text-amber-500 italic text-left">"CONSUMO DE RECURSOS"</p>
</div>
</div>

<v-click>
<div class="mt-10 p-4 border-4 border-dashed border-primary/30 rounded-2xl text-center bg-primary/5">
  <p class="font-bold text-lg leading-relaxed">
    Son <span class="text-primary font-black italic underline">ISOMORFOS</span>. El análisis de Sprague-Grundy siempre mira hacia el <span class="text-red-600 font-black italic">Estado Terminal</span>.
  </p>
</div>
</v-click>

---
transition: fade-out
---

# Estados <span class="text-green-600 italic underline font-black">Winning (W)</span> y <span class="text-red-600 italic underline font-black">Losing (L)</span>

- <span class="text-red-600 font-black text-left">Estado Terminal:</span> Es un **Losing State (L)**. Alice no tiene movimientos $\to$ Bob gana.
- <span class="text-green-600 font-black text-left">Transición a L:</span> Si Alice puede mover a Bob a un estado L, el estado de Alice es **W**.
- <span class="text-red-600 font-black text-left">Transición a W:</span> Si *todos* los movimientos de Alice llevan a Bob a estados W, Alice está en **L**.

<br>
<div class="flex justify-center mt-10 p-6 bg-gray-900 rounded-3xl shadow-2xl">
  <blockquote class="text-white text-2xl font-black italic tracking-tighter">
    "El objetivo es siempre regalarle un estado <span class="text-red-500 underline">L</span> a tu rival."
  </blockquote>
</div>

---
layout: center
---

# El Pilar: <span class="text-primary">El Juego de Nim</span>

Alice y Bob tienen $N$ montones. En su turno, toman **cualquier cantidad (>0)** de un solo montón. El último en mover gana.

### <span class="text-primary font-black underline">Teorema de Bouton</span>
Alice está en un estado <span class="text-red-600 font-black italic underline text-2xl">Perdedor (L)</span> si y solo si la <span class="text-primary font-black underline italic">Suma XOR</span> es 0.

<div class="my-10 text-4xl font-mono p-6 rounded-2xl border-2 border-gray-200">
  
  $p_1 \oplus p_2 \oplus \dots \oplus p_n = 0$

</div>

Si el XOR $\neq 0$, Alice está en un estado <span class="text-green-600 font-black italic underline text-2xl">Ganador (W)</span>.

---

# Ejemplo: Nim con <span class="text-primary">(3, 4, 5)</span>

<div class="grid grid-cols-2 gap-4 mt-10">
<div class="space-y-4">
  <p class="font-black uppercase tracking-tighter text-gray-400 text-left">1. Binario:</p>
  <ul class="font-mono text-2xl space-y-2 text-left">
    <li>3 = <span class="text-primary">011</span>₂</li>
    <li>4 = <span class="text-primary">100</span>₂</li>
    <li>5 = <span class="text-primary">101</span>₂</li>
  </ul>
</div>

<v-click>
<div class="p-6 bg-gray-900 dark:bg-black rounded-3xl shadow-2xl text-left">
  <p class="font-black uppercase tracking-tighter text-gray-500 mb-4">2. Suma XOR:</p>

```text
  0 1 1 (3)
  1 0 0 (4)
^ 1 0 1 (5)
-----------
  0 1 0 (2)
```

  <p class="text-green-500 font-black text-3xl mt-6 italic text-center">XOR = 2. ¡GANAS!</p>
</div>
</v-click>
</div>

---
layout: two-cols
---

# ¿Optimización a <span class="text-primary">$O(1)$</span>?

Alice y Bob tienen una pila de $N$ piedras. Movimiento: Tomar de <span class="text-amber-600 underline">1 a K</span>. Gana el último.

<v-click>
<div class="mt-10 p-6 bg-green-50 dark:bg-green-900/20 rounded-3xl border-4 border-green-200 shadow-xl shadow-green-100 dark:shadow-none">
  <h3 class="font-black text-green-800 dark:text-green-300 uppercase mb-2 tracking-tighter text-left italic">Patrón Encontrado:</h3>
  <p class="text-3xl font-mono text-green-600 font-black text-left">
    
  $G = N \pmod{K+1}$</p>
  <p class="mt-4 text-[10px] font-black uppercase italic text-gray-500 text-left">
    Si el residuo es 0, Alice está en un estado <span class="text-red-600 underline">Perdedor (L)</span>.
  </p>
</div>
</v-click>

::right::

<div class="mt-10 p-6 bg-gray-50 dark:bg-gray-900 rounded-3xl border-2 border-dashed border-gray-300 ml-8">
  <h3 class="font-black text-primary uppercase tracking-tighter mb-4 italic underline text-xl text-left">Análisis:</h3>
  <ul class="space-y-6 text-left font-bold text-lg">
    <li>¿Quién tiene la ventaja?</li>
    <li>¿Cómo asegurar la victoria?</li>
  </ul>
  <p class="mt-12 text-[9px] uppercase font-black text-gray-400 tracking-widest animate-pulse text-left">
    TIP: Alice debe dejar a Bob siempre en un múltiplo de K+1.
  </p>
</div>

---
layout: two-cols
---

# Nim con <span class="text-primary font-black underline italic text-left">múltiples</span> pilas

**Alice y Bob** juegan sobre un estado compuesto:

* $N$ pilas con $S_1, S_2, \dots, S_n$ piedras.
* **Movimiento:** Elegir **UNA** pila $i$ y quitar entre **1 y $K_i$** piedras. Se alternan empezando por Alice.
* **Victoria:** El último en mover <span class="text-green-600 underline font-black">GANA</span>. El que no puede mover, <span class="text-red-600 underline font-black">PIERDE</span>.

<v-click>
<div class="mt-6 p-6 bg-blue-50 dark:bg-blue-900/20 rounded-3xl border-4 border-blue-200 shadow-xl shadow-blue-100 dark:shadow-none">
  <h3 class="font-black text-blue-800 dark:text-blue-300 uppercase mb-2 tracking-tighter italic underline text-left text-left text-left">La Gran Pregunta:</h3>
  <p class="text-lg font-bold text-left leading-tight text-left text-left text-left">
    Si cada pila por separado es un <span class="text-primary font-black">
    
$S_i \pmod{K_i+1}$
    
    
    
    
  </span>
  </p>
  <p class="mt-4 text-xl font-black text-green-600 text-left italic text-left text-left text-left">
    ¿Podemos simplemente hacerles XOR a esos resultados?
  </p>
</div>
</v-click>

::right::

<div class="mt-10 flex flex-col items-center gap-4 pl-8">
  <div class="p-4 bg-gray-50 dark:bg-gray-900 rounded-2xl border-2 border-gray-200 w-full text-center shadow-sm">
    <p class="font-black text-[10px] uppercase text-gray-400 mb-2 italic text-left">Pila 1: $S=5, K=3$</p>
    <div class="flex justify-center gap-1">
      <img src="/Rocky.png" class="w-6 h-6" v-for="i in 5" />
    </div>
  </div>
  <div class="p-4 bg-gray-50 dark:bg-gray-900 rounded-2xl border-2 border-gray-200 w-full text-center shadow-sm">
    <p class="font-black text-[10px] uppercase text-gray-400 mb-2 italic text-left">Pila 2: $S=4, K=2$</p>
    <div class="flex justify-center gap-1">
      <img src="/Rocky.png" class="w-6 h-6" v-for="i in 4" />
    </div>
  </div>
  <div class="p-4 bg-gray-50 dark:bg-gray-900 rounded-2xl border-2 border-gray-200 w-full text-center shadow-sm">
    <p class="font-black text-[10px] uppercase text-gray-400 mb-2 italic text-left">Pila 3: $S=7, K=5$</p>
    <div class="flex justify-center gap-1">
      <img src="/Rocky.png" class="w-6 h-6" v-for="i in 7" />
    </div>
  </div>
</div>

---
layout: two-cols
---

# <span class="text-primary font-black italic underline">Teorema de Sprague-Grundy</span>

Cualquier juego imparcial es equivalente a una sola pila de <span class="text-primary font-bold italic underline">Nim</span>.

**La función MEX (Minimum Excluded):**
El menor entero no negativo que **no** está en un conjunto.
Ejemplo: <span class="text-primary font-black italic underline text-left text-left">MEX({0, 1, 3}) = 2</span>.

**Números de Grundy (G):**
* Estado terminal: <span class="text-red-600 font-black underline italic text-left text-left text-left text-left">G = 0</span>.
* Otros estados: <span class="text-green-600 font-black underline italic text-left text-left text-left text-left">G = MEX</span> de los valores Grundy de sus movimientos legales.

::right::

<br><br>
### Combinando Juegos

Si Alice y Bob juegan en varios tableros independientes:
1. Calcular el <span class="text-primary font-black">Grundy ($G$)</span> de cada uno.
2. Aplicar <span class="text-primary font-black underline italic text-left text-left text-left text-left">XOR</span> a todos los resultados.

---
layout: default
---

# <span class="text-primary">Implementación</span> (Función MEX)

```cpp {all|12-17|20-24|26-38|all}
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

int main() {
    memset(memo, -1, sizeof(memo));
    
    // Construir DAG de ejemplo:
    adj[1] = {0};       // Grundy(0) = 0, Grundy(1) = MEX({0}) = 1
    adj[2] = {0, 1};    // Grundy(2) = MEX({0, 1}) = 2
    adj[3] = {1};       // Grundy(3) = MEX({1}) = 0
    
    cout << "G(0): " << grundy(0) << endl; // Output: 0 (Terminal)
    cout << "G(1): " << grundy(1) << endl; // Output: 1
    cout << "G(2): " << grundy(2) << endl; // Output: 2
    cout << "G(3): " << grundy(3) << endl; // Output: 0
    return 0;
}
```
