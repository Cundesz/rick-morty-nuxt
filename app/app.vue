<template>
  <div class="flex flex-wrap max-w-[1220px] mx-auto">
      <div v-for="currentCharacter in data.results" class="bg-[#313234] text-white rounded-lg p-[16px] m-2 w-[300px]">
        <div>
          <img :src="currentCharacter.image" class="h-[200px] w-[262px] rounded-lg"/>
          <h3> {{ currentCharacter.name }}</h3>
          <p> {{ currentCharacter.status }}</p>
          <p> {{ currentCharacter.species }}</p>
          <p> {{ currentCharacter.origin.name }}</p>
        </div>
      </div>
  </div>
      
</template>

<script lang="ts" setup>
const { data, status, error, refresh, clear } = await useFetch('https://rickandmortyapi.com/api/character')

const mostrarLog = () => {
  console.log(data.value)
}
console.log(data, status, error)

</script>