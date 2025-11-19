<template>
    <div class="header__right">
        <div class="header__web">
            <div class="header__icon-word"></div>
            <span>Website tuyển dụng</span>
        </div>

        <div class="header__icon-notification header__icon--border "></div>

        <div class="header__icon-store"></div>

        <div class="header__icon--style">
            <div class="header__icon-user"></div>
        </div>
        <div class="header__icon--style">
            <div class="header__icon-mes"></div>
        </div>
        <div class="header__icon--style">
            <div class="header__icon-notifi"></div>
        </div>
        <div class="header__icon--style">
            <div class="header__icon-help"></div>
        </div>
        <div class="header__icon--style">
            <div class="header__icon-control"></div>
        </div>
        <div class="header__icon--style">
            <div class="header__icon-knowledge"></div>
        </div>

        <div class="header__avata"><img src="@/assets/images/vue.png" alt=""></div>
    </div>
</template>

<script>
export default {

}
</script>

<style>
.header__right {
    display: flex;
    align-items: center;
    gap: 8px;
    padding-right: 15px;
}

.header__web {
    display: flex;
    align-items: center;
    gap: 2px;
    transform: translateX(-30px);
}

.header__web span {
    font-size: 16px;
    font-weight: 500;
}
</style>