<template>
    <div class="content__main">
        <div class="content__main-in">
            <Header></Header>
            <Main></Main>
            <Footer></Footer>
        </div>

    </div>

</template>

<script>
import Header from '@/views/content/content-main/Header.vue'
import Main from '@/views/content/content-main/Main.vue'
import Footer from '@/views/content/content-main/Footer.vue'
export default {
    name: 'AppContentMain',
    components: {
        Header,
        Main,
        Footer
    }
}
</script>

<style>
.content__main {
    display: flex;
    flex: 1;
    background-color: #e0e0e0;
    padding: 20px;
}

.content__main-in {
    display: flex;
    flex: 1;
    flex-direction: column;
    background-color: white;
}
</style>