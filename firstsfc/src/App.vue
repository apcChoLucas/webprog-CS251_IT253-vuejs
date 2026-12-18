<template>
  <h1>I la vue</h1>
  <h2>This mesej is for weak 8 they 1 tax 6</h2>
  <h1>{{message}}</h1>
  <h1>Food</h1>
  <food-item/>
  <food-item/>
  <food-item/>
</template>

<script>
export default {
  data() {
    return {
      message: 'This is some text'
    };
  }
};
</script>

<style>
  #app > div {
      border: dashed black 1px;
      display: inline-block;
      margin: 10px;
      padding: 10px;
      background-color: lightgreen;
    }
</style>