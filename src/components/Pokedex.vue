<script setup>
import { nextTick, ref, watch } from 'vue';
const props = defineProps(['pokemonData', 'pokemonSpeciesData', 'moves', 'gameList', 'pokedexEntryGames', 'firstGame', 'pokemonDataResponse', 'pokemonSpeciesDataResponse']);

const modes = ref("dexMode");
const pokemonMoves = ref([]);
const lookUpGame = ref(props.firstGame);

//Can only select default value if we know the value is going to be available in the drop down list
const selectedGame = ref(props.firstGame);
const moveFilter = ref(['level-up']);
const showAbilityModal = ref(false);
const showMoveModal = ref(false);

const pokedexEntry = ref('');
const moveData = ref();
const abilityData = ref();
//Move's flavor text is a separate variable because need to get flavor text from the game we are getting the move list for.
const moveFlavorText = ref('');
const abilityDescription = ref('');

const arrowRegex = /\f/g;
const dashRegex = /-/g;

defineExpose({filterMoves, resetMoves});

function formatName(pokemonName) {
    return `${pokemonName[0].toUpperCase()}${pokemonName.slice(1)}`
}

function applyRegex(text, regex, replaceText) {
    return text.replace(regex, replaceText);
}

function capitalizeWords(text) {
    let splitText = text.split(' ');
    for (let i = 0; i < splitText.length; i++) {
        let formattedText = splitText[i][0].toUpperCase() + splitText[i].slice(1);
        splitText[i] = formattedText;
    }
    return splitText.join(' ');
}

function getPokedexEntry() {
    pokedexEntry.value = '';
    if (lookUpGame.value == undefined) {
        for (let i = 0; i < props.pokemonSpeciesData.flavor_text_entries.length; i++) {
        if (props.pokemonSpeciesData.flavor_text_entries[i].language.name == 'en') {
            pokedexEntry.value = props.pokemonSpeciesData.flavor_text_entries[i].flavor_text;
            break;
            }
        }
    }
    else {
        for (let i = 0; i < props.pokemonSpeciesData.flavor_text_entries.length; i++) {
        if (props.pokemonSpeciesData.flavor_text_entries[i].language.name == 'en' && props.pokemonSpeciesData.flavor_text_entries[i].version.name == lookUpGame.value) {
            pokedexEntry.value = props.pokemonSpeciesData.flavor_text_entries[i].flavor_text;
            break;
            }
        }
        //If by any chance, the Pokedex entry variable is still blank, grab the first Pokedex entry
        if (pokedexEntry.value == '') {
            for (let i = 0; i < props.pokemonSpeciesData.flavor_text_entries.length; i++) {
            if (props.pokemonSpeciesData.flavor_text_entries[i].language.name == 'en') {
                pokedexEntry.value = props.pokemonSpeciesData.flavor_text_entries[i].flavor_text;
                break;
                }
            }
        }
    }
    return pokedexEntry.value;
}

async function displayAbilityModal(abilityURL) {
    showAbilityModal.value = true;
    abilityDescription.value = '';
    try {
        let abilityDataResponse = await fetch(abilityURL);
        if (abilityDataResponse.status == 404 || abilityDataResponse.status == 400) {
            abilityData.value = {
                name: "Move not found"
            }
        }
        else {
            abilityData.value = await abilityDataResponse.json();
            console.log(abilityData.value);
            let filteredAbilityDescription = abilityData.value.effect_entries.filter((abilityDescription) => {
                return(abilityDescription.language.name == 'en');
            });
            console.log(filteredAbilityDescription);
            abilityDescription.value = filteredAbilityDescription[0].effect;
        }
    }
    catch (e) {
        console.error(`Failed to fetch data: ${e}`);
    }
}

function resetMoves() {
    pokemonMoves.value = [];
}

function filterMoves() {
    let filteredMoves = [];
    console.log(props.gameList);
    console.log(props.moves);
    for (let i = 0; i < props.moves.length; i++) {
        for (let j = 0; j < props.moves[i].version_group_details.length; j++) {
            if (props.moves[i].version_group_details[j].version_group.name == selectedGame.value) {
                filteredMoves.push({
                    move: props.moves[i].move,
                    version_group_details: props.moves[i].version_group_details[j]
                });
            }
        }
    }
    filteredMoves = filteredMoves.filter(filterByMoveMethod);
    pokemonMoves.value = filteredMoves;
    console.log(pokemonMoves.value);
    console.log("Filtered");
    sortMoves();
}

