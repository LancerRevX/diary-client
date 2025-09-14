<script setup lang="ts">
let { record } = defineProps<{ record: RecordJson }>();
let recordDate = new Date(record.createdAt);
</script>

<template>
  <article>
    {{ record.content }} <br />
    {{  }}
  </article>
</template>
