1. https://code.google.com/archive/p/prettytable/wikis/Tutorial.wiki
2. https://pypi.org/project/prettytable/
3. https://pokemondb.net/pokedex/game/x-y


- from prettytable import PrettyTable

- table = PrettyTable()
- table.add_column("Pokemon Name", ["Pikachu", "Squirtle", "Charmander"])
- table.add_column("Type", ["Electric", "Water", "Fire"])

- ##see documentation what u can change

- table.aligen = "l"
- print(table)