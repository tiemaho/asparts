
<template>
  <div id="app">
    <!-- Верхний блок с ASP -->
    <div class="asp-header">
      <div class="asp-container">
        <div class="asp-logo">ASP</div>
        <div class="asp-tagline">У ОРИГИНАЛА НЕТ АНАЛОГОВ</div>
      </div>
    </div>

    <!-- Hero-секция с фоном из машины -->
    <header class="hero-section">
      <!-- Фоновое изображение -->
      <div class="hero-background"></div>
      
      <!-- Затемнение для лучшей читаемости -->
      <div class="hero-overlay"></div>
      
      <div class="hero-content">
        <h1 class="hero-title" data-aos="fade-down">
          <span class="gradient-text">Автозапчасти для вашего автомобиля </span>
        </h1>
        <p class="hero-subtitle" data-aos="fade-up" data-aos-delay="200">
          Оригинальные запчасти с доставкой по всему Казахстану
        </p>
        <div class="cta-buttons" data-aos="zoom-in" data-aos-delay="400">
          <a href="#contact" class="btn-primary">Связаться с нами</a>
          <a href="#brands" class="btn-secondary">Наши бренды</a>
        </div>
      </div>
      
      <!-- Анимированные элементы -->
      <div class="hero-particles">
        <div class="particle" v-for="i in 15" :key="i" :style="particleStyle(i)"></div>
      </div>
      
      <div class="floating-plate" data-aos="fade-in" data-aos-delay="600">
        <div class="plate-content">
          <span class="plate-text">🚚 Отправка по всему Казахстану</span>
          <span class="plate-badge">Быстро</span>
        </div>
      </div>
    </header>

    <!-- Секция брендов -->
    <section id="brands" class="brands-section">
      <div class="container">
        <h2 class="section-title" data-aos="fade-up">Наши бренды</h2>
        <p class="section-subtitle" data-aos="fade-up" data-aos-delay="100">
          Оригинальные запчасти от официальных поставщиков и дистрибьюторов
        </p>
        
        <div class="brands-grid">
          <div 
            v-for="(brand, index) in brands" 
            :key="brand.id"
            class="brand-card"
            :data-aos="'fade-up'"
            :data-aos-delay="100 + (index * 50)"
            @mouseenter="hoverBrand = brand.id"
            @mouseleave="hoverBrand = null"
          >
            <div class="brand-card-inner" :class="{ 'hovered': hoverBrand === brand.id }">
              <div class="brand-logo">
                <div class="text-logo" :style="brand.gradient">
                  {{ brand.logoText }}
                </div>
              </div>
              <div class="brand-info">
                <h3 class="brand-name">{{ brand.name }}</h3>
                <div class="brand-stats">
                  <span class="stat">🎯 {{ brand.parts }}+ запчастей</span>
                </div>
                <p class="brand-description">{{ brand.description }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Секция контактов и моя логика  -->
    <section id="contact" class="contact-section">
      <div class="container">
        <div class="contact-header" data-aos="fade-up">
          <h2 class="section-title">Свяжитесь с нами</h2>
          <p class="section-subtitle">Мы в Алматы, отправляем по всему Казахстану</p>
        </div>
        
        <div class="contact-content">
          <div class="contact-info" data-aos="fade-right">
            <div class="contact-card">
              <div class="contact-card-header">
                <div class="contact-icon">📍</div>
                <h3>Наш адрес</h3>
              </div>
              <div class="contact-card-body">
                <p><strong>Казахстан, г. Алматы</strong></p>
                <p>проспект Сейфуллина 312, 2 этаж 10 кабинет</p>
                <p class="contact-note">Самовывоз доступен</p>
              </div>
            </div>
            
            <div class="contact-card">
              <div class="contact-card-header">
                <div class="contact-icon">📞</div>
                <h3>Телефон</h3>
              </div>
              <div class="contact-card-body">
                <a href="tel:+77751455559" class="contact-phone">
                  +7 (775) 145-55-59
                </a>
                <p class="contact-note">Звоните с 9:00 до 20:00</p>
              </div>
            </div>
            
            <div class="contact-card">
              <div class="contact-card-header">
                <div class="contact-icon">🚚</div>
                <h3>Доставка</h3>
              </div>
              <div class="contact-card-body">
                <p><strong>По всему Казахстану</strong></p>
                <p>• Курьерская доставка</p>
                <p>• Транспортные компании</p>
                <p>• Самовывоз из Алматы</p>
              </div>
            </div>
          </div>
          
          <div class="whatsapp-section" data-aos="fade-left">
            <div class="whatsapp-card">
              <div class="whatsapp-header">
                <div class="whatsapp-icon">
                  <div class="wa-bubble">💬</div>
                </div>
                <div class="whatsapp-title">
                  <h3>WhatsApp</h3>
                  <p class="whatsapp-subtitle">Быстрый способ связи</p>
                </div>
              </div>
              
              <div class="whatsapp-info">
                <p class="whatsapp-desc">
                  Напишите нам в WhatsApp для быстрого подбора запчастей и консультации
                </p>
                
                <a 
                  href="https://wa.me/77751455559" 
                  target="_blank" 
                  class="whatsapp-button"
                >
                  <span class="wa-button-icon">📱</span>
                  <span class="wa-button-text">Написать в WhatsApp</span>
                  <span class="wa-button-arrow">→</span>
                </a>
                
                <div class="whatsapp-features">
                  <div class="feature">
                    <span class="feature-icon">⚡</span>
                    <span>Ответ в течение 5 минут</span>
                  </div>
                  <div class="feature">
                    <span class="feature-icon">📸</span>
                    <span>Присылайте VIN код автомобиля</span>
                  </div>
                  <div class="feature">
                    <span class="feature-icon">💰</span>
                    <span>Узнайте цену сразу</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Футер с ASP -->
    <footer class="footer">
      <div class="asp-footer">
        <div class="asp-footer-content">
          <div class="asp-footer-logo">ASP</div>
          <div class="asp-footer-text">
            <h3>Автозапчасти от ASP</h3>
            
          </div>
        </div>
      </div>
      
      <div class="footer-main">
        <div class="container">
          <div class="footer-content">
            <div class="footer-brand">
              <h2 class="footer-logo">AutoParts<span class="logo-dot">.</span></h2>
              <p class="footer-tagline">Качество для дорог Казахстана</p>
              <p class="footer-location">📍 Алматы, Казахстан</p>
            </div>
            
            <div class="footer-links">
              <div class="footer-column">
                <h3>Бренды</h3>
                <a href="#brands">Toyota</a>
                <a href="#brands">Hyundai</a>
                <a href="#brands">LI Auto</a>
                <a href="#brands">Lexus</a>
                <a href="#brands">KIA</a>
                <a href="#brands">Land Rover</a>
              </div>
              
              <div class="footer-column">
                <h3>Информация</h3>
                <a href="#contact">Контакты</a>
                <a href="#">Доставка</a>
                <a href="#">Оплата</a>
                <a href="#">Гарантия</a>
              </div>
              
              <div class="footer-column">
                <h3>Контакты</h3>
                <a href="tel:+77751455559">+7 (775) 145-55-59</a>
                <a href="https://wa.me/77751455559" target="_blank">WhatsApp</a>
                <span>Алматы, Казахстан</span>
              </div>
            </div>
          </div>
          
          <div class="footer-bottom">
            <p class="copyright">© 2024 AutoParts Казахстан. Все права защищены.</p>
            <p class="footer-note">Отправка запчастей по всему Казахстану</p>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import AOS from 'aos'
import 'aos/dist/aos.css'

const hoverBrand = ref(null)

// Генерация стилей для частиц
const particleStyle = (index) => {
  const size = Math.random() * 4 + 2
  const left = Math.random() * 100
  const top = Math.random() * 100
  const delay = Math.random() * 5
  const duration = Math.random() * 10 + 10
  
  return {
    width: `${size}px`,
    height: `${size}px`,
    left: `${left}%`,
    top: `${top}%`,
    animationDelay: `${delay}s`,
    animationDuration: `${duration}s`
  }
}

// Данные брендов
const brands = ref([
  {
    id: 'toyota',
    name: 'Toyota',
    logoText: 'TOYOTA',
    gradient: 'background: linear-gradient(135deg, #EB0A1E 0%, #9B0000 100%)',
    parts: 10000,
    description: 'Оригинальные запчасти для всех моделей'
  },
  {
    id: 'hyundai',
    name: 'Hyundai',
    logoText: 'HYUNDAI',
    gradient: 'background: linear-gradient(135deg, #002C5F 0%, #0066CC 100%)',
    parts: 16000,
    description: 'Оригинальные запчасти для всех моделей'
  },
  {
    id: 'li',
    name: 'LI Auto',
    logoText: 'LI',
    gradient: 'background: linear-gradient(135deg, #000000 0%, #333333 100%)',
    parts: 3000,
    description: 'Оригинальные запчасти для всех моделей'
  },
  {
    id: 'lexus',
    name: 'Lexus',
    logoText: 'LEXUS',
    gradient: 'background: linear-gradient(135deg, #1C1C1C 0%, #4A4A4A 100%)',
    parts: 10000,
    description: 'Оригинальные запчасти для всех моделей'
  },
  {
    id: 'kia',
    name: 'KIA',
    logoText: 'KIA',
    gradient: 'background: linear-gradient(135deg, #C21A30 0%, #E63946 100%)',
    parts: 15000,
    description: 'Оригинальные запчасти для всех моделей'
  },
  {
    id: 'landrover',
    name: 'Land Rover',
    logoText: 'LAND ROVER',
    gradient: 'background: linear-gradient(135deg, #005A2B 0%, #008744 100%)',
    parts: 10000,
    description: 'Оригинальные запчасти для всех моделей'
  }
])

// Инициализация AOS
onMounted(() => {
  AOS.init({
    duration: 800,
    offset: 50,
    once: true,
    easing: 'ease-out-cubic'
  })
})
</script>

<style scoped>
/* Базовые стили */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Inter', 'Segoe UI', system-ui, sans-serif;
}

