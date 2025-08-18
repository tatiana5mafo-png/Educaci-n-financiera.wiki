## Uso
### 1. Abrir el programa
Ejecuta el archivo `finanzas.py` desde la terminal.

### 2. Registrar ingresos
Llama al método `registrar_ingreso` con el monto que desees:

```python
app.registrar_ingreso(1000)
```
### 3. Registrar gastos
Llama al método `registrar_gasto` indicando monto y categoría:
```python 
app.registrar_gasto(120, "Comida")
app.registrar_gasto(250, "Transporte")
app.registrar_gasto(180, "Ocio")
```
#### 4. Ver el reporte financiero
Llama al método `mostrar_reporte` para ver ingresos, gastos, balance y alertas:
```python
app.mostrar_reporte()
```