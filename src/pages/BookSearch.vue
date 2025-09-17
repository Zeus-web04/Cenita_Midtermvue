<template>
  <div>
    <form @submit.prevent="searchComment">
      <input v-model="commentId" type="number" placeholder="Enter Comment ID">
      <button type="submit">Search</button>
    </form>
    <div v-if="loading">Loading...</div>
    <div v-if="error">Comment not found!</div>
    <div v-if="comment">
      <h2>{{ comment.name }}</h2>
      <p>Email: {{ comment.email }}</p>
      <p>Body: {{ comment.body }}</p>
    </div>
  </div>
</template>
<script>
export default {
  data() {
    return {
      commentId: '',
      comment: null,
      loading: false,
      error: false,
    }
  },
  methods: {
    async searchComment() {
      this.loading = true
      this.error = false
      this.comment = null
      try {
        const response = await fetch(`https://jsonplaceholder.typicode.com/comments/${this.commentId}`)
        if (!response.ok) {
          throw new Error('Comment not found')
        }
        const data = await response.json()
        this.comment = data
      } catch (error) {
        this.error = true
      } finally {
        this.loading = false
      }
    },
  },
}
</script>
