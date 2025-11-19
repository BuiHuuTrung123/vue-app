<script>
import Header from '@/layouts/header/Header.vue'
import Sidebar from '@/layouts/sidebar/Sidebar.vue'
import Content from '@/views/content/Content.vue'

export default {
  name: 'App',
  components: {
    Header,
    Sidebar,
    Content
  },

};
</script>
<template>
  <div class="app">
    <Header></Header>
    <div class="app__main">
      <Sidebar></Sidebar>
      <Content></Content>
    </div>

  </div>
</template>

<style>
.app {
  display: flex;
  flex-direction: column;
  height: 100vh;
  overflow-x: hidden;

}

.app__main {
  display: flex;
  flex: 1;

}
</style>
