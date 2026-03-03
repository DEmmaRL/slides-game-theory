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

Propiedades fundamentales que los hacen analizables:

* **Dos jugadores** que se alternan.
* <span class="text-primary font-bold italic">Información perfecta:</span> Ambos ven todo el estado, siempre.
* <span class="text-primary font-bold italic">Sin azar:</span> No hay dados ni barajas aleatorias.
* <span class="text-primary font-bold italic">Finitos:</span> El juego **siempre** termina.
* <span class="text-primary font-bold italic">Sin empates.</span>

---

# La Gran División: <span class="text-green-600">Imparcial</span> vs <span class="text-red-600">Parcial</span>

### <span class="text-green-600">Juegos Imparciales</span>
Los movimientos disponibles dependen **solo del estado**, no de quién sea el turno.

### <span class="text-red-600">Juegos Parciales (Partizan)</span>
Los movimientos dependen de **quién es el jugador** (Blancas vs Negras, X vs O).

---
layout: center
class: text-center
---

# <span class="text-primary text-5xl font-black">Trivia</span>
¿Imparcial o Parcial?

---

# Caso 1: Ajedrez

<div class="grid grid-cols-2 gap-4">

<v-click>
<div class="bg-red-50 p-6 rounded-2xl border-2 border-red-200 text-red-900 shadow-xl">
  <h3 class="font-black text-3xl mb-2 italic">PARCIAL</h3>
  <p class="font-bold">Cada jugador tiene piezas con movimientos distintos.</p>
</div>
</v-click>
</div>

---

# Caso 2: El Gato

<div class="grid grid-cols-2 gap-4">

<v-click>
<div class="bg-red-50 p-6 rounded-2xl border-2 border-red-200 text-red-900 shadow-xl">
  <h3 class="font-black text-3xl mb-2 italic">PARCIAL</h3>
  <p class="font-bold">Símbolos distintos y objetivos distintos para cada jugador.</p>
</div>
</v-click>
</div>

---

# Caso 3: Adivina Quién

<div class="grid grid-cols-2 gap-4">

<v-click>
<div class="bg-gray-100 p-6 rounded-2xl border-2 border-gray-300 text-gray-900 shadow-xl">
  <h3 class="font-black text-2xl mb-2 italic uppercase tracking-tighter text-gray-500">No es Combinatorio</h3>
  <p class="font-bold">Hay <span class="text-red-600">información oculta</span>. No aplica lo que veremos hoy.</p>
</div>
</v-click>
</div>

---

# Caso 4: El Juego de la Resta (21)

<div class="grid grid-cols-2 gap-4">
<div>
  <ul class="text-left space-y-2">
    <li>Dices uno o dos números siguientes.</li>
    <li>Gana quien llega a 21.</li>
  </ul>
</div>

<v-click>
<div class="bg-green-50 p-6 rounded-2xl border-2 border-green-200 text-green-900 shadow-xl">
  <h3 class="font-black text-3xl mb-2 italic">IMPARCIAL</h3>
  <p class="font-bold">Las opciones de movimiento son <span class="underline">idénticas</span> para ambos.</p>
</div>
</v-click>
</div>

---

# Caso 5: Cram (Dominó)

<div class="grid grid-cols-2 gap-4">
<div>
  <ul class="text-left space-y-2 font-bold">
    <li>Colocar fichas de 1x2 en un tablero.</li>
    <li>Pierde quien ya no puede poner una ficha.</li>
  </ul>
</div>

<v-click>
<div class="bg-green-50 p-6 rounded-2xl border-2 border-green-200 text-green-900 shadow-xl">
  <h3 class="font-black text-3xl mb-2 italic">IMPARCIAL</h3>
  <p class="font-bold">Cualquier espacio libre puede ser usado por cualquiera.</p>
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

* **Dos jugadores**.
* **Información perfecta**.
* **Juego finito**.
* **Imparcialidad**.

::right::

