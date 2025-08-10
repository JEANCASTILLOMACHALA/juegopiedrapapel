# juego.py
# Piedra, Papel o Tijera en Python

import random

def jugar():
    opciones = ["piedra", "papel", "tijera"]
    print("=== Bienvenido a Piedra, Papel o Tijera ===")
    
    while True:
        jugador = input("Elige piedra, papel o tijera (o 'salir' para terminar): ").lower()
        
        if jugador == "salir":
            print("Gracias por jugar. ¡Hasta pronto!")
            break
        
        if jugador not in opciones:
            print("Opción no válida. Intenta de nuevo.")
            continue
        
        computadora = random.choice(opciones)
        print(f"La computadora eligió: {computadora}")
        
        if jugador == computadora:
            print("¡Empate!")
        elif (jugador == "piedra" and computadora == "tijera") \
             or (jugador == "papel" and computadora == "piedra") \
             or (jugador == "tijera" and computadora == "papel"):
            print("¡Ganaste!")
        else:
            print("Perdiste. Inténtalo otra vez.")

if __name__ == "__main__":
    jugar()
