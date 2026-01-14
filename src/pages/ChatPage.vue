<template>
  <div class="chat-page">

    <!-- ===== Circuit Canvas ===== -->
    <CircuitCanvas v-if="circuit" :circuit="circuit" />

    <!-- ===== Sticky Header ===== -->
    <div class="sticky top-0 bg-white shadow p-4 z-50">
      <h2 class="text-xl font-bold">GKR Protocol: Verifier ↔ Prover 互動頁面</h2>
      <p class="text-gray-600 text-sm">目前進行到 Layer {{ currentLayer }}</p>
    </div>

    <!-- ===== Layer Blocks ===== -->
    <div class="mt-4 space-y-4">
      <LayerBlock
        v-for="(layer, index) in layers"
        :key="index"
        :title="'Layer ' + index"
        :open="layer.open"
        @toggle="toggleLayer(index)"
      >
        <!-- Layer content: chat messages -->
        <div class="grid grid-cols-2 gap-4 px-2 py-2">
          
          <!-- ===== Left: Verifier ===== -->
          <div class="border-r pr-4">
            <h3 class="font-semibold mb-2">Verifier</h3>
            <ChatBubble
              v-for="(msg, i) in layer.verifier"
              :key="'v' + i"
              :side="'left'"
              :text="msg"
            />
          </div>

          <!-- ===== Right: Prover ===== -->
          <div class="pl-4">
            <h3 class="font-semibold mb-2">Prover</h3>
            <ChatBubble
              v-for="(msg, i) in layer.prover"
              :key="'p' + i"
              :side="'right'"
              :text="msg"
            />
          </div>

        </div>
      </LayerBlock>
    </div>

    <!-- Bottom Control -->
    <div class="flex justify-between py-6">
      <button class="btn" @click="prevStep">Previous Step</button>
      <button class="btn" @click="nextStep">Next Step</button>
    </div>

  </div>
</template>



<script setup>
import { reactive, ref, computed } from "vue";
import { useRoute } from "vue-router";
import LayerBlock from "../components/LayerBlock.vue";
import ChatBubble from "../components/ChatBubble.vue";
import CircuitCanvas from "../components/CircuitCanvas.vue";

const route = useRoute();

const circuit = computed(() => {
  return route.query.circuit
    ? JSON.parse(route.query.circuit)
    : null;
});

const input = computed(() => {
  return route.query.input
    ? JSON.parse(route.query.input)
    : null;
});

// ===== Mock Data（假資料，等後端接上時再改）=====
const layers = reactive([
  {
    open: true,
    verifier: ["你現在在哪一層？送我 boundary!", "給我 g1(t) 多項式"],
    prover: ["目前在 Layer 2，這是 boundary。", "g1(t)=5 + 3t"]
  },
  {
    open: false,
    verifier: ["請給我下一個隨機 r"],
    prover: ["r = 7"]
  },
  {
    open: false,
    verifier: ["Sumcheck 完成，請給我最後 gate value"],
    prover: ["最終 gate value = 42"]
  }
]);

const currentLayer = ref(0);

// ===== 功能：展開/收合 Layer =====
function toggleLayer(idx) {
  layers[idx].open = !layers[idx].open;
}

// ===== 下一步 / 上一步（下一步 later 換成 call API）=====
function nextStep() {
  if (currentLayer.value < layers.length - 1) {
    currentLayer.value++;
    layers[currentLayer.value].open = true;
  }
}

function prevStep() {
  if (currentLayer.value > 0) {
    currentLayer.value--;
    layers[currentLayer.value].open = true;
  }
}
</script>



<style scoped>
.chat-page {
  padding: 20px;
  font-family: sans-serif;
}

.btn {
  background: #2563eb;
  color: white;
  padding: 8px 16px;
  border-radius: 6px;
}

.btn:hover {
  background: #1d4ed8;
}
</style>
