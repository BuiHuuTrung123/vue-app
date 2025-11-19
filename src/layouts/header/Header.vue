<template>
    <div class="header">
        <LeftSection></LeftSection>
        <RightSection></RightSection>
    </div>
</template>

<script>
import LeftSection from '@/layouts/header/LeftSection.vue';
import RightSection from '@/layouts/header/RightSection.vue';
export default {
    name: 'AppHeader',
    components: {
        LeftSection,
        RightSection
    }
}
</script>

<style>
.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
    height: 48px;
    background-color: var(--bg-color);
    padding-left: 15px;
}

</style>