<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const message = ref("SanchOS '26")

const educationData = [
  {
    level: 'College',
    img: '/images/APC.jpeg',
    alt: 'APC Logo',
    title: 'Asia Pacific College',
    years: '2025 – Present',
    line1: 'Pursuing a Bachelor of Science in Information Technology.',
    line2: 'Currently in 2nd year level.'
  },
  {
    level: 'High School (JHS – SHS)',
    img: '/images/CMSHS.jpg',
    alt: 'CMSHS Logo',
    title: 'City of Mandaluyong Science High School',
    years: '2019 – 2025',
    line1: 'Graduated With High Honors in STEM Strand',
    line2: 'Various achievements in Mathematics, Science, and Research.'
  }
]

const galleryData = {
  Gallery: [
    { src: '/images/Acheron.png', caption: 'Acheron' },
    { src: '/images/DHIL.png', caption: 'Dan Heng Imbibitor Lunae' },
    { src: '/images/JYuan.png', caption: 'Jing Yuan' },
    { src: '/images/Kazusa.jpg', caption: 'Kazusa' }
  ],
  Likes: [
    { src: '/images/Games.jpg', caption: 'Games (Currently shown: Tekken 8)' },
    { src: '/images/Anime.jpeg', caption: 'Anime (Currently shown: One Punch Man)' },
    { src: '/images/Manga.jpg', caption: 'Manga (Currently shown: Death Note)' },
    { src: '/images/Visual Novels.jpg', caption: 'Visual Novels (Currently shown: White Album 2)' },
    { src: '/images/Music.jpg', caption: 'Music (Currently shown: Kazusa Touma WA2 Soundtrack)' },
    { src: '/images/Table.jpg', caption: 'Organizing and Inventory Keeping' }
  ],
  Tinker: [
    { src: '/images/MLenovo.jpg', caption: 'My Lenovo Laptop Tinkering' },
    { src: '/images/Dell.jpg', caption: 'Old Dell Laptop Tinkering' },
    { src: '/images/Lenovo.jpg', caption: 'Lenovo Legion Tinkering' },
    { src: '/images/MDell.jpg', caption: 'My Dell Laptop Tinkering' },
    { src: '/images/2ds.jpg', caption: 'Nintendo 2DS Hardware Tinkering' },
    { src: '/images/Calc.jpg', caption: 'Casio Classwiz Tinkering' }
  ],
  'Game Achievements': [
    { src: '/images/ML1.jpg', caption: 'Mobile Legends: Bang Bang Early Season Mythical Immortal' },
    { src: '/images/CODM1.jpg', caption: 'Former Call of Duty: Mobile MP (SND) and BR (Solo) Player' },
    { src: '/images/PUBG1.jpg', caption: 'Former PUBG Mobile Amateur Scrimmages Clan Player' },
    { src: '/images/SM1.jpg', caption: 'Former Sausage Man Amateur Scrimmages Clan Player' },
    { src: '/images/PU1.jpg', caption: 'Pokémon Unite' },
    { src: '/images/PTCG.jpg', caption: 'Pokémon TCG Collection' },
    { src: '/images/HSR1.jpg', caption: 'Honkai: Star Rail Divergent Universe Highest Rank' },
    { src: '/images/HSR2.jpg', caption: 'Honkai: Star Rail Currency Wars Highest Rank' },
    { src: '/images/MLA1.jpg', caption: 'Former Mobile Legends: Adventure Server Leaderboards Player' }
  ]
}

const categories = Object.keys(galleryData)
const currentEduIndex = ref(0)
const currentCategory = ref('Gallery')
const currentIndex = ref(0)

const lightbox = ref({ open: false, src: '', caption: '' })

const currentEdu = computed(() => educationData[currentEduIndex.value])
const currentItems = computed(() => galleryData[currentCategory.value])
const currentItem = computed(() => currentItems.value[currentIndex.value])

function prevEdu() {
  currentEduIndex.value = (currentEduIndex.value - 1 + educationData.length) % educationData.length
}
function nextEdu() {
  currentEduIndex.value = (currentEduIndex.value + 1) % educationData.length
}
function selectCategory(cat) {
  currentCategory.value = cat
  currentIndex.value = 0
}
function prevGallery() {
  const len = currentItems.value.length
  currentIndex.value = (currentIndex.value - 1 + len) % len
}
function nextGallery() {
  const len = currentItems.value.length
  currentIndex.value = (currentIndex.value + 1) % len
}
function openLightbox(src, caption) {
  lightbox.value = { open: true, src, caption }
}
function closeLightbox() {
  lightbox.value.open = false
}
function onKeydown(e) {
  if (e.key === 'Escape') closeLightbox()
}

onMounted(() => window.addEventListener('keydown', onKeydown))
onUnmounted(() => window.removeEventListener('keydown', onKeydown))
</script>

