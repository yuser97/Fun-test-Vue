<template>
  <div class="add-quote">
    <h3>Добавить свою цитату</h3>
    <textarea v-model="text" placeholder="Текст цитаты"></textarea>
    <input 
      v-model="author" 
      placeholder="Автор" 
      class="author-input"
    >
    <button @click="handleAddQuote" class="btn add-btn">Добавить</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      text: '',
      author: ''
    }
  },
  methods: {
    handleAddQuote() {
      if (this.text.trim() && this.author.trim()) {
        this.$emit('add-quote', {
          text: this.text,
          author: this.author
        });
        this.text = '';
        this.author = '';
      }
    }
  }
}
</script>