body {
  background: #0f172a;
  color: #f8fafc;
  line-height: 1.6;
  margin: 0px;
}

#app {
  max-width: 100vw;
  overflow-x: hidden;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Верхний блок ASP */
.asp-header {
  background: rgba(15, 23, 42, 0.95);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(59, 130, 246, 0.2);
  padding: 20px 0;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
}

.asp-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
}

.asp-logo {
  font-size: 2.5rem;
  font-weight: 900;
  background: linear-gradient(45deg, #3b82f6, #8b5cf6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: 2px;
}

.asp-tagline {
  font-size: 1.1rem;
  color: #94a3b8;
  font-weight: 300;
  border-left: 2px solid rgba(59, 130, 246, 0.3);
  padding-left: 20px;
}

/* Hero секция с фоном */
.hero-section {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 120px 20px 100px;
  position: relative;
  overflow: hidden;
}

/* Фоновое изображение разобранной машины */
.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image: url('./assets/sss.jpg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  z-index: 1;
}

/* Затемнение для читаемости текста */
.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    135deg,
    rgba(15, 23, 42, 0.9) 0%,
    rgba(15, 23, 42, 0.7) 50%,
    rgba(15, 23, 42, 0.9) 100%
  );
  z-index: 2;
}

.hero-content {
  position: relative;
  z-index: 3;
  max-width: 800px;
  padding: 40px;
  background: rgba(15, 23, 42, 0.4);
  backdrop-filter: blur(20px);
  border-radius: 24px;
  border: 1px solid rgba(59, 130, 246, 0.2);
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.5);
}

