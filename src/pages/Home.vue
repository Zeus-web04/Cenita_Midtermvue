<template>
  <div class="row">
    <div class="col-md-6">
      <div class="card p-3 mb-3">
        <h5 class="card-title">Search for a Book</h5>

        <form @submit.prevent="onSubmit" novalidate>
          <div class="mb-3">
            <label for="title" class="form-label">Book Title</label>
            <input
              id="title"
              v-model="query"
              :class="['form-control', titleError ? 'is-invalid' : '']"
              placeholder="e.g. Harry Potter"
            />
            <div class="invalid-feedback" v-if="titleError">{{ titleError }}</div>
          </div>

          <div class="d-flex gap-2">
            <button class="btn btn-primary" type="submit" :disabled="loading">Search</button>
            <button class="btn btn-outline-secondary" type="button" @click="clear">Clear</button>
          </div>
        </form>
      </div>

      <div v-if="errorMessage" class="alert alert-danger">{{ errorMessage }}</div>
      <div v-if="notFound" class="alert alert-warning">No books found.</div>
    </div>

    <div class="col-md-6">
      <h5>Results</h5>
      <div v-if="loading" class="text-center my-3">
        <div class="spinner-border" role="status"></div>
      </div>

      <div v-if="books.length === 0 && !loading" class="text-muted">No results yet.</div>

      <div class="row row-cols-1 g-3">
        <div v-for="book in books" :key="book.key" class="col">
          <div class="card h-100">
            <div class="card-body">
              <h5 class="card-title">{{ book.title }}</h5>
              <p class="card-text mb-1">
                <strong>Author(s):</strong>
                <span v-if="book.author_name">{{ book.author_name.join(', ') }}</span>
                <span v-else>No author info</span>
              </p>
              <p class="card-text mb-1">
                <strong>First Published:</strong>
                {{ book.first_publish_year || 'N/A' }}
              </p>
            </div>
            <div class="card-footer">
              <a :href="'https://openlibrary.org' + book.key" target="_blank" class="btn btn-sm btn-outline-primary">View Book</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const query = ref('');
const books = ref([]);
const loading = ref(false);
const errorMessage = ref('');
const notFound = ref(false);

function validate() {
  if (!query.value || query.value.trim().length < 2) {
    return 'Please enter at least 2 characters.';
  }
  return '';
}

async function onSubmit() {
  const v = validate();
  if (v) {
    errorMessage.value = v;
    return;
  }

  errorMessage.value = '';
  notFound.value = false;
  books.value = [];
  loading.value = true;

  try {
    const url = https://openlibrary.org/search.json?title=${encodeURIComponent(query.value.trim())};
    const res = await fetch(url);
    if (!res.ok) throw new Error('Network error');

    const data = await res.json();
    if (!data.docs || data.docs.length === 0) {
      notFound.value = true;
    } else {

      books.value = data.docs.slice(0, 10);
    }
  } catch (err) {
    errorMessage.value = 'Error fetching data.';
    console.error(err);
  } finally {
    loading.value = false;
  }
}

function clear() {
  query.value = '';
  books.value = [];
  errorMessage.value = '';
  notFound.value = false;
}
</script>
