<script>
let id=0;

export default {  
  data() {
    return {
      dice: [ 
        { id: id++, name:"d4" },
        { id: id++, name:"d6" },
        { id: id++, name:"d8" },
        { id: id++, name:"d10" },
        { id: id++, name:"d12" },
      ]
    }
  },
  
  methods: {
    changed(sel) {
        this.$emit('modify', sel);
    }
  },

  computed: {
  }
}
</script>

<template>
  <select v-model="selected" @select="changed">
    <option class="select select-bordered" v-for="die in dice">{{ die.name }}</option>
  </select>
</template>