.hero-title {
  font-size: 4rem;
  font-weight: 900;
  margin-bottom: 1.5rem;
  line-height: 1.1;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
}

.gradient-text {
  background: linear-gradient(45deg, #3b82f6, #8b5cf6, #ec4899);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-size: 200% auto;
  animation: gradient 3s ease infinite;
}

@keyframes gradient {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

.hero-subtitle {
  font-size: 1.4rem;
  color: #e2e8f0;
  max-width: 600px;
  margin: 0 auto 3rem;
  line-height: 1.6;
  font-weight: 300;
  text-shadow: 0 1px 5px rgba(0, 0, 0, 0.5);
}

.cta-buttons {
  display: flex;
  gap: 20px;
  justify-content: center;
  flex-wrap: wrap;
  margin-top: 2rem;
}

.btn-primary, .btn-secondary {
  padding: 18px 40px;
  border-radius: 12px;
  font-size: 1.1rem;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 2px solid transparent;
  position: relative;
  overflow: hidden;
}

.btn-primary {
  background: linear-gradient(135deg, #3b82f6, #2563eb);
  color: white;
  box-shadow: 0 10px 30px rgba(59, 130, 246, 0.4);
}

.btn-primary::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: 0.5s;
}

.btn-primary:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 40px rgba(59, 130, 246, 0.6);
}

.btn-primary:hover::before {
  left: 100%;
}

.btn-secondary {
  background: rgba(30, 41, 59, 0.7);
  color: #3b82f6;
  border-color: rgba(59, 130, 246, 0.3);
  backdrop-filter: blur(10px);
}

.btn-secondary:hover {
  background: rgba(59, 130, 246, 0.1);
  transform: translateY(-5px);
  border-color: rgba(59, 130, 246, 0.5);
}

/* Анимированные частицы */
.hero-particles {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 2;
  pointer-events: none;
}

.particle {
  position: absolute;
  background: rgba(59, 130, 246, 0.3);
  border-radius: 50%;
  animation: floatParticle linear infinite;
}

@keyframes floatParticle {
  0% {
    transform: translateY(0) rotate(0deg);
    opacity: 0;
  }
  10% {
    opacity: 1;
  }
  90% {
    opacity: 1;
  }
  100% {
    transform: translateY(-100vh) rotate(360deg);
    opacity: 0;
  }
}

/* Плавающая плашка */
.floating-plate {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(30, 41, 59, 0.9);
  backdrop-filter: blur(15px);
  border: 1px solid rgba(59, 130, 246, 0.3);
  border-radius: 16px;
  padding: 18px 35px;
  animation: float-plate 6s ease-in-out infinite;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
  z-index: 4;
}

@keyframes float-plate {
  0%, 100% { transform: translateX(-50%) translateY(0) scale(1); }
  50% { transform: translateX(-50%) translateY(-15px) scale(1.02); }
}

.plate-content {
  display: flex;
  align-items: center;
  gap: 20px;
}

.plate-text {
  font-weight: 600;
  color: #e2e8f0;
  font-size: 1.1rem;
}

.plate-badge {
  background: linear-gradient(135deg, #10b981, #34d399);
  color: white;
  padding: 6px 16px;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 700;
  white-space: nowrap;
}

/* Секция брендов */
.brands-section {
  padding: 100px 0;
  background: #1e293b;
  position: relative;
}

.brands-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(59, 130, 246, 0.5), transparent);
}

