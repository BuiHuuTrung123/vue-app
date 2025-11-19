<template>
    <div class="content__header">
        <div class="content__header-title"><span>Ứng viên</span></div>
        <div class="content__header-btn">
            <div class="content__header-add-candidate">
                <button @click="showFormPopup = true">

                    <div class="content__header-icon-add"></div>
                    <span>Thêm ứng viên</span>

                </button>

            </div>
            <Button>
                <div class="content__header-icon-down"></div>
            </Button>
        </div>
        <FormSubmit v-if="showFormPopup" @close="showFormPopup = false" @submit="handleFormSubmit" />
    </div>
</template>
<script setup>
import FormSubmit from '@/views/form-submit/FormSubmit.vue';
import { ref } from 'vue'
const showFormPopup = ref(false)

const handleFormSubmit = (formData) => {
    console.log('Form data:', formData)
    // Gọi API, update table, v.v...
    showFormPopup.value = false
}
</script>
<script>

export default {

}
</script>

<style>
.content__header {
    height: 50px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 15px 0 20px;
    background-color: #e0e0e0;
    padding-top: 15px;

}

.content__header-title span {
    font-size: 22px;
}

.content__header-btn {
    height: 35px;
    display: flex;
    align-items: center;
    background-color: var(--primary-color);
    gap: 19px;
    border-radius: 3px;
    transform: translateX(-5px);
}

.content__header-add-candidate:hover {
    background-color: #4da6ff;
}

.content__header-btn button {
    transform: translateX(-12px);
    height: 100%;

}

.content__header-add-candidate {
    height: 35px;
    display: flex;
    align-items: center;
    background-color: var(--primary-color);
    gap: 19px;
    border-radius: 3px;
    transform: translateX(-5px);
}

.content__header-add-candidate button {
    display: flex;
    gap: 9px;
    height: 100%;
    border-right: #254894 1px solid;
    align-items: center;
    padding: 0 20px
}

.content__header-add-candidate span {
    color: white;

}
</style>