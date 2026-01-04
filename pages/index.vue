<script setup>
import { ref, computed } from 'vue'

// 검색어와 페이지 번호를 반응형 변수로 관리
const searchQuery = ref('')
const currentPage = ref(1)
const itemsPerPage = 5

// dummyjson API 사용
const { data: users, pending, error, refresh } = await useFetch('https://dummyjson.com/users', {

  //server: false,  
  query: {
    limit: itemsPerPage,
    skip: computed(() => (currentPage.value - 1) * itemsPerPage)
  },
  
  watch: [currentPage],
  
  // ⭐ 핵심: dummyjson은 { users: [...] } 형태로 반환
  transform: (response) => {
    console.log('API 응답:', response)
    
    // response.users가 실제 배열
    const userArray = response.users || []
    
    return userArray.map(user => ({
      ...user,
      fullName: `${user.firstName} ${user.lastName}`,
      emailDomain: user.email.split('@')[1],
      joinedDate: new Date().toLocaleDateString('ko-KR'),
      registeredAt: new Date().toISOString()
    }))
  },
  
  default: () => []
})

// 클라이언트에서 검색 필터링
const filteredUsers = computed(() => {
  if (!searchQuery.value) return users.value || []
  
  const search = searchQuery.value.toLowerCase()
  return (users.value || []).filter(user => 
    user.firstName.toLowerCase().includes(search) ||
    user.lastName.toLowerCase().includes(search) ||
    user.email.toLowerCase().includes(search)
  )
})

// 검색 함수
function handleSearch(event) {
  searchQuery.value = event.target.value
}

// 페이지 변경
function goToPage(page) {
  currentPage.value = page
  searchQuery.value = '' // 페이지 변경 시 검색 초기화
}

// 전체 페이지 수
const totalPages = ref(6) // dummyjson은 총 100명 / 5명 = 20페이지 (여기선 6으로 제한)
</script>

<template>
  <div class="container">
    <div class="header">
      <h1>👥 사용자 관리</h1>
      <button @click="refresh" class="refresh-btn" :disabled="pending">
        {{ pending ? '🔄 로딩 중...' : '🔄 새로고침' }}
      </button>
    </div>

    <!-- 검색 입력 -->
    <div class="search-box">
      <input
        type="text"
        :value="searchQuery"
        @input="handleSearch"
        placeholder="이름 또는 이메일로 검색..."
        class="search-input"
      />
      <span v-if="searchQuery" class="search-info">
        "{{ searchQuery }}" 검색 중
      </span>
    </div>

    <!-- 로딩 상태 -->
    <div v-if="pending" class="loading">
      <div class="spinner"></div>
      <p>데이터를 불러오는 중입니다...</p>
    </div>

    <!-- 에러 상태 -->
    <div v-else-if="error" class="error">
      <p>⚠️ 오류가 발생했습니다</p>
      <p class="error-message">{{ error.message }}</p>
      <button @click="refresh" class="retry-btn">다시 시도</button>
    </div>

    <!-- 데이터 표시 -->
    <div v-else>
      <!-- 검색 결과가 없을 때 -->
      <div v-if="filteredUsers.length === 0" class="no-data">
        <p>😔 검색 결과가 없습니다</p>
      </div>

      <!-- 사용자 목록 -->
      <div v-else class="user-list">
        <div v-for="user in filteredUsers" :key="user.id" class="user-card">
          <div class="user-avatar">
            {{ user.firstName[0] }}{{ user.lastName[0] }}
          </div>
          <div class="user-info">
            <h3 class="user-name">{{ user.fullName }}</h3>
            <p class="user-email">📧 {{ user.email }}</p>
            <p class="user-domain">🌐 {{ user.emailDomain }}</p>
            <p class="user-joined">📅 가입일: {{ user.joinedDate }}</p>
          </div>
          <div class="user-status">
            <span :class="['status-badge', user.id % 2 === 0 ? 'active' : 'inactive']">
              {{ user.id % 2 === 0 ? '활성' : '비활성' }}
            </span>
          </div>
        </div>
      </div>

      <!-- 페이지네이션 -->
      <div class="pagination">
        <button
          @click="goToPage(currentPage - 1)"
          :disabled="currentPage === 1"
          class="page-btn"
        >
          ← 이전
        </button>

        <div class="page-numbers">
          <button
            v-for="page in totalPages"
            :key="page"
            @click="goToPage(page)"
            :class="['page-number', { active: currentPage === page }]"
          >
            {{ page }}
          </button>
        </div>

        <button
          @click="goToPage(currentPage + 1)"
          :disabled="currentPage === totalPages"
          class="page-btn"
        >
          다음 →
        </button>
      </div>

      <!-- 현재 상태 정보 -->
      <div class="info-bar">
        <p>현재 페이지: {{ currentPage }} / {{ totalPages }}</p>
        <p>표시 중: {{ filteredUsers.length }}명</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 900px;
  margin: 40px auto;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}

