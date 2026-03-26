<script setup>
import { ref, computed } from 'vue'

const people = ref([
  { name: 'Jan', age: 12 },
  { name: 'Piet', age: 20 }
])


const newName = ref("")
const newAge = ref()

const children = computed(() => {
  return people.value.filter(person => person.age < 18)
})

const adults = computed(() => {
  return people.value.filter(person => person.age >= 18)
})

const totalPeople = computed(() => {
  return people.value.length
})

const numberOfChildren = computed(() => {
  return children.value.length
})
</script>

<template>
  <input v-model.trim="newName" type="text">
  <input v-model.number="newAge" type="number">
  <button @click="people.push({ name: newName, age: newAge })">Toevoegen</button>
  <h3>People</h3>
  <ul>
    <li v-for="(people, index) in people" :key="index">
      {{ people.name }}
      {{ people.age }}

    </li>
  </ul>
  <h3>Children</h3>
  <ul>
    <li v-for="(person, index) in children" :key="index">
      {{ person.name }}
      {{ person.age }}
    </li>
  </ul>
  <h3>Adults</h3>
  <ul>
    <li v-for="(person, index) in adults" :key="index">
      {{ person.name }}
      {{ person.age }}
    </li>
  </ul>
  <h3>Total People</h3>
  {{ totalPeople }}
  <h3>Number of children</h3>
  {{ numberOfChildren }}
</template>

<style scoped></style>
