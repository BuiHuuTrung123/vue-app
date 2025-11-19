<template>
    <div class="content">
        <ContentHeader></ContentHeader>
        <ContentMain></ContentMain>
    </div>
</template>

<script>
import ContentMain from '@/views/content/content-main/ContentMain.vue'
import ContentHeader from '@/views/content/ContentHeader.vue'
export default {
    name: 'AppContent',
    components: {
        ContentHeader,
        ContentMain
    }
}
</script>



<style>
.content {
    display: flex;
    flex: 1;
    flex-direction: column;
    /* background-color: var(--icon-hover-color); */
}
</style>