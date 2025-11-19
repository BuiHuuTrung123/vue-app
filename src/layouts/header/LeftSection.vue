<template>
    <div class="header__left">
        <div class="header__icon-app"></div>
        <div class="header__logo"></div>
        <span class="header__page-title">Tuyển dụng</span>
        <div class="header__input-search">
            <input type="text" name="" id="" placeholder="Tìm kiếm tin tuyển dụng, ứng viên, nhân tài...">
        </div>
    </div>
</template>

<script>
export default {

}
</script>

<style scope>
.header__left {
    display: flex;
    align-items: center;
    width: auto;
    gap: 15px;

}

.header__page-title {
    font-size: 20px;
}

.header__input-search {
    width: 365px;
    height: 32px;
    display: flex;
    justify-content: center;
    border: var(--border-color) 1px solid;
    align-items: center;
    padding: 0 10px 0 10px;
    gap: 10px;
    background-color: var(--bg-input-color);
    border-radius: 3px;
    border: none
}

.header__input-search input {
    width: 100%;
    border: none;
    height: 100%;
    font-size: 13px;
    background-color: transparent;
    color: var(--border-color)
}
</style>