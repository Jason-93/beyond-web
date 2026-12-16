<script setup lang="ts">
import { computed } from "vue";
const props = defineProps<{ theme: string; title: string }>();
const seed = computed(() =>
  Array.from(props.title).reduce(
    (a, c) => (a * 31 + c.charCodeAt(0)) % 99991,
    0,
  ),
);
const palettes: Record<string, string[]> = {
  bread: ["#fcd9dc", "#bc502d", "#ffedbd"],
  light: ["#181734", "#9ef2f8", "#ff478a"],
  fossil: ["#d2b188", "#5e3b2a", "#f5deb1"],
  orbit: ["#121c42", "#c0deff", "#ff8850"],
  sound: ["#ffddd2", "#ee5033", "#702956"],
  math: ["#173834", "#fff3c8", "#cfff36"],
  energy: ["#ffd344", "#1a2b42", "#f54923"],
  shield: ["#c3d4fe", "#2345b2", "#171735"],
  atom: ["#341947", "#f69177", "#ffefad"],
  leaf: ["#eae9c8", "#12645c", "#eb6128"],
  house: ["#f6d3a5", "#145355", "#ec6b3c"],
  tools: ["#183445", "#7fecc0", "#ffd18d"],
  assistant: ["#ddd2ff", "#572dc4", "#ff6b38"],
  studio: ["#ff754b", "#fdf5cf", "#42244e"],
};
const colors = computed(() => palettes[props.theme] || palettes.studio);
</script>
<template>
  <g :fill="colors[1]">
    <rect width="800" height="540" :fill="colors[0]" />
    <g v-if="theme === 'bread'">
      <g transform="rotate(-14 400 270)"
        ><path
          d="M222 220C100 90 308 38 400 78C510 43 690 100 578 220V430Q578 469 532 469H268Q222 469 222 430Z"
          fill="#f09494"
          stroke="#b95335"
          stroke-width="32" />
        <ellipse
          v-for="i in 50"
          :key="i"
          :cx="267 + ((i * 37) % 273)"
          :cy="139 + ((i * i * 27) % 269)"
          rx="4"
          ry="7"
          fill="#502332" /></g
    ></g>
    <g v-else-if="theme === 'light'">
      <path
        v-for="i in 31"
        :key="i"
        :d="'M0 ' + i * 18 + 'L400 270L800 ' + (i * 10 + 110)"
        :stroke="i % 2 ? colors[1] : colors[2]"
        stroke-width="2"
        fill="none" />
      <path d="M0 270H800" stroke="#fff" stroke-width="6" />
      <path
        d="M280 145Q355 270 280 395M520 145Q445 270 520 395"
        fill="none"
        stroke="#ffffff"
        stroke-width="11"
    /></g>
    <g v-else-if="theme === 'fossil'">
      <path
        v-for="i in 25"
        :key="i"
        :d="'M0 ' + i * 24 + 'L310 ' + (i * 24 - 45) + 'L800 ' + (i * 24 - 13)"
        stroke="#ae8d69"
        fill="none"
        stroke-width="2" />
      <g transform="translate(419 291) rotate(-25)">
        <path
          d="M-110 0 Q-250 -41 -229 -163 Q-209 -247 -110 -181 L-126 -150"
          stroke="#5e3b2a"
          stroke-linecap="round"
          stroke-dasharray="22 14"
          stroke-width="31"
          fill="none" />
        <g v-for="k in [1, -1]" :key="k" :transform="'scale(1 ' + k + ')'">
          <path
            v-for="i in 4"
            :key="i"
            :d="'M' + (i * 41 - 139) + ' 10l-25 80 -54 24'"
            fill="none"
            stroke="#5e3b2a"
            stroke-width="14" />
          <path
            d="M28 14L104 91L160 76Q203 28 242 64L182 91L249 113Q182 163 146 105L94 121L9 60Z"
        /></g>
        <ellipse
          v-for="i in 8"
          :key="i"
          :cx="i * 24 - 139"
          cy="0"
          rx="20"
          :ry="36 + 26 * Math.sin(i * 0.35)"
          stroke="#d2b188"
          stroke-width="3" /></g
    ></g>
    <g v-else-if="theme === 'orbit'">
      <circle
        v-for="i in 75"
        :key="i"
        :cx="(i * 191 + seed) % 800"
        :cy="(i * i * 111 + seed) % 510"
        :r="(i % 3) + 0.6" />
      <circle cx="180" cy="690" r="435" fill="#477eff" />
      <path
        v-for="i in 8"
        :key="i"
        :d="'M-50 ' + (370 + i * 32) + 'Q175 ' + (90 + i * 22) + ' 615 540'"
        fill="none"
        :stroke="colors[1]"
        stroke-width="2" />
      <g transform="translate(465 207) rotate(-24)">
        <rect
          x="-204"
          y="-46"
          width="408"
          height="92"
          fill="#394aa0"
          stroke="#c9eaff"
          stroke-width="4" />
        <path
          v-for="i in 13"
          :key="i"
          :d="'M' + (i * 29 - 203) + ' -46v92'"
          stroke="#b4c8ff"
          stroke-width="2" />
        <rect
          x="-55"
          y="-73"
          width="110"
          height="146"
          rx="12"
          :fill="colors[2]" /><path d="M-65 82H65Q0 190 -65 82" /></g
    ></g>
    <g v-else-if="theme === 'sound'">
      <circle cx="400" cy="270" r="213" :fill="colors[2]" />
      <circle
        v-for="i in 24"
        :key="i"
        cx="400"
        cy="270"
        :r="54 + 6 * i"
        fill="none"
        stroke="#ffbaa0"
        opacity=".4" />
      <circle cx="400" cy="270" r="74" /><circle
        cx="400"
        cy="270"
        r="11"
        fill="#fff3e6" />
      <path
        d="M672 86V284L557 382"
        fill="none"
        stroke="#211f36"
        stroke-width="20" /><path
        d="M593 352l-66 58"
        stroke="#ff7751"
        stroke-width="34"
    /></g>
    <g v-else-if="theme === 'energy'">
      <g
        v-for="i in 34"
        :key="i"
        :transform="'rotate(' + (i * 360) / 34 + ' 400 270)'"
        ><path d="M388 64l12 -48 12 48 -12 83Z"
      /></g>
      <path d="M438 127L292 292H391L357 413L514 230H421Z" :fill="colors[2]"
    /></g>
    <g v-else-if="theme === 'shield'">
      <rect x="105" y="85" width="590" height="375" rx="22" :fill="colors[2]" />
      <circle
        v-for="i in 3"
        :key="i"
        :cx="119 + i * 25"
        cy="118"
        r="7"
        fill="#ffd596" />
      <path d="M105 150H695" stroke="#6472b8" stroke-width="3" />
      <path
        d="M400 171L520 214Q513 376 400 414Q287 376 280 214Z"
        stroke="#8ba6ff"
        stroke-width="5" /><path
        d="M345 287l42 42 72-91"
        fill="none"
        stroke="#b0fbce"
        stroke-width="21"
    /></g>
    <g v-else-if="theme === 'atom'">
      <g v-for="i in 6" :key="i" :transform="'rotate(' + i * 30 + ' 400 270)'"
        ><ellipse
          cx="400"
          cy="270"
          rx="246"
          ry="97"
          fill="none"
          :stroke="colors[1]"
          stroke-width="4" /><circle cx="646" cy="270" r="14" /></g
      ><circle cx="400" cy="270" r="54" :fill="colors[2]"
    /></g>
    <g v-else-if="theme === 'leaf'">
      <circle cx="550" cy="155" r="107" :fill="colors[2]" />
      <g transform="rotate(-28 400 270)"
        ><path d="M400 0V540" :stroke="colors[1]" stroke-width="9" /><g
          v-for="i in 9"
          :key="i"
          :transform="'translate(400 ' + (i * 57 - 9) + ')'"
          ><path
            d="M0 55Q-160 70 -216 -40Q-40 -35 0 55M0 55Q160 70 216 -40Q40 -35 0 55" /></g></g
    ></g>
    <g v-else-if="theme === 'house'">
      <path d="M72 275L331 86L590 275V460H72Z" /><path
        d="M331 460V275L531 129L731 275V460Z"
        :fill="colors[2]" /><path
        d="M169 460V315H264V460M461 460V353A70 70 0 1 1 601 353V460"
        fill="#fbf2d3"
    /></g>
    <g v-else-if="theme === 'tools'">
      <path
        d="M180 113V424M180 372C180 229 620 380 620 113"
        fill="none"
        :stroke="colors[1]"
        stroke-width="25" />
      <circle
        v-for="pos in [
          [180, 113],
          [180, 424],
          [620, 113],
        ]"
        :key="pos.join()"
        :cx="pos[0]"
        :cy="pos[1]"
        r="46"
        :fill="colors[0]"
        :stroke="colors[2]"
        stroke-width="22" />
      <path
        d="M511 410l45 45 100 -119"
        fill="none"
        :stroke="colors[2]"
        stroke-width="21"
    /></g>
    <g v-else-if="theme === 'assistant'">
      <path
        d="M96 181Q96 84 193 84H466Q563 84 563 181V249Q563 337 466 337H258L139 425V330Q96 306 96 248Z" />
      <circle
        v-for="i in 3"
        :key="i"
        :cx="125 + 95 * i"
        cy="207"
        r="25"
        fill="white" />
      <path
        d="M476 226L704 333L592 366L528 477Z"
        :fill="colors[2]"
        stroke="#fff6ea"
        stroke-width="8"
    /></g>
    <g v-else>
      <g
        v-for="i in 35"
        :key="i"
        :transform="'rotate(' + i * (2 + (seed % 4)) + ' 400 270)'"
      >
        <ellipse
          cx="400"
          cy="270"
          rx="282"
          :ry="90 + i * 2"
          fill="none"
          :stroke="colors[1]"
          stroke-width="4"
      /></g>
      <circle cx="400" cy="270" r="60" :fill="colors[2]"
    /></g>
  </g>
</template>
