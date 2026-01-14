<template>
  <div class="circuit-canvas">

    <h3 class="title">Circuit Visualization</h3>

    <div
      v-for="(layer, layerIndex) in circuit"
      :key="layerIndex"
      class="layer"
    >
      <div class="layer-label">
        Layer {{ layerIndex }}
      </div>

      <div class="gates">
        <div
          v-for="(gate, gateIndex) in layer"
          :key="gateIndex"
          class="gate"
          :class="gate === 0 ? 'add' : 'mul'"
        >
          {{ gate === 0 ? '+' : '×' }}
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
defineProps({
  circuit: {
    type: Array,
    required: true
  }
});
</script>

<style scoped>
.circuit-canvas {
  border: 1px solid #ccc;
  padding: 16px;
  margin-bottom: 20px;
  background: #fff;
}

.title {
  font-weight: bold;
  margin-bottom: 12px;
}

.layer {
  display: flex;
  align-items: center;
  margin-bottom: 12px;
}

.layer-label {
  width: 80px;
  font-weight: bold;
}

.gates {
  display: flex;
  gap: 12px;
}

.gate {
  width: 50px;
  height: 50px;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  font-weight: bold;
  border: 2px solid #333;
}

.gate.add {
  background: #e0f2fe;
}

.gate.mul {
  background: #fee2e2;
}
</style>
