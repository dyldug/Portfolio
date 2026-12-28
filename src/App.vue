<script setup>
import SiteIcon from './components/SiteIcon.vue'
import { computed, nextTick, onMounted, onUnmounted, ref } from 'vue'

const projects = [
  { name: 'Weather Ops Dashboard', short: 'Weather Ops', type: '01 / CURRENT BUILD', category: 'Full-stack · Containers', description: 'From a weather lookup to a platform I can operate. A Vue dashboard, FastAPI backend, and persistent PostgreSQL storage, packaged with Docker Compose.', tags: ['Vue', 'FastAPI', 'PostgreSQL', 'Docker'], repo: 'weather-ops-dashboard', detail: 'Saved cities, weather lookup history, database migrations, and backend tests. GitHub Actions verifies migrations and integration tests; Trivy scans gate publishing of ARM64 and AMD64 images.', kind: 'weather' },
  { name: 'Developer Portfolio', short: 'Portfolio', type: '02 / PORTFOLIO', category: 'Frontend · GitHub Pages', description: 'A responsive Vue portfolio presenting my DevOps projects, technical background, and approach to building and operating applications.', tags: ['Vue', 'Vite', 'GitHub Pages'], repo: 'Portfolio', detail: 'Built with Vue and Vite, deployed through GitHub Actions to GitHub Pages. Includes adaptive themes, keyboard-accessible controls, and a responsive project showcase.', kind: 'portfolio' },
  { name: 'Geck Rekt', short: 'Geck Rekt', type: '03 / UPCOMING', category: 'Game delivery · CI/CD', description: 'A planned hybrid build and release pipeline for the Steam game Geck Rekt.', tags: ['GitHub Actions', 'Unity Build Automation', 'SteamPipe'], detail: 'The plan: GitHub Actions coordinates self-hosted Windows and Linux workflows and Unity cloud builds for macOS, then stages builds on Steam through SteamPipe.', steam: 'https://store.steampowered.com/app/5385750/', kind: 'geck' },
]
const selected = ref(0)
const project = computed(() => projects[selected.value])
const reduced = window.matchMedia('(prefers-reduced-motion: reduce)')
const playing = ref(!reduced.matches)
const theme = ref('light')
const contact = ref(null)
const copied = ref(false)
const copyMessage = ref('')
const copyCount = ref(0)
const copyEffect = ref('plain')
const copyFeedback = [
  { message: 'Email copied.', effect: 'plain' },
  { message: 'Copy combo! Email copied.', effect: 'spark' },
  { message: 'Pipeline passed. Email copied.', effect: 'terminal' },
  { message: 'Achievement unlocked: Clipboard Wizard. Email copied!', effect: 'gold' },
  { message: 'All systems go. Email copied!', effect: 'orbit' },
]
let timer, returnFocus, contactSession = 0
const base = import.meta.env.BASE_URL
function setTheme(value) {
  theme.value = value
  document.documentElement.dataset.theme = value
}
function toggleTheme() {
  setTheme(theme.value === 'light' ? 'dark' : 'light')
  try { localStorage.setItem('portfolio-theme', theme.value) } catch {}
}
function selectProject(index) { selected.value = index; playing.value = false }
async function openContact() {
  returnFocus = document.activeElement
  contactSession++
  copied.value = false
  copyCount.value = 0
  copyEffect.value = 'plain'
  copyMessage.value = ''
  await nextTick()
  contact.value.showModal()
}
function restoreFocus() { contactSession++; returnFocus?.focus() }
async function copyEmail() {
  const session = contactSession
  try {
    await navigator.clipboard.writeText('Dylan.dugadko@gmail.com')
    if (session !== contactSession) return
    copied.value = true
    const count = ++copyCount.value
    // Keep the first two confirmations professional; unlock styles on repeated successful copies.
    const tier = count < 3 ? 0 : count < 12 ? Math.floor(count / 3) : 1 + Math.floor((count - 12) / 3 + 3) % 4
    const feedback = copyFeedback[tier]
    copyEffect.value = feedback.effect
    copyMessage.value = feedback.message
  } catch {
    if (session !== contactSession) return
    copied.value = false
    copyEffect.value = 'plain'
    copyMessage.value = 'Please select and copy the email address above.'
  }
}
function motionChanged(e) { if (e.matches) playing.value = false }
onMounted(() => {
  let saved
  try { saved = localStorage.getItem('portfolio-theme') } catch {}
  const hour = new Date().getHours()
  setTheme(['light', 'dark'].includes(saved) ? saved : hour >= 7 && hour < 18 ? 'light' : 'dark')
  timer = setInterval(() => { if (playing.value && !document.hidden && !contact.value.open) selected.value = (selected.value + 1) % projects.length }, 8000)
  reduced.addEventListener('change', motionChanged)
})
onUnmounted(() => { clearInterval(timer); reduced.removeEventListener('change', motionChanged) })
</script>