function filterByMoveMethod(moveToFilter) {
    if (moveFilter.value.includes(moveToFilter.version_group_details.move_learn_method.name)) return true;
    else return false;
}

function sortMoves() {
    for (let i = 0; i < pokemonMoves.value.length; i++) {
        for (let j = 0; j < pokemonMoves.value.length-i-1; j++) {
            if (pokemonMoves.value[j].version_group_details.level_learned_at > pokemonMoves.value[j+1].version_group_details.level_learned_at) {
                let temp = pokemonMoves.value[j];
                pokemonMoves.value[j] = pokemonMoves.value[j+1];
                pokemonMoves.value[j+1] = temp;
            }
        }
    }
    pokemonMoves.value.sort((a, b) => a.version_group_details.move_learn_method.name.localeCompare(b.version_group_details.move_learn_method.name));
    console.log(pokemonMoves.value);
}

function toggleModes() {
    if (modes.value == "dexMode") {
        modes.value = "moveListMode";
    }
    else if (modes.value == "moveListMode") modes.value = "dexMode";
}

async function displayMoveModal(moveURL) {
    moveData.value = null;
    moveFlavorText.value = '';
    showMoveModal.value = true;
    try {
        let moveDataResponse = await fetch(moveURL);
        if (moveDataResponse.status == 404 || moveDataResponse.status == 400) {
            moveData.value = {
                name: "Move not found"
            }
        }
        else {
            moveData.value = await moveDataResponse.json();
            console.log(moveData.value);
            let filteredMoveFlavorText = moveData.value.flavor_text_entries.filter((flavorText) => {
                return(flavorText.language.name == 'en' && flavorText.version_group.name == selectedGame.value);
            });
            console.log(filteredMoveFlavorText);
            moveFlavorText.value = filteredMoveFlavorText[0].flavor_text;
        }
    }
    catch (e) {
        console.error(`Failed to fetch data: ${e}`);
    }
}


</script>

