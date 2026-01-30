<script>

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
  }
}
</script>

<template>
  <div class="grid grid-row">
    <div class="grid grid-cols-2 gap-4">
      <div>Name</div><div>{{ character.name }}</div>
    </div>
    <div class="grid grid-cols-2 gap-4">
      <div>Player</div><div>{{ character.player }}</div>
    </div>
    <div class="grid grid-cols-2 gap-4">
      <div>Species</div><div>{{ character.species }}</div>
    </div>
    <div class="grid grid-cols-2 gap-4">
      <div>Concept</div><div>{{ character.concept }}</div>
    </div>
  </div>
</template>
