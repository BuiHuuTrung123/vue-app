<template>
    <div class="sidebar" :class="{ collapsed: isCollapsed, expended: isExpended }">
        <div class="sidebar__btn " tabindex="0">
            <div class="sidebar__icon-recruiment sidebar__icon--focus"></div>
            <span class="sidebar__label">Tin tuyển dụng</span>
        </div>
        <div class="sidebar__btn" tabindex="0">
            <div class="sidebar__icon-candidate sidebar__icon--focus"></div>
            <div class="sidebar__text"><span class="sidebar__label">Ứng viên</span></div>
        </div>
        <div class="sidebar__btn" tabindex="0">
            <div class="sidebar__icon-calendar sidebar__icon--focus"></div>
            <div class="sidebar__text"> <span class="sidebar__label">Lịch</span></div>

        </div>
        <div class="sidebar__btn" tabindex="0">
            <div class="sidebar__icon-talent sidebar__icon--focus"></div>
            <div class="sidebar__text"> <span class="sidebar__label">Kho tiềm năng</span></div>

        </div>
        <div class="sidebar__btn" tabindex="0">
            <div class="sidebar__icon-recruiment-campaign sidebar__icon--focus"></div>
            <div class="sidebar__text"> <span class="sidebar__label">Chiến dịch tuyển dụng</span></div>

        </div>
        <div class="sidebar__btn" tabindex="0">
            <div class="sidebar__icon-task sidebar__icon--focus"></div>
            <div class="sidebar__text"> <span class="sidebar__label">Công việc</span></div>

        </div>
        <div class="sidebar__btn" tabindex="0">
            <div class="sidebar__icon-marketing sidebar__icon--focus"></div>
            <span class="sidebar__label">aiMarketing</span>
        </div>
        <div class="sidebar__btn" tabindex="0">
            <div class="sidebar__icon-chat sidebar__icon--focus"></div>
            <span class="sidebar__label">Trao đổi với ứng viên</span>
        </div>
        <div class="sidebar__btn" tabindex="0">
            <div class="sidebar__icon-report sidebar__icon--focus"></div>
            <span class="sidebar__label">Báo cáo</span>
        </div>
        <div class="sidebar__btn" tabindex="0">
            <div class="sidebar__icon-setting sidebar__icon--focus"></div>
            <span class="sidebar__label">Thiết lập</span>
        </div>
        <div class="sidebar__btn" tabindex="0">
            <div class="sidebar__icon-other sidebar__icon--focus"></div>
            <span class="sidebar__label">Khác</span>
        </div>

        <div class="sidebar__btn sidebar__btn--bg ">
            <button @click="handle">
                <div class="sidebar__icon-left "></div>
                <span class="sidebar__label">Thu gọn</span>
            </button>
        </div>
    </div>
</template>

<script>
export default {
    data() {
        return {
            isCollapsed: false,
            isThuGon: false
        };
    },
    mounted() {
        // Load trạng thái từ localStorage khi trang reload
        const saved = localStorage.getItem('sidebarCollapsed');
        if (saved !== null) {
            this.isCollapsed = JSON.parse(saved);
        }
    },

    watch: {
        // Khi thay đổi isCollapsed, tự động lưu vào localStorage
        isCollapsed(newValue) {
            localStorage.setItem('sidebarCollapsed', JSON.stringify(newValue));
        }
    },
    methods: {
        handle() {
            this.isCollapsed = !this.isCollapsed;
            this.isExpended = !this.isExpended;
        }
    }
}
</script>

<style scoped>
.sidebar {
    width: 233px;
    background-color: var(--bg-color-sidebar);
    display: flex;
    flex-direction: column;
    gap: 15px;
    padding: 15px;


}

.sidebar.collapsed {
    width: 70px;
}

.sidebar.collapsed .sidebar__label {
    display: none;
}

.sidebar__btn {
    display: flex;
    gap: 10px;
    height: 40px;
    align-items: center;
    border-radius: 3px;
    font-size: 14px;
    padding-left: 10px;
}

.sidebar__btn button {
    display: flex;
    gap: 10px;
    height: 40px;
    align-items: center;
    border-radius: 3px;
    font-size: 14px;
    padding-left: 10px;
}

.sidebar__btn:hover {
    background-color: var(--hover-bg);
}

.sidebar__btn:focus span {
    color: white
}

.sidebar__btn:focus .sidebar__icon--focus {
    background-color: white;
}

.sidebar__btn:focus {
    background-color: var(--primary-color);
    color: aqua
}

.sidebar__btn span {
    color: var(--text-color-sidebar);
}



.sidebar__text {
    display: flex;
    align-items: center;
}

.sidebar__btn--bg {
    background-color: var(--hover-bg);
    transform: translateY(15px);

}
</style>