<script setup>
const profile = {
  name: '芒果🥭',
  title: '全栈前端工程师',
  summary:
    '热爱打造优雅易用的前端体验，拥有跨平台移动开发与后端服务实战经验。擅长把复杂的业务需求拆解为清晰的界面和稳定的服务。',
  location: '中国 · 上海',
  availability: '可接受远程与驻场合作',
  email: '550832876@qq.com',
  phone: '176-1078-2192',
  resumeUrl:
    'https://example.com/resume-liudong.pdf',
  socialLinks: [
    { label: 'GitHub', url: 'https://github.com/liudong', icon: 'mdi-github' },
    { label: 'LinkedIn', url: 'https://www.linkedin.com/in/liudong', icon: 'mdi-linkedin' },
    { label: '掘金', url: 'https://juejin.cn/user/liudong', icon: 'mdi-feather' }
  ]
}

const navItems = [
  { label: '关于我', target: '#about' },
  { label: '技能栈', target: '#skills' },
  { label: '经历', target: '#experience' },
  { label: '项目', target: '#projects' },
  { label: '博客', target: '#blog' },
  { label: '联系', target: '#contact' }
]

const skills = [
  {
    category: '前端开发',
    description: '构建高性能 Web 与移动端界面，关注交互细节与组件化设计。',
    items: ['Vue 3 / Pinia / Vue Router', 'React Native / Expo', 'TypeScript', 'Tailwind / UnoCSS', 'ECharts / AntV', 'Vite / Webpack']
  },
  {
    category: '后端与 DevOps',
    description: '设计 RESTful 与 GraphQL 服务，保障线上稳定与高可用。',
    items: ['Node.js / Express / NestJS', 'GraphQL / REST API', 'MySQL / MongoDB / Redis', 'CI/CD (GitHub Actions, GitLab CI)', 'Docker / Nginx', 'AWS / Vercel / 腾讯云']
  },
  {
    category: '工程实践',
    description: '追求可维护的代码与团队协作效率，注重测试与持续交付。',
    items: ['前端工程化与模块联邦', '单元测试 / E2E 测试', '性能监控与可观测性', '设计系统与 Storybook', '敏捷开发 / Scrum', '文档化与知识沉淀']
  }
]

const experiences = [
  {
    company: '自由职业前端顾问',
    role: '全栈前端工程师',
    period: '2023.03 - 至今',
    achievements: [
      '为多家创业团队定制数据可视化后台，基于 Vue3 + Vite 打造模块化组件库，交付效率提升 35%。',
      '主导 React Native 跨平台移动端的架构升级，引入 Expo Router 与 Zustand，实现 OTA 更新与灰度发布。',
      '协助建设 Node.js BFF 层，接入 GraphQL Federation 与数据缓存，接口响应速度下降 40%。'
    ]
  },
  {
    company: '上海未来科技有限公司',
    role: '前端开发工程师',
    period: '2020.07 - 2023.02',
    achievements: [
      '负责核心 SaaS 产品的前端架构演进，引入微前端与模块联邦方案，支持 5 个业务团队并行迭代。',
      '推动前端自动化测试落地，覆盖率从 35% 提升至 75%，显著降低上线回归成本。',
      '与设计与后端协作定义设计系统，基于 Figma Token 与 Storybook 打造统一的组件规范。'
    ]
  }
]

const projects = [
  {
    name: 'Nebula Mobile',
    description:
      '基于 React Native + Expo 打造的企业内部协同移动应用，覆盖任务管理、即时沟通与审批流程。',
    stack: ['React Native', 'Expo', 'TypeScript', 'Zustand', 'Firebase'],
    highlights: [
      '实现模块化动态加载与深度链接方案，平均首屏加载时间控制在 1.4s 以内。',
      '封装统一的 UI Kit 与动画交互，提高需求交付一致性。'
    ],
    link: 'https://github.com/liudong/nebula-mobile'
  },
  {
    name: 'Aurora Admin',
    description:
      '基于 Vue 3 + Vite + Element Plus 的数据可视化中台，服务于物流行业的运营决策。',
    stack: ['Vue 3', 'TypeScript', 'Element Plus', 'ECharts', 'Pinia'],
    highlights: [
      '构建插件化仪表盘系统，业务团队可自定义指标与数据源。',
      '通过异步路由与权限守卫实现多角色可视化配置。'
    ],
    link: 'https://aurora-admin.example.com'
  },
  {
    name: 'Nimbus BFF',
    description:
      'Node.js 驱动的 BFF 层，整合三方 API 与内部服务，为前端供应统一的数据接口。',
    stack: ['Node.js', 'NestJS', 'GraphQL', 'Redis', 'Jest'],
    highlights: [
      '设计数据缓存与熔断机制，关键接口可用性达 99.98%。',
      '构建自动化契约测试，确保前后端接口同步。'
    ],
    link: 'https://github.com/liudong/nimbus-bff'
  }
]

