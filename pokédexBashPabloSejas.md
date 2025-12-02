

# Crear archivo y guardar:

	{
	  "nombre": "Ana",
	  "edad": 30,
	  "skills": ["bash", "python", "jq"],
	  "direccion": { "ciudad": "Madrid", "cp": "28001" },
	  "usuarios": [
	    { "nombre": "Ana", "edad": 30 },
	    { "nombre": "Luis", "edad": 22 }
	  ]
	}

# Ahora instalamos JQ

En mi caso Ubuntu:

	sudo apt install jq

# Ahora seguimos la lista de comandos que nos pone el ejercicio.

	jq . datos.json
	jq -r '.nombre' datos.json
	jq '.edad' datos.json
	jq -r '.direccion.ciudad' datos.json
	jq -r '.skills[0]' datos.json
	jq -r '.skills[]' datos.json | while read -r skill; do 
		echo "Skill: $skill" 
	done
	jq -r '.usuarios[] | select(.edad > 25) | .nombre' datos.json

![[Pasted image 20251114174514.png]]


# Ahora pasamos al ejercicio:

Hay que crear un script Bash que lea datos desde un archivo llamado pokedex.json usando **jq** y que permita al usuario buscar informacion de un Pokémon por nombre o número mostrando las características.

**Hay que usar condicionales como "if" y entrada por teclado "read".

El archivo base para este ejercicio es:

	{  
	  "pokemons": [  
    { "numero": 1, "nombre": "Bulbasaur", "tipo": "Planta/Veneno", "nivel": 5 },  
    { "numero": 4, "nombre": "Charmander", "tipo": "Fuego", "nivel": 5 },  
    { "numero": 7, "nombre": "Squirtle", "tipo": "Agua", "nivel": 5 },  
    { "numero": 25, "nombre": "Pikachu", "tipo": "Eléctrico", "nivel": 8 }  
	  ]  
	}

Yo lo voy a completar más:

	{  
	  "pokemons": [  
    { "numero": 1, "nombre": "Bulbasaur", "tipo": "Planta/Veneno", "nivel": 5 },  
    { "numero": 2, "nombre": "Ivysaur", "tipo": "Planta/Veneno", "nivel": 16 },  
    { "numero": 3, "nombre": "Venusaur", "tipo": "Planta/Veneno", "nivel": 32 },  
    { "numero": 4, "nombre": "Charmander", "tipo": "Fuego", "nivel": 5 },  
    { "numero": 5, "nombre": "Charmeleon", "tipo": "Fuego", "nivel": 16 },  
    { "numero": 6, "nombre": "Charizard", "tipo": "Fuego/Volador", "nivel": 36 },  
    { "numero": 7, "nombre": "Squirtle", "tipo": "Agua", "nivel": 5 },  
    { "numero": 8, "nombre": "Wartortle", "tipo": "Agua", "nivel": 16 },  
    { "numero": 9, "nombre": "Blastoise", "tipo": "Agua", "nivel": 36 },  
    { "numero": 10, "nombre": "Caterpie", "tipo": "Bicho", "nivel": 5 },  
    { "numero": 11, "nombre": "Metapod", "tipo": "Bicho", "nivel": 10 },  
    { "numero": 12, "nombre": "Butterfree", "tipo": "Bicho/Volador", "nivel": 10 },  
    { "numero": 13, "nombre": "Weedle", "tipo": "Bicho/Veneno", "nivel": 5 },  
    { "numero": 14, "nombre": "Kakuna", "tipo": "Bicho/Veneno", "nivel": 10 },  
    { "numero": 15, "nombre": "Beedrill", "tipo": "Bicho/Veneno", "nivel": 10 },  
    { "numero": 16, "nombre": "Pidgey", "tipo": "Normal/Volador", "nivel": 5 },  
    { "numero": 17, "nombre": "Pidgeotto", "tipo": "Normal/Volador", "nivel": 18 },  
    { "numero": 18, "nombre": "Pidgeot", "tipo": "Normal/Volador", "nivel": 36 },  
    { "numero": 19, "nombre": "Rattata", "tipo": "Normal", "nivel": 5 },  
    { "numero": 20, "nombre": "Raticate", "tipo": "Normal", "nivel": 20 },  
    { "numero": 25, "nombre": "Pikachu", "tipo": "Eléctrico", "nivel": 8 }  
	  ]  
	}

# POKEDEX.SH

Lo creamos dentro de nuestra carpeta con "sudo nano pokedex.sh"
Para darle permisos de ejecución usamos "sudo chmod +x ./pokedex.sh"

```
#!/usr/bin/env bash

# Colores
verde="\e[32m"
rojo="\e[31m"
amarillo="\e[33m"
reset="\e[0m"

# --- 1) Comprobar si jq está instalado ---

echo -e "${amarillo}Comprobando si jq está instalado...${reset}"

if ! command -v jq &> /dev/null; then
    echo -e "${rojo}jq no está instalado.${reset}"

    # Detectar si es Ubuntu o Raspbian
    if grep -qi "ubuntu" /etc/os-release || grep -qi "raspbian" /etc/os-release; then
        echo -e "${amarillo}Sistema Ubuntu o Raspbian detectado.${reset}"
        echo "Instalando jq..."
        sudo apt update && sudo apt install -y jq
    else
        echo -e "${rojo}Este script solo instala jq automáticamente en Ubuntu o Raspbian.${reset}"
        echo "Instálalo manualmente con: sudo apt install jq"
        exit 1
    fi

    # Verificar que jq se haya instalado correctamente
    if ! command -v jq &> /dev/null; then
        echo -e "${rojo}Error: jq no se pudo instalar correctamente.${reset}"
        exit 1
    fi
else
    echo -e "${verde}jq ya está instalado.${reset}"
fi

# --- 2) Leer datos de un archivo JSON ---

json_file="pokedex.json"

if [ ! -f "$json_file" ]; then
    echo -e "${rojo}No se encuentra el archivo ${json_file}.${reset}"
    exit 1
fi

# --- 3) Función para buscar Pokémon ---

buscar_pokemon() {
    local input="$1"
    local pokemon

    # Buscar el Pokémon por nombre o número
    pokemon=$(jq -r --arg input "$input" '
      .pokemons[] | select(.nombre == $input or .numero == ($input | tonumber))' "$json_file")

    if [ -n "$pokemon" ]; then
        # Extraer y mostrar las características del Pokémon
        local numero nombre tipo nivel
        numero=$(echo "$pokemon" | jq -r '.numero')
        nombre=$(echo "$pokemon" | jq -r '.nombre')
        tipo=$(echo "$pokemon" | jq -r '.tipo')
        nivel=$(echo "$pokemon" | jq -r '.nivel')

        echo -e "\n${verde}=== Pokémon encontrado ===${reset}"
        echo "Número: $numero"
        echo "Nombre: $nombre"
        echo "Tipo: $tipo"
        echo "Nivel: $nivel"
    else
        echo -e "\n${rojo}Pokémon no encontrado.${reset}"
    fi
}

# --- 4) Interacción con el usuario ---
while true; do
    echo -e "\n${amarillo}Introduce el nombre o número del Pokémon (o 'salir' para terminar):${reset}"
    read -r input

    if [ "$input" == "salir" ]; then
        echo -e "${verde}¡Hasta luego!${reset}"
        break
    fi

    buscar_pokemon "$input"
done
```

Ahora iniciamos nuestro "pokedex.sh" para ver que funcione todo correctamente:

![[Pasted image 20251114182243.png]]

Con esta comprobación ya finalizamos la tarea :).