<script setup lang="ts">
let {data: records} = await useFetch<RecordJson[]>("http://localhost:8000/records", {
  credentials: "include",
  server: false
});
</script>

<template>
  <Record :record="record" v-for="record in records" />
</template>