const blogPosts = [
  {
    title: 'Vue 3 组合式 API 在复杂表单中的最佳实践',
    date: '2024-09-18',
    tags: ['Vue', 'TypeScript', '表单引擎'],
    excerpt:
      '拆解复杂表单的状态管理策略，结合组合式 API 与自定义指令实现动态校验与渲染。'
  },
  {
    title: 'React Native 与 Node.js BFF 的协同演进',
    date: '2024-03-11',
    tags: ['React Native', 'Node.js', 'GraphQL'],
    excerpt:
      '分享移动端到服务端的联调经验，通过 GraphQL Federation 与 Expo Router 优化开发体验。'
  },
  {
    title: '从设计系统到组件库：一个前端团队的协作复盘',
    date: '2023-12-02',
    tags: ['Design System', 'Storybook'],
    excerpt:
      '记录与设计、产品合作打造设计系统的过程，如何确保一致性、扩展性与可维护性。'
  }
]

const contactCTA = [
  { label: '下载简历', action: () => window.open(profile.resumeUrl, '_blank'), variant: 'primary' },
  { label: '发送邮件', action: () => (window.location.href = `mailto:${profile.email}`), variant: 'outline' }
]

const scrollToSection = (selector) => {
  const el = document.querySelector(selector)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}
</script>

