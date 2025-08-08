<script setup>
import LandingPage from './components/LandingPage.vue'
import HasilPenelitian from './components/HasilPenelitian.vue'
import HasilKodifikasi from './components/HasilKodifikasi.vue'
import PemetaanIndividu from './components/PemetaanIndividu.vue'
import PemetaanAgregat from './components/PemetaanAgregat.vue'
import ManfaatRelSig from './components/ManfaatRelSig.vue'
import SebabAkibat from './components/SebabAkibat.vue'
</script>

<template>
  <div>
    <LandingPage />
    <HasilPenelitian />
    <HasilKodifikasi />
    <PemetaanIndividu />
    <PemetaanAgregat/>
    <ManfaatRelSig/>
    <SebabAkibat/>
  </div>
</template>



<style scoped>
header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style>
