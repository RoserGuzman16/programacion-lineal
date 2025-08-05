# programacion-lineal
from scipy.optimize import linprog

def resolver_simplex(c, A, b):
    resultado = linprog(c=-1 * c, A_ub=A, b_ub=b, method="simplex")
    return {
        "estado": resultado.message,
        "valores_variables": resultado.x,
        "valor_optimo": -1 * resultado.fun
    }
import matplotlib.pyplot as plt
import numpy as np

def resolver_grafico(A, b, c):
    x = np.linspace(0, 10, 200)
    plt.figure()

    for i in range(len(A)):
        y = (b[i] - A[i][0] * x) / A[i][1]
        plt.plot(x, y, label=f"Restricción {i+1}")

    plt.xlim((0, 10))
    plt.ylim((0, 10))
    plt.xlabel("x")
    plt.ylabel("y")
    plt.grid()
    plt.legend()
    plt.title("Solución gráfica (solo para 2 variables)")
    plt.show()
def analisis_sensibilidad(c, A, b):
    print("Análisis de sensibilidad no implementado aún.")
    # Para versión avanzada: revisar shadow prices y rangos
from simplex_solver import resolver_simplex
from grafico_solver import resolver_grafico
from sensibilidad import analisis_sensibilidad

# Ejemplo:
# Max Z = 3x + 5y
# s.a. x + 2y ≤ 10
#      3x + y ≤ 15
#      x, y ≥ 0

c = [3, 5]
A = [
    [1, 2],
    [3, 1]
]
b = [10, 15]

print("Método Simplex:")
resultado = resolver_simplex(c, A, b)
print(resultado)

print("\nMétodo Gráfico:")
resolver_grafico(A, b, c)

print("\nAnálisis de sensibilidad:")
analisis_sensibilidad(c, A, b)
