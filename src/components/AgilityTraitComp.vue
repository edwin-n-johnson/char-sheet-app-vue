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
        { name: "Athletics", value:1, min: 1 },
        { name: "Boating", value:0, min: 0 },
        { name: "Driving", value:0, min: 0 },
        { name: "Fighting", value:0, min: 0 },
        { name: "Piloting", value:0, min: 0 },
        { name: "Riding", value:0, min: 0 },
        { name: "Shooting", value:0, min: 0 },
        { name: "Stealth", value:1, min: 1 },
        { name: "Thievery", value:0, min: 0 },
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
    <p class="text-lg font-semibold">Agility</p>
    <br/>

    <div>
        <DiceDropComp />
    </div>
    
    <div>
      <SkillChooser @modify="(msg) => modify(msg)" v-for="trait in traits" :name="trait.name" :value="this.dice[trait.value]"/>
    </div>
  </div>
</template>
