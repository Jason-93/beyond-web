<script setup lang="ts">
import Editorial from "./Editorial.vue";
import { computed, ref, watch, useId } from "vue";
export type Visual = {
  theme: string;
  focus?: string;
  label?: string;
  kind?: string;
  src?: string;
  credit?: string;
  source?: string;
  license?: string;
  terms?: string;
  caption?: string;
};
const props = defineProps<{
  cover: Visual;
  title: string;
  tag: string;
  detail?: boolean;
}>();
const broken = ref(false),
  id = useId();
watch(
  () => props.cover,
  () => (broken.value = false),
);
const photo = computed(() => props.cover.src && !broken.value);
const t = computed(() => props.cover.theme);
</script>
<template>
  <img
    v-if="photo"
    :src="cover.src"
    :style="{ objectPosition: cover.focus }"
    referrerpolicy="no-referrer"
    class="art"
    :class="{
      contain: cover.license?.includes('ND') || cover.src?.endsWith('png'),
    }"
    :alt="cover.caption"
    @error="broken = true"
    :loading="detail ? 'eager' : 'lazy'"
  />
  <svg
    v-else
    viewBox="0 0 800 540"
    preserveAspectRatio="xMidYMid slice"
    role="img"
    :aria-label="title + ' · 原创示意图'"
    class="art"
  >
    <defs>
      <linearGradient :id="id + 'sky'" x2=".85" y2="1">
        <stop stop-color="#1469ff" />
        <stop offset=".55" stop-color="#92caff" />
        <stop offset="1" stop-color="#fbdfed" />
      </linearGradient>
      <linearGradient :id="id + 'dark'" x2=".9" y2="1">
        <stop stop-color="#111427" />
        <stop offset="1" stop-color="#274d67" />
      </linearGradient>
      <pattern
        :id="id + 'grid'"
        width="56"
        height="32"
        patternUnits="userSpaceOnUse"
      >
        <path d="M0 0L56 32M0 32L56 0" stroke="#76ded5" opacity=".32" />
      </pattern>
    </defs>
    <g v-if="t === 'astra'">
      <rect width="800" height="540" :fill="'url(#' + id + 'dark)'" />
      <g transform="translate(400 270) rotate(-23)">
        <ellipse
          v-for="i in 98"
          :key="i"
          fill="none"
          stroke-width="1.45"
          :stroke="i < 49 ? '#93fbd9' : '#99a5ff'"
          :rx="221 + i * 1.16"
          :ry="130 + i * 0.34"
          :transform="'rotate(' + (i * 1.38 - 67) + ')'"
        />
      </g>
      <g fill="white" text-anchor="middle" font-family="Arial">
        <text x="400" y="274" font-size="56" font-weight="bold">GPT-6.3</text>
        <text x="405" y="314" font-size="18" letter-spacing="10">ASTRA</text>
      </g>
    </g>
    <g v-else-if="t === 'decision'">
      <rect width="800" height="540" fill="#e7f1ff" />
      <path
        v-for="i in 5"
        :key="i"
        :d="
          'M-10 190 H265 Q390 190 456 ' +
          (i * 56 - 2) +
          ' T850 ' +
          (i * 71 - 85)
        "
        fill="none"
        :stroke="['#437bf7', '#9cbffa', '#f45a4b', '#fabd20', '#199969'][i - 1]"
        stroke-width="12"
      />
      <path
        d="M260 80Q260 188 148 190Q260 190 260 300Q260 190 372 190Q260 190 260 80"
        fill="#1651e8"
      />
      <text
        x="65"
        y="415"
        font-size="76"
        font-family="Arial"
        letter-spacing="-4"
        fill="#172849"
      >
        Gemini Decision 2
      </text>
    </g>
    <g v-else-if="t === 'kimi'">
      <rect width="800" height="540" fill="#161616" />
      <g
        v-for="i in 14"
        :key="i"
        :transform="'translate(' + (i * 17 - 40) + ' 0)'"
      >
        <path
          d="M130 40L-70 270L130 500M460 40L660 270L460 500"
          fill="none"
          stroke="#4779ff"
          stroke-width="5"
        />
      </g>
      <rect x="195" y="179" width="410" height="180" fill="#161616" />
      <text
        x="400"
        y="267"
        fill="white"
        text-anchor="middle"
        font-size="70"
        font-weight="700"
      >
        Kimi K3.1
      </text>
      <text
        x="400"
        y="320"
        text-anchor="middle"
        fill="#80a8ff"
        font-size="23"
        letter-spacing="6"
      >
        PRO / COPILOT
      </text>
    </g>
    <g v-else-if="t === 'code'">
      <rect width="800" height="540" fill="#ad96ee" />
      <rect x="95" y="86" width="610" height="368" rx="24" fill="#21202b" />
      <circle
        v-for="i in 3"
        :key="i"
        :cx="107 + i * 24"
        cy="120"
        r="7"
        :fill="['#fa7272', '#ffd468', '#6dd989'][i - 1]"
      />
      <g font-family="monospace" font-size="28" fill="#f9f4ff">
        <text x="140" y="202">$ copilot</text>
        <text x="140" y="260" fill="#bba4ff">› run tests --cloud</text>
        <text x="140" y="366" fill="#87f9c4">✓ tests passed</text>
      </g>
      <path
        d="M580 312H673C760 312 752 216 701 211C684 112 556 148 558 218C492 228 505 312 580 312"
        fill="#fff"
      />
    </g>
    <g v-else-if="t === 'simulation'">
      <rect width="800" height="540" fill="#112939" />
      <rect width="800" height="540" :fill="'url(#' + id + 'grid)'" />
      <g
        v-for="(pos, i) in ['110 240', '380 120', '424 330']"
        :key="pos"
        :transform="'translate(' + pos + ')'"
        stroke="#c2faf4"
        stroke-width="2"
      >
        <path
          d="M0 0L120 -65 240 0 120 65Z"
          :fill="i === 1 ? '#cdf648' : '#80ccc6'"
        />
        <path d="M0 0V115L120 180V65Z" fill="#368f93" />
        <path d="M240 0V115L120 180V65Z" fill="#194b5d" />
      </g>
      <path
        d="M240 210V113L356 50M630 293L727 240V120"
        stroke="#caff33"
        stroke-width="5"
        fill="none"
        stroke-dasharray="9 8"
      />
    </g>
    <g v-else-if="t === 'rotation'">
      <rect width="800" height="540" fill="#d6bca4" />
      <path d="M90 540V320Q90 125 400 0Q710 125 710 320V540" fill="#947863" />
      <path
        d="M140 540V320Q140 150 400 54Q660 150 660 320V540"
        fill="#2c2524"
      />
      <rect
        v-for="i in 18"
        :key="i"
        x="258"
        y="148"
        width="284"
        height="284"
        :transform="'rotate(' + i * 4 + ' 400 290)'"
        fill="none"
        stroke="#ff5929"
        stroke-width="6"
      />
    </g>
    <g v-else-if="t === 'slide'">
      <rect width="800" height="540" fill="#ffb51e" />
      <g transform="rotate(-14 400 290)">
        <circle
          cx="588"
          cy="124"
          r="99"
          stroke="#525259"
          stroke-width="17"
          fill="none"
        />
        <rect x="212" y="94" width="370" height="370" rx="32" fill="#24232a" />
        <rect x="241" y="121" width="316" height="317" rx="18" fill="#fff9ed" />
        <path d="M275 185H524V366H275Z" fill="#95c4e1" />
        <circle cx="456" cy="243" r="39" fill="#ff682e" />
        <path d="M275 362V314L365 241L453 324L524 286V366Z" fill="#216263" />
        <text x="276" y="410" fill="#d94621" font-weight="bold" font-size="28">
          SlideTag
        </text>
      </g>
    </g>
    <g v-else-if="t === 'roof'">
      <rect width="800" height="540" fill="#aad7ed" />
      <path d="M0 391L182 290 327 377 588 210 800 384V540H0" fill="#618f79" />
      <path d="M0 452L800 410V540H0" fill="#c8d298" />
      <g stroke="#34322e" stroke-width="12">
        <path d="M186 225V446M340 230V440M510 210V427M653 198V424" />
      </g>
      <g
        v-for="i in 4"
        :key="i"
        :transform="'translate(' + i * 6 + ' ' + i * 35 + ')'"
      >
        <path
          d="M58 101L169 51 381 73 602 35 729 56 694 114 467 134 295 120 80 150Z"
          :fill="['#f7edcf', '#c8bda6', '#aaa18e', '#726959'][i - 1]"
        />
      </g>
    </g>
    <g v-else-if="t === 'library'">
      <rect width="800" height="540" fill="#f1cb91" />
      <path d="M0 450H800V540H0" fill="#d48246" />
      <g
        v-for="i in 4"
        :key="i"
        :transform="'translate(0 ' + (i * 106 - 49) + ')'"
      >
        <rect
          v-for="j in 35"
          :key="j"
          :x="j * 23 - 16"
          :y="(j * i * 31) % 36"
          width="21"
          :height="90 - ((j * i * 31) % 36)"
          :fill="
            ['#33527f', '#e45531', '#faf4dc', '#298e8c', '#f6a321'][(j + i) % 5]
          "
        />
        <path d="M0 92H800" stroke="#98633c" stroke-width="11" />
      </g>
      <path
        d="M216 455V249A184 184 0 0 1 584 249V455Z"
        fill="#ef782d"
        stroke="#f8d29c"
        stroke-width="26"
      />
      <rect x="253" y="360" width="295" height="60" rx="29" fill="#ffe5ad" />
      <path
        d="M400 334Q357 298 300 303V222Q359 212 400 251Q441 212 500 222V303Q443 298 400 334"
        fill="#fff8df"
      />
    </g>
    <g v-else-if="t === 'eyes'">
      <rect width="800" height="540" fill="#bbd2a7" />
      <path d="M145 166H655L590 540H210Z" fill="#b35132" />
      <rect x="110" y="112" width="580" height="110" rx="32" fill="#e87947" />
      <g v-for="x in [286, 514]" :key="x">
        <circle :cx="x" cy="244" r="105" fill="#fffdf2" />
        <circle :cx="x + 32" cy="220" r="58" />
        <circle :cx="x + 46" cy="192" r="13" fill="white" />
      </g>
    </g>
    <g v-else-if="t === 'new99'">
      <rect width="800" height="540" :fill="'url(#' + id + 'sky)'" />
      <rect x="108" y="78" width="584" height="380" rx="26" fill="#fbfaf7" />
      <g fill="#222638">
        <circle v-for="i in 3" :key="i" :cx="120 + 24 * i" cy="110" r="7" />
        <text
          x="165"
          y="240"
          font-size="83"
          font-family="Arial"
          font-weight="bold"
          letter-spacing="-4"
        >
          Skydive
        </text>
        <rect x="160" y="288" width="432" height="83" rx="42" />
      </g>
      <path
        v-for="i in 35"
        :key="i"
        :d="
          'M' +
          (198 + i * 10) +
          ' 330 v' +
          23 * Math.sin(i * 2) * Math.sin(i / 11)
        "
        stroke="#aaf9eb"
        stroke-width="5"
        stroke-linecap="round"
      />
      <path
        d="M504 260L702 362L615 378L657 456L602 485L559 404L499 467Z"
        fill="#214bf6"
        stroke="#fff"
        stroke-width="8"
      />
    </g>
    <g v-else-if="t === 'new18'">
      <rect width="800" height="540" :fill="'url(#' + id + 'dark)'" />
      <circle cx="573" cy="93" r="55" fill="#ffdfa1" />
      <path
        v-for="i in 17"
        :key="i"
        :d="'M0 ' + (135 + i * 24) + 'q100 -28 200 0t200 0t200 0t200 0v50H0Z'"
        :fill="'hsl(199,70%,' + (48 - i * 2.5) + '%)'"
      />
      <g
        v-for="i in 55"
        :key="i"
        :transform="
          'translate(' +
          (60 + ((i * 167) % 685)) +
          ' ' +
          (191 + ((i * 131) % 325)) +
          ') rotate(-38) scale(' +
          (0.4 + (i % 7) / 8) +
          ')'
        "
      >
        <path d="M-20 -8L-5 0Q10 -15 30 0Q10 15 -5 0L-20 8Z" fill="#d1ffdf" />
      </g>
    </g>
    <g v-else-if="t === 'new56'">
      <rect width="800" height="540" fill="#d8ebfc" />
      <rect
        v-for="i in 62"
        :key="i"
        :x="56 + i * 11"
        :y="207 - 125 * Math.abs(Math.sin(i * 0.28) * Math.cos(i * 1.25))"
        width="7"
        :height="9 + 250 * Math.abs(Math.sin(i * 0.28) * Math.cos(i * 1.25))"
        rx="4"
        :fill="i < 38 ? '#184ad9' : '#719dfb'"
      />
      <text
        x="400"
        y="409"
        font-size="54"
        font-family="Arial"
        fill="#12367e"
        text-anchor="middle"
      >
        Gemini Transcribe
      </text>
    </g>
    <g v-else-if="t === 'new30'">
      <rect width="800" height="540" fill="#ffcf80" />
      <circle cx="610" cy="170" r="94" fill="#fa713a" />
      <path d="M0 320L800 290V540H0" fill="#d39665" />
      <g
        v-for="i in 5"
        :key="i"
        :transform="'translate(' + (i * 165 - 166) + ' 240)'"
      >
        <rect width="145" height="162" fill="#fff0ce" />
        <rect x="30" y="50" width="85" height="112" fill="#135652" />
        <path d="M-15 41L16 0H130L161 41Z" fill="#e05432" />
        <path d="M0 100H145" stroke="#edab57" stroke-width="18" />
      </g>
      <path
        d="M0 90Q210 266 471 115Q635 216 800 142"
        fill="none"
        stroke="#303033"
        stroke-width="5"
      />
      <path d="M471 82V480M432 108H507" stroke="#383033" stroke-width="12" />
    </g>
    <g v-else-if="t === 'new53'">
      <rect width="800" height="540" fill="#152b46" />
      <g
        v-for="i in 105"
        :key="i"
        :transform="
          'translate(' +
          (402 + Math.sin(i * 0.16) * (180 + 52 * Math.cos(i * 0.56))) +
          ' ' +
          (270 + Math.sin(i * 0.37) * 151) +
          ')'
        "
      >
        <circle
          :r="14 + (i % 21)"
          :fill="i % 5 < 3 ? '#71daee' : '#fa9584'"
          stroke="#193754"
          stroke-width="2"
        />
        <circle cx="-6" cy="-7" r="6" fill="#fffc" />
      </g>
    </g>
    <g v-else-if="t === 'new21'">
      <rect width="800" height="540" fill="#e6e4db" />
      <path
        d="M20 270H260C380 270 350 124 470 124H780M260 270C380 270 350 416 470 416H780"
        stroke="#202c4b"
        fill="none"
        stroke-width="12"
      />
      <circle cx="254" cy="270" r="55" fill="#203456" />
      <circle cx="568" cy="124" r="78" fill="#168262" />
      <path
        d="M530 124L558 151L611 92"
        fill="none"
        stroke="#fff"
        stroke-width="16"
      />
      <circle cx="568" cy="416" r="78" fill="#fa632e" />
      <text
        x="568"
        y="447"
        font-weight="bold"
        font-size="94"
        fill="white"
        text-anchor="middle"
      >
        ?
      </text>
    </g>
    <g v-else-if="t === 'new100'">
      <rect width="800" height="540" fill="#201639" />
      <g v-for="i in 22" :key="i">
        <ellipse
          cx="398"
          cy="271"
          rx="320"
          ry="109"
          fill="none"
          stroke-width="3"
          :stroke="i % 2 ? '#fb9cb8' : '#9d9cff'"
          :transform="'rotate(' + (i * 5 - 56) + ' 398 271)'"
        />
      </g>
      <circle cx="400" cy="270" r="61" fill="#ffe198" />
    </g>
    <g v-else-if="t === 'new65'">
      <rect width="800" height="540" fill="#aacbbd" />
      <g
        v-for="i in 3"
        :key="i"
        :transform="'translate(' + (36 + i * 65) + ' ' + (24 + i * 49) + ')'"
      >
        <rect
          width="450"
          height="285"
          rx="17"
          fill="#fff8ec"
          stroke="#254547"
          stroke-width="5"
        />
        <path d="M0 45H450" stroke="#254547" stroke-width="4" />
        <circle
          v-for="j in 3"
          :key="j"
          :cx="j * 20"
          cy="24"
          r="6"
          fill="#ed623e"
        />
      </g>
      <text x="300" y="376" font-weight="bold" font-size="103" fill="#254547">
        Skills
      </text>
    </g>
    <Editorial v-else-if="t && t !== 'topic'" :theme="t" :title="title" />
    <g v-else>
      <rect width="800" height="540" :fill="'url(#' + id + 'dark)'" />
      <path
        v-for="i in 24"
        :key="i"
        :d="
          'M-40 ' +
          (i * 9 + 75) +
          'Q300 ' +
          (i * 17 - 130) +
          ' 440 150T880 ' +
          (i * 10 + 35)
        "
        stroke="#79d6da"
        fill="none"
        stroke-width="2"
      />
      <text
        x="60"
        y="392"
        fill="white"
        :font-size="Math.min(58, 650 / (cover.label || tag).length)"
        font-weight="bold"
      >
        {{ cover.label || tag }}
      </text>
    </g>
  </svg>
  <figcaption v-if="detail" class="credit">
    <template v-if="photo"
      >{{ cover.kind }} · {{ cover.caption }}<br /><a
        :href="cover.source"
        target="_blank"
        rel="noopener noreferrer"
        >{{ cover.credit }} ↗</a
      >
      ·
      <a :href="cover.terms" target="_blank" rel="noopener noreferrer">{{
        cover.license
      }}</a></template
    >
    <template v-else>界外原创示意图 · {{ cover.label || tag }}</template>
  </figcaption>
</template>
