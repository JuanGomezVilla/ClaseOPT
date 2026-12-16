1. Definir una lista `years` que contenga unos años, imprimirla por pantalla y mostrar la cantidad de años.
    - Output:
        ```
        [2000, 1950, 2026]
        3
        ```
    - Solución
        ```py
        years = [2000, 1950, 2026]
        print(years)
        print(len(years))
        ```
2. Utilizando la lista anterior, ordenarla de forma ascendente y descendente, y se imprime por pantalla.
    - Output:
        ```
        [1950, 2000, 2026]
        [2026, 2000, 1950]
        ```
    - Solución:
        ```py
        years = [2000, 1950, 2026]
        years.sort()  # Ordenar de menor a mayor
        print(years)
        years.sort(reverse=True)  # Ordenar de mayor a menor
        print(years)
        ```
3. A partir de los años anteriores, obtener la suma total y calcular la media.
    - Output:
        ```
        La suma es 5976 y la media es 1992.0
        ```
    - Solución:
        ```py
        years = years = [2000, 1950, 2026]

        # Cálculos
        suma = sum(years) # Suma de todos los elementos
        cantidad = len(years) # Cantidad de años
        media = suma / cantidad # Cálculo de la media

        # Resultado final
        print(f"La suma es {suma} y la media es {media}")
        ```
4. Crea una lista `nombre_completo` con tu nombre y primer apellido, muestra dicha lista, añade tu segundo apellido, ordena la lista, e imprímela de nuevo.
    - Output:
        ```
        ['Nombre1', 'Apellido1']
        ['Apellido1', 'Apellido2', 'Nombre1']
        ```
    - Solución:
        ```py
        nombre_completo = ["Nombre1", "Apellido1"]
        print(nombre_completo)
        nombre_completo.append("Apellido2") # Añadir el segundo apellido
        nombre_completo.sort() # Ordenar alfabéticamente
        print(nombre_completo)
        ```
5. Dada una lista `nombres = ["Fulano", "Zutano"]`, inserta entre ambos dos el nombre *Mengano*.
    - Output:
        ```
        ['Fulano', 'Mengano', 'Zutano']
        ```
    - Solución:
        ```py
        nombres = ["Fulano", "Zutano"]

        # Insertar en la posición 1
        nombres.insert(1, "Mengano") # El valor "empuja" al siguiente
        print(nombres) # Imprimir lista
        ```
6. Dado un *string* cualquiera, por ejemplo, `Fulano Mengano Zutano`, separa las palabras por espacios e imprime la lista.
    - Output:
        ```
        ['Fulano', 'Mengano', 'Zutano']
        ```
    - Solución:
        ```py
        texto = "Fulano Mengano Zutano"

        # Separar por espacios y mostrar lista
        palabras = texto.split(" ")
        print(palabras)
        ```
7. Partiendo del *string* anterior, comprueba si el texto empieza por la letra *M* y acaba por la letra *o* (minúscula).
    - Output:
        ```
        False
        True
        ```
    - Solución:
        ```py
        texto = "Fulano Mengano Zutano"
        print(texto.startswith("M")) # Comprobar si empieza por la letra "M"
        print(texto.endswith("o")) # Comprobar si empieza por la letra "o"
        ```
8. Pide al usuario una frase y muestra el número de palabras.
    - Output:
        ```
        FRASE: Hola buenos días
        3
        ```
    - Solución:
        ```py
        frase = input("FRASE: ") # Pedir al usuario un texto
        palabras = frase.split(" ") # Separar por espacios
        print(len(palabras)) # Mostrar la cantidad de la lista
        ```
9. Pedir al usuario un texto, y mostrarlo todo en minúsculas, en mayúsculas, capitalizado todas las palabras, y capitalizado solo la primera palabra.
    - Output:
        ```
        TEXTO: Buenos días
        buenos días
        BUENOS DÍAS
        Buenos Días
        Buenos días
        ```
    - Solución:
        ```py
        texto = input("TEXTO: ")
        print(texto.lower()) # Minúsculas
        print(texto.upper()) # Mayúsculas
        print(texto.title()) # Todas las palabras capitalizadas
        print(texto.capitalize()) # Capitalizado solo la primera palabra
        ```
10. Pedir al usuario una palabra y comprobar si empieza por una vocal.
    - Output:
        ```
        PALABRA: hola
        False
        ```
    - Solución:
        ```py
        palabra = input("Palabra: ")

        # Imprimir verdadero o falso si la primera letra es una vocal
        print(palabra[0] in "aeiou")
        ```
11. Define una lista con 4 notas, por ejemplo, 2, 3, 4 y 5. Crea un *backup*, modifica la lista original para cambiar la primera nota (un 2) a un 9, y muestra ambas listas:
    - Output:
        ```
        [9, 3, 4, 5]
        [2, 3, 4, 5]
        ```
    - Solución:
        ```py
        notas = [2, 3, 4, 5]

        # Hago una copia de las notas (reservo memoria)
        notas_backup = notas.copy()

        # Cambio la primera nota
        notas[0] = 9

        # Imprimo las notas y la copia de seguridad
        print(notas)
        print(notas_backup)
        ```
12. Dada una lista de nombre *Fulano*, *Mengano*, *Zutano*, y *Mengano*, imprime la posición de la primera ocurrencia de *Mengano*, y elimina el valor de dicha posición. Por último, muestra el valor borrado y la lista.
    - Output:
        ```
        Mengano
        ['Fulano', 'Zutano', 'Mengano']
        ```
    - Solución:
        ```py
        nombres = ["Fulano", "Mengano", "Zutano", "Mengano"]

        posicion = nombres.index("Mengano") # Posición de la 1ª ocurrencia posible
        valor_borrado = nombres.pop(posicion) # Eliminar y guardar el valor borrado

        # Imprimir resultados
        print(valor_borrado)
        print(nombres)
        ```