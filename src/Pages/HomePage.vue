<template>
  <div class="home-page">

    <Header />

    <!-- HERO -->
    <main class="hero">
      <div class="hero-left">
        <h1>ПРИЮТ<br>ДЛЯ<br>ЖИВОТНЫХ</h1>
        <p>Мы предоставляем любящий дом для бездомных питомцев</p>
      </div>
      <div class="hero-right">
        <img src="/assets/images/MainImg.png" alt="hero">
      </div>
    </main>

    <!-- МИССИЯ -->
    <section class="mission">
      <div class="mission-inner">
        <img src="/assets/images/Mission.png" class="mission-img" alt="mission image">
        <div class="mission-text">
          <h2>Наша миссия</h2>
          <p>Мы стремимся спасать, реабилитировать и пристраивать в новые семьи брошенных животных.
             Наша цель — обеспечить безопасную и любящую среду, в которой эти животные могут жить
             полноценной жизнью.</p>
        </div>
      </div>
    </section>

    <!-- ПИТОМЦЫ -->
    <section class="pets">
      <h2 class="pets-title">Питомцы, ищущие дом</h2>
      <div class="pets-bg">
        <div class="pets-grid">
          <div
            v-for="(pet, i) in pets"
            :key="i"
            class="pet-card"
          >
            <div class="pet-img">
              <img :src="pet.image" alt="">
            </div>
            <div class="pet-info">
              <h3>{{ pet.name }}</h3>
              <p>{{ pet.age }}</p>
              <p>{{ pet.breed }}</p>
              <button class="btn-more">Узнать больше...</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA VOLUNTEER -->
    <section class="volunteer">
      <div class="volunteer-inner">
        <div class="volunteer-text">
          <h2>Волонтерство</h2>
          <p>Узнайте, как вы можете помочь.
            Нам нужна помощь пожертвованиями, передержкой и волонтёрством.</p>
          <button class="btn-contact">Связаться с нами</button>
        </div>
      </div>
    </section>

    <!-- FORM -->
    <section class="contact">
      <div class="contact-card">
        <h2>Связаться с нами</h2>
        <form class="contact-form">
          <input type="text" placeholder="Имя" />
          <input type="email" placeholder="Почта" />
          <textarea placeholder="Сообщение"></textarea>
          <button class="btn-send">Отправить</button>
        </form>
      </div>
    </section>



    <Footer />

  </div>
</template>

<script>
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'

export default {
  components: { Header, Footer },
  data() {
    return {
      pets: [
        { name: 'Дружок', age: '2 года', breed: 'Джек-рассел', image: '/assets/images/Jack.png' },
        { name: 'Кира', age: '3 года', breed: 'Ориент', image: '/assets/images/Orient.png' },
        { name: 'Муля', age: '1 год', breed: 'Шотландская', image: '/assets/images/Scotland.png' },
        { name: 'Джек', age: '3 месяца', breed: 'Мальтипу', image: '/assets/images/Maltipu.png' },
      ],
    }
  },
};
</script>

<style scoped>
.home-page {
  background: #F5F1ED;
  font-family: 'Montserrat', sans-serif;
  color: #3D2C25;
  display: flex;
  flex-direction: column;
  gap: 80px; 
}

section {
  padding: 0 160px;
}

/* ================= HERO =============== */
.hero {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 408px;
  background: #E4DBD2;
  padding: 0 160px; 
}
.hero-left h1 {
  font-size: 96px;
  font-weight: 800;
  line-height: 0.85;
  margin: 0;
}
.hero-left p {
  margin-top: 24px;
  font-size: 24px;
}
.hero-right img {
  width: 520px;
}

/* ============== МИССИЯ ============== */
.mission-inner {
  display: flex;
  background: #D6CFC6;
  border-radius: 16px;
  overflow: hidden; 
  height: 360px; 
  padding: 0; 
}

.mission-img {
  flex: 0 0 20%; 
  position: relative;
}

.mission-img img {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover; 
}

.mission-text {
  flex: 1;
  padding: 40px; 
  display: flex;
  flex-direction: column;
  justify-content: center;
  font-size: 20px;
}

.mission-text h2 {
  font-size: 48px;
  margin: 0 0 20px 0;
}

/* ============== ПИТОМЦЫ ============== */
.pets-title {
  font-size: 48px;
  text-align: center;
  margin: 0 0 40px 0;
  color: #3D2C25;
}

.pets-bg {
  background: #D6CFC6; 
  padding: 40px;
  border-radius: 16px;
}

.pets-grid {
  display: flex;
  justify-content: center;
  gap: 40px;
}

.pet-card {
  width: 300px;
  background: #FFFFFF;
  border-radius: 15px;
  overflow: hidden;
}

.pet-img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.pet-info {
  padding: 16px;
  text-align: center;
}

.pet-info h3 {
  margin: 0 0 10px 0;
  font-size: 20px;
}

.btn-more {
  margin-top: 12px;
  padding: 10px 16px;
  border-radius: 15px;
  background-color: #FFFFFF;
  border: #4d4d4d 1px solid;
}

/* ===== VOLUNTEER CTA ===== */
.volunteer {
  height: 100%;
  background: url('/assets/images/Volont.png') center/cover no-repeat;
  min-height: 595px;
  display: flex;
  align-items: center;
}
.volunteer-inner {
  background: rgba(255,255,255,0.85);
  padding: 40px;
  border-radius: 16px;
  width: 900px;
  min-height: 300px;
  text-align: center;

}
.volunteer-text h2 {
  margin-top: 50px;
  font-size: 80px;
}

.volunteer-text p {
  font-size: 30px;
  margin-top: -50px;
}

.btn-contact {
  padding: 10px 80px ;
  font-size: 25px;
  background-color: #549719;
  color: #ffffff;
  border-radius: 15px;
  border: none;
}

/* ===== ФОРМА ===== */
/* === FORM SECTION === */
.contact {
  display: flex;
  justify-content: center;
}

.contact-card {
  width: 640px;
  background: #D7E6D2;
  padding: 48px;
  border-radius: 16px;
  text-align: center; /* центрируем заголовок и кнопку */
}

.contact-card h2 {
  font-size: 40px;
  font-weight: 700;
  margin: 0 0 32px;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 24px; /* ровные отступы между элементами */
}

.contact-form input,
.contact-form textarea {
  width: calc(100% - 40px);  /* одинаковые отступы слева и справа */
  padding: 16px 20px;        /* внутренний отступ */
  font-size: 18px;
  border: 1px solid #C5C5C5;
  border-radius: 12px;
  background: #fff;
  outline: none;
  margin: 0 auto; /* центрируем поля */
}

.contact-form textarea {
  min-height: 140px;
  resize: none;
}

.btn-send {
  display: inline-block;
  margin: 0 auto;
  margin-top: 20px;
  padding: 14px 32px;
  background: #4DA12B;
  color: white;
  border: none;
  border-radius: 12px;
  font-size: 18px;
  cursor: pointer;
  transition: 0.2s;
}

.btn-send:hover {
  opacity: 0.9;
}

</style>