<template>
  <video class="bg-video" autoplay muted loop playsinline>
    <source src="/videos/mybg.mp4" type="video/mp4" />
  </video>
  <div class="bg-overlay"></div>

  <header class="site-header">
    <div class="header-left">
      <div class="main-header">{{ message }}</div>
      <audio class="bg-audio" controls loop preload="metadata">
        <source src="/audios/bgmusic.mp3" type="audio/mpeg" />
      </audio>
    </div>
    <span class="subtitle">Start // Personal Profile</span>
  </header>

  <main class="metro-grid">
    <section class="tile tile-about" style="--tile-color: #00ABA9;">
      <div class="tile-header"><h2>About Me</h2></div>
      <div class="tile-body about-trio">
        <div class="about-item">
          <img src="/images/Me.jpg" alt="Me" class="about-square-img" />
          <div class="about-label"><span>Le Pic of Me</span></div>
        </div>
        <div class="about-item">
          <img src="/images/MBTI.png" alt="INTP-T 5W6" class="about-square-img" />
          <div class="about-label"><span>INTP-T</span><span>5W6</span></div>
        </div>
        <div class="about-item">
          <img src="/images/Zodiac.png" alt="June Gemini" class="about-square-img" />
          <div class="about-label"><span>June</span><span>Gemini</span></div>
        </div>
      </div>
    </section>

    <section class="tile tile-education" style="--tile-color: #2D89EF;">
      <div class="tile-header edu-header-bar">
        <h2>Education &amp; Course</h2>
        <span class="edu-counter">{{ currentEduIndex + 1 }}/{{ educationData.length }}</span>
      </div>
      <div class="tile-body edu-carousel-wrapper">
        <button class="edu-nav-btn" aria-label="Previous education" @click="prevEdu">&#10094;</button>
        <div class="edu-layout">
          <img
            :src="currentEdu.img"
            :alt="currentEdu.alt"
            class="edu-img"
            @click="openLightbox(currentEdu.img, `${currentEdu.title} (${currentEdu.years})`)"
          />
          <div class="edu-text">
            <span class="edu-level-badge">{{ currentEdu.level }}</span>
            <p class="course-title">{{ currentEdu.title }}</p>
            <p><strong>{{ currentEdu.years }}</strong></p>
            <p>{{ currentEdu.line1 }}</p>
            <p>{{ currentEdu.line2 }}</p>
          </div>
        </div>
        <button class="edu-nav-btn" aria-label="Next education" @click="nextEdu">&#10095;</button>
      </div>
    </section>

    <section class="tile tile-experience" style="--tile-color: #DA532C;">
      <div class="tile-header"><h2>IT Experience</h2></div>
      <div class="tile-body">
        <p><strong>Languages:</strong> HTML, CSS, JavaScript, Java, Python, Flutter</p>
        <p><strong>Tools &amp; Databases:</strong> OutSystems, Cisco Packet Tracer, MySQL</p>
      </div>
    </section>

    <section class="tile tile-goals" style="--tile-color: #603CBA;">
      <div class="tile-header goals-header"><h2>Goals in Life</h2></div>
      <div class="tile-body goals-layout">
        <img src="/images/Dog Question.jpg" alt="Goal" class="goal-img" />
        <div class="goal-text-box">
          <p>To graduate, give my mom a good life, have a family of my own, be successful, happy, and content when I grow old, and do more good deeds.</p>
        </div>
      </div>
    </section>

    <section class="tile tile-hobbies" style="--tile-color: #00A300;">
      <div class="hobbies-content">
        <span class="tag-badge">The things I enjoy doing &amp; engaging</span>
        <h2>Hobbies &amp; Interests</h2>
        <p class="hobbies-desc">
          Gaming, tinkering with gadgets, studying hardware and software, organizing and inventory keeping, sleeping, eating, Japanese media and culture, listening to various genres of music, and cleaning.
        </p>
        <div class="category-nav" role="tablist">
          <button
            v-for="cat in categories"
            :key="cat"
            class="nav-pill"
            :class="{ active: currentCategory === cat }"
            :data-category="cat"
            @click="selectCategory(cat)"
          >
            {{ cat }}
          </button>
        </div>
      </div>

      <div class="hobbies-viewer">
        <div class="carousel-frame" @click="openLightbox(currentItem.src, currentItem.caption)">
          <button class="carousel-btn prev-btn" aria-label="Previous image" @click.stop="prevGallery">&#10094;</button>
          <img :src="currentItem.src" :alt="currentItem.caption" title="Click to enlarge" />
          <button class="carousel-btn next-btn" aria-label="Next image" @click.stop="nextGallery">&#10095;</button>
          <div class="image-caption-overlay">{{ currentItem.caption }}</div>
        </div>
        <p class="showing-label">
          Showing: <span>{{ currentCategory }}</span> (<span>{{ currentIndex + 1 }}/{{ currentItems.length }}</span>) &bull; Click image to enlarge
        </p>
      </div>
    </section>
  </main>

  <div class="simple-lightbox" :class="{ open: lightbox.open }" @click.self="closeLightbox">
    <span class="simple-lightbox-close" @click="closeLightbox">&times;</span>
    <img :src="lightbox.src" alt="Enlarged Image" />
    <p>{{ lightbox.caption }}</p>
  </div>
</template>