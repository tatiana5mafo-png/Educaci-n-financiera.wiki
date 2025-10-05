## Aplicación el Python 

```python
import datetime
import tkinter as tk
from tkinter import ttk, messagebox

class FinanzasOptimas:
    def __init__(self, ingreso, categorias):
        self.ingreso = ingreso
        self.categorias = categorias

    def distribucion_optima(self):
        n = len(self.categorias)
        W = self.ingreso
        dp = [[0]*(W+1) for _ in range(n+1)]

        for i in range(1, n+1):
            costo, valor, _ = self.categorias[i-1]
            for w in range(W+1):
                if costo <= w:
                    dp[i][w] = max(dp[i-1][w], valor + dp[i-1][w-costo])
                else:
                    dp[i][w] = dp[i-1][w]

        w = W
        seleccionadas = []
        for i in range(n, 0, -1):
            if dp[i][w] != dp[i-1][w]:
                costo, valor, nombre = self.categorias[i-1]
                seleccionadas.append((nombre, costo))
                w -= costo

        return dp[n][W], seleccionadas

    def consejos_financieros(self):
        hoy = datetime.date.today()
        consejos = []

        # Eventos especiales por mes
        if hoy.month == 9:
            consejos.append("💝 Se acerca Amor y Amistad, reserva algo para un regalo.")
        if hoy.month == 10:
            consejos.append("🎃 Octubre: ahorra para Halloween o gastos de fin de semestre.")
        if hoy.month == 12:
            consejos.append("🎄 Navidad: guarda dinero para regalos y celebraciones.")
        if hoy.month == 6:
            consejos.append("📚 Mitad de año: revisa si cumpliste el 50% de tu meta de ahorro.")

        # Consejos generales siempre presentes
        consejos.append("💡 Ahorra al menos el 10% de tus ingresos.")
        consejos.append("📊 Reduce un 20% tus gastos de ocio para ahorrar más.")
        consejos.append("🥗 Controla tus gastos en comida rápida.")
        consejos.append("🚍 Usa transporte compartido para reducir costos.")
        return consejos


# Interfaz gráfica con Tkinter
class AppGUI:
    def __init__(self, root, finanzas):
        self.root = root
        self.finanzas = finanzas
        self.root.title("Optimización Financiera Inteligente")
        self.root.geometry("600x500")
        self.root.configure(bg="#2c2f33")

        # Título
        titulo = tk.Label(root, text="Optimización Financiera", font=("Arial", 20, "bold"), bg="#2c2f33", fg="white")
        titulo.pack(pady=10)

        # Resultados
        valor_max, seleccion = self.finanzas.distribucion_optima()

        frame_resultado = tk.Frame(root, bg="#23272a")
        frame_resultado.pack(pady=10, fill="x", padx=20)

        tk.Label(frame_resultado, text=f"Ingreso disponible: {self.finanzas.ingreso}", font=("Arial", 12), bg="#23272a", fg="white").pack(anchor="w", padx=10, pady=5)
        tk.Label(frame_resultado, text=f"Valor financiero máximo: {valor_max}", font=("Arial", 12, "bold"), bg="#23272a", fg="#43b581").pack(anchor="w", padx=10, pady=5)

        tk.Label(frame_resultado, text="Mejor distribución:", font=("Arial", 12, "underline"), bg="#23272a", fg="white").pack(anchor="w", padx=10)

        for nombre, costo in seleccion:
            tk.Label(frame_resultado, text=f" - {nombre}: {costo}", font=("Arial", 11), bg="#23272a", fg="#7289da").pack(anchor="w", padx=30)

        # Consejos
        tk.Label(root, text="Consejos financieros:", font=("Arial", 14, "bold"), bg="#2c2f33", fg="white").pack(pady=10)

        frame_consejos = tk.Frame(root, bg="#2c2f33")
        frame_consejos.pack(padx=20, pady=10)

        for consejo in self.finanzas.consejos_financieros():
            tk.Label(frame_consejos, text="• " + consejo, font=("Arial", 11), bg="#2c2f33", fg="lightgray", wraplength=500, justify="left").pack(anchor="w", pady=2)


if __name__ == "__main__":
    categorias = [
        (120, 5, "Comida"),
        (250, 2, "Transporte"),
        (180, 3, "Ocio"),
        (100, 4, "Ahorro"),
        (80, 1, "Regalo")
    ]

    app = FinanzasOptimas(400, categorias)

    root = tk.Tk()
    gui = AppGUI(root, app)
    root.mainloop()