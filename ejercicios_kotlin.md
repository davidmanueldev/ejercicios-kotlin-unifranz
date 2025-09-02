<style>
  * {
    font-family: "JetBrainsMono Nerd Font Mono", monospace !important;
  }
  
  code {
    font-family: "JetBrainsMono Nerd Font Mono", monospace !important;
  }
</style>

# Ejercicios de Kotlin

## Estudiante: David Manuel Mamani Huanca

## [Enlace al Repositorio de GitHub Aquí 👈](https://github.com/davidmanueldev/ejercicios-kotlin-unifranz)

## 1. Notificaciones móviles

Por lo general, el teléfono te proporciona un resumen de las notificaciones.
En el código inicial que se proporciona en el siguiente fragmento de código, escribe un programa que
imprima el mensaje de resumen según la cantidad de notificaciones que recibiste. El mensaje debe
incluir lo siguiente:

- La cantidad exacta de notificaciones cuando haya menos de 100
- 99+ como cantidad de notificaciones cuando haya 100 o más

### Código inicial:

```kotlin
fun main() {
    val morningNotification = 51
    val eveningNotification = 135

    printNotificationSummary(morningNotification)
    printNotificationSummary(eveningNotification)
}

fun printNotificationSummary(numberOfMessages: Int) {
    // Fill in the code.
}
```

### Solución:

```kotlin
// Lo puse en inglés el mensaje pq todo el enunciado está en inglés.
fun main() {
    val morningNotification = 51
    val eveningNotification = 135

    printNotificationSummary(morningNotification)
    printNotificationSummary(eveningNotification)
}

fun printNotificationSummary(numberOfMessages: Int) {
    if (numberOfMessages < 100) {
        println("You have $numberOfMessages notifications.")
    } else {
        println("Your phone is blowing up! You have 99+ notifications.")
    }
}
```

### Resultado de ejecución:

```
You have 51 notifications.
Your phone is blowing up! You have 99+ notifications.
```

### Comentario:

Salen los 2 mensajes debido a que en el `main` se llaman 2 veces a la función `printNotificationSummary`, una con 51 y otra con 135.

---

## 2. Precio de las entradas de cine

Las entradas de cine suelen tener un precio diferente según la edad de los espectadores.
En el código inicial que se proporciona en el siguiente fragmento de código, escribe un programa que calcule los precios de estas entradas basados en la edad:

- Un precio de entrada infantil de USD 15 para personas de 12 años o menos.
- Un precio de entrada estándar de USD 30 para personas de entre 13 y 60 años. Los lunes, un precio estándar con descuento de USD 25 para el mismo grupo etario.
- Un precio para adultos mayores de USD 20 para personas de 61 años o más (asumimos que la edad máxima de un espectador es de 100 años).
- Un valor de **-1** para indicar que el precio no es válido cuando un usuario ingresa una edad fuera de las especificaciones

### Código inicial:

```kotlin
fun main() {
    val child = 5
    val adult = 28
    val senior = 87

    val isMonday = true

    println("The movie ticket price for a person aged $child is \$${ticketPrice(child, isMonday)}.")
    println("The movie ticket price for a person aged $adult is \$${ticketPrice(adult, isMonday)}.")
    println("The movie ticket price for a person aged $senior is \$${ticketPrice(senior, isMonday)}.")
}

fun ticketPrice(age: Int, isMonday: Boolean): Int {
    // Fill in the code.
}
```

### Solución:

```kotlin
fun main() {
    val child = 5
    val adult = 28
    val senior = 87

    val isMonday = true

    println("The movie ticket price for a person aged $child is \$${ticketPrice(child, isMonday)}.")
    println("The movie ticket price for a person aged $adult is \$${ticketPrice(adult, isMonday)}.")
    println("The movie ticket price for a person aged $senior is \$${ticketPrice(senior, isMonday)}.")
}

fun ticketPrice(age: Int, isMonday: Boolean): Int {
    return when {
        age < 0 || age > 100 -> -1
        age <= 12 -> 15
        age in 13..60 -> if (isMonday) 25 else 30
        else -> 20
    }
}
```

### Resultado de ejecución:

```
The movie ticket price for a person aged 5 is $15.
The movie ticket price for a person aged 28 is $25.
The movie ticket price for a person aged 87 is $20.
```

### Comentario:

El programa calcula correctamente el precio de las entradas según la edad y si es lunes o no.

Explicación:

Si la edad es menor a 0 o mayor a 100, se devuelve -1.

Si la edad es 12 o menos, cuesta 15.

Si está entre 13 y 60, cuesta 30, pero si es lunes, cuesta 25.

Si tiene 61 o más, cuesta 20.

## 3. Conversor de temperatura

En el mundo, se usan tres escalas de temperatura principales: Celsius, Fahrenheit y Kelvin.

En el código inicial que se proporciona en el siguiente fragmento de código, escribe un programa que convierta una temperatura de una escala a otra con estas fórmulas:

- De grados Celsius a Fahrenheit: °F = 9/5 (C) + 32
- Kelvin a Celsius: °C = K - 273.15
- De Fahrenheit a Kelvin: K = 5/9 (°F - 32) + 273.15

Ten en cuenta que el método `String.format("%.2f",/* measurement */)` se usa para convertir un número en un tipo `String` con 2 decimales.

### Código inicial:

```kotlin
fun main() {
    // Fill in the code.
}

fun printFinalTemperature(
    initialMeasurement: Double,
    initialUnit: String,
    finalUnit: String,
    conversionFormula: (Double) -> Double
) {
    val finalMeasurement = String.format("%.2f", conversionFormula(initialMeasurement)) // 2 decimales
    println("$initialMeasurement degrees $initialUnit is $finalMeasurement degrees $finalUnit.")
}
```

