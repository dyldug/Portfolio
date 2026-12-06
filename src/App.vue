<script setup>
import { computed, nextTick, onMounted, onUnmounted, ref } from 'vue'

const projects = [
  { name: 'Weather Ops Dashboard', short: 'Weather Ops', type: '01 / CURRENT BUILD', category: 'Full-stack · Containers', description: 'From a weather lookup to a platform I can operate. A Vue dashboard, FastAPI backend, and persistent PostgreSQL storage, packaged with Docker Compose.', tags: ['Vue', 'FastAPI', 'PostgreSQL', 'Docker'], repo: 'weather-ops-dashboard', detail: 'Saved cities, weather lookup history, database migrations, and backend tests. CI, Kubernetes, and observability are the next stages.', kind: 'weather' },
  { name: 'Real-Time Chat', short: 'Cloud Chat', type: '02 / CLOUD PROJECT', category: 'Azure · Infrastructure as code', description: 'Exploring the infrastructure behind a chat application: a Python service with Terraform, Kubernetes, and a GitOps deployment approach on Azure.', tags: ['Azure', 'Terraform', 'Kubernetes', 'Argo CD'], repo: 'real-time-chat', detail: 'The repository brings together AKS infrastructure, Helm deployment, secret management, and application monitoring. Explore the source for implementation details.', kind: 'cloud' },
  { name: 'This little corner of the web', short: 'Portfolio', type: '03 / YOU ARE HERE', category: 'Frontend · GitHub Pages', description: 'A personal space for the things I build. Made with Vue, a little periwinkle, and the belief that a technical portfolio can have some personality.', tags: ['Vue', 'Vite', 'GitHub Pages'], repo: 'Portfolio', detail: 'Responsive layouts, time-aware themes, accessible project controls, and a showcase that puts the work first.', kind: 'portfolio' },
]
const selected = ref(0)
const project = computed(() => projects[selected.value])
const reduced = window.matchMedia('(prefers-reduced-motion: reduce)')
const playing = ref(!reduced.matches)
const theme = ref('light')
const contact = ref(null)
const copied = ref(false)
const copyMessage = ref('')
let timer, returnFocus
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
  copied.value = false
  copyMessage.value = ''
  await nextTick()
  contact.value.showModal()
}
function restoreFocus() { returnFocus?.focus() }
async function copyEmail() {
  try { await navigator.clipboard.writeText('Dylan.dugadko@gmail.com'); copied.value = true; copyMessage.value = 'Email copied.' }
  catch { copyMessage.value = 'Please select and copy the email address above.' }
}
function motionChanged(e) { if (e.matches) playing.value = false }
onMounted(() => {
  let saved
  try { saved = localStorage.getItem('portfolio-theme') } catch {}
  const hour = new Date().getHours()
  setTheme(['light', 'dark'].includes(saved) ? saved : hour >= 7 && hour < 19 ? 'light' : 'dark')
  timer = setInterval(() => { if (playing.value && !document.hidden && !contact.value.open) selected.value = (selected.value + 1) % projects.length }, 8000)
  reduced.addEventListener('change', motionChanged)
})
onUnmounted(() => { clearInterval(timer); reduced.removeEventListener('change', motionChanged) })
</script>

