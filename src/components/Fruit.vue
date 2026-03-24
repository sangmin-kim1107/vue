<template>
  <li>{{ name1 }}?!</li>
</template>

<script>
export default {
 props : {
    name1 : {
       type :String,
       default : ''
    }
 }
}
</script>

<style scoped>
    h1 {color : rgb(229, 255, 0) !important}
</style>