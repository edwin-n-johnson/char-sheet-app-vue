<script>
import ConceptComp from './components/ConceptComp.vue'
import RaceComp from './components/RaceComp.vue'
import HindrancesComp from './components/HindrancesComp.vue'
import TraitsComp from './components/TraitsComp.vue'
//import EdgesComp from './EdgesComp.vue'
//import GearComp from './GearComp.vue'
import AttributesDisp from './components/AttributesDisp.vue'

export default {
  data() {
    return {
      CHARACTER: {
        "name": "Obi-wan Kenobi",
        "player": "Ed",
        "concept": "Powerful jedi master",
        "species": "ewok",
        "hindrances": [
          {
            "name": "Loyal",
            "description": "The hero is loyal to his friends and allies",
            "type": "minor"
          },
          {
            "name": "Obligation",
            "description": "The character has a weekly obligation of 20 (Minor) to 40 (Major) hours",
            "type": "minor"
          }
        ],
        "agility": "d10",
        "smarts": "d4",
        "spirit": "d6",
        "strength": "d4",
        "vigor": "d6",
        "skills": [
          {
            "skill": {
                "name": "Common Knowledge",
                "attribute": "Smarts",
                "core": true
            },
            "die": "d6"
          },
          {
            "skill": {
                "name": "Athletics",
                "attribute": "Agility",
                "core": true
            },
            "die": "d4"
          },
          {
            "skill": {
                "name": "Notice",
                "attribute": "Smarts",
                "core": true
            },
            "die": "d6"
          },
          {
            "skill": {
                "name": "Persuasion",
                "attribute": "Spirit",
                "core": true
            },
            "die": "d8"
          },
          {
            "skill": {
                "name": "Stealth",
                "attribute": "Agility",
                "core": true
            },
            "die": "d6"
          }
        ]
    },

      HINDRANCES_TEST: [
      {
        "id": 251,
        "name": "Arrogant",
        "description": "Likes to dominate his opponent, challenge the most powerful foe in combat",
        "type": "minor"
      },
      {
        "id": 255,
        "name": "Big Mouth",
        "description": "Unable to keep secrets and constantly gives away private information",
        "type": "minor"
      },
      {
        "id": 256,
        "name": "Blind",
        "description": "-6 to all tasks that require vision (but choice of a free Edge to offset)",
        "type": "minor"
      },
    ] }
  },
  
  components: {
    ConceptComp,
    RaceComp,
    HindrancesComp,
    TraitsComp,
    //EdgesComp,
    //GearComp,
    AttributesDisp,
  },
  
  methods: {
  },

  computed: {
  }
}
</script>

<template>
  <div class="grid grid-cols-3">
      <div><AttributesDisp :character="CHARACTER" /></div>
  </div>

  <div v-if="false">

    <div class="flex flex-col">
      <div class="navbar bg-base-100 place-items-center">
        <a class="btn btn-ghost normal-case text-xl">Concept</a>
        <a class="btn btn-ghost normal-case text-xl">Race</a>
        <a class="btn btn-ghost normal-case text-xl">Hindrances</a>
        <a class="btn btn-ghost normal-case text-xl">Traits</a>
        <a class="btn btn-ghost normal-case text-xl">Edges</a>
      </div>

      <div class="divider"></div>

      <div class="bg-base-100 place-items-center">
        <ConceptComp />
        <RaceComp />
        <HindrancesComp :options="HINDRANCES_TEST"/>
        <TraitsComp />
      </div>
    </div>
  </div>


</template>
