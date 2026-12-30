<template>
  <h1>I la vue</h1>
  <h1>{{message}}</h1>
  <h1>Food</h1>
  <food-item/>
  <food-item2/>
</template>

<script>
export default {
  data() {
    return {
      message: 'Happy New Year!'
    };
  }
};
</script>

<style>
</style>