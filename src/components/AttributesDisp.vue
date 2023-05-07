<script>
import AttributeDisp from './AttributeDisp.vue'

export default {
  data() {
    return {
    }
  },
  
  props: {
    character: Object,
  },

  methods: {
  },

  computed: {
  },

  components: {
    AttributeDisp,
  }
}
</script>

<template>
  <div class="grid grid-row"><AttributeDisp :name="Agility" :value="character.agility" /></div>
  <div class="grid grid-row"><AttributeDisp :name="Smarts" :value="character.smarts" /></div>
  <div class="grid grid-row"><AttributeDisp :name="Spirit" :value="character.spirit" /></div>
  <div class="grid grid-row"><AttributeDisp :name="Strength" :value="character.strength" /></div>
  <div class="grid grid-row"><AttributeDisp :name="Vigor" :value="character.vigor" /></div>
</template>
