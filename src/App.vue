<script>
import AttributesGroup from './components/AttributesGroup.vue'
import Profile from './components/Profile.vue'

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
    AttributesGroup,
    Profile,
  },
  
  methods: {
  },

  computed: {
  }
}
</script>

<template>
  <div class="grid grid-flow-row auto-rows-max gap-4">
    <div class="grid grid-cols-3 gap-4">
        <div><AttributesGroup :character="CHARACTER" /></div>
        <div><Profile :character="CHARACTER" /></div>
        <div>Put image here</div>
    </div>
    <div class="grid grid-cols-3 gap-4">
        <div>Skills go here</div>
        <div>Computed values go here</div>
        <div>Put image here</div>
    </div>
  </div>

</template>
