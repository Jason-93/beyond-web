<script setup lang="ts">
import { ref, computed, nextTick, onMounted } from "vue";
import Cover, { type Visual } from "./Cover.vue";
type Story = {
  id: string;
  category: string;
  title: string;
  tag: string;
  intro: string;
  summary?: string;
  body: string;
  thought: string;
  source: string;
  url: string;
  date: string;
  issue: string;
  cover: Visual;
};
const items = ref<Story[]>([]),
  error = ref(false),
  page = ref("今日精选"),
  cat = ref("全部"),
  query = ref(""),
  issue = ref(""),
  saved = ref<string[]>([]),
  active = ref<Story>(),
  modal = ref<HTMLDialogElement>(),
  warning = ref("");
const pages = ["今日精选", "探索", "往期", "收藏"],
  cats = [
    "全部",
    "AI 与模型",
    "前沿科技",
    "科学与未知",
    "未来生活",
    "艺术与设计",
    "意料之外",
  ];
const issues = computed(() =>
  [...new Set(items.value.map((s) => s.issue))].sort().reverse(),
);
const today = computed(() =>
  items.value.filter((s) => s.issue === issues.value[0]),
);
const home = computed(() => page.value === pages[0]);
const pool = computed(() =>
  home.value
    ? today.value.slice(1)
    : page.value === "收藏"
      ? items.value.filter((s) => saved.value.includes(s.id))
      : page.value === "往期"
        ? items.value.filter((s) => s.issue === issue.value)
        : items.value,
);
const list = computed(() =>
  pool.value.filter(
    (s) =>
      (cat.value === "全部" || s.category === cat.value) &&
      [
        s.title.replaceAll("‑", "-"),
        s.category,
        s.intro,
        s.summary,
        s.tag,
        s.source,
        s.body,
      ]
        .join(" ")
        .toLowerCase()
        .includes(query.value.trim().replaceAll("‑", "-").toLowerCase()),
  ),
);
const surprise = computed(() =>
  list.value.find((s) => s.category === "意料之外"),
);
function go(p: string) {
  page.value = p;
  cat.value = "全部";
  query.value = "";
  issue.value = issues.value[0];
  window.scrollTo(0, 0);
}
function save(s: Story) {
  saved.value = saved.value.includes(s.id)
    ? saved.value.filter((i) => i !== s.id)
    : [...saved.value, s.id];
  try {
    localStorage.setItem("beyond", JSON.stringify(saved.value));
  } catch {
    warning.value = "当前浏览器只支持临时收藏";
  }
}
async function open(s: Story) {
  active.value = s;
  await nextTick();
  modal.value?.showModal();
  modal.value?.scrollTo(0, 0);
}
function random() {
  const a = items.value.filter((s) => s.id !== active.value?.id);
  open(a[Math.floor(Math.random() * a.length)] || items.value[0]);
}
onMounted(async () => {
  try {
    saved.value = JSON.parse(localStorage.getItem("beyond") || "[]");
  } catch {}
  try {
    items.value =
      (window as any).seed || (await (await fetch("./data/news.json")).json());
    if (!items.value.length) throw Error();
  } catch {
    error.value = true;
  }
});
</script>
<template>
  <svg style="position: absolute; width: 0; height: 0">
    <symbol id="mark" viewBox="0 0 24 24">
      <path
        d="M5 3h14v18l-7-5-7 5Z"
        stroke="currentColor"
        stroke-width="1.8"
        stroke-linejoin="round"
      />
    </symbol>
  </svg>
  <header>
    <button class="logo" @click="go(pages[0])">
      <svg width="41" height="41" viewBox="0 0 40 40">
        <ellipse
          v-for="i in 6"
          :key="i"
          cx="20"
          cy="20"
          rx="7"
          ry="19"
          :transform="'rotate(' + i * 30 + ' 20 20)'"
          stroke="#ff5126"
          stroke-width="2"
          fill="none"
        /></svg
      >界外 <b>Beyond</b>
    </button>
    <nav>
      <button
        v-for="p in pages"
        :key="p"
        @click="go(p)"
        :class="{ on: p === page }"
      >
        {{ p }}<sup v-if="p === '收藏' && saved.length">{{ saved.length }}</sup>
      </button>
    </nav>
    <button class="shuffle" @click="random" :disabled="!items.length">
      <svg
        width="19"
        height="19"
        viewBox="0 0 24 24"
        stroke="currentColor"
        stroke-width="2"
        fill="none"
      >
        <path
          d="M2 6h3c6 0 7 12 13 12h4m-4-4 4 4-4 4M2 18h3q2 0 5-4m4-5q2-3 4-3h4m-4-4 4 4-4 4"
        /></svg
      >随机发现
    </button>
  </header>
  <p role="status" v-if="warning">{{ warning }}</p>
  <main v-if="today.length">
    <template v-if="home">
      <div class="strap">
        <span>科技、科学与创造的新进展。</span
        ><small
          >{{ issues[0].replaceAll("-", " . ") }}　 /　VOL.
          {{ String(issues.length).padStart(2, "0") }}</small
        >
      </div>
      <article class="hero" v-for="s in today.slice(0, 1)" :key="s.id">
        <button class="picture" @click="open(s)" :aria-label="s.title">
          <Cover :cover="s.cover" :title="s.title" :tag="s.tag" />
        </button>
        <section>
          <small class="label">本期主打　/　FEATURE</small>
          <h1>
            <button @click="open(s)">{{ s.title }}</button>
          </h1>
          <p>{{ s.intro }}</p>
          <small
            >{{ s.category }}　 ·　 {{ s.source }}　 ·　
            {{ s.date.slice(5).replace("-", ".") }}</small
          >
          <div class="actions">
            <button class="read" @click="open(s)">阅读全文　↗</button
            ><button
              class="save"
              :aria-pressed="saved.includes(s.id)"
              aria-label="收藏主打"
              @click="save(s)"
            >
              <svg><use href="#mark" /></svg>
            </button>
          </div>
        </section>
      </article>
    </template>
    <div class="heading">
      <h2>
        {{ home ? "更多发现" : page }} <sup>{{ list.length }}</sup>
      </h2>
      <select v-if="page === '往期'" v-model="issue" aria-label="选择日期">
        <option v-for="d in issues" :key="d">{{ d }}</option>
      </select>
      <input
        v-if="!home"
        v-model="query"
        placeholder="搜索文章、领域或来源"
        aria-label="搜索"
      />
      <div class="filters">
        <button
          v-for="c in cats"
          :key="c"
          @click="cat = c"
          :class="{ chosen: c === cat }"
        >
          {{ c }}
        </button>
      </div>
    </div>
    <div class="grid">
      <article
        v-for="(s, i) in list"
        :key="s.id"
        :class="{ wide: home && surprise === s && cat === '全部' }"
        :style="{
          '--rank': (i - (surprise && i > list.indexOf(surprise) ? 1 : 0)) * 2,
        }"
      >
        <button class="picture" @click="open(s)" :aria-label="s.title">
          <Cover :cover="s.cover" :title="s.title" :tag="s.tag" />
        </button>
        <section>
          <small class="label"
            >{{ home && surprise === s ? "跳出信息茧房" : s.category }}　/　{{
              s.tag
            }}</small
          >
          <button
            class="save"
            :aria-pressed="saved.includes(s.id)"
            :aria-label="'收藏' + s.title"
            @click="save(s)"
          >
            <svg><use href="#mark" /></svg>
          </button>
          <h3>
            <button @click="open(s)">{{ s.title }}</button>
          </h3>
          <p>{{ s.intro }}</p>
          <small>{{ s.source }}　·　{{ s.date }}</small>
        </section>
      </article>
    </div>
    <p v-if="!list.length" class="empty">
      {{
        page === "收藏" && !saved.length
          ? "点文章旁的书签，把想重读的内容收在这里。"
          : "没有匹配的文章，换个分类或关键词试试。"
      }}
    </p>
    <footer>
      界外 Beyond　 /　 图片来源与授权信息见文章详情。<button @click="go(page)">
        回到顶部 ↑
      </button>
    </footer>
  </main>
  <p v-else>{{ error ? "内容加载失败，请刷新重试。" : "正在加载…" }}</p>
  <dialog ref="modal" @click.self="modal?.close()">
    <div v-if="active">
      <div class="closebar">
        <button class="close" aria-label="关闭" @click="modal?.close()">
          ×
        </button>
      </div>
      <Cover
        :cover="active.cover"
        :title="active.title"
        :tag="active.tag"
        detail
      />
      <section>
        <small class="label">{{ active.category }}　/　{{ active.tag }}</small>
        <h2>{{ active.title }}</h2>
        <small
          >{{ active.source }}　·　原文 {{ active.date }}　·　收录
          {{ active.issue }}</small
        >
        <p class="lead">{{ active.intro }}</p>
        <template v-if="active.summary">
          <h3>报道摘要</h3>
          <p class="detail">{{ active.summary }}</p>
        </template>
        <h3>{{ active.summary ? "编辑分析" : "为什么值得关注" }}</h3>
        <p class="detail">{{ active.body }}</p>
        <h3>换个角度看</h3>
        <p class="question">{{ active.thought }}</p>
        <div class="actions">
          <a
            class="read"
            :href="active.url"
            target="_blank"
            rel="noopener noreferrer"
            >前往原文 ↗</a
          ><button
            class="save"
            aria-label="收藏文章"
            :aria-pressed="saved.includes(active.id)"
            @click="save(active)"
          >
            <svg><use href="#mark" /></svg></button
          ><button @click="random">再看一篇 →</button>
        </div>
      </section>
    </div>
  </dialog>
</template>
