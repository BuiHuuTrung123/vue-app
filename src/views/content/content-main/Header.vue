<template>
    <div class="header">
        <div class="header__search">
            <div class="header__btn-ai">
                <div class="header__icon-ai">
                </div>
            </div>
            <div class="header__input-search-ai"><input type="text" placeholder="Tìm kiếm hoặc nhờ Ai trợ giúp...">
            </div>
        </div>

        <div class="header__btn">
            <div class="header__btn-style">
                <div class="header__btn-icon-filter header__btn-icon-filter--hover"></div>
            </div>
            <div class="header__btn-style ">
                <div class="header__btn-icon-export header__btn-icon-filter--hover"></div>
            </div>
            <div class="header__btn-style">
                <div class="header__btn-icon-interactive-history header__btn-icon-filter--hover"></div>
            </div>
            <div class="header__btn-style">
                <div class="header__btn-icon-setting header__btn-icon-filter--hover"></div>
            </div>

        </div>
    </div>
</template>

<script setup>

</script>

<style scoped>
.header {
    height: 68px;
    display: flex;

    justify-content: space-between;
}

.header__search {
    align-items: center;
    display: flex;
    border: var(--border-color) 1px solid;
    height: 36px;
    border-radius: 5px;
    gap: 10px
}

.header__input-search-ai {
    width: 250px;
    display: flex;


}

.header__input-search-ai input {
    font-size: 12px;
    width: 100%;

}

.header__btn-ai {
    width: 30px;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
}

.header__btn-ai:hover {
    background-color: var(--icon-color-defautl);
}

.header__btn {
    display: flex;
    gap: 20px;
    align-items: center;
    transform: translateX(-35px);
}

.header__btn-style {
    height: 35px;
    width: 35px;
    border: #f2f2f2 1px solid;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 5px;

}

.header__btn-style:hover {
    border: var(--primary-color) 1px solid;
    background-color: #f2f2f2;
}

.header__btn-style:hover .header__btn-icon-filter--hover {
    background: var(--primary-color);
}
</style>