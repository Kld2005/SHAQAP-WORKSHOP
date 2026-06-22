// ================= 1. إعدادات وتوصيل Firebase السحابي =================
// !!! استبدل القيم المكتوبة بأحرف كبيرة أدناه ببيانات تطبيقك الخاصة من إعدادات مشروع Firebase !!!
const firebaseConfig = {
    apiKey: "YOUR_API_KEY", 
    authDomain: "customs-workshop.firebaseapp.com",
    databaseURL: "https://customs-workshop-default-rtdb.firebaseio.com", 
    projectId: "customs-workshop",
    storageBucket: "customs-workshop.appspot.com",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};

// تهيئة الخدمة في الموقع
firebase.initializeApp(firebaseConfig);
const database = firebase.database();

// مصفوفات البيانات المحلية (تتحدث تلقائياً وفورياً عند القراءة من السحابة)
let products = [];
let staff = [];

const ADMIN_PASSWORD = "123"; 
let isAdminLoggedIn = false;

// مزامنة المنتجات والخدمات من Firebase مباشرة في الوقت الفعلي للجميع
database.ref('products').on('value', (snapshot) => {
    const data = snapshot.val();
    products = data ? Object.values(data) : [];
    
    renderPricesTable();
    calculateTotals();
    renderAdminProductsTable();
});

// مزامنة طاقم الموظفين من Firebase مباشرة في الوقت الفعلي للجميع
database.ref('staff').on('value', (snapshot) => {
    const data = snapshot.val();
    staff = data ? Object.values(data) : [];
    
    renderStaffCards();
    renderAdminStaffTable();
});

// ================= 2. نظام شاشة الترحيب المؤقتة (Splash Screen) =================
window.addEventListener('DOMContentLoaded', () => {
    switchPage('welcome-page');
    setTimeout(() => {
        const splash = document.getElementById('splash-screen');
        if (splash) splash.classList.add('fade-out');
    }, 3000);
});

// ================= 3. نظام التنقل والتحكم بالصفحات =================
function switchPage(pageId) {
    const pages = document.querySelectorAll('.page');
    pages.forEach(page => {
        page.classList.remove('active');
        page.style.display = 'none';
    });

    const targetPage = document.getElementById(pageId);
    if (targetPage) {
        targetPage.classList.add('active');
        if (pageId === 'welcome-page') {
            targetPage.style.display = 'flex';
        } else {
            targetPage.style.display = 'block';
        }
    }
}

// ================= 4. رندرة وحساب جداول الأسعار والخدمات =================
function renderPricesTable() {
    const perfBody = document.getElementById('perf-table-body');
    const cosmBody = document.getElementById('cosm-table-body');
    
    if (!perfBody || !cosmBody) return;
    perfBody.innerHTML = '';
    cosmBody.innerHTML = '';

    let hasPerf = false;
    let hasCosm = false;

    products.forEach(p => {
        const row = `
            <tr>
                <td>${p.name}</td>
                <td class="price-military txt-left">${Number(p.military).toLocaleString()}</td>
                <td class="price-civilian txt-left">${Number(p.civilian).toLocaleString()}</td>
            </tr>
        `;

        if (p.category === 'performance' || p.category === 'both') {
            perfBody.innerHTML += row;
            hasPerf = true;
        }
        if (p.category === 'cosmetic' || p.category === 'both') {
            cosmBody.innerHTML += row;
            hasCosm = true;
        }
    });

    if (!hasPerf) perfBody.innerHTML = `<tr><td colspan="3" class="empty-msg">لا توجد خدمات أداء حالياً</td></tr>`;
    if (!hasCosm) cosmBody.innerHTML = `<tr><td colspan="3" class="empty-msg">لا توجد خدمات تجميلية حالياً</td></tr>`;
}

function calculateTotals() {
    let totalMilitary = 0;
    let totalCivilian = 0;

    products.forEach(p => {
        totalMilitary += Number(p.military) || 0;
        totalCivilian += Number(p.civilian) || 0;
    });

    const mElem = document.getElementById('total-military');
    const cElem = document.getElementById('total-civilian');

    if (mElem) mElem.innerText = totalMilitary.toLocaleString();
    if (cElem) cElem.innerText = totalCivilian.toLocaleString();
}