<template>
  <div class="page">
    <header class="hero" id="top">
      <nav class="top-nav">
        <div class="brand">{{ profile.name }}</div>
        <ul>
          <li v-for="item in navItems" :key="item.target">
            <button type="button" @click="scrollToSection(item.target)">
              {{ item.label }}
            </button>
          </li>
        </ul>
      </nav>
      <div class="hero-content">
        <div class="hero-left">
          <p class="location">{{ profile.location }} · {{ profile.availability }}</p>
          <h1>{{ profile.name }}</h1>
          <h2>{{ profile.title }}</h2>
          <p class="summary">
            {{ profile.summary }}
          </p>
          <div class="hero-actions">
            <button
              v-for="action in contactCTA"
              :key="action.label"
              class="action-button"
              :data-variant="action.variant"
              type="button"
              @click="action.action"
            >
              {{ action.label }}
            </button>
          </div>
          <div class="contact-info">
            <span>{{ profile.email }}</span>
            <span>{{ profile.phone }}</span>
          </div>
          <div class="social-links">
            <a
              v-for="social in profile.socialLinks"
              :key="social.label"
              :href="social.url"
              target="_blank"
              rel="noopener"
            >
              {{ social.label }}
            </a>
          </div>
        </div>
        <div class="hero-right">
          <div class="hero-card">
            <p class="hero-card-title">技术关键词</p>
            <ul>
              <li>Vue 3 · React Native · Node.js</li>
              <li>TypeScript · GraphQL · 微前端</li>
              <li>设计系统 · 性能优化 · DevOps</li>
            </ul>
          </div>
        </div>
      </div>
    </header>

    <main>
      <section id="about" class="section">
        <h3>关于我</h3>
        <p>
          我关注用户体验与工程效率，希望通过稳定的工程实践帮助团队快速验证与迭代业务价值。擅长跨端解决方案，能在前端、移动端与 Node.js 服务之间游刃有余，同时注重知识传递与团队协作。
        </p>
      </section>

      <section id="skills" class="section">
        <h3>技能栈</h3>
        <div class="section-grid">
          <article v-for="skill in skills" :key="skill.category" class="card">
            <h4>{{ skill.category }}</h4>
            <p class="card-description">{{ skill.description }}</p>
            <ul>
              <li v-for="item in skill.items" :key="item">{{ item }}</li>
            </ul>
          </article>
        </div>
      </section>

      <section id="experience" class="section">
        <h3>工作经历</h3>
        <div class="timeline">
          <article v-for="experience in experiences" :key="experience.company" class="timeline-item">
            <header>
              <h4>{{ experience.role }}</h4>
              <div class="company">
                <span>{{ experience.company }}</span>
                <span class="period">{{ experience.period }}</span>
              </div>
            </header>
            <ul>
              <li v-for="achievement in experience.achievements" :key="achievement">
                {{ achievement }}
              </li>
            </ul>
          </article>
        </div>
      </section>

      <section id="projects" class="section">
        <h3>代表项目</h3>
        <div class="section-grid">
          <article v-for="project in projects" :key="project.name" class="card project-card">
            <header>
              <h4>{{ project.name }}</h4>
              <a v-if="project.link" :href="project.link" target="_blank" rel="noopener">
                查看详情
              </a>
            </header>
            <p class="card-description">{{ project.description }}</p>
            <div class="tags">
              <span v-for="tech in project.stack" :key="tech">{{ tech }}</span>
            </div>
            <ul>
              <li v-for="highlight in project.highlights" :key="highlight">{{ highlight }}</li>
            </ul>
          </article>
        </div>
      </section>

      <section id="blog" class="section">
        <h3>最新文章</h3>
        <div class="section-grid blog-grid">
          <article v-for="post in blogPosts" :key="post.title" class="card blog-card">
            <header>
              <h4>{{ post.title }}</h4>
              <span class="post-date">{{ post.date }}</span>
            </header>
            <p class="card-description">{{ post.excerpt }}</p>
            <div class="tags">
              <span v-for="tag in post.tags" :key="tag">{{ tag }}</span>
            </div>
          </article>
        </div>
      </section>
    </main>

    <footer id="contact" class="footer section">
      <h3>联系我</h3>
      <p>喜欢我的项目或想要合作？欢迎通过邮件与我联系。</p>
      <div class="footer-actions">
        <button
          v-for="action in contactCTA"
          :key="`footer-${action.label}`"
          class="action-button"
          :data-variant="action.variant"
          type="button"
          @click="action.action"
        >
          {{ action.label }}
        </button>
      </div>
      <p class="footer-note">
        © {{ new Date().getFullYear() }} {{ profile.name }} · 期待与更多伙伴一起创造价值 ·
        <a
          href="https://beian.miit.gov.cn/"
          target="_blank"
          rel="noopener"
        >
          京ICP备2025149334号
        </a>
      </p>
    </footer>
  </div>
</template>

<style scoped>
.page {
  display: flex;
  flex-direction: column;
  gap: 4rem;
}

.top-nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 2rem;
}

.top-nav .brand {
  font-size: 1.125rem;
  font-weight: 600;
  letter-spacing: 0.08em;
}

.top-nav ul {
  display: flex;
  gap: 1.25rem;
  list-style: none;
  padding: 0;
  margin: 0;
}

.top-nav button {
  background: transparent;
  border: none;
  font: inherit;
  color: inherit;
  cursor: pointer;
  padding: 0.2rem 0;
  position: relative;
}

.top-nav button::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: -0.2rem;
  width: 100%;
  height: 2px;
  background: var(--color-accent);
  transform: scaleX(0);
  transform-origin: right;
  transition: transform 0.2s ease;
}

.top-nav button:hover::after {
  transform: scaleX(1);
  transform-origin: left;
}

.hero {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.hero-content {
  display: grid;
  grid-template-columns: minmax(0, 2fr) minmax(0, 1fr);
  gap: 2rem;
  align-items: start;
}

.hero-left h1 {
  font-size: clamp(2.5rem, 5vw, 3.75rem);
  margin: 0.2rem 0;
}

.hero-left h2 {
  font-size: 1.5rem;
  font-weight: 500;
  color: var(--color-muted);
  margin: 0 0 1.5rem 0;
}

.summary {
  margin-bottom: 1.5rem;
  color: var(--color-foreground);
}

.location {
  color: var(--color-muted);
  font-size: 0.95rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  margin-bottom: 1rem;
}

.action-button {
  border-radius: 999px;
  padding: 0.65rem 1.6rem;
  font-weight: 600;
  border: 1px solid transparent;
  background: var(--color-surface-stronger);
  color: var(--color-foreground-stronger);
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
}

.action-button[data-variant='primary'] {
  background: var(--color-accent);
  color: #fff;
  box-shadow: 0 10px 30px rgba(59, 130, 246, 0.2);
}

.action-button[data-variant='outline'] {
  background: transparent;
  border-color: var(--color-border);
  color: var(--color-foreground-stronger);
}

.action-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 32px rgba(15, 23, 42, 0.12);
}

