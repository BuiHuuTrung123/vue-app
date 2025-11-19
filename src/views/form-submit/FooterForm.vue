<template>
    <div class="footer-form">
        <button>Hủy</button>
        <div class="footer-form__btn-save"><button>Lưu</button></div>
    </div>
</template>

<script>
export default {

}
</script>

<style scoped>
.footer-form {
    height: 60px;
    background-color: #dbdde3;
    justify-content: flex-end;
    align-items: center;
    display: flex;
    gap: 25px;
    padding-right: 20px
}

.footer-form__btn-save {
    display: flex;
    align-items: center;
    justify-content: center;
    height: 36px;
    width: 72px;
    background-color: var(--primary-color);
    border-radius: 4px;
}

.footer-form__btn-save button {
    color: white
}
</style>