---
layout: false
---

<script setup>
import { onMounted } from 'vue'
import { useRouter } from 'vitepress'

const router = useRouter()

onMounted(() => {
  router.go(navigator.language.startsWith('zh') ? '/zh-CN/' : '/en/')
})
</script>

<main class="language-entry">
  <h1>AsNumpy</h1>
  <nav aria-label="Documentation languages">
    <a href="/en/" lang="en">English</a>
    <a href="/zh-CN/" lang="zh-CN">简体中文</a>
  </nav>
</main>

<style scoped>
.language-entry {
  max-width: 32rem;
  margin: 4rem auto;
  padding: 0 1.5rem;
}

.language-entry nav {
  display: flex;
  gap: 1.5rem;
  margin-top: 1rem;
}

.language-entry a {
  color: var(--vp-c-brand-1);
  text-decoration: underline;
}
</style>
