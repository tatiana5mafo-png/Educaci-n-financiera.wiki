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



```
### 2. Clase `Cola`
Representa alertas como una cola (FIFO).

```python
class Cola:
    def __init__(self):
        self.items = []

    def encolar(self, item):
        """Agrega una alerta"""
        self.items.append(item)

    def desencolar(self):
        """Quita la alerta más antigua"""
        return self.items.pop(0) if self.items else None

    def mostrar(self):
        """Muestra todas las alertas"""
        for item in self.items:
            print(item)
```

### 3. Clase `Finanzas`
Gestiona ingresos, gastos, alertas y presupuestos.

```python
class Finanzas:
    def __init__(self):
        self.ingresos = []
        self.historial_gastos = Pila()   # pila para gastos
        self.alertas = Cola()            # cola para alertas
        self.presupuesto = {"Comida": 300, "Transporte": 200, "Ocio": 150}

    def registrar_ingreso(self, monto):
        """Agrega un ingreso"""
        self.ingresos.append(monto)

    def registrar_gasto(self, monto, categoria):
        """Registra un gasto y genera alerta si supera presupuesto"""
        self.historial_gastos.push((categoria, monto))

        # verificar presupuesto
        if categoria in self.presupuesto:
            if monto > self.presupuesto[categoria]:
                self.alertas.encolar(f"Has gastado demasiado en {categoria}: {monto}")

    def calcular_balance(self):
        """Calcula balance total: ingresos - gastos"""
        total_gastos = 0
        for categoria, monto in self.historial_gastos.obtener_items():
            total_gastos += monto
        return sum(self.ingresos) - total_gastos

    def mostrar_reporte(self):
        """Muestra reporte financiero completo y alertas"""
        print("\n--- REPORTE FINANCIERO ---")
        print("Ingresos:", sum(self.ingresos))

        total_gastos = 0
        print("Gastos registrados (últimos primero):")
        self.historial_gastos.mostrar()

        for categoria, monto in self.historial_gastos.obtener_items():
            total_gastos += monto
            if monto > 100:
                print(f"Nota: gasto alto detectado en {categoria} de {monto}")

        print("Balance:", self.calcular_balance())

        print("\n--- ALERTAS ---")
        self.alertas.mostrar()
```
### Ejemplo de uso
```python 
# Crear instancia de Finanzas
app = Finanzas()

# Registrar ingresos
app.registrar_ingreso(1000)

# Registrar gastos
app.registrar_gasto(120, "Comida")
app.registrar_gasto(250, "Transporte")
app.registrar_gasto(180, "Ocio")

# Mostrar reporte completo
app.mostrar_reporte()


