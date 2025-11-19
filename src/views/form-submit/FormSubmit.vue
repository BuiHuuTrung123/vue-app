<template>
    <div class="overlay">
        <div class="overlay__popup">
            <HeaderForm></HeaderForm>
            <ContentForm></ContentForm>
            <FooterForm></FooterForm>
        </div>
    </div>
</template>

<script>
import HeaderForm from '@/views/form-submit/HeaderForm.vue'
import ContentForm from '@/views/form-submit/ContentForm.vue'
import FooterForm from '@/views/form-submit/FooterForm.vue'
export default {
    name: 'AppFormSubmit',
    components: {
        HeaderForm,
        ContentForm,
        FooterForm
    }
}
</script>

<style>
.overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 999;
}

.overlay__popup {
    background-color: #fff;
    width: 590px;
    height: 700px;
    display: flex;
    flex-direction: column;
}
</style>