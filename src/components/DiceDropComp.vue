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
  },

  computed: {
  }
}
</script>

<template>
  <select>
    <option class="select select-bordered" v-for="die in dice">{{ die.name }}</option>
  </select>
</template>