<template>
    <div id="pokedex-body">
        <div id="pokedex-circle">
            <div id="pokeball">
                <div id="pokeball-inner">
                    <div id="pokeball-line"></div>
                </div>
            </div>
        </div>
        <div id="pokedex-screen">
            <div v-if="modes == 'dexMode' && pokemonData.name != 'Pokemon not found' && pokemonData.name != null" id="dex-mode">
                <img id="pokemon-sprite" v-if="pokemonData.sprites.front_default != null" :src="pokemonData.sprites.front_default">
                <div id="pokedex-entry">
                    <p id="pokemon-name">{{ capitalizeWords(formatName(applyRegex(pokemonData.name, dashRegex, " "))) }}</p>
                    <select v-model="lookUpGame">
                        <option disabled value="">Please select one</option>
                        <option v-for="(game, index) in props.pokedexEntryGames" :value="game" :selected="index===0">{{ capitalizeWords(applyRegex(game, dashRegex, " ")) }}</option>
                    </select>
                        <p class="bold" v-if="pokemonData.types.length === 1">Pokemon type: <span>{{ formatName(pokemonData.types[0].type.name) }}</span></p>
                        <p class="bold" v-else-if="pokemonData.types.length === 2">Pokemon type: <span>{{ formatName(pokemonData.types[0].type.name) }} / {{ formatName(pokemonData.types[1].type.name) }} </span></p>
                    <p id="pokemon-abilities" class="bold">Abilities:</p>
                    <ul>
                        <li v-for="ability in pokemonData.abilities"><a @click="displayAbilityModal(ability.ability.url)" class="ability-name">{{ capitalizeWords(applyRegex(ability.ability.name, dashRegex, " ")) }}</a> <span v-if="ability.is_hidden">(Hidden)</span></li>
                    </ul>
                    <p id="flavor-text" class="bold">Pokédex entry: <span>{{ applyRegex(getPokedexEntry(), arrowRegex, " ") }}</span></p>
                    <div id="pokemon-stats">
                        <span class="bold stat">HP: <span>{{ pokemonData.stats[0].base_stat }}</span></span>
                        <span class="bold stat">Attack: <span>{{ pokemonData.stats[1].base_stat }}</span></span>
                        <span class="bold stat">Defense: <span>{{ pokemonData.stats[2].base_stat }}</span></span>
                        <span class="bold stat">Sp. Attack: <span>{{ pokemonData.stats[3].base_stat }}</span></span>
                        <span class="bold stat">Sp. Defense: <span>{{ pokemonData.stats[4].base_stat }}</span></span>
                        <span class="bold stat">Speed: <span>{{ pokemonData.stats[5].base_stat }}</span></span>
                    </div>
                </div>
                <div v-if="showAbilityModal" id="modal">
                    <div class="modal-window">
                        <div class="ability-modal">
                            <div class="ability-data-container">
                                <p class="center bold modal-move-name">{{ capitalizeWords(applyRegex(abilityData.name, dashRegex, " ")) }}</p>
                                <p>{{ abilityDescription }}</p>
                            </div>
                            <button id="close-modal-button" @click="showAbilityModal = !showAbilityModal">Close</button>
                        </div>
                    </div>
                </div>
            </div>
            <p v-else-if="pokemonDataResponse == 'loading' || pokemonSpeciesDataResponse == 'loading'">Loading...</p>
            <p v-else-if="pokemonData.name == 'Pokemon not found'">Pokemon not found</p>
            <div v-else-if="modes == 'moveListMode' && pokemonData.name != null" id="move-list-mode">
                <p id="pokemon-name" class="center">{{ capitalizeWords(formatName(applyRegex(pokemonData.name, dashRegex, " "))) }} - Move List</p>
                <form @submit.prevent="filterMoves" id="move-filter-form">
                    <select v-model="selectedGame">
                        <option disabled value="">Please select one</option>
                        <option v-for="(game, index) in gameList" :value="game" :selected="index==0">{{ capitalizeWords(applyRegex(game, dashRegex, " ")) }}</option>
                    </select>
                    <label for="level-up">Level up moves</label>
                    <input v-model="moveFilter" type="checkbox" id="level-up" value="level-up" @click="console.log(moveFilter)">
                    <label for="machine">TM/HM moves</label>
                    <input v-model="moveFilter" type="checkbox" id="machine" value="machine" @click="console.log(moveFilter)">
                    <label for="tutor">Tutor moves</label>
                    <input v-model="moveFilter" type="checkbox" id="tutor" value="tutor" @click="console.log(moveFilter)">
                    <input type="submit" value="Search">
                </form>
                <table id="move-list">
                    <thead>
                        <tr>
                            <th scope="col">Move</th>
                            <th scope="col">Level learned at</th>
                            <th scope="col">Learn method</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr v-for="move in pokemonMoves">
                            <th scope="row"><a @click="displayMoveModal(move.move.url)" id="move-name">{{ capitalizeWords(applyRegex(move.move.name, dashRegex, " ")) }}</a></th>
                            <td class="center">{{ move.version_group_details.level_learned_at }}</td>
                            <td class="center">{{ capitalizeWords(applyRegex(move.version_group_details.move_learn_method.name, dashRegex, " ")) }}</td>
                        </tr>
                    </tbody>
                </table>
                <div v-if="showMoveModal" id="modal">
                    <div class="modal-window">
                        <div class="move-modal">
                            <div class="move-data-container">
                                <p class="center bold modal-move-name">{{ capitalizeWords(applyRegex(moveData.name, dashRegex, " ")) }}</p>
                                <p><span class="bold">Type:</span> {{ capitalizeWords(moveData.type.name) }}</p>
                                <p><span class="bold">Accuracy: </span>
                                    <span v-if="moveData.accuracy != null">{{ moveData.accuracy }}</span>
                                    <span v-else>N/A</span>
                                </p>
                                <p><span class="bold">Power: </span> 
                                    <span v-if="moveData.power != null">{{ moveData.power }}</span>
                                    <span v-else>N/A</span>
                                </p>
                                <p><span class="bold">PP:</span> {{ moveData.pp }}</p>
                                <p><span class="bold">Description:</span> {{ moveFlavorText }}</p>
                            </div>
                            <button id="close-modal-button" @click="showMoveModal = !showMoveModal">Close</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <button @click="toggleModes" :disabled="pokemonData.name == 'Pokemon not found' || pokemonData.name == null">
        <span v-if="modes == 'dexMode'">Move list mode</span>
        <span v-else-if="modes == 'moveListMode'">Pokedex mode</span>
    </button>
</template>

