<script>
export default {
  data() {
    return {
    }
  },
  
  props: {
    options: Array
  },

  methods: {
  },

  computed: {
  }
}
</script>

<template>
  <select class="select select-bordered w-full max-w-xs">
    <option disabled selected>- Select a Hindrance -</option>
    <option v-for="option in options" :key="option.id">
      {{ option.name }} ({{ option.type }})
    </option>
  </select>
</template>