Completa la función `main()` para que llame a la función `printFinalTemperature()` e imprima las siguientes líneas:

Debes pasar argumentos para la fórmula de conversión y temperatura. Sugerencia: Te recomendamos usar valores `Double` para evitar el truncamiento de `Integer` durante las operaciones de división.

<br>

Salida en Pantalla:
```
27.0 degrees Celsius is 80.60 degrees Fahrenheit.
350.0 degrees Kelvin is 76.85 degrees Celsius.
10.0 degrees Fahrenheit is 260.93 degrees Kelvin.
```

### Solución:

```kotlin
fun main() {
    // Celsius a Fahrenheit
    printFinalTemperature(
        initialMeasurement = 27.0,
        initialUnit = "Celsius",
        finalUnit = "Fahrenheit",
        conversionFormula = { c -> (9.0/5.0) * c + 32 }
    )

    // Kelvin a Celsius
    printFinalTemperature(
        initialMeasurement = 350.0,
        initialUnit = "Kelvin",
        finalUnit = "Celsius",
        conversionFormula = { k -> k - 273.15 }
    )

    // Fahrenheit a Kelvin
    printFinalTemperature(
        initialMeasurement = 10.0,
        initialUnit = "Fahrenheit",
        finalUnit = "Kelvin",
        conversionFormula = { f -> (5.0/9.0) * (f - 32) + 273.15 }
    )
}

fun printFinalTemperature(
    initialMeasurement: Double,
    initialUnit: String,
    finalUnit: String,
    conversionFormula: (Double) -> Double
) {
    val finalMeasurement = String.format("%.2f", conversionFormula(initialMeasurement)) // 2 decimales
    println("$initialMeasurement degrees $initialUnit is $finalMeasurement degrees $finalUnit.")
}

```

## 4. Catálogo de canciones

Imagina que necesitas crear una app de reproducción de música. Crea una clase que pueda representar la estructura de una canción. La clase `Song` debe incluir estos elementos de código:

- Propiedades para el título, el artista, el año de publicación y el recuento de reproducciones.
- Propiedad que indica si la canción es popular (si el recuento de reproducciones es inferior a 1000, considera que es poco popular).
- Un método para imprimir la descripción de una canción en este formato:

```
"[Título], interpretada por [artista], se lanzó en [año de lanzamiento]".
```

## Código inicial:

```kotlin
fun main() {
    // Fill in the code.
}
```

### Solución:

```kotlin
fun main() {
    val song1 = Song("Shape of You", "Ed Sheeran", 2017, 500_000)
    val song2 = Song("Unknown Indie Track", "Indie Artist", 2020, 800)

    song1.printDescription()
    println("¿Es popular? ${song1.isPopular}")

    song2.printDescription()
    println("¿Es popular? ${song2.isPopular}")
}

class Song(
    val title: String,
    val artist: String,
    val year: Int,
    val playCount: Int
) {
    val isPopular: Boolean
        get() = playCount >= 1000

    fun printDescription() {
        println("$title, interpretada por $artist, se lanzó en $year.")
    }
}
```
### Resultado de ejecución:

```
Shape of You, interpretada por Ed Sheeran, se lanzó en 2017.
¿Es popular? true
Unknown Indie Track, interpretada por Indie Artist, se lanzó en 2020.
¿Es popular? false
```
### Comentario:
El programa crea dos objetos de la clase `Song` y llama a sus métodos para imprimir la descripción y verificar si son populares según el recuento de reproducciones.

## 5. Perfil de Internet

A menudo, debes completar los perfiles de sitios web en línea que contienen campos obligatorios y no
obligatorios. Por ejemplo, puedes agregar tu información personal y un vínculo a otras personas que te
refirieron para que registraras tu perfil.

En el código inicial que se proporciona en el siguiente fragmento de código, escribe un programa que
imprima los detalles del perfil de una persona.

### Código inicial:

```kotlin
fun main() {
    val amanda = Person("Amanda", 33, "play tennis", null)
    val atigah = Person("Atigah", 28, "climb", amanda)

    amanda.showProfile()
    atigah.showProfile()
}

class Person(
    val name: String,
    val age: Int,
    val hobby: String?,
    val referrer: Person?
) {
    fun showProfile() {
        // Fill in the code.
    }
}
```

Completa la función `showProfile()` para que el programa imprima estas líneas:

```
Name: Amanda
Age: 33
Likes to play tennis. Doesn't have a referrer.

Name: Atigah
Age: 28
Likes to climb. Has a referrer named Amanda, who likes to play tennis.
```
### Solución:

```kotlin
fun main() {
    val amanda = Person("Amanda", 33, "play tennis", null)
    val atigah = Person("Atigah", 28, "climb", amanda)

    amanda.showProfile()
    println()
    atigah.showProfile()
}

class Person(
    val name: String,
    val age: Int,
    val hobby: String?,
    val referrer: Person?
) {
    fun showProfile() {
        println("Name: $name")
        println("Age: $age")
        if (hobby != null) {
            print("Likes to $hobby. ")
        }

        if (referrer == null) {
            println("Doesn't have a referrer.")
        } else {
            println("Has a referrer named ${referrer.name}, who likes to ${referrer.hobby}.")
        }
    }
}

```
### Resultado de ejecución:

```
Name: Amanda
Age: 33
Likes to play tennis. Doesn't have a referrer.

Name: Atigah
Age: 28
Likes to climb. Has a referrer named Amanda, who likes to play tennis.
```
### Comentario:
El programa crea dos objetos de la clase `Person` y llama a sus métodos para imprimir los detalles del perfil, manejando correctamente los casos con y sin referidor.