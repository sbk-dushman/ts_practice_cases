<script setup lang="ts">
import { computed } from 'vue';
import AppForm from './components/AppForm.vue';
import AppMatrix from './components/AppMatrix.vue';
// import AppTest from './components/AppTest.vue';
import { useTasksStore } from '@/stores/task';
import AppHeader from './components/AppHeader.vue';
    const taskStore=  useTasksStore();
const getGroupA = computed(() => taskStore.getGroup(1));
const getGroupB = computed(() => taskStore.getGroup(2));
const getGroupC = computed(() => taskStore.getGroup(3));
const getGroupD = computed(() => taskStore.getGroup(4))
</script>

<template>


  <AppHeader/>
  <main class="main">
    <aside class="aside">
  <nav>
    <span>logo</span>
      <ul>
    <li> Пункт 1</li>
     <li> Пункт 2</li>
      <li> Пункт 3</li>
  </ul>
  </nav>
</aside>
    <component :is="AppMatrix"></component>


  <!-- <AppTest/> -->
      <!-- <AppForm msg="You did it!" /> -->
      <!-- <AppMatrix  :groupA = getGroupA
                  :groupB = getGroupB
                  :groupC = "getGroupC"
                  :groupD = "getGroupD" /> -->
      <!-- <div class="wrapper">

     </div> -->


  </main>
</template>

<style >

*{
  padding: 0;
  margin: 0;
}
.aside{
  padding: 20px;
}
ul{
  list-style-type: none;
}
header {
  line-height: 1.5;
}


@media (min-width: 1024px) {
  /* header {
    display: flex;
    place-items: center;
  } */

  .logo {
    margin: 0 2rem 0 0;
  }

}
</style>
