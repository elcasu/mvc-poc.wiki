# Scope de una variable
En ES5, solo se podían declarar variables con la palabra reservada `var`, el scope de éstas variables solo es global y de función.
Es decir:

```javascript
var miGlobal = 1

function someFunc() {
  var miLocal = 2
  if (miGlobal === 1) {
    var miBloque = 3
    console.log('miBloque dentro del if:', miBloque)
  }
  console.log('miBloque dentro de la funcion:', miBloque)
  console.log('miLocal dentro de la funcion:', miLocal)
}

someFunc()

console.log('miGlobal fuera de la funcion:', miGlobal)
console.log('miLocal fuera de la funcion:', miLocal)
```
En el ejemplo, `miGlobal` puede ser accedida desde `someFunc()` y desde sus bloques internos (por ejemplo el `if`).
En el caso de `miLocal` solo puede ser accedida desde dentro de la función, por lo que la salida sería:

```
miBloque dentro del if: 3
miBloque dentro de la funcion: 3
miLocal dentro de la funcion: 2
miGlobal fuera de la funcion: 1
```
Y terminará con el error `ReferenceError: miLocal is not defined`, ya que intentamos referenciarla desde fuera de su scope.

Ahora, para el caso de ES6, tenemos dos nuevas palabras reservadas: `let` y `const`. A diferencia de `var`, éstas
tienen un scope a nivel global, función y de bloque. Veamos como sería la implementación del ejemplo anterior:

```javascript
const miGlobal = 1

function someFunc() {
  const miLocal = 2
  if (miGlobal === 1) {
    const miBloque = 3
    console.log('miBloque dentro del if:', miBloque)
  }
  console.log('miBloque dentro de la funcion:', miBloque)
  console.log('miLocal dentro de la funcion:', miLocal)
}

someFunc()

console.log('miGlobal fuera de la funcion:', miGlobal)
console.log('miLocal fuera de la funcion:', miLocal)
```

Si corremos éste código (el único cambio fué reemplazar `var` por `const`), la salida será diferente.
Solo mostrará

```
miBloque dentro del if: 3
```

Y terminará con el error `ReferenceError: miBloque is not defined`. Ésto se debe a que `miBloque` fué declarada dentro del bloque `if`
y fuera de él esa referencia ya no existe. Lo mismo pasa con `let`, la única diferencia entre ambas es que la primera no nos permite modificar su valor, y la segunda si.