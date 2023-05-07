<script>
export default {
  data() {
    return {
    }
  },
  
  props: {
    name: String,
    value: String,
  },

  methods: {
  },

  computed: {
  },
}
</script>

<template>
  <div class="grid grid-col">{{ name }}</div>
  <div class="grid grid-col">{{ value }}</div>
</template>