<div class="mt-20 ml-8 space-y-6">
  <div class="p-4 bg-blue-50 rounded-xl border-l-8 border-blue-500 shadow-md">
    <p class="font-black text-blue-900 uppercase tracking-widest mb-1">Juego Normal</p>
    <p class="text-sm">El último jugador en mover <span class="text-green-600 font-black">GANA</span>.</p>
  </div>
  
  <div class="p-4 bg-red-50 rounded-xl border-l-8 border-red-500 shadow-md">
    <p class="font-black text-red-900 uppercase tracking-widest mb-1">Misère</p>
    <p class="text-sm">El último en mover <span class="text-red-600 font-black">PIERDE</span>.</p>
  </div>
</div>

---

# ¡A jugar! <span class="text-primary">Contar hasta 21</span>

En cada turno sumas **1** o **2** al total. Gana quien llegue a **21**.

<div class="mt-8">
  <Game21 />
</div>

---

# Analizando un juego: <span class="text-primary">Contar hasta 21</span>

Quien dice "21" gana. Trabajemos <span class="text-primary font-bold italic underline">hacia atrás</span>:

<div class="grid grid-cols-2 gap-4 mt-4">
<div>
  <ul class="space-y-4 text-left font-bold">
    <li>Si dices <span class="text-green-600 text-2xl">21</span>, ganas.</li>
    <li>Para asegurar el 21, debes decir <span class="text-green-600 text-2xl">18</span>.</li>
    <li>Si dices 18, el rival dirá 19 o 20...</li>
    <li>En cualquier caso, tú vuelves a tener el control.</li>
  </ul>
</div>

<v-click>
<div class="flex flex-col items-center justify-center p-6 bg-blue-50 rounded-3xl border-4 border-blue-200">
  <p class="uppercase font-black text-blue-800 tracking-tighter mb-4">Secuencia Ganadora:</p>
  <h2 class="text-4xl font-black text-blue-600 tabular-nums">3, 6, 9, 12, 15, 18, 21</h2>
  <div class="mt-6 px-4 py-2 bg-white rounded-full text-xs font-black text-blue-500 shadow-sm uppercase italic">
    ¡Múltiplos de 3 son trampas!
  </div>
</div>
</v-click>
</div>

---

# Variación: <span class="text-primary">Nim de una pila</span>

Tienes **15** piedras. Puedes tomar **1, 2 o 3**. Gana quien tome la última.

<div class="mt-8">
  <GameNimSingle />
</div>

---

# Enfoques de Resolución

<div class="grid grid-cols-2 gap-8 mt-10">
<div class="p-6 bg-blue-50 dark:bg-blue-900/20 rounded-3xl border-2 border-blue-200">
  <h3 class="font-black text-blue-800 dark:text-blue-300 border-b-2 border-blue-200 mb-4 uppercase">Top-Down</h3>
  <p class="text-sm font-bold">Desde un estado inicial (0) hacia una meta (21).</p>
  <p class="text-[10px] mt-4 uppercase font-black text-blue-400 italic">"CARRERA HACIA EL OBJETIVO"</p>
</div>

<div class="p-6 bg-amber-50 dark:bg-amber-900/20 rounded-3xl border-2 border-amber-200">
  <h3 class="font-black text-amber-800 dark:text-amber-300 border-b-2 border-amber-200 mb-4 uppercase">Bottom-Up</h3>
  <p class="text-sm font-bold">Desde un estado "lleno" (15) hacia un estado terminal (0).</p>
  <p class="text-[10px] mt-4 uppercase font-black text-amber-500 italic">"CONSUMO DE RECURSOS"</p>
</div>
</div>

<v-click>
<div class="mt-10 p-4 border-4 border-dashed border-primary/30 rounded-2xl text-center bg-primary/5">
  <p class="font-bold text-lg leading-relaxed">
    Son <span class="text-primary font-black italic underline">ISOMORFOS</span>. Sprague-Grundy siempre prefiere mirar cuánto falta para llegar al <span class="text-red-600 font-black italic">Estado Terminal</span>.
  </p>
</div>
</v-click>

---
transition: fade-out
---

# Estados <span class="text-green-600 italic underline font-black">Winning (W)</span> y <span class="text-red-600 italic underline font-black">Losing (L)</span>

