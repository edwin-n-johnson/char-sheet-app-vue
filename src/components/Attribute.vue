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
  <div class="grid grid-cols-2 gap-4">
    <div>{{ name }}</div>
    <div>{{ value }}</div>
  </div>
</template>
