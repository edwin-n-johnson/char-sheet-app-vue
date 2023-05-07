<script>
import Attribute from './Attribute.vue'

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
    Attribute,
  }
}
</script>

<template>
  <div class="grid grid-row"><Attribute :name="Agility" :value="character.agility" /></div>
  <div class="grid grid-row"><Attribute :name="Smarts" :value="character.smarts" /></div>
  <div class="grid grid-row"><Attribute :name="Spirit" :value="character.spirit" /></div>
  <div class="grid grid-row"><Attribute :name="Strength" :value="character.strength" /></div>
  <div class="grid grid-row"><Attribute :name="Vigor" :value="character.vigor" /></div>
</template>