.section-title {
  font-size: 2.8rem;
  text-align: center;
  margin-bottom: 1rem;
  color: #f8fafc;
  font-weight: 700;
}

.section-subtitle {
  text-align: center;
  color: #94a3b8;
  margin-bottom: 4rem;
  font-size: 1.2rem;
  font-weight: 300;
}

.brands-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 30px;
  margin-top: 40px;
}

.brand-card {
  perspective: 1000px;
}

.brand-card-inner {
  background: rgba(30, 41, 59, 0.8);
  border: 1px solid rgba(59, 130, 246, 0.15);
  border-radius: 20px;
  padding: 30px;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  height: 100%;
  display: flex;
  flex-direction: column;
  position: relative;
  overflow: hidden;
  backdrop-filter: blur(10px);
}

.brand-card-inner::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #3b82f6, #8b5cf6);
  transform: scaleX(0);
  transition: transform 0.4s ease;
}

.brand-card-inner.hovered {
  transform: translateY(-10px) rotateX(5deg);
  border-color: rgba(59, 130, 246, 0.4);
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.4);
}

.brand-card-inner.hovered::before {
  transform: scaleX(1);
}

.brand-logo {
  height: 100px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 25px;
}

.text-logo {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 15px;
  color: white;
  font-family: 'Arial', sans-serif;
  font-size: 2.4rem;
  font-weight: 800;
  letter-spacing: 1px;
  text-transform: uppercase;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
  transition: all 0.4s ease;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
  position: relative;
  overflow: hidden;
}

.brand-card-inner.hovered .text-logo {
  transform: scale(1.05);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.3);
}

.brand-info {
  flex: 1;
}

.brand-name {
  font-size: 1.6rem;
  margin-bottom: 15px;
  color: #e2e8f0;
  font-weight: 600;
}

.brand-stats {
  display: flex;
  justify-content: flex-start;
  margin-bottom: 15px;
}

