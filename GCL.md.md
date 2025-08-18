## GCL 
      var ingresos : array of int
      var pila_gastos : array of (string,int)

      var tope : int

      var cola_alertas : array of string
      var frente, fin : int

      var presupuesto : dict = {("Comida",300), ("Transporte",200), ("Ocio",150)}
      var balance, total_gastos : int


     -- Inicialización
     tope := 0;
     frente, fin := 0, 0;
     balance := 0;
     total_gastos := 0;


    -- Procedimiento registrar_ingreso(monto)
    proc registrar_ingreso(monto : int) =
    ingresos := ingresos U {monto}


    -- Procedimiento registrar_gasto(monto, categoria)
    proc registrar_gasto(monto : int, categoria : string) =
    pila_gastos[tope] := (categoria, monto);
    tope := tope + 1;

    if categoria ∈ presupuesto →
        if monto > presupuesto[categoria] →
            cola_alertas[fin] := "Has gastado demasiado en " + categoria + ": " + str(monto);
            fin := fin + 1
        fi
    fi


    -- Función calcular_balance()
    proc calcular_balance() ret balance : int =
    total_gastos := 0;
    var i : int; i := 0;

    do i < tope →
        total_gastos := total_gastos + pila_gastos[i].monto;
        i := i + 1
    od;

    balance := sum(ingresos) - total_gastos;
    ret balance


    -- Procedimiento mostrar_reporte()
    proc mostrar_reporte() =
    print("--- REPORTE FINANCIERO ---");
    print("Ingresos:", sum(ingresos));

    print("Gastos registrados (últimos primero):");
    var j : int; j := tope - 1;

    do j ≥ 0 →
        print(pila_gastos[j]);
        if pila_gastos[j].monto > 100 →
            print("Nota: gasto alto detectado en ", pila_gastos[j].categoria, " de ", pila_gastos[j].monto)
        fi;
        j := j - 1
    od;

    print("Balance:", calcular_balance());

    print("--- ALERTAS ---");
    var k : int; k := frente;
    do k < fin →
        print(cola_alertas[k]);
        k := k + 1
    od;
