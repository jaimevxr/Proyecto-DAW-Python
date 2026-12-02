# Pokédex de colección

Programa de terminal en Python para gestionar capturas de Pokémon de Kanto.

## Funciones

- Capturar varios Pokémon de la misma especie.
- Buscar capturas por ID y filtrar por especie, mote, shiny, número de Pokédex o tipo.
- Modificar el mote o el nivel de una captura.
- Liberar Pokémon y mostrar la colección.

Cada captura tiene un ID, especie, nivel, mote y estado shiny. Los números de Pokédex y los tipos se consultan desde `pokemon_validos.py`.

## Archivos

- `pokedex.py`: programa principal.
- `pokemon_validos.py`: datos de los 151 Pokémon de Kanto.

## Requisitos

Python 3 instalado.

## Ejecución

Guarda ambos archivos en la misma carpeta y ejecuta:

```bash
python pokedex.py
```

Las capturas se mantienen mientras el programa está abierto. Al cerrarlo, se pierden; el guardado permanente se añadirá en una entrega posterior.