// ================= 5. رندرة كروت الموظفين حسب الرتبة =================
function renderStaffCards() {
    const container = document.getElementById('staff-categories-container');
    if (!container) return;
    container.innerHTML = '';

    const rankOrder = ["Owner", "Co Owner", "General Manager", "Supervisor", "Mechanic", "Trainee"];
    
    rankOrder.forEach(rank => {
        const filteredStaff = staff.filter(s => s.rank === rank);
        if (filteredStaff.length === 0) return;

        let categoryHTML = `
            <div class="staff-category-section">
                <div class="staff-category-title">${getRankLabel(rank)}</div>
                <div class="table-container">
                    <table>
                        <thead>
                            <tr>
                                <th>اسم الموظف</th>
                                <th>ID السيرفر</th>
                                <th>رقم الجوال</th>
                            </tr>
                        </thead>
                        <tbody>
        `;

        filteredStaff.forEach(s => {
            const classRank = rank.toLowerCase().replace(/\s+/g, '');
            categoryHTML += `
                <tr>
                    <td><span class="badge-${classRank}">${s.name}</span></td>
                    <td>${s.gameId}</td>
                    <td>${s.phone}</td>
                </tr>
            `;
        });

        categoryHTML += `</tbody></table></div></div>`;
        container.innerHTML += categoryHTML;
    });
}

function getRankLabel(rank) {
    const labels = {
        'Owner': 'Owner - الملاك',
        'Co Owner': 'Co Owner - نواب المالك',
        'General Manager': 'General Manager - الإدارة العامة',
        'Supervisor': 'Supervisor - المشرفين',
        'Mechanic': 'Mechanic - الفنيين والميكانيكيين',
        'Trainee': 'Trainee - المتدربين'
    };
    return labels[rank] || rank;
}

// ================= 6. الأمان ولوحة التحكم الإدارية =================
function checkPassword() {
    const passwordInput = document.getElementById('admin-password');
    const errorMsg = document.getElementById('login-error');

    if (passwordInput && passwordInput.value === ADMIN_PASSWORD) {
        isAdminLoggedIn = true;
        errorMsg.style.display = 'none';
        passwordInput.value = '';
        checkAdminDashboardStatus();
    } else if (errorMsg) {
        errorMsg.style.display = 'block';
    }
}

function checkAdminDashboardStatus() {
    const loginBox = document.getElementById('login-box');
    const dashboard = document.getElementById('admin-dashboard');

    if (isAdminLoggedIn) {
        if (loginBox) loginBox.style.display = 'none';
        if (dashboard) {
            dashboard.style.display = 'block';
            renderAdminProductsTable();
            renderAdminStaffTable();
        }
    } else {
        if (loginBox) loginBox.style.display = 'block';
        if (dashboard) dashboard.style.display = 'none';
    }
}

function logoutAdmin() {
    isAdminLoggedIn = false;
    switchPage('welcome-page');
}

// ================= 7. لوحة التحكم - إدارة وحفظ المنتجات سحابياً =================
function renderAdminProductsTable() {
    const tbody = document.getElementById('admin-products-table');
    if (!tbody) return;
    tbody.innerHTML = '';

    products.forEach(p => {
        tbody.innerHTML += `
            <tr>
                <td>${p.name}</td>
                <td>${p.category === 'performance' ? 'أداء' : p.category === 'cosmetic' ? 'تجميلي' : 'كلاهما'}</td>
                <td class="txt-left">${p.military}</td>
                <td class="txt-left">${p.civilian}</td>
                <td class="txt-center">
                    <button class="btn-edit" onclick="editProduct(${p.id})">تعديل</button>
                    <button class="btn-delete" onclick="deleteProduct(${p.id})">حذف</button>
                </td>
            </tr>
        `;
    });
}