<template>
  <a class="skip" href="#main">Skip to content</a>
  <div class="ambient" aria-hidden="true"></div>
  <header class="site-header wrap">
    <a class="wordmark" href="#" aria-label="Dylan Dugadko home">dylan<span>.</span>dugadko<span class="cursor">_</span></a>
    <nav aria-label="Main navigation"><a href="#projects">Projects</a><a href="#toolkit">Toolkit</a><a href="#about">About</a></nav>
    <div class="header-actions"><button class="theme-toggle" @click="toggleTheme" :aria-label="`Switch to ${theme === 'light' ? 'dark' : 'light'} theme`">{{ theme === 'light' ? '☾' : '☀' }}</button><button class="button small" @click="openContact">Let’s talk <span>↗</span></button></div>
  </header>

  <main id="main" class="wrap">
    <section class="hero" aria-label="Introduction and featured projects">
      <div class="introduction">
        <p class="availability"><span></span> OPEN TO JUNIOR DEVOPS & CLOUD ROLES</p>
        <h1>Curious mind.<br>Hands-on builder.<br><span>DevOps engineer.</span></h1>
        <p class="intro-copy">Hi, I’m Dylan. I build applications, connect the infrastructure, and figure out how to make the whole thing run better.</p>
        <div class="hero-actions"><a class="button primary" href="#projects">Explore my work <span>↓</span></a><button class="text-button" @click="openContact">Get in touch ↗</button></div>
        <div class="hero-note"><span class="little-star" aria-hidden="true">✳</span><span>Always tinkering.<br><strong>Currently building with containers & cloud.</strong></span></div>
      </div>

      <div class="showcase">
        <div class="showcase-heading"><span class="mono">ON MY WORKBENCH</span><span class="mini-tag">{{ String(selected + 1).padStart(2, '0') }} / 03</span></div>
        <div class="project-window">
          <div class="window-bar"><span class="window-dots" aria-hidden="true"><i></i><i></i><i></i></span><span>{{ project.repo }}</span><span aria-hidden="true">↗</span></div>
          <Transition name="preview" mode="out-in">
            <div :key="project.kind" class="preview-content">
              <div v-if="project.kind === 'weather'" class="weather-concept">
                <div class="concept-top"><strong>weather<span> / ops</span></strong><span>CONCEPT PREVIEW</span></div>
                <div class="weather-search">⌕ <span>Explore a city</span><span>↵</span></div>
                <div class="weather-main"><div><p>ASHDOD, ISRAEL</p><strong>24<span>°</span></strong><p>A little sunshine. A lot of possibility.</p></div><div class="sun" aria-hidden="true">☀</div></div>
                <div class="weather-bottom"><span>Vue frontend</span><b>→</b><span>FastAPI</span><b>→</b><span>PostgreSQL</span></div>
              </div>
              <div v-else-if="project.kind === 'cloud'" class="cloud-concept"><span class="mono">INFRASTRUCTURE / CONCEPT</span><h3>Small messages.<br>Cloud-sized thinking.</h3><div class="architecture"><span>Git + Argo CD</span><b>↓</b><span>Azure Kubernetes</span><b>↓</b><span>Flask + PostgreSQL</span></div></div>
              <div v-else class="portfolio-concept"><span class="mono">A PERSONAL WORKSPACE</span><h3>Build things.<br>Stay curious<span>✳</span></h3><p>Code, cloud, and a few things in between.</p><span class="concept-pill">dylan.dugadko_</span></div>
            </div>
          </Transition>
          <div class="preview-caption">Illustrative {{ project.kind === 'cloud' ? 'architecture' : 'design' }} preview · Explore the implementation below</div>
        </div>
        <div class="showcase-info" aria-live="off"><div><span class="mono">{{ project.type }}</span><h2>{{ project.name }}</h2></div><a :href="`https://github.com/dyldug/${project.repo}`" target="_blank" rel="noreferrer" class="round-link" :aria-label="`View ${project.name} on GitHub`">↗</a></div>
        <div class="project-controls"><div class="project-tabs" role="group" aria-label="Choose project"><button v-for="(item, i) in projects" :key="item.repo" :aria-pressed="selected === i" @click="selectProject(i)">{{ item.short }}</button></div><button class="pause" @click="playing = !playing" :aria-label="playing ? 'Pause project rotation' : 'Start project rotation'">{{ playing ? 'Ⅱ' : '▷' }}</button></div>
      </div>
    </section>

    <div class="stack-strip" aria-label="Core technologies"><span class="mono">A FEW TOOLS I WORK WITH</span><div><span>Docker</span><i>✳</i><span>Terraform</span><i>✳</i><span>Linux</span><i>✳</i><span>Azure</span><i>✳</i><span>Python</span></div></div>

    <section id="projects" class="section projects-section">
      <div class="section-heading"><div><p class="mono">01 / SELECTED WORK</p><h2>Less talk. More building<span>.</span></h2></div><a href="https://github.com/dyldug" target="_blank" rel="noreferrer" class="text-link">All repositories ↗</a></div>
      <div class="project-grid"><article v-for="(item, i) in projects" :key="item.repo" class="project-card"><div class="card-top"><span class="project-number">0{{ i + 1 }}</span><span class="mono">{{ i === 0 ? 'IN PROGRESS' : 'PERSONAL PROJECT' }}</span><span aria-hidden="true">{{ ['☀', '⌘', '✳'][i] }}</span></div><p class="category">{{ item.category }}</p><h3>{{ item.name }}</h3><p>{{ item.description }}</p><p class="project-detail">{{ item.detail }}</p><ul class="tags"><li v-for="tag in item.tags" :key="tag">{{ tag }}</li></ul><div class="card-links"><a :href="`https://github.com/dyldug/${item.repo}`" target="_blank" rel="noreferrer">Explore source ↗</a><a href="#main" @click="selectProject(i)" :aria-label="`Preview ${item.name}`">Preview ↑</a></div></article></div>
    </section>

    <section id="toolkit" class="section toolkit-section"><div class="section-heading"><div><p class="mono">02 / THE TOOLKIT</p><h2>From local to cloud<span>.</span></h2></div><p class="section-aside">Tools I’ve worked with through<br>personal projects and hands-on training.</p></div><div class="toolkit-grid"><article><span class="tool-icon">&gt;_</span><h3>Build & automate</h3><p>Linux · Bash · Python · Git<br>Jenkins · GitLab CI · GitHub Actions</p></article><article><span class="tool-icon">⌘</span><h3>Package & deploy</h3><p>Docker · Docker Compose<br>Kubernetes · Helm · Terraform</p></article><article><span class="tool-icon">↗</span><h3>Operate & observe</h3><p>Azure · AWS<br>Prometheus · Grafana</p></article></div></section>

    <section id="about" class="section about-section"><div class="about-art" aria-hidden="true"><div class="orbit"></div><span class="big-star">✳</span><span class="art-label mono">CURIOSITY IS THE COMMON THREAD.</span><span class="art-sticker">build / break / learn / repeat</span></div><div class="about-copy"><p class="mono">03 / AWAY FROM THE TERMINAL</p><h2>A tinkerer, by default<span>.</span></h2><p>I like understanding how things work—and finding out what happens when I change them. That curiosity takes me from cloud infrastructure to electronics, small side projects, and flying drones.</p><p>I’m early in my DevOps career, looking for a team where I can contribute, ask good questions, and keep building practical experience.</p><div class="education"><span class="mono">EDUCATION</span><strong>DevOps Professional Program</strong><span>Sela College · 688 hours of hands-on training</span></div><div class="resume-links"><a :href="`${base}resume/Dylan-Dugadko-CV.pdf`" target="_blank" rel="noreferrer">Résumé / English ↗</a><a :href="`${base}resume/Dylan-Dugadko-CV-Hebrew.pdf`" target="_blank" rel="noreferrer">עברית ↗</a></div></div></section>

    <section class="contact-banner"><div><p class="mono">HAVE A ROLE OR A PROJECT IN MIND?</p><h2>Let’s build something good.</h2></div><button class="button primary" @click="openContact">Say hello <span>↗</span></button><span class="banner-star" aria-hidden="true">✳</span></section>
  </main>
  <footer class="wrap"><a class="wordmark" href="#">dylan.dugadko<span>_</span></a><p>Built with curiosity. And Vue.</p><div><a href="https://github.com/dyldug" target="_blank" rel="noreferrer">GitHub ↗</a><a href="https://www.linkedin.com/in/dylan-dugadko" target="_blank" rel="noreferrer">LinkedIn ↗</a><button class="text-button" @click="openContact">Email ↗</button></div></footer>
  <dialog ref="contact" class="contact-dialog" @close="restoreFocus" @click="e => { if (e.target === contact) contact.close() }"><div class="dialog-content"><button class="dialog-close" aria-label="Close contact dialog" @click="contact.close()">×</button><p class="mono">LET’S CONNECT</p><h2>Good things start<br>with a hello<span>.</span></h2><p>Have an opportunity, a question, or something interesting to share? Send me an email.</p><a class="email-address" href="mailto:Dylan.dugadko@gmail.com">Dylan.dugadko@gmail.com</a><div class="dialog-actions"><a class="button primary" href="mailto:Dylan.dugadko@gmail.com">Open email app ↗</a><button class="button" @click="copyEmail">{{ copied ? 'Copied ✓' : 'Copy address' }}</button></div><p class="copy-status" role="status">{{ copyMessage }}</p></div></dialog>
</template>
