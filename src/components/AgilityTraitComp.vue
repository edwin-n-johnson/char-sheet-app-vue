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
      attribute: { value: 1, min: 1 },   // Agility value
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
          let minimum = this.traits[i].min;
          let maximum = this.dice.length - 1;
          let new_value = this.traits[i].value + msg.mod;
          new_value = Math.max(minimum, Math.min(maximum, new_value));
          
          this.traits[i].value = new_value;
          let points_used = this.traits.reduce((accum, cur) => accum + cur.value, 0);
          points_used -= this.traits.reduce((accum, cur) => accum + cur.min, 0);
          points_used += this.attribute.value - this.attribute.min;
          console.log("Points used: " + points_used);
          this.$emit('points_used', points_used);
        }
      }
      console.log(this.traits);
    },
    selected(msg) {
      console.log(msg);
    }
  },
}
</script>

<template>
  <div class="grid grid-cols-1">
    <p class="text-lg font-semibold">Agility</p>
    <br/>

    <div>
        <DiceDropComp @modify="(msg) => selected(msg)"/>
    </div>
    
    <div>
      <SkillChooser @modify="(msg) => modify(msg)" 
        v-for="trait in traits" :name="trait.name" :value="this.dice[trait.value]"/>
    </div>
  </div>
</template>
