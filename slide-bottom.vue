<!-- Logo da CWI no canto de todos os slides, menos na capa (que já tem o logo grande) -->
<template>
  <img v-if="$page !== 1" src="/cwi-logo.png" alt="CWI" class="cwi-mark" />
</template>
