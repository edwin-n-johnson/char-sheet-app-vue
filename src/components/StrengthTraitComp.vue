<script>
import DiceDropComp from './DiceDropComp.vue'

export default {
  components: {
    DiceDropComp,
  },

  data() {
    return {
    }
  },
  
  methods: {
  },

  computed: {
  }
}
</script>

<template>
  <div class="grid grid-cols-1">
    <p class="text-lg font-semibold">Strength</p>
    <br/>
    
    <div>
        <DiceDropComp />
    </div>
    
    <div>
      No skills
    </div>
  </div>
</template>
