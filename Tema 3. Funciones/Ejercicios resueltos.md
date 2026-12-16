1. Crea una función `avg` que se le pasa una lista de números, y devuelve el promedio.
    ```py
    def avg(valores:list[int]) -> float:
        # return sum(valores) / len(valores)
        suma = sum(valores)
        cantidad = len(valores)
        media = suma / cantidad
        return media

    print(avg([2, 3, 4, 5]))
    print(avg([8, 8, 8]))
    ```
2. Función llamada `contar_palabras` que devuelve el nº de palabras de un texto pasado por parámetro.
    ```py
    def contar_palabras(texto:str) -> int:
        # return len(texto.split(" "))
        palabras = texto.split(" ")
        cantidad = len(palabras)
        return cantidad

    print(contar_palabras("Buenos días"))
    print(contar_palabras("Mengano Fulano Zutano"))
    ```
3. Crea una función que se llame `raiz_cuadrada` y devuelve la raíz cuadrada de un número pasado por parámetro.
    ```py
    def raiz_cuadrada(numero:int) -> float:
        return numero ** 0.5

    print(raiz_cuadrada(49))
    print(raiz_cuadrada(60))
    ```
4. Crea una función `contar_letras` que cuente el número de letras de una palabra pasada por parámetro.
    ```py
    def contar_letras(palabra:str) -> int:
        return len(palabra)

    print(contar_letras("Mengano"))
    print(contar_letras("Fulano"))
    print(contar_letras("Zutano"))
    ```
5. Crea una función llamada `multiplicar`, que recibe dos números y devuelve la multiplicación de ambos.
    ```py
    def multiplicar(numero1:int, numero2:int) -> int:
        return numero1 * numero2

    print(multiplicar(4, 5))
    print(multiplicar(3, 9))
    ```
6. Crea una función de nombre `is_par`, que recibe un número por parámetro, y devuelve verdadero o falso si es par o impar, respectivamente.
    ```py
    def is_par(numero:int) -> bool:
        return numero%2 == 0

    print(is_par(9))
    print(is_par(8))
    print(is_par(7))
    ```
7. Crea una función que se llame `factorial`, se le pasa un número, y devuelve la multiplicaciones de los inferiores, por ejemplo: `5! = 5 · 4 · 3 · 2 · 1`
    ```py
    def factorial(numero:int) -> int:
        resultado = 1
        for i in range(1, numero+1):
            resultado *= i
        return resultado

    print(factorial(0))
    print(factorial(1))
    print(factorial(2))
    print(factorial(3))
    ```