- <span class="text-red-600 font-black">Estado Terminal:</span> Es un **Losing State (L)**. No tienes movimientos $\to$ Pierdes.
- <span class="text-green-600 font-black">Transición a L:</span> Si puedes mover a un estado L, tu estado es **W**.
- <span class="text-red-600 font-black">Transición a W:</span> Si *todos* tus movimientos llevan a estados W, tu estado es **L**.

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

Tienes $N$ montones de piedras. En tu turno, tomas cualquier cantidad ($>0$) de un solo montón.

### <span class="text-primary font-black underline">Teorema de Bouton</span>
Un estado es <span class="text-red-600 font-black italic underline text-2xl">Perdedor (L)</span> si y solo si la <span class="text-primary font-black underline italic">Suma XOR</span> de todos los montones es igual a 0.

<div class="my-10 text-4xl font-mono p-6 rounded-2xl border-2 border-gray-200">
  
  $p_1 \oplus p_2 \oplus \dots \oplus p_n = 0$

</div>

Si el XOR es distinto de 0, el estado es <span class="text-green-600 font-black italic underline text-2xl">Ganador (W)</span>.

---

# Ejemplo: Nim con <span class="text-primary">(3, 4, 5)</span>

<div class="grid grid-cols-2 gap-4 mt-10">
<div class="space-y-4">
  <p class="font-black uppercase tracking-tighter text-gray-400">1. Binario:</p>
  <ul class="font-mono text-2xl space-y-2">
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

¿Cómo determinarías si este estado es <span class="text-green-600 font-bold italic underline">W</span> o <span class="text-red-600 font-bold italic underline">L</span> sin simular nada?

<v-click>
<div class="mt-10 p-6 bg-green-50 dark:bg-green-900/20 rounded-3xl border-4 border-green-200 shadow-xl shadow-green-100 dark:shadow-none">
  <h3 class="font-black text-green-800 dark:text-green-300 uppercase mb-2 tracking-tighter">Patrón Encontrado:</h3>
  <p class="text-3xl font-mono text-green-600 font-black">
  
  $G = N \pmod{K+1}$</p>
  <p class="mt-4 text-[10px] font-black uppercase italic text-gray-500">
    Si el residuo es 0, estás en un estado <span class="text-red-600 underline">Perdedor (L)</span>.
  </p>
</div>
</v-click>

::right::

<div class="mt-10 p-6 bg-gray-50 dark:bg-gray-900 rounded-3xl border-2 border-dashed border-gray-300 ml-8">
  <h3 class="font-black text-primary uppercase tracking-tighter mb-4 italic underline text-xl">El Problema:</h3>
  <ul class="space-y-6 text-left font-bold text-lg">
    <li>Una pila de <span class="text-primary text-2xl font-black">N</span> piedras.</li>
    <li>Puedes tomar desde <span class="text-amber-600 underline text-2xl">1 hasta K</span> piedras.</li>
    <li>¿Quién tiene la ventaja?</li>
  </ul>
  <p class="mt-12 text-[9px] uppercase font-black text-gray-400 tracking-widest animate-pulse">
    TIP: Los estados se repiten cíclicamente cada K+1.
  </p>
</div>

---
layout: two-cols
---

# <span class="text-primary font-black italic underline">Teorema de Sprague-Grundy</span>

Todo juego imparcial equivale a una pila de <span class="text-primary font-bold italic underline">Nim</span>.

**La función MEX (Minimum Excluded):**
El menor entero no negativo que **no** está en un conjunto.
Ejemplo: <span class="text-primary font-black italic underline">MEX({0, 1, 3}) = 2</span>.

**Números de Grundy (G):**
* Estado terminal: <span class="text-red-600 font-black underline italic">G = 0</span>.
* Otros estados: <span class="text-green-600 font-black underline italic">G = MEX</span> de los valores Grundy de sus movimientos.

::right::

<br><br>
### Combinando Juegos

Si el juego se compone de varios sub-juegos independientes:
1. Calcular el <span class="text-primary font-black">Grundy ($G$)</span> de cada uno.
2. Aplicar <span class="text-primary font-black underline italic">XOR</span> a todos los resultados.

---
layout: default
---

# <span class="text-primary">Implementación</span> (Función MEX)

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