function handleProductSubmit() {
    const idField = document.getElementById('edit-product-id').value;
    const name = document.getElementById('new-pname').value;
    const military = Number(document.getElementById('new-pmilitary').value);
    const civilian = Number(document.getElementById('new-pcivilian').value);
    const category = document.getElementById('new-pcategory').value;

    if (!name || !military || !civilian) {
        alert("الرجاء ملء جميع حقول المنتج!");
        return;
    }

    let targetId = idField;
    if (!targetId) {
        targetId = products.length > 0 ? Math.max(...products.map(p => p.id)) + 1 : 1;
    }

    // الرفع والمزامنة المباشرة مع Firebase Realtime Database
    database.ref('products/' + targetId).set({
        id: Number(targetId),
        name: name,
        military: military,
        civilian: civilian,
        category: category
    }).then(() => {
        resetProductForm();
    });
}

// تعديل جلب بيانات القطعة تمهيداً للتحديث
function editProduct(id) {
    const p = products.find(prod => prod.id == id);
    if (!p) return;

    document.getElementById('edit-product-id').value = p.id;
    document.getElementById('new-pname').value = p.name;
    document.getElementById('new-pmilitary').value = p.military;
    document.getElementById('new-pcivilian').value = p.civilian;
    document.getElementById('new-pcategory').value = p.category;
    document.getElementById('product-form-title').innerText = "تعديل الخدمة الحالية";
}

// الحذف السحابي الفوري
function deleteProduct(id) {
    if (confirm("هل أنت متأكد من حذف هذه الخدمة/القطعة؟")) {
        database.ref('products/' + id).remove();
    }
}

function resetProductForm() {
    document.getElementById('edit-product-id').value = '';
    document.getElementById('new-pname').value = '';
    document.getElementById('new-pmilitary').value = '';
    document.getElementById('new-pcivilian').value = '';
    document.getElementById('product-form-title').innerText = "إضافة خدمة أو قطعة جديدة";
}

// ================= 8. لوحة التحكم - إدارة وحفظ الموظفين سحابياً =================
function renderAdminStaffTable() {
    const tbody = document.getElementById('admin-staff-table');
    if (!tbody) return;
    tbody.innerHTML = '';

    staff.forEach(s => {
        tbody.innerHTML += `
            <tr>
                <td>${s.name}</td>
                <td>${getRankLabel(s.rank)}</td>
                <td>${s.gameId}</td>
                <td>${s.phone}</td>
                <td class="txt-center">
                    <button class="btn-edit" onclick="editStaff(${s.id})">تعديل</button>
                    <button class="btn-delete" onclick="deleteStaff(${s.id})">حذف</button>
                </td>
            </tr>
        `;
    });
}

function handleStaffSubmit() {
    const idField = document.getElementById('edit-staff-id').value;
    const name = document.getElementById('staff-name').value;
    const gameId = document.getElementById('staff-game-id').value;
    const phone = document.getElementById('staff-phone').value;
    const rank = document.getElementById('staff-rank').value;

    if (!name || !gameId || !phone) {
        alert("الرجاء ملء كافة معلومات الموظف!");
        return;
    }

    let targetId = idField;
    if (!targetId) {
        targetId = staff.length > 0 ? Math.max(...staff.map(s => s.id)) + 1 : 1;
    }

    // الرفع والمزامنة السحابية الفورية للموظفين
    database.ref('staff/' + targetId).set({
        id: Number(targetId),
        name: name,
        gameId: gameId,
        phone: phone,
        rank: rank
    }).then(() => {
        resetStaffForm();
    });
}

function editStaff(id) {
    const s = staff.find(st => st.id == id);
    if (!s) return;

    document.getElementById('edit-staff-id').value = s.id;
    document.getElementById('staff-name').value = s.name;
    document.getElementById('staff-game-id').value = s.gameId;
    document.getElementById('staff-phone').value = s.phone;
    document.getElementById('staff-rank').value = s.rank;
    document.getElementById('staff-form-title').innerText = "تعديل بيانات الموظف الحالي";
}

function deleteStaff(id) {
    if (confirm("هل أنت متأكد من فصل أو حذف هذا الموظف من القائمة؟")) {
        database.ref('staff/' + id).remove();
    }
}

function resetStaffForm() {
    document.getElementById('edit-staff-id').value = '';
    document.getElementById('staff-name').value = '';
    document.getElementById('staff-game-id').value = '';
    document.getElementById('staff-phone').value = '';
    document.getElementById('staff-form-title').innerText = "إضافة / تعديل موظف بالورشة";
}