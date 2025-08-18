# Sistema de Finanzas

Este sistema permite registrar ingresos y gastos, manejar alertas y calcular el balance financiero usando estructuras de datos como **pila** y **cola**.

---

## Clases

### 1. Clase `Pila`
Representa los gastos como una **pila (LIFO)**.

```python
class Pila:
    def __init__(self):
        self.items = []

    def push(self, item):
        """Agrega un gasto a la pila"""
        self.items.append(item)

    def pop(self):
        """Quita el último gasto registrado"""
        return self.items.pop() if self.items else None

    def mostrar(self):
        """Muestra los elementos de la pila (último primero)"""
        for item in reversed(self.items):
            print(item)

    def obtener_items(self):
        """Devuelve la lista interna de la pila"""
        return self.items
