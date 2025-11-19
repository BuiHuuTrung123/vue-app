<template>
    <div class="content-form">
        <div class="content-form__upload-cv">
            <button>
                <span>Kéo thả hoặc bấm vào đây để tải CV lên</span>
                Chấp nhận file .doc, .docx, .pdf, .jpg, .jpeg,.png (Dung lượng &lt; 15 Mb)
            </button>
        </div>
        <div class="content-form__main">
            <div class="content-form__main-left">
                <div class="content-form__btn-avata"><button>Ảnh</button></div>
            </div>
            <div class="content-form__main-right">

            </div>
        </div>
    </div>
</template>

<script>
export default {

}
</script>

<style scoped>
.content-form {
    flex: 1;
    display: flex;
    flex-direction: column;
    padding: 20px;
}

.content-form__upload-cv {
    padding: 0px 20px 20px 20px;
    display: flex;
    justify-content: center;
}

.content-form__upload-cv button {
    display: flex;
    flex-direction: column;
    gap: 5px;
    height: 90px;
    padding: 25px;
    border: rgb(206, 205, 206) 1px dashed;
    color: #c4c4c4;
    width: 100%;
    font-size: 13px;
}

.content-form__upload-cv button span {
    color: #198cf0;
}

.content-form__main {
    display: flex;
    flex: 1;
}

.content-form__main-left {
    width: 79px;

}

.content-form__btn-avata {
    display: flex;
    justify-content: center;
    align-items: center;

}

.content-form__btn-avata button {
    width: 70px;
    height: 70px;
    background-color: white;
    border-radius: 50%;
    border: none;
    cursor: pointer;
    color: #a5a4a4;
    border: rgb(206, 205, 205) 1px dashed;
}
</style>