<style scoped>
.center {
    text-align: center;
}

.bold {
    font-weight: bold;
}

#pokedex-body {
    position: static;
    z-index: 2;
    margin-left: 15%;
    width: 80%;
    height: 74.8vh;
    background-color: rgb(247, 57, 57);
    border-radius: 8px;
}

#pokedex-circle {
    position: absolute;
    z-index: 2;
    right: 68%;
    background-color: rgb(247, 57, 57);
    width: 30%;
    height: 74.8%;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-items: center;
    justify-content: space-around;
}

#pokeball {
    z-index: 3;
    width: 75%;
    height: 75%;
    border-radius: 50%;
    background-color: aliceblue;
    border: 0.8em solid rgb(68, 77, 87);
    display: flex;
    align-items: center;
    justify-items: center;
    justify-content: space-around;
}

#pokeball-inner {
    position: relative;
    width: 45%;
    height: 45%;
    background-color: rgb(79, 79, 255);
    border-radius: 50%;
    border: 0.8em solid rgb(68, 77, 87);
}

#pokeball-line {
    position: relative;
    z-index: -1;
    left: 45%;
    bottom: 62%;
    height: 225%;
    width: 10%;
    background-color: rgb(68, 77, 87);
}

#pokedex-screen {
    position: relative;
    z-index: 2;
    top: 10%;
    left: 18%;
    background-color: rgb(47, 50, 53);
    width: 80%;
    height: 80%;
    color: azure;
    display: flex;
    flex-direction: row;
    overflow-y: auto;
}

#dex-mode {
    display: flex;
    flex-direction: row;
}

#move-list-mode {
    width: 100%;
    overflow-y: scroll;
    padding: 0.5em;
}

#pokemon-sprite {
    margin-top: auto;
    margin-bottom: auto;
    width: 30%;
    height: 60%;
    display: inline-block;
}

#pokedex-entry {
    display: flex;
    flex-direction: column;
    width: 100%;
    padding: 1em;
}

#pokemon-name {
    font-weight: bold;
    font-size: 2em;
    text-align: center;
    margin: 0;
}

#pokemon-abilities {
    margin-top: 0;
    margin-bottom: 0;
}

.ability-name {
    font-weight: bold;
    text-decoration: underline;
    color: aqua;
    cursor: pointer;
}

ul {
    margin-top: 0;
    margin-bottom: 0;
}

#pokemon-stats {
    width: 75%;
    height: 20%;
    display: grid;
    grid-template-columns: auto auto;
    /*
    display: flex;
    flex-flow: column;
    flex-wrap: wrap;
    */
}

.stat {
    margin-top: 0;
    margin-bottom: 0;
}

.bold > span {
    font-weight: 400;
}

button {
  background-color: rgb(47, 50, 53);
  border-radius: 4px;
  font-size: 1.1em;
  color: azure;
}

#move-filter-form {
    display: inline-block;
    margin: 0 auto;
}

table {
    border-collapse: collapse;
}

#move-list {
    margin: 0 auto;
}

th, td {
    border: 1px solid azure;
    padding: 0.2em;
}

th[scope="row"] {
    text-decoration: underline;
    color: aqua;
}

th[scope="row"]:hover {
    cursor: pointer;
}

#modal {
  position: fixed;
  z-index: 1;
  left: 0;
  top: 0;
  width: 100vw;
  height: 100vh;
  background-color: rgba(0,0,0,0.5);
}

.ability-modal {
    display: flex;
    flex-flow: column;
    height: 100%;
    align-items: center;
    justify-content: space-between;
    overflow-y: auto;
}

.ability-data-container {
    height: 85%;
    width: 80%;
    color: azure;
    padding: 1em;
    overflow-y: scroll;
}

.modal-window {
  background-color: rgb(47, 50, 53);
  padding: 0.5em;
  margin: 5% auto;
  width: 30%;
  height: 80%;
  color: black;
  border-radius: 8px;
  box-shadow: 0 0 8em black;
}

.move-modal {
    display: flex;
    flex-flow: column;
    height: 100%;
    align-items: center;
    justify-content: space-between;
    overflow-y: auto;
}

#close-modal-button {
    font-size: 1.5em;
}

.move-data-container {
    height: 85%;
    width: 80%;
    color: azure;
    padding: 1em;
}

.modal-move-name {
    font-size: 1.5em;
}
</style>