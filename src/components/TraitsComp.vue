<script>
import AgilityTraitComp from './AgilityTraitComp.vue'
import SmartsTraitComp from './SmartsTraitComp.vue'
import SpiritTraitComp from './SpiritTraitComp.vue'
import StrengthTraitComp from './StrengthTraitComp.vue'
import VigorTraitComp from './VigorTraitComp.vue'

export default {
  components: {
    AgilityTraitComp, 
    SmartsTraitComp,
    SpiritTraitComp,
    StrengthTraitComp,
    VigorTraitComp,
  },

  data() {
    return {
      points: 0
    }
  },
  
  methods: {

  },

  computed: {
  }
}
</script>

<template>

  <div class="grid grid-cols-2 gap-2">
    <div class="flex justify-center border-2" @agility="agility"><AgilityTraitComp /></div>
    <div class="flex justify-center border-2"><SmartsTraitComp /></div>
    <div class="flex justify-center border-2"><SpiritTraitComp /></div>
    <div class="flex justify-center border-2"><StrengthTraitComp /></div>
    <div class="flex justify-center border-2"><VigorTraitComp /></div>
  </div>
</template>
