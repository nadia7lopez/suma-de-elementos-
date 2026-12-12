# suma-de-elementos-
def sumar_elementos():
    
    numeros = []
    total = 0

    print("Ingresa 5 números enteros:")
    for i in range(5):
        num = int(input(f"Número {i + 1}: "))
        numeros.append(num)

    for num in numeros:
        total += num

    
    print("Números almacenados:", numeros)
    print("Suma total:", total)

sumar_elementos()

