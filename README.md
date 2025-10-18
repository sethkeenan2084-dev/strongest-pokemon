# strongest-pokemon
Here is a Python function that determines the strongest Pokémon (based on the highest stat total) for each generation. This function assumes that the Pokémon data is provided in a CSV file with the following columns: Name, Generation, and individual stats such as HP, Attack, Defense, Sp. Atk, Sp. Def, and Speed.

def find_strongest_pokemons(file_path):
    # Open the CSV file and read its content
    with open(file_path, 'r') as file:
        # Read the header line
        header = file.readline().strip().split(',')
        
        # Identify the column indices for relevant fields
        name_index = header.index('name')  # Updated to lowercase
        generation_index = header.index('generation')  # Updated to lowercase
        stats_indices = [header.index(stat) for stat in ['hp', 'attack', 'defense', 'sp_atk', 'sp_def', 'speed']]  # Updated to lowercase
        
        # Dictionary to store the strongest Pokémon for each generation
        strongest_pokemons = {}
        
        # Read each line of the file
        for line in file:
            # Split the line into columns
            columns = line.strip().split(',')
            
            # Extract the Pokémon's name, generation, and stats
            name = columns[name_index]
            generation = int(columns[generation_index])
            stats = [int(columns[i]) for i in stats_indices]
            
            # Calculate the total stats
            total_stats = sum(stats)
            
            # Check if this Pokémon is the strongest in its generation
            if generation not in strongest_pokemons or total_stats > strongest_pokemons[generation]['total_stats']:
                strongest_pokemons[generation] = {
                    'name': name,
                    'total_stats': total_stats
                }
    
    # Return the strongest Pokémon for each generation
    return strongest_pokemons

# Example usage:
if __name__ == "__main__":
    file_path = 'pokemon_data.csv'  # Update this path if necessary

    ChatGPT said:

The program find_strongest_pokemon.py is made to figure out which Pokémon is the strongest in each generation by adding up their overall stats. It takes a CSV file as input that lists each Pokémon’s name, generation, and stats like HP, Attack, Defense, Special Attack, Special Defense, and Speed. The program goes through the file, adds up each Pokémon’s stats, and compares them to find the one with the highest total in each generation. In the end, it shows which Pokémon came out on top for every generation and their total stats. To use it, you just need to have a CSV file with the right columns, save the script, and run it in a terminal using python find_strongest_pokemon.py. The program will then print out something like “Generation 1: Mewtwo with total stats 680,” showing the strongest Pokémon from each generation.
    strongest = find_strongest_pokemons(file_path)
    for gen, data in strongest.items():
        print(f"Generation {gen}: {data['name']} with total stats {data['total_stats']}")