<template>
  <a class="skip" href="#main">Skip to content</a>
  <div class="ambient" aria-hidden="true"></div>
  <header class="site-header wrap">
    <a class="wordmark" href="#" aria-label="Dylan Dugadko home"><span class="name-initial">d</span>ylan<span>.</span><span class="name-initial">d</span>ugadko<span class="cursor">_</span></a>
    <nav aria-label="Main navigation"><a href="#toolkit">Toolkit</a><a href="#projects">Projects</a><a href="#about">About</a></nav>
    <div class="header-actions"><button class="theme-toggle" @click="toggleTheme" :aria-label="`Switch to ${theme === 'light' ? 'dark' : 'light'} theme`"><SiteIcon :name="theme === 'light' ? 'moon' : 'sun'" /></button><button class="button small" @click="openContact">Let’s talk <span><SiteIcon name="arrow-up-right" /></span></button></div>
  </header>

  <main id="main" class="wrap">
    <section class="hero" aria-label="Introduction and featured projects">
      <div class="introduction">
        <p class="availability"><span></span> OPEN TO JUNIOR DEVOPS & CLOUD ROLES</p>
        <h1 class="personal-intro">Hi, I’m Dylan,<br>a junior <span>DevOps engineer.</span></h1>
        <p class="intro-copy">I build applications, connect the infrastructure, and figure out how to make the whole thing run better.</p>
        <div class="hero-actions"><button class="button primary" @click="openContact">Get in touch <SiteIcon name="arrow-up-right" /></button><a class="text-button" href="#projects">Explore my work <SiteIcon name="arrow-down" /></a></div>
        <div class="hero-note"><span class="little-star" aria-hidden="true"><SiteIcon name="asterisk" /></span><span>Always tinkering.<br><strong>Currently building with containers & cloud.</strong></span></div>
      </div>

      <div class="showcase">
        <div class="showcase-heading"><span class="mono">RECENT AND CURRENT PROJECTS</span><span class="mini-tag">{{ String(selected + 1).padStart(2, '0') }} / {{ String(projects.length).padStart(2, '0') }}</span></div>
        <div class="project-window">
          <div class="window-bar"><span class="window-dots" aria-hidden="true"><i></i><i></i><i></i></span><span>{{ project.repo || project.short }}</span><span aria-hidden="true"><SiteIcon name="arrow-up-right" /></span></div>
          <div class="preview-content">
            <Transition name="preview" mode="out-in">
              <div :key="project.kind" class="preview-panel">
                <div v-if="project.kind === 'weather'" class="weather-screenshots">
                  <a :href="`${base}weather-ops/studio.jpg`" target="_blank" rel="noreferrer"><img :src="`${base}weather-ops/studio.jpg`" alt="Weather Ops Studio theme with city forecast and saved cities" fetchpriority="high"><span>Studio theme</span></a>
                  <a :href="`${base}weather-ops/observatory.jpg`" target="_blank" rel="noreferrer"><img :src="`${base}weather-ops/observatory.jpg`" alt="Observatory theme with hourly forecast"><span>Observatory theme</span></a>
                  <a :href="`${base}weather-ops/weekly-seoul.jpg`" target="_blank" rel="noreferrer"><img :src="`${base}weather-ops/weekly-seoul.jpg`" alt="Seven-day weather forecast for Seoul"><span>Weekly forecast</span></a>
                </div>
              <div v-else-if="project.kind === 'geck'" class="portfolio-concept"><span class="mono">UPCOMING PROJECT</span><h3>Geck Rekt<span>.</span></h3><p>Local and cloud builds for a Steam game.</p><span class="concept-pill">GitHub Actions · SteamPipe</span></div>
              <div v-else class="portfolio-concept"><span class="mono">DEVELOPER PORTFOLIO</span><h3>Projects.<br>Practice. Progress<span><SiteIcon name="asterisk" /></span></h3><p>DevOps projects, infrastructure, and continuous learning.</p><span class="concept-pill">dylan.dugadko_</span></div>
              </div>
            </Transition>
          </div>
          <div class="preview-caption">{{ project.kind === 'weather' ? 'Weather Ops screenshots · Open an image to see it full-size' : project.kind === 'geck' ? 'Planned workflow · Not yet released' : 'Portfolio overview' }}</div>
        </div>
        <div class="showcase-info" aria-live="off"><div><span class="mono">{{ project.type }}</span><h2>{{ project.name }}</h2></div><a v-if="project.repo" :href="`https://github.com/dyldug/${project.repo}`" target="_blank" rel="noreferrer" class="round-link" :aria-label="`View ${project.name} on GitHub`"><SiteIcon name="arrow-up-right" /></a><a v-else-if="project.steam" :href="project.steam" target="_blank" rel="noreferrer" class="round-link" :aria-label="`View ${project.name} on Steam`"><SiteIcon name="arrow-up-right" /></a></div>
        <div class="project-controls"><div class="project-tabs" role="group" aria-label="Choose project"><button v-for="(item, i) in projects" :key="item.kind" :aria-pressed="selected === i" @click="selectProject(i)">{{ item.short }}</button></div><button class="pause" @click="playing = !playing" :aria-label="playing ? 'Pause project rotation' : 'Start project rotation'"><SiteIcon :name="playing ? 'pause' : 'play'" /></button></div>
      </div>
    </section>


    <div class="decorative-bar" aria-hidden="true">
      <span class="bar-end"></span><span class="bar-track"></span>
      <SiteIcon name="asterisk" /><span class="bar-track short"></span>
      <span class="bar-center"><i></i><i></i><i></i><i></i><i></i><i></i><i></i></span>
      <span class="bar-track short"></span><SiteIcon name="asterisk" />
      <span class="bar-track"></span><span class="bar-end"></span>
    </div>

    <section id="toolkit" class="section toolkit-section"><div class="section-heading"><div><p class="mono">01 / THE TOOLKIT</p><h2>Tools I work with<span>.</span></h2></div></div><div class="toolkit-grid"><article><div class="tool-category"><span class="tool-icon"><SiteIcon name="terminal" /></span><h3>Build & automate</h3></div><p>Linux · Bash · Python · Git<br>Jenkins · GitLab CI · GitHub Actions</p></article><article><div class="tool-category"><span class="tool-icon"><SiteIcon name="layers" /></span><h3>Package & deploy</h3></div><p>Docker · Docker Compose<br>Kubernetes · Helm · Terraform</p></article><article><div class="tool-category"><span class="tool-icon"><SiteIcon name="chart" /></span><h3>Operate & observe</h3></div><p>Azure · AWS<br>Prometheus · Grafana</p></article></div></section>


    <section id="projects" class="section projects-section">
      <div class="section-heading"><div><p class="mono">02 / SELECTED WORK</p><h2>Less talk. More building<span>.</span></h2></div><a href="https://github.com/dyldug" target="_blank" rel="noreferrer" class="text-link">All repositories <SiteIcon name="arrow-up-right" /></a></div>
      <div class="project-grid"><article v-for="(item, i) in projects" :key="item.kind" class="project-card"><div class="card-top"><span class="project-number">0{{ i + 1 }}</span><span class="mono">{{ item.kind === 'geck' ? 'UPCOMING' : 'PERSONAL PROJECT' }}</span><span aria-hidden="true"><SiteIcon :name="i === 0 ? 'sun' : 'asterisk'" /></span></div><p class="category">{{ item.category }}</p><h3>{{ item.name }}</h3><p>{{ item.description }}</p><p class="project-detail">{{ item.detail }}</p><ul class="tags"><li v-for="tag in item.tags" :key="tag">{{ tag }}</li></ul><div class="card-links"><a v-if="item.repo" :href="`https://github.com/dyldug/${item.repo}`" target="_blank" rel="noreferrer">{{ item.kind === 'weather' ? 'Weather Ops on GitHub' : 'Explore source' }} <SiteIcon name="arrow-up-right" /></a><a v-else-if="item.steam" :href="item.steam" target="_blank" rel="noreferrer">View on Steam <SiteIcon name="arrow-up-right" /></a><a href="#main" @click="selectProject(i)" :aria-label="`Preview ${item.name}`">Preview <SiteIcon name="arrow-up" /></a></div></article></div>
    </section>

    <section id="about" class="section about-section"><div class="about-art" aria-hidden="true"><div class="orbit"></div><span class="big-star"><SiteIcon name="asterisk" /></span><span class="art-label mono">CURIOSITY IS THE COMMON THREAD.</span><span class="art-sticker">build / break / learn / repeat</span></div><div class="about-copy"><p class="mono">03 / AWAY FROM THE TERMINAL</p><h2>A tinkerer, by default<span>.</span></h2><p>I like understanding how things work - and finding out what happens when I change them. That curiosity takes me from cloud infrastructure to electronics, small side projects, and flying drones.</p><p>I’m early in my DevOps career, looking for a team where I can contribute, ask good questions, and keep building practical experience.</p><div class="education"><span class="mono">EDUCATION</span><strong>DevOps Professional Program</strong><span>Sela College · 688 hours of hands-on training</span></div><div class="resume-links"><a :href="`${base}resume/Dylan-Dugadko-CV.pdf`" target="_blank" rel="noreferrer">Résumé / English <SiteIcon name="arrow-up-right" /></a><a :href="`${base}resume/Dylan-Dugadko-CV-Hebrew.pdf`" target="_blank" rel="noreferrer">עברית <SiteIcon name="arrow-up-right" /></a></div></div></section>

    <section class="contact-banner"><div><p class="mono">HAVE A ROLE OR A PROJECT IN MIND?</p><h2>Let’s build something good.</h2></div><button class="button primary" @click="openContact">Say hello <span><SiteIcon name="arrow-up-right" /></span></button><span class="banner-star" aria-hidden="true"><SiteIcon name="asterisk" /></span></section>
  </main>
  <footer class="wrap"><a class="wordmark" href="#"><span class="name-initial">d</span>ylan.<span class="name-initial">d</span>ugadko<span>_</span></a><p>Built with curiosity. And Vue.</p><div><a href="https://github.com/dyldug" target="_blank" rel="noreferrer">GitHub <SiteIcon name="arrow-up-right" /></a><a href="https://www.linkedin.com/in/dylan-dugadko" target="_blank" rel="noreferrer">LinkedIn <SiteIcon name="arrow-up-right" /></a><button class="text-button" @click="openContact">Email <SiteIcon name="arrow-up-right" /></button></div></footer>
  <dialog ref="contact" class="contact-dialog" @close="restoreFocus" @click="e => { if (e.target === contact) contact.close() }"><div class="dialog-content"><button class="dialog-close" aria-label="Close contact dialog" @click="contact.close()"><SiteIcon name="close" /></button><p class="mono">LET’S CONNECT</p><h2>Good things start<br>with hello<span>.</span></h2><a class="email-address" href="mailto:Dylan.dugadko@gmail.com">Dylan.dugadko@gmail.com</a><div class="dialog-actions"><a class="button primary" href="mailto:Dylan.dugadko@gmail.com">Open email app <SiteIcon name="arrow-up-right" /></a><button class="button copy-button" :data-copy-effect="copyEffect" aria-label="Copy email address" @click="copyEmail">{{ copied ? 'Copied' : 'Copy address' }}</button></div><p class="copy-status" role="status"><span v-if="copyMessage" :key="`${copyCount}-${copyMessage}`" class="copy-feedback" :data-copy-effect="copyEffect"><SiteIcon v-if="copied" :name="copyEffect === 'terminal' ? 'terminal' : copyEffect === 'spark' || copyEffect === 'gold' ? 'asterisk' : copyEffect === 'orbit' ? 'sun' : 'check'" />{{ copyMessage }}</span></p><div class="contact-resumes"><h3>My résumé</h3><div class="resume-links"><a :href="`${base}resume/Dylan-Dugadko-CV.pdf`" target="_blank" rel="noreferrer">English <SiteIcon name="arrow-up-right" /></a><a :href="`${base}resume/Dylan-Dugadko-CV-Hebrew.pdf`" target="_blank" rel="noreferrer">עברית <SiteIcon name="arrow-up-right" /></a></div></div></div></dialog>
</template>