.header h1 {
  color: #2c3e50;
  margin: 0;
}

.refresh-btn {
  padding: 10px 20px;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.3s;
}

.refresh-btn:hover:not(:disabled) {
  background: #2980b9;
}

.refresh-btn:disabled {
  background: #95a5a6;
  cursor: not-allowed;
}

/* 검색 */
.search-box {
  margin-bottom: 20px;
}

.search-input {
  width: 100%;
  padding: 12px 16px;
  font-size: 16px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  transition: border-color 0.3s;
}

.search-input:focus {
  outline: none;
  border-color: #3498db;
}

.search-info {
  display: inline-block;
  margin-top: 8px;
  color: #7f8c8d;
  font-size: 14px;
}

/* 로딩 */
.loading {
  text-align: center;
  padding: 60px 20px;
}

.spinner {
  width: 50px;
  height: 50px;
  margin: 0 auto 20px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #3498db;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* 에러 */
.error {
  text-align: center;
  padding: 40px;
  background: #ffe6e6;
  border-radius: 8px;
  color: #c0392b;
}

.error-message {
  margin: 10px 0 20px;
  font-size: 14px;
}

.retry-btn {
  padding: 10px 24px;
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.retry-btn:hover {
  background: #c0392b;
}

/* 데이터 없음 */
.no-data {
  text-align: center;
  padding: 60px 20px;
  color: #7f8c8d;
  font-size: 18px;
}

/* 사용자 카드 */
.user-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 30px;
}

.user-card {
  display: flex;
  align-items: center;
  padding: 20px;
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 12px;
  transition: all 0.3s;
}

.user-card:hover {
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  transform: translateY(-2px);
}

.user-avatar {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  font-weight: bold;
  margin-right: 20px;
  flex-shrink: 0;
}

.user-info {
  flex: 1;
}

.user-name {
  margin: 0 0 8px 0;
  color: #2c3e50;
  font-size: 18px;
}

.user-email,
.user-domain,
.user-joined {
  margin: 4px 0;
  color: #7f8c8d;
  font-size: 14px;
}

.user-status {
  margin-left: 20px;
}

.status-badge {
  padding: 6px 16px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: bold;
}

.status-badge.active {
  background: #d4edda;
  color: #155724;
}

.status-badge.inactive {
  background: #f8d7da;
  color: #721c24;
}

/* 페이지네이션 */
.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}

.page-btn {
  padding: 8px 16px;
  background: white;
  border: 1px solid #ddd;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s;
}

.page-btn:hover:not(:disabled) {
  background: #f8f9fa;
  border-color: #3498db;
}

.page-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.page-numbers {
  display: flex;
  gap: 6px;
}

.page-number {
  width: 40px;
  height: 40px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s;
}

.page-number:hover {
  background: #f8f9fa;
  border-color: #3498db;
}

.page-number.active {
  background: #3498db;
  color: white;
  border-color: #3498db;
}

/* 정보 바 */
.info-bar {
  display: flex;
  justify-content: space-between;
  padding: 16px;
  background: #f8f9fa;
  border-radius: 8px;
  font-size: 14px;
  color: #7f8c8d;
}

.info-bar p {
  margin: 0;
}
</style>