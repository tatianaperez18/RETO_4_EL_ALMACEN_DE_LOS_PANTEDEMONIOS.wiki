# RETO_Nº_4_EL_ALMACEN_DE_LOS_PANDEMONIOS

##### Resolver los siguientes problemas usando notebook de Python 
1. Dado un número entero, determinar si ese número corresponde al código ASCII de una vocal minúscula.

* en este punto, cree las entradas para insertar el numero con la función int( ), que declara que sea entero y input( ), para que el usuario ejecute el dato, y cree la lista del numero correspondiente de las vocales minúsculas del código ASCII.
* luego, en el proceso si este numero pertenece a la lista del numero de las vocales minúsculas, entonces, enviara el mensaje correspondiente, si no es así, también imprimirá el mensaje correspondiente.

```pseudocode
print("Determinar si el número n corresponde al código ASCII de una vocal minúscula")
#Entradas
n_entero = int(input("ingresa el numero entero: "))
vocales_min = [97, 101, 105, 111, 117]
#Proceso  
if n_entero in vocales_min:
    print("el numero corresponde a una vocal minuscula.")
else: 
    print("el numero corresponde NO a una vocal minuscula.")
```
[![punto1.png](https://i.postimg.cc/C1j9X4vT/punto1.png)](https://postimg.cc/62pHGCJY)

2.  Dada una cadena de longitud 1, determine si el código ASCII de primera letra de la cadena es par o no.

* Para este declare la entrada cadena para ingresar el carácter de longitud 1.
* luego, en proceso declare un condicional if, verificando si la cadena contiene longitud 1 utilizando la función len( ),  entonces, si la cadena contiene 1 carácter el código dentro del bloque if se ejecutara de lo contrario se imprimirá que este debe contener una longitud de 1 
* Luego, ejecute una entrada para obtener el valor ASCII utilizando la función ord( ), para hallar el valor ASCII de la cadena  y que se imprima el valor de ASCII.
* consiguiente a esto, declare otro condicional, para hallar si es par o impar dividiéndolo en dos y verificando que su residuo sea de cero.

```pseudocode
print("Código ASCII de la letra de una cadena es par o no")
#Entradas
cadena = input("ingresa una cadena de longitud 1: ")
#Proceso  
if len(cadena) != 1:
    print("La cadena tiene longitud 1.")
else: 
    print("La cadena tiene longitud 1.")
codigo_ascii = ord( cadena )
print(codigo_ascii)
if codigo_ascii % 2 == 0:
    print("el codigo ASCII de es par")
else:
    print("el codigo ASCII es impar.")
```
[![punto2.png](https://i.postimg.cc/brbm5YL6/punto2.png)](https://postimg.cc/p5WQhHw8)
3.  Dado un carácter, construya un programa en Python para determinar si el carácter es un dígito o no.
* para este en la entrada solicite con la función input( ), que se ingresara el carácter. 
* Luego, verifica si el carácter es digito o no con la función isdigit( ), si este es un digito imprime el mensaje indicando que es un digito, de lo contrario, muestra que no lo es. 

```pseudocode
print("programa para determinar si un carácter es digito o no")
#Entradas
carácter = input("ingrese un carácter:  ")
#Proceso 
if caracter.isdigit():
    print(f"'{carácter}' es un digito.")
else:
    print(f"'{carácter}' NO es un digito.")
```
[![punto3.png](https://i.postimg.cc/rsQN3dxN/punto3.png)](https://postimg.cc/N22XrjNK)

4. Dado un número real x, construya un programa que permita determinar si el número es positivo, negativo o cero. Para cada caso de debe imprimir el texto que se especifica a continuación:
 + Positivo: "El número x es positivo"
 + Negativo: "El número x es negativo"
 + Cero (0): "El número x es el neutro para la suma"
*  para esta entrada utilice la función float( ), para determinar que sean números decimales y reales tanto positivos como negativos y utilizando la función input( ) para que el usuario ejecute el numero.
* con siguiente a esto, verifique con un condicional con la estructura if, elif para comprobar la siguiente condición si la primera es falsa , else y imprimiendo el mensaje para cada uno.

```pseudocode
print("programa para determinar si un numero real es negativo, positivo o cero)
#Entradas
n = float(input("ingresa un numero real:  "))
#Proceso 
if n > 0:
    print("el numero es positivo.")
elif x < 0:
    print("el numero es negativo.")
else:
    print("el numero es cero.")
```
[![punto4.png](https://i.postimg.cc/BQym0VjW/punto4.png)](https://postimg.cc/KRPP7Q7Q)

5. Dado el centro y el radio de un círculo, determinar si un punto de R2 pertenece o no al interior del círculo.

* para este en primer lugar , empecé para que el usuario ponga las coordenadas del centro y del punto frente a los ejes x, y, desde luego indique el radio lo ejecute con la función int( ), para presentar los números enteros tanto positivos como negativos y el radio del circulo.
* luego, calcule la distancia con la funcion math.sqrt( ) para hallar la raíz cuadrada del punto menos el centro de la coordenada en x elevado al cuadrado esto sumado  con el punto menos el centro de la coordenada en y elevado al cuadrado. 
* luego agregue un condicional con la estructura if, elif para comprobar la siguiente condición si la primera es falsa , else, para verificar si la distancia calculada, esta entre el radio o en la circunferencia del circulo o ,de lo contrario, fuera del circulo imprimiendo el mensaje para cada uno. 

```pseudocode
print("programa para determinar si punto R2 pertenece en el interior del circulo")
#Entradas
radio = int(input("ingresa el radio del circulo: "))
centro_x = int(input("ingresa la coordenada x del centro del circulo: "))
centro_y = int(input("ingresa la coordenada y del centro del circulo: "))
punto_x = int(input("ingresa la coordenada x del punto: "))
punto_y = int(input("ingresa la coordenada y del punto: "))
#Proceso
distancia = math,sqrt((punto_x - centro_x)**2 + (punto_y - centro_y)**2) 
if distancia < radio:
    print("el punto esta dentro del circulo")
elif distancia == radio:
    print("el punto esta en la circunferencia del circulo")
else: 
    print("el punto esta afuera del circulo")
```
[![punto5.png](https://i.postimg.cc/9QYWZqRJ/punto5.png)](https://postimg.cc/JstVW0Qk)
6. Dadas tres longitudes positivas, determinar si con esas longitudes se
puede construir un triángulo.
* para este, declare las entradas de las tres longitudes que especifique el usuario con la función float( ), para indicar que sean positios y además decimales.
* luego, con un condicional verifique si es posible construir un triangulo dadas las longitudes sumando dos lados y que la suma de estos sea mayo que el tercer lado y así hasta que se aplique con todos los lados y sumas posibles. Luego, imprimí el mensaje si cumple con la condición o no.
 
```pseudocode
print("programa para verificar si es posible construir un triangulo con tres longitudes dadas")
#Entradas
L1 = float(input("Ingrese la longitud del primer lado: "))
L2 = float(input("Ingrese la longitud del segundo lado: "))
L3 = float(input("Ingrese la longitud del tercer lado: "))
#Proceso
if L1 + L2 > L3 and L2 + L3 > L1 and L1 + L3 > L2:
    print("es posible formar un triagulo con estas longitudes")
else:
    print("NO es posible formar un triagulo con estas longitudes")
```
[![punto6.png](https://i.postimg.cc/pd7XLMnH/punto6.png)](https://postimg.cc/FfyQTqZW)