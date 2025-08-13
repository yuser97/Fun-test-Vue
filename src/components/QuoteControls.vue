<template>
  <div class="controls">
    <button @click="$emit('new-quote')" class="btn new-quote">
      Новая цитата
    </button>
    <button 
      @click="$emit('toggle-favorite')" 
      class="btn favorite"
      :class="{ active: isFavorite }"
    >
      {{ isFavorite ? '★ В избранном' : '☆ Добавить в избранное' }}
    </button>
  </div>
</template>

<script>
export default {
  props: {
    isFavorite: Boolean
  }
}
</script>