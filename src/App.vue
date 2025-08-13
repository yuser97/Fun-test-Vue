<template>
  <div class="app">
    <header>
      <h1>Генератор мудрых цитат</h1>
      <p>Нажмите кнопку, когда вам нужна доза правды о нашей профессии</p>
    </header>

    <main>
      <QuoteDisplay :quote="currentQuote" />
      
      <QuoteControls 
        @new-quote="getRandomQuote"
        @toggle-favorite="toggleFavorite"
        :is-favorite="isFavorite"
      />
      
      <AddQuoteForm @add-quote="addCustomQuote" />
      
      <FavoritesList 
        :favorites="favorites" 
        @remove-favorite="removeFavorite"
      />
    </main>
  </div>
</template>

<script>
import { defaultQuotes, saveToLocalStorage, loadFromLocalStorage } from './components/quotes'
import QuoteDisplay from './components/QuoteDisplay.vue'
import QuoteControls from './components/QuoteControls.vue'
import AddQuoteForm from './components/AddQuoteForm.vue'
import FavoritesList from './components/FavoritesList.vue'

export default {
  components: {
    QuoteDisplay,
    QuoteControls,
    AddQuoteForm,
    FavoritesList
  },
  data() {
    return {
      quotes: [...defaultQuotes],
      currentQuote: { text: "", author: "" },
      favorites: []
    }
  },
  computed: {
    isFavorite() {
      return this.favorites.some(fav => 
        fav.text === this.currentQuote.text && 
        fav.author === this.currentQuote.author
      );
    }
  },
  methods: {
    getRandomQuote() {
      const randomIndex = Math.floor(Math.random() * this.quotes.length);
      this.currentQuote = { ...this.quotes[randomIndex] };
    },
    toggleFavorite() {
      if (this.isFavorite) {
        this.favorites = this.favorites.filter(fav => 
          !(fav.text === this.currentQuote.text && 
          fav.author === this.currentQuote.author)
        );
      } else {
        this.favorites.push({ ...this.currentQuote });
      }
      saveToLocalStorage('favorites', this.favorites);
    },
    addCustomQuote(quote) {
      this.quotes.push(quote);
      saveToLocalStorage('quotes', this.quotes);
      alert("Цитата добавлена!");
    },
    removeFavorite(index) {
      this.favorites.splice(index, 1);
      saveToLocalStorage('favorites', this.favorites);
    },
    loadData() {
      const savedQuotes = loadFromLocalStorage('quotes');
      if (savedQuotes) this.quotes = savedQuotes;

      const savedFavorites = loadFromLocalStorage('favorites');
      if (savedFavorites) this.favorites = savedFavorites;

      if (this.quotes.length > 0) this.getRandomQuote();
    }
  },
  mounted() {
    this.loadData();
  }
}
</script>