<template>
  <v-card>
    <v-card-title>Select a Framework</v-card-title>
    <v-card-text>
      <v-select
        v-model="selected"
        :items="frameworks"
        label="Favorite Framework"
        clearable
        return-object
      />
      <v-card v-if="selected" class="mt-4" variant="outlined">
        <v-card-text>
          You selected <strong>{{ selected.name }}</strong> — {{ selected.description }}
        </v-card-text>
      </v-card>
    </v-card-text>
  </v-card>
</template>

<script setup>
import { ref } from 'vue'

const selected = ref(null)

const frameworks = null
// const frameworks = [
//   { title: 'Vue', description: 'Progressive framework for building UIs' },
//   { title: 'React', description: 'Library for building user interfaces' },
//   { title: 'Angular', description: 'Platform for building mobile and desktop web applications' },
//   { title: 'Svelte', description: 'Cybernetically enhanced web apps' },
// ]
</script>
