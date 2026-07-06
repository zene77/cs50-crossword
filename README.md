---

#  Crossword Solver (CSP)

Este proyecto implementa un **solver de crucigramas** usando técnicas de **CSP (Constraint Satisfaction Problems)**: consistencia de nodos, consistencia de arcos, AC‑3, heurísticas MRV/LCV y búsqueda con backtracking.

---

##  1. Representación del problema

Un crucigrama se modela como:

- **Variables** → cada palabra que debe colocarse en el tablero.  
- **Dominios** → todas las palabras posibles que pueden ocupar esa variable.  
- **Restricciones** → reglas que deben cumplirse para que el crucigrama sea válido.

### Tipos de restricciones

####  Restricciones unarias (longitud)
Una palabra es válida para una variable **solo si** su longitud coincide con la longitud que esa variable necesita.

> Si la variable necesita una palabra de 5 letras, solo palabras de 5 letras son válidas.

####  Restricciones binarias (solapamientos)
Cuando dos palabras se cruzan, la letra en la posición del cruce debe coincidir.

> Si la palabra X y la palabra Y se cruzan, la letra de X en su posición de cruce debe ser igual a la letra de Y en su posición correspondiente.

---

##  2. Consistencia de nodos

Antes de empezar, se eliminan del dominio todas las palabras cuya longitud no coincide con la variable.

Esto reduce el espacio de búsqueda y acelera el solver.

---

##  3. Consistencia de arcos (AC‑3)

El algoritmo AC‑3 garantiza que cada variable sea compatible con sus vecinas.

### Regla explicada en lenguaje normal

Para cada palabra posible de X:

1. Mira la letra en la posición donde X se cruza con Y.  
2. Si ninguna palabra de Y tiene esa misma letra en su posición correspondiente,  
3. Entonces esa palabra de X **no puede funcionar** y se elimina del dominio de X.

Si algún dominio queda vacío, significa que **no hay solución posible**.

---

##  4. Búsqueda con Backtracking

El solver intenta construir una solución palabra por palabra:

1. Selecciona una variable sin asignar.  
2. Prueba una palabra de su dominio.  
3. Comprueba si la asignación es consistente.  
4. Si no lo es, prueba otra palabra.  
5. Si ninguna funciona, retrocede (backtrack) y cambia la palabra anterior.

---

##  5. Heurísticas para acelerar la búsqueda

### MRV — Minimum Remaining Values  
Se elige primero la variable con **menos palabras posibles** en su dominio.  
Esto reduce el número de caminos inútiles.

### Degree Heuristic  
Si hay empate en MRV, se elige la variable con **más vecinos**, porque afecta más al resto del crucigrama.

### LCV — Least Constraining Value  
Se elige primero la palabra que **elimina menos opciones** en las variables vecinas.

---

##  6. Funciones principales del solver

- **enforce_node_consistency()** → elimina palabras con longitud incorrecta.  
- **revise(x, y)** → elimina palabras de X que no pueden coincidir con Y.  
- **ac3()** → aplica revise a todos los pares de variables.  
- **consistent()** → comprueba restricciones unarias y binarias.  
- **order_domain_values()** → aplica LCV.  
- **select_unassigned_variable()** → aplica MRV + Degree.  
- **backtrack()** → busca la solución final.

---

## 7. Generación de imagen PNG

Si se proporciona un nombre de archivo, el solver genera una imagen del crucigrama usando Pillow.

---

##  8. Ejecución

```
python3 generate.py estructura.txt palabras.txt
```

Para guardar imagen:

```
python3 generate.py estructura.txt palabras.txt salida.png
```

---
