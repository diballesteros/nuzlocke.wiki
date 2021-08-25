The Tracker is the main view of the app, composed of three different components:

* Badges - Contains the levelcaps and badge selectors for the base games
* Options - Encounter list CRUD options
* Encounters - List of pokemon encounters

# Badges
Maintains link to Zustand store for selected badge per game. Also contains an inner button that links to the gym/elite 4 details. The entire constant of these details can be found in constants/details.ts

# Options

When in small screens its replaced by the `FAB` component. Contains the search bar, share button, add encounter button and reset encounters button

#  Encounters

The meat of the app. contains the full list of encounters of the app. the list shown depends on the selected game. Every encounter is an object that contains the following:

```bash
{
  details?: PokemonDetail;
  filter?: string[];
  id: number;
  location: string;
  nickname?: string;
  pokemon: number;
  status: TStatus;
};
```
* details of the pokemon encounter
* filter refers to the pokemon that can be found in that encounter (by ID)
* location - name of the encounter location
* nickname - pokemon nickname
* pokemon - pokemon ID that links to a pokemon in pokemon.ts
* status - pokemon status that links to a status in status.ts