.contact-info {
  display: flex;
  gap: 1.5rem;
  margin-bottom: 0.75rem;
  color: var(--color-muted);
  flex-wrap: wrap;
}

.social-links {
  display: flex;
  gap: 1.25rem;
  flex-wrap: wrap;
}

.social-links a {
  font-weight: 500;
  color: var(--color-foreground);
  transition: color 0.2s ease;
}

.social-links a:hover {
  color: var(--color-accent);
}

.hero-card {
  padding: 1.75rem;
  border-radius: 1.5rem;
  background: linear-gradient(135deg, rgba(59, 130, 246, 0.08), rgba(14, 165, 233, 0.08));
  backdrop-filter: blur(8px);
  border: 1px solid rgba(148, 163, 184, 0.2);
  box-shadow: 0 12px 30px rgba(15, 23, 42, 0.08);
}

.hero-card-title {
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 1rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--color-muted);
}

.hero-card ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  color: var(--color-foreground);
}

.section {
  display: flex;
  flex-direction: column;
  gap: 1.75rem;
}

.section > h3 {
  font-size: 1.75rem;
  margin: 0;
}

.section-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}

.card {
  padding: 1.75rem;
  border-radius: 1.25rem;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  box-shadow: 0 12px 24px rgba(15, 23, 42, 0.05);
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.card h4 {
  margin: 0;
  font-size: 1.2rem;
}

.card-description {
  margin: 0;
  color: var(--color-muted);
}

.card ul {
  margin: 0;
  padding-left: 1.1rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  color: var(--color-foreground);
}

.timeline {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.timeline-item {
  padding: 1.75rem;
  border-left: 3px solid var(--color-accent);
  background: var(--color-surface);
  border-radius: 1.25rem;
  box-shadow: 0 12px 26px rgba(15, 23, 42, 0.06);
}

.timeline-item header {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  margin-bottom: 1rem;
}

.timeline-item h4 {
  margin: 0;
}

.timeline-item .company {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: var(--color-muted);
  gap: 1rem;
  flex-wrap: wrap;
}

.timeline-item ul {
  margin: 0;
  padding-left: 1.1rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.project-card header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}

.project-card header a {
  font-size: 0.95rem;
  color: var(--color-accent);
  text-decoration: none;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tags span {
  padding: 0.25rem 0.75rem;
  border-radius: 999px;
  background: var(--color-chip);
  color: var(--color-foreground);
  font-size: 0.85rem;
}

.blog-grid {
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
}

.blog-card header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.post-date {
  color: var(--color-muted);
  font-size: 0.85rem;
}

.footer {
  text-align: center;
  padding: 3rem 1.5rem;
  border-radius: 1.5rem;
  background: linear-gradient(135deg, rgba(59, 130, 246, 0.12), rgba(14, 165, 233, 0.08));
  border: 1px solid rgba(148, 163, 184, 0.25);
  box-shadow: 0 18px 40px rgba(37, 99, 235, 0.18);
}

.footer-actions {
  display: flex;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap;
  margin: 1.5rem 0;
}

.footer-note {
  margin: 0;
  color: var(--color-muted);
  font-size: 0.9rem;
}

@media (max-width: 960px) {
  .hero-content {
    grid-template-columns: 1fr;
  }

  .hero-right {
    order: -1;
  }

  .top-nav {
    flex-direction: column;
    gap: 1rem;
  }
}

@media (max-width: 640px) {
  .top-nav ul {
    flex-wrap: wrap;
    justify-content: center;
  }

  .page {
    gap: 3rem;
  }

  .card,
  .timeline-item {
    padding: 1.25rem;
  }

  .section > h3 {
    font-size: 1.5rem;
  }
}
</style>
