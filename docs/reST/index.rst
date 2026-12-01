jugador = "Cuadrado"
x = 0
meta = 10
vivo = True
pinchos = [3, 6, 8]

print("=== GEOMETRY DASH (MODO DIBUJO) ===")
print("Leyenda: J = Tú | ^ = Pincho | _ = Suelo\n")

while vivo and x < meta:
    x = x + 1

    # 1. Creamos el dibujo del nivel casilla por casilla
    mapa = ""
    for casilla in range(1, meta + 1):
        if casilla == x:
            mapa = mapa + "J "   # Tu posición actual
        elif casilla in pinchos:
            mapa = mapa + "^ "   # Pincho
        else:
            mapa = mapa + "_ "   # Suelo vacío

    print(f"Paso {x}/{meta}: {mapa}")

    # 2. Comprobamos si hay pincho en la casilla actual
    if x in pinchos:
        accion = input("¡Pincho delante! ¿Saltas? (si/no): ").strip().lower()
        if accion == "si":
            print("¡Bien! Saltaste por encima.\n")
        else:
            print("¡CRASH! Te chocaste.\n")
            vivo = False
    else:
        print("Avanzas sin problemas.\n")

if vivo:
    print("¡NIVEL COMPLETADO! Llegaste a la meta.")
else:
    print("GAME OVER. ¡A la próxima lo pasas!")
