<template>
  <header class="site-header">
    <div class="header-inner">
      <div class="logo">Home&Care</div>
      <nav class="main-nav">
        <ul>
          <li>О нас</li>
          <li>Волонтерство</li>
          <li>Питомцы</li>
          <li>Контакты</li>
        </ul>
      </nav>
    </div>
  </header>
</template>

<script>
export default {
  name: 'Header',
}
</script>

<style scoped>
.site-header {
  width: 100%;
  background: #DEDAD4; /* как макет */
  padding: 20px 0;
}

.header-inner {
  max-width: 100%;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 60px; /* отступы как в макете */
}

.logo {
  font-size: 40px; /* ровно как на макете */
  font-weight: 400;
  color: #3A2E28;
  font-family: 'Arial', sans-serif;
}

.main-nav ul {
  list-style: none;
  display: flex;
  gap: 50px; /* расстояние между пунктами */
  padding: 0;
  margin: 0;
}

.main-nav li {
  font-size: 24px;
  color: #3A2E28;
  cursor: pointer;
  font-weight: 400;
}
</style>
