<template>
  <div class="quote-container">
    <blockquote class="quote">
      "{{ quote.text }}"
    </blockquote>
    <p class="author">— {{ quote.author }}</p>
  </div>
</template>

<script>
export default {
  props: {
    quote: {
      type: Object,
      required: true
    }
  }
}
</script>