<script setup>
import { ref } from 'vue';

const clientName = ref('');
const phone = ref('');
const brand = ref('');
const testDriveDate = ref('');
const applications = ref([]);
const showNotification = ref(false);
const isLoading = ref(false);

const brands = ['Chevrolet', 'JAC', 'Jetour', 'Kia'];

// Имитация отправки на сервер
function simulateApiRequest(delay = 800) {
  return new Promise(resolve => setTimeout(resolve, delay));
}

async function addApplication() {
  if (!clientName.value || !phone.value) {
    alert('Заполните обязательные поля');
    return;
  }
  
  if (phone.value.length < 10) {
    alert('Телефон должен содержать минимум 10 символов');
    return;
  }

  const newApp = {
    id: Date.now(),
    name: clientName.value,
    phone: phone.value,
    brand: brand.value,
    date: testDriveDate.value
  };

  isLoading.value = true;
  
  // Имитация отправки данных на сервер
  await simulateApiRequest(600);
  
  applications.value.unshift(newApp);
  
  clientName.value = '';
  phone.value = '';
  brand.value = '';
  testDriveDate.value = '';
  
  isLoading.value = false;
  showNotification.value = true;
  setTimeout(() => {
    showNotification.value = false;
  }, 2000);
}

async function removeApplication(id) {
  isLoading.value = true;
  
  // Имитация удаления на сервере
  await simulateApiRequest(400);
  
  applications.value = applications.value.filter(app => app.id !== id);
  isLoading.value = false;
}

function sortByDate() {
  applications.value.sort((a, b) => {
    if (!a.date) return 1;
    if (!b.date) return -1;
    return new Date(a.date) - new Date(b.date);
  });
}
</script>

<template>
  <div class="container">
    <h1>Регистрация клиента на тест-драйв</h1>
    
    <div class="notification" v-if="showNotification">
      Заявка добавлена
    </div>

    <div class="loading-overlay" v-if="isLoading">
      <div class="spinner"></div>
    </div>

    <div class="form-card">
      <h2>Новая заявка</h2>
      <form @submit.prevent="addApplication">
        <div class="form-group">
          <label>Имя клиента *</label>
          <input 
            type="text" 
            v-model="clientName" 
            placeholder="Введите имя"
          />
        </div>

        <div class="form-group">
          <label>Телефон *</label>
          <input 
            type="tel" 
            v-model="phone" 
            placeholder="+7 (___) ___-__-__"
          />
        </div>

        <div class="form-group">
          <label>Бренд автомобиля</label>
          <select v-model="brand">
            <option value="">Выберите бренд</option>
            <option v-for="b in brands" :key="b" :value="b">{{ b }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Дата тест-драйва</label>
          <input type="date" v-model="testDriveDate" />
        </div>

        <button type="submit" class="btn-add" :disabled="isLoading">
          {{ isLoading ? 'Отправка...' : 'Добавить' }}
        </button>
      </form>
    </div>

    <div class="table-section">
      <div class="table-header">
        <h2>Список заявок</h2>
        <button @click="sortByDate" class="btn-sort">Сортировать по дате</button>
      </div>
      
      <table v-if="applications.length > 0">
        <thead>
          <tr>
            <th>Имя</th>
            <th>Телефон</th>
            <th>Бренд</th>
            <th>Дата</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="app in applications" :key="app.id">
            <td>{{ app.name }}</td>
            <td>{{ app.phone }}</td>
            <td>{{ app.brand || '—' }}</td>
            <td>{{ app.date || '—' }}</td>
            <td>
              <button 
                @click="removeApplication(app.id)" 
                class="btn-delete"
                :disabled="isLoading"
              >
                Удалить
              </button>
            </td>
          </tr>
        </tbody>
      </table>
      
      <p v-else class="empty-message">Пока нет заявок</p>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  color: #333;
  margin-bottom: 25px;
}

h2 {
  color: #555;
  font-size: 20px;
  margin-bottom: 15px;
}

.notification {
  background: #4CAF50;
  color: white;
  padding: 12px;
  border-radius: 5px;
  margin-bottom: 20px;
  text-align: center;
}

.form-card {
  background: #f9f9f9;
  padding: 25px;
  border-radius: 8px;
  margin-bottom: 30px;
  border: 1px solid #ddd;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  color: #555;
  font-weight: 500;
}

input, select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
}

input:focus, select:focus {
  outline: none;
  border-color: #4CAF50;
}

.btn-add {
  background: #4CAF50;
  color: white;
  padding: 12px 30px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
  margin-top: 10px;
}

.btn-add:hover {
  background: #45a049;
}

.table-section {
  margin-top: 30px;
}

.table-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.btn-sort {
  background: #2196F3;
  color: white;
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.btn-sort:hover {
  background: #0b7dda;
}

table {
  width: 100%;
  border-collapse: collapse;
  background: white;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

th, td {
  padding: 12px;
  text-align: left;
  border-bottom: 1px solid #ddd;
}

th {
  background: #f0f0f0;
  font-weight: 600;
  color: #555;
}

tr:hover {
  background: #f5f5f5;
}

.btn-delete {
  background: #f44336;
  color: white;
  padding: 6px 12px;
  border: none;
  border-radius: 3px;
  cursor: pointer;
  font-size: 13px;
}

.btn-delete:hover {
  background: #da190b;
}

.empty-message {
  text-align: center;
  color: #999;
  padding: 20px;
}

.loading-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.3);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.spinner {
  width: 50px;
  height: 50px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #4CAF50;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