.stat {
  color: #60a5fa;
  font-size: 1rem;
  font-weight: 500;
  padding: 6px 14px;
  background: rgba(59, 130, 246, 0.1);
  border-radius: 20px;
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.brand-description {
  color: #94a3b8;
  font-size: 1rem;
  line-height: 1.5;
  margin-top: 10px;
}

/* Секция контактов */
.contact-section {
  padding: 100px 0;
  background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
  position: relative;
}

.contact-header {
  text-align: center;
  margin-bottom: 60px;
}

.contact-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: start;
}

@media (max-width: 992px) {
  .contact-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }
}

.contact-info {
  display: flex;
  flex-direction: column;
  gap: 25px;
}

.contact-card {
  background: rgba(30, 41, 59, 0.8);
  border: 1px solid rgba(59, 130, 246, 0.15);
  border-radius: 20px;
  padding: 30px;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
}

.contact-card:hover {
  border-color: rgba(59, 130, 246, 0.4);
  transform: translateX(10px);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
}

.contact-card-header {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 20px;
}

.contact-icon {
  font-size: 2.5rem;
  width: 60px;
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(59, 130, 246, 0.1);
  border-radius: 50%;
}

.contact-card-header h3 {
  font-size: 1.4rem;
  color: #f8fafc;
  font-weight: 600;
}

.contact-card-body {
  color: #cbd5e1;
}

.contact-card-body p {
  margin-bottom: 10px;
  line-height: 1.5;
}

.contact-card-body strong {
  color: #f8fafc;
  font-weight: 600;
}

.contact-phone {
  display: block;
  font-size: 1.5rem;
  color: #60a5fa;
  text-decoration: none;
  font-weight: 700;
  margin: 15px 0;
  transition: color 0.3s ease;
}

.contact-phone:hover {
  color: #3b82f6;
}

.contact-note {
  color: #94a3b8;
  font-size: 0.95rem;
  margin-top: 10px;
  font-style: italic;
}

/* WhatsApp секция */
.whatsapp-section {
  position: sticky;
  top: 100px;
}

.whatsapp-card {
  background: rgba(30, 41, 59, 0.9);
  border: 1px solid rgba(37, 211, 102, 0.25);
  border-radius: 25px;
  padding: 35px;
  backdrop-filter: blur(10px);
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.3);
}

.whatsapp-header {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 30px;
}

.whatsapp-icon {
  position: relative;
}

