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

# Closures

Ya teniendo claro el tema de los scopes, podemos ir un paso más allá con las closures.
Una closure se define como una función dentro de otra función, la cual tiene acceso a su propio scope y al scope de la función que la contiene.
Es decir, por ejemplo:

```javascript
function user(firstName, lastName) {
  function getFullName() {
    return `${firstName} ${lastName}`
  }

  return {
    getFullName
  }
}
```

Teniendo en cuenta lo mencionado anteriormente, sabemos que `getFullName()` queda definida dentro de la función `user()`. Esto significa que no puede accederse desde afuera.

Lo interesante es que la función `user()` *retorna la función interna* `getFullName()`.

> Nótese que en éste caso retornamos una *referencia* a la función, por lo que no le ponemos los paréntesis (si así fuera e hicieramos un `return { getFullName: getFullName() }, estaríamos ejecutando la función en lugar de devolver la referencia para ser llamada luego.

Esto nos permite acceder a la referencia de `getFullName()` desde afuera, por lo que podemos hacer:

```javascript
const myUser = user('Jorge', 'Sarlanga')
console.log(myUser.getFullName()) // -> salida: Jorge Sarlanga
```

Es interesante ver qué pasa acá. Primero llamamos a la función `user()`. Los parámetros pasados a (y usados por) la función `user()`, por lo que vimos, dejan de ser accesibles. Sin embargo, `myUser` es una *función*, y al ser una closure, preserva su propio scope y además <u>**preserva el scope de la función padre**</u>

Ésto quiere decir que cuando hacemos la llamada `myUser.getFullName()`, `myUser` aún tiene disponibles los valores de `firstName` y `lastName`. De nuevo, ésta disponibilidad está en el scope de `myUser`.

Entonces, podemos hacer lo siguiente:

```javascript
const user1 = user('Jorge', 'Sarlanga')
const user2 = user('María', 'López')

console.log(user1.getFullName()) // -> salida: Jorge Sarlanga
console.log(user2.getFullName()) // -> salida: María López
```

Ahora, para qué nos sirve ésto? Javascript no es un lenguaje pensado para ser orientado a objetos (al menos en ES5), pero podemos "imitar" ese comportamiento con closures.

```javascript
function User(firstName, lastName) {
  let _id = someRandomValue()
  let _state = 'inactive'
  let _address
  const _userStates = ['active', 'inactive']

  function _validateState(state) {
    return _userStates.includes(state)
  }

  function getFullName() {
    return `${_firstName} ${_lastName}`
  }

  function setState(state) {
    if(!_validateState(state)) {
      throw new Error('Invalid state')
    }
    _state = state
  }

  function getState() {
    return _state
  }

  return {
    getFullName,
    setState,
    getState
  }
}
```

En el ejemplo, nuestra "clase" sería `User`, los atributos privados (accesibles solo desde un closure dentro de User) son las constantes declaradas con el prefijo `_`, lo cual es solo una convención para distinguir entre algo privado y público.

Nótese que también tenemos definido un "método privado" `_validateState()`, que solo puede ser llamado dentro de User, ya que no se expone en el return.

Y finalmente los "métodos públicos", que son las referencias que retorna `User` para ser accedidas desde afuera.
