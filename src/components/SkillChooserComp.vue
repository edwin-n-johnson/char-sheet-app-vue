<script>
export default {
  emits: [
    'modify'
  ],

  data() {
    return {
    }
  },
  
  props: {
    name: String,
    value: String
  },

  methods: {
    add() {
      this.$emit('modify', {name: this.name, mod: +1});
    },
    subtract() {
      this.$emit('modify', {name: this.name, mod: -1});
    }
  },

  computed: {
  }
}
</script>

<template>
  <div>
    {{ name }} - {{ value }}
    <button class="btn btn-xs" @click="subtract">-</button>
    <button class="btn btn-xs" @click="add">+</button>
  </div>
</template>
