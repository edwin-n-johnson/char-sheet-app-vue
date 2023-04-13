<script>
import DiceDropComp from './DiceDropComp.vue'
import SkillChooser from './SkillChooserComp.vue'

export default {
  components: {
    DiceDropComp,
    SkillChooser,
  },

  data() {
    return {
      dice: [
        "", "d4", "d6", "d8", "d10", "d12"
      ],
      traits: [
        { name: "Academics", value: 1, min: 1 },
        { name: "Battle", value: 0, min: 0 },
        { name: "Common Knowledge", value: 1, min: 1 },
        { name: "Electronics", value: 0, min: 0 },
        { name: "Gambling", value: 0, min: 0 },
        { name: "Hacking", value: 0, min: 0 },
        { name: "Healing", value: 0, min: 0 },
        { name: "Language (native)", value: 3, min: 3 },
        { name: "Notice", value: 1, min: 1 },	
        { name: "Occult", value: 0, min: 0 },
        { name: "Repair", value: 0, min: 0 },
        { name: "Research", value: 0, min: 0 },
        { name: "Science", value: 0, min: 0 },
        { name: "Survival", value: 0, min: 0 },
        { name: "Taunt", value: 0, min: 0 }, 	
      ] 
    }
  },
  
  methods: {
    modify(msg) {
      for( let i = 0; i < this.traits.length; i++ ) {
        if( msg.name === this.traits[i].name ) {
          console.log(this.traits[i]);
          this.traits[i].value += msg.mod;
          this.traits[i].value = Math.max(this.traits[i].min, Math.min(this.dice.length-1, this.traits[i].value));
        }
      }
      console.log(this.traits);
    }
  },

  computed: {
  }
}
</script>

<template>
  <div class="grid grid-cols-1">
    <p class="text-lg font-semibold">Smarts</p>
    <br/>

    <div>
        <DiceDropComp />
    </div>
    
    <div>
      <SkillChooser @modify="(msg) => modify(msg)" v-for="trait in traits" :name="trait.name" :value="this.dice[trait.value]"/>
    </div>
  </div>
</template>
