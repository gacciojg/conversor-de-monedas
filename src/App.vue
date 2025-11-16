<template>
  <div class="fondo"> 
    <AlgoNavbar />
  <AppConvertidor />
  </div>
</template>

<script>
import AlgoNavbar from './components/AlgoNavbar.vue';
import AppConvertidor from './components/AppConvertidor';

export default {
  name: 'App',
  components: {
    AlgoNavbar,
    AppConvertidor
  }
}
</script>

<style>
.fondo{
  background-image: url('./assets/fondo\ 1.jpg');
  height: 100vh;
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
}
</style>
