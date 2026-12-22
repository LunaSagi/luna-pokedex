<script setup>
import Pokedex from './components/Pokedex.vue';
import { ref, useTemplateRef } from 'vue';

const pokemonSpeciesData = ref({});
const pokemonData = ref({
  name: null,
  sprites: {
    front_default: null
  }
});
const pokemonMoves = ref([]);
const games = ref([]);
const pokedexGames = ref([])
const pokemonName = ref();

const pokedexRef = useTemplateRef('pokedex');

const pokemonSpeciesDataResponse = ref();
const pokemonDataResponse = ref();

async function getPokemon() {
    pokemonSpeciesDataResponse.value = 'loading';
    pokemonDataResponse.value = 'loading';
    //We reset the name in pokemonData to default because we check if the name is null as part of the pokemon lookup process. This ensures it works as intended
    pokemonData.value.name = null;
    let lookUpName = pokemonName.value.split(/\s|\W/g).filter((x) => x != '').join('-');
    console.log(pokemonName.value.split(/\s|\W/g));
    console.log(lookUpName);
    pokemonSpeciesDataResponse.value = await fetch(`https://pokeapi.co/api/v2/pokemon-species/${lookUpName}`);
    pokemonDataResponse.value = await fetch(`https://pokeapi.co/api/v2/pokemon/${lookUpName}`);
    if (pokemonSpeciesDataResponse.value.status == 404 || pokemonSpeciesDataResponse.status == 400) {
      if (pokemonDataResponse.value.status == 404 || pokemonDataResponse.value.status == 400) {
        pokemonData.value = {
          name: "Pokemon not found",
          sprites: {
            front_default: 'not found'
          }
        }
        pokemonSpeciesData.value = {
          name: "Pokemon not found"
        }
        return; //We return here to break out of the function since we don't want the rest to run if the Pokemon is not found
      }
      else {
        pokemonData.value = await pokemonDataResponse.value.json();
        pokemonSpeciesDataResponse.value = await fetch(pokemonData.value.species.url);
      }
    }
    pokemonSpeciesData.value = await pokemonSpeciesDataResponse.value.json();
    let pokemonDataVariety = pokemonSpeciesData.value.varieties.filter((variety) => {
      return variety.is_default;
    });
    console.log(pokemonDataVariety);
    let pokemonDataURL = pokemonDataVariety[0].pokemon.url;
    pokemonDataResponse.value = await fetch(pokemonDataURL);
    console.log(pokemonDataResponse.value);
    if (pokemonData.value.name === null) {
      pokemonData.value = await pokemonDataResponse.value.json();
    }
    console.log(pokemonData.value);
    console.log(pokemonSpeciesData.value);
    pokemonMoves.value = pokemonData.value.moves;
    games.value = getGames();
    pokedexGames.value = getPokedexEntryGames();
    console.log(pokedexGames.value);
    pokedexRef.value.resetMoves();
    console.log(pokemonSpeciesData.value);
}

function getGames() {
  let gameList = [];
    for (let i = 0; i < pokemonMoves.value.length; i++) {
        for (let j = 0; j < pokemonMoves.value[i].version_group_details.length; j++) {
            if (!gameList.includes(pokemonMoves.value[i].version_group_details[j].version_group.name)) {
                gameList.push(pokemonMoves.value[i].version_group_details[j].version_group.name);
            }
        }
    }
    return gameList;
}

function getPokedexEntryGames() {
  let gamesList = [];
  //We need all the games to ensure we can display the correct pokedex entry - they are not the same in game pairs (e.g. ruby/sapphire)
  //pokedexEntryGames looks through all entries, adding games which have not yet been added and are also in English (to prevent duplicates)
  gamesList = pokemonSpeciesData.value.flavor_text_entries.filter((entry) => {
      if (!gamesList.includes(entry.version.name) && entry.language.name == 'en') return true;
  });
  //Using map() to get just the game as a string - not the whole Pokedex entry object
  gamesList = gamesList.map((entry) => entry.version.name);
  return gamesList;
}
</script>

<template>
  <Pokedex ref="pokedex" :pokemonData="pokemonData" :pokemonSpeciesData="pokemonSpeciesData" :moves="pokemonMoves" :gameList="games" :pokedexEntryGames="pokedexGames" :firstGame="pokedexGames[0]" :pokemonDataResponse="pokemonDataResponse" :pokemonSpeciesDataResponse="pokemonSpeciesDataResponse"></Pokedex>
  <form id="searchbox" @submit.prevent="getPokemon">
    <label for="pokemon-name">Pokemon Name/Pokedex Number</label>
    <input v-model="pokemonName" id="pokemon-name" type="text"/>
    <input type="submit" value="Search">
  </form>
</template>

<style scoped>
#searchbox {
  font-size: 1.5em;
  margin-top: 2em;
  display: flex;
  flex-direction: row;
}

label {
  color: azure;
}

input[type="submit"] {
  background-color: rgb(47, 50, 53);
  color: azure;
  border-radius: 4px;
}

#pokemon-name {
  background-color: rgb(47, 50, 53);
  color: azure;
}
</style>
