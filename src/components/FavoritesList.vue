<template>
  <div class="favorites" v-if="favorites.length > 0">
    <h3>Избранные цитаты ({{ favorites.length }})</h3>
    <ul>
      <li v-for="(quote, index) in favorites" :key="index" class="favorite-item">
        <p>"{{ quote.text }}"</p>
        <p>— {{ quote.author }}</p>
        <button @click="$emit('remove-favorite', index)" class="btn remove-btn">
          Удалить
        </button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  props: {
    favorites: {
      type: Array,
      required: true
    }
  }
}
</script>