.wa-bubble {
  width: 70px;
  height: 70px;
  background: linear-gradient(135deg, #25D366, #128C7E);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2.5rem;
  box-shadow: 0 10px 30px rgba(37, 211, 102, 0.4);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

.whatsapp-title h3 {
  font-size: 1.8rem;
  color: #f8fafc;
  margin-bottom: 5px;
}

.whatsapp-subtitle {
  color: #94a3b8;
  font-size: 1rem;
}

.whatsapp-info {
  display: flex;
  flex-direction: column;
  gap: 25px;
}

.whatsapp-desc {
  color: #cbd5e1;
  font-size: 1.1rem;
  line-height: 1.6;
}

.whatsapp-button {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: linear-gradient(135deg, #25D366, #128C7E);
  color: white;
  text-decoration: none;
  padding: 22px 30px;
  border-radius: 15px;
  font-weight: 600;
  font-size: 1.1rem;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 10px 30px rgba(37, 211, 102, 0.4);
}

.whatsapp-button:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 40px rgba(37, 211, 102, 0.5);
}

.wa-button-icon {
  font-size: 1.5rem;
}

.wa-button-text {
  flex: 1;
  text-align: center;
}

.wa-button-arrow {
  font-size: 1.3rem;
  opacity: 0.8;
}

.whatsapp-features {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-top: 20px;
}

.feature {
  display: flex;
  align-items: center;
  gap: 12px;
  color: #cbd5e1;
  font-size: 0.95rem;
}

.feature-icon {
  width: 35px;
  height: 35px;
  background: rgba(37, 211, 102, 0.1);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.1rem;
}

/* Футер с ASP */
.footer {
  background: #0f172a;
}

.asp-footer {
  background: linear-gradient(135deg, rgba(15, 23, 42, 0.95), rgba(30, 41, 59, 0.95));
  border-top: 1px solid rgba(59, 130, 246, 0.2);
  padding: 50px 0;
  backdrop-filter: blur(10px);
}

.asp-footer-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 30px;
  flex-wrap: wrap;
}

.asp-footer-logo {
  font-size: 4rem;
  font-weight: 900;
  background: linear-gradient(45deg, #3b82f6, #8b5cf6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: 3px;
  text-shadow: 0 10px 20px rgba(59, 130, 246, 0.3);
}

.asp-footer-text {
  text-align: center;
}

.asp-footer-text h3 {
  font-size: 2rem;
  color: #f8fafc;
  margin-bottom: 10px;
  font-weight: 700;
}

.asp-footer-text p {
  font-size: 1.2rem;
  color: #94a3b8;
  font-weight: 300;
  font-style: italic;
}

/* Основной футер */
.footer-main {
  border-top: 1px solid rgba(59, 130, 246, 0.1);
  padding: 60px 0 30px;
}

.footer-content {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 60px;
  margin-bottom: 40px;
}

@media (max-width: 768px) {
  .footer-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }
}

.footer-brand {
  display: flex;
  flex-direction: column;
}

.footer-logo {
  font-size: 2.5rem;
  font-weight: 800;
  color: #f8fafc;
  margin-bottom: 15px;
}

.logo-dot {
  color: #3b82f6;
}

.footer-tagline {
  color: #94a3b8;
  font-size: 1.1rem;
  margin-bottom: 10px;
}

.footer-location {
  color: #60a5fa;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 8px;
}

.footer-links {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 40px;
}

@media (max-width: 992px) {
  .footer-links {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 576px) {
  .footer-links {
    grid-template-columns: 1fr;
  }
}

.footer-column h3 {
  color: #f8fafc;
  font-size: 1.2rem;
  margin-bottom: 20px;
  font-weight: 600;
}

.footer-column a, .footer-column span {
  display: block;
  color: #cbd5e1;
  text-decoration: none;
  margin-bottom: 12px;
  transition: color 0.3s ease;
}

.footer-column a:hover {
  color: #3b82f6;
}

.footer-bottom {
  padding-top: 30px;
  border-top: 1px solid rgba(59, 130, 246, 0.1);
  text-align: center;
}

.copyright {
  color: #64748b;
  font-size: 0.95rem;
  margin-bottom: 10px;
}

.footer-note {
  color: #94a3b8;
  font-size: 0.9rem;
}

/* Адаптивность */
@media (max-width: 768px) {
  .asp-header {
    padding: 15px 0;
  }
  
  .asp-container {
    flex-direction: column;
    gap: 10px;
    text-align: center;
  }
  
  .asp-tagline {
    border-left: none;
    border-top: 2px solid rgba(59, 130, 246, 0.3);
    padding-left: 0;
    padding-top: 10px;
  }
  
  .hero-section {
    padding: 140px 20px 80px;
  }
  
  .hero-content {
    padding: 30px 20px;
  }
  
  .hero-title {
    font-size: 2.8rem;
  }
  
  .hero-subtitle {
    font-size: 1.1rem;
    padding: 0 10px;
  }
  
  .cta-buttons {
    flex-direction: column;
    align-items: center;
    width: 100%;
    max-width: 400px;
    margin: 0 auto;
  }
  
  .btn-primary, .btn-secondary {
    width: 100%;
    padding: 16px 20px;
  }
  
  .brands-grid {
    grid-template-columns: 1fr;
    max-width: 400px;
    margin: 0 auto;
  }
  
  .section-title {
    font-size: 2.2rem;
  }
  
  .section-subtitle {
    font-size: 1.1rem;
    padding: 0 20px;
  }
  
  .floating-plate {
    width: 90%;
    padding: 15px 20px;
  }
  
  .plate-content {
    flex-direction: column;
    gap: 10px;
    text-align: center;
  }
  
  .asp-footer-logo {
    font-size: 3rem;
  }
  
  .asp-footer-text h3 {
    font-size: 1.5rem;
  }
}

@media (max-width: 480px) {
  .hero-title {
    font-size: 2.2rem;
  }
  
  .text-logo {
    font-size: 2rem;
    height: 80px;
  }
  
  .whatsapp-button {
    padding: 18px 20px;
    font-size: 1rem;
  }
  
  .contact-phone {
    font-size: 1.3rem;
  }
  
  .asp-logo {
    font-size: 2rem;
  }
  
  .asp-footer-logo {
    font-size: 2.5rem;
  }
}







</style>