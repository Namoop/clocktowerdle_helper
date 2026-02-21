<script lang="ts">
    import {Characters} from "$lib";
    import type {Character} from "$lib";

    const script = ["Trouble Brewing", "Sects and Violets", "Blood Moon Rising", "Experimental"]
    const type = ["Townsfolk", "Outsider", "Minion", "Demon", "Traveller"]
    const wake = ["No", "Sometimes", "Once", "Always", "Always*", "?"]
    const select = ["No", "Optional", "Required", "?"]
    const info = ["No", "Yes", "?"]
    const ability = [
        "Prevents Death",
        "On Death",
        "Execution",
        "Causes Death",
        "Drunk/Poison",
        "Learns Character",
        "Selects Character",
        "Specific Character",
        "Yes/No",
        "Learns Number",
        "Public",
        "Nomination/Voting",
        "Once/First Time",
        "Setup",
        "Madness",
        "Alignment",
        "Outsiders",
        "Townsfolk",
        "Minions",
        "Demon",
        "Win/Loss",
        "Changes Character",
        "Can Revive",
        "Positioning",
        "Storyteller",
        "?"
    ]

    const filters = $state({
        script: [false, false, false, false],
        type: [false, false, false, false, false],
        wake: [false, false, false, false, false, false],
        select: [false, false, false, false],
        info: [false, false, false],
        ability: [],
    });

    function filterCharacters(characters: Character[], filter: typeof filters) {
        return characters.filter(character => {
            if (filter.script.some((val) => val && !filter.script[character.originalScript])) {
                return false;
            }
            if (filter.type.some((val) => val && !filter.type[character.characterType])) {
                return false;
            }
            if (filter.wake.some((val) => val && !filter.wake[character.wakesInNight])) {
                return false;
            }
            if (filter.select.some((val) => val && !filter.select[character.selectsPlayer])) {
                return false;
            }
            if (filter.info.some((val) => val && !filter.info[character.learnsInfo])) {
                return false;
            }
            // Additional filter checks can be added here
            return true;
        });
    }

</script>

<table class="text-center">
    <thead>
    <tr>
        <th>Name</th>
        <th class="">
            <div>
                <p>Original Script</p>
                {#snippet script_filter(n: number, color: string)}
                    <label oncontextmenu={(e)=>{e.preventDefault(); filters.script.forEach((v, i)=> n === i ? 0 : filters.script[i] = !filters.script[n])}}>
                        <input class="peer" type="checkbox" hidden bind:checked={filters.script[n]}/>
                        <span class="font-normal {color} not-peer-checked:brightness-200 peer-checked:font-semibold peer-checked:text-white rounded-xl px-2 py-1">{["TB", "SV", "BMR", "EX"][n]}</span>
                    </label>
                {/snippet}
                {#each [0, 1, 2, 3] as n (n)}
                    {@render script_filter(n, ['bg-red-500', 'bg-purple-500', 'bg-orange-500', 'bg-blue-500'][n])}
                {/each}
            </div>
        </th>
        <th>
            <div>
                <p>Character Type</p>
                {#snippet type_filter(n: number, color: string)}
                    <label oncontextmenu={(e)=>{e.preventDefault(); filters.type.forEach((v, i)=> n === i ? 0 :  filters.type[i] = !filters.type[n])}}>
                        <input class="peer" type="checkbox" hidden bind:checked={filters.type[n]}/>
                        <span class="font-normal {color} not-peer-checked:brightness-200 peer-checked:font-semibold peer-checked:text-white rounded-xl px-2 py-1">{["To", "O", "M", "D", "Tr"][n]}</span>
                    </label>
                {/snippet}
                {#each [0, 1, 2, 3, 4] as n (n)}
                    {@render type_filter(n, ['bg-green-700', 'bg-lime-600', 'bg-rose-500', 'bg-red-500', 'bg-gray-500'][n])}
                {/each}
            </div>
        </th>
        <th>
            <div>
                <p>Wake in Night</p>
                {#snippet wake_filter(n: number, color: string)}
                    <label oncontextmenu={(e)=>{e.preventDefault(); filters.wake.forEach((v, i)=> n === i ? 0 : filters.wake[i] = !filters.wake[n])}}>
                        <input class="peer" type="checkbox" hidden bind:checked={filters.wake[n]}/>
                        <span class="font-normal {color} not-peer-checked:brightness-200 peer-checked:font-semibold peer-checked:text-white rounded-xl px-2 py-1">{["No", "S", "1", "A", "A*", "?"][n]}</span>
                    </label>
                {/snippet}
                {#each [0, 1, 2, 3, 4, 5] as n (n)}
                    {@render wake_filter(n, ['bg-gray-500', 'bg-rose-500', 'bg-blue-500', 'bg-yellow-500', 'bg-amber-500', 'bg-gray-500'][n])}
                {/each}
            </div>
        </th>
        <th>
            <div>
                <p>Selects Player</p>
                {#snippet select_filter(n: number, color: string)}
                    <label oncontextmenu={(e)=>{e.preventDefault(); filters.select.forEach((v, i)=> n === i ? 0 : filters.select[i] = !filters.select[n])}}>
                        <input class="peer" type="checkbox" hidden bind:checked={filters.select[n]}/>
                        <span class="font-normal {color} not-peer-checked:brightness-200 peer-checked:font-semibold peer-checked:text-white rounded-xl px-2 py-1">{["No", "Opt", "Req", "?"][n]}</span>
                    </label>
                {/snippet}
                {#each [0, 1, 2, 3] as n (n)}
                    {@render select_filter(n, ['bg-gray-500', 'bg-blue-500', 'bg-yellow-500', 'bg-gray-500'][n])}
                {/each}
            </div>
        <th>
            <div>
                <p>Learns Info</p>
                {#snippet info_filter(n: number, color: string)}
                    <label oncontextmenu={(e)=>{e.preventDefault(); filters.info.forEach((v, i)=> n === i ? 0 : filters.info[i] = !filters.info[n])}}>
                        <input class="peer" type="checkbox" hidden bind:checked={filters.info[n]}/>
                        <span class="font-normal {color} not-peer-checked:brightness-200 peer-checked:font-semibold peer-checked:text-white rounded-xl px-2 py-1">{["No", "Yes", "?"][n]}</span>
                    </label>
                {/snippet}
                {#each [0, 1, 2] as n (n)}
                    {@render info_filter(n, ['bg-gray-500', 'bg-green-500', 'bg-gray-500'][n])}
                {/each}
            </div>
        </th>
        <th>Abilities</th>
    </tr>
    </thead>
    <tbody>
    {#each filterCharacters(Characters.characters, filters) as character}
        <tr>
            <td><a class="text-blue-800 hover:text-blue-900 visited:text-purple-800 underline"
                   href="https://wiki.bloodontheclocktower.com/{character.name.replace(' ', '_')}"
                   target="_blank">{character.name}</a></td>
            <td>{script[character.originalScript]}</td>
            <td>{type[character.characterType]}</td>
            <td>{wake[character.wakesInNight]}</td>
            <td>{select[character.selectsPlayer]}</td>
            <td>{info[character.learnsInfo]}</td>
            <td>{character.ability.map(n => ability[n])}</td>
        </tr>
    {/each}
    </tbody>
</table>
