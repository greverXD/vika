<template>
  <div class="wrapper">
  
    <div class="center">
      Цифровая экономика<br />
      2025–2030
    </div>

    <div
      v-for="item in nodes"
      :key="item.id"
      class="node"
      :style="{ top: item.top, left: item.left, background: item.color }"
      @click="select(item)"
    >
      <h3>{{ item.title }}</h3>
      <ul>
        <li v-for="sub in item.items" :key="sub">{{ sub }}</li>
      </ul>
    </div>

    <div v-if="selected" class="panel" :key="selected.id">
      <h2>{{ selected.title }}</h2>
      <p><b>Описание:</b> {{ selected.description }}</p>
      <p><b>Драйверы:</b> {{ selected.drivers }}</p>
      <p><b>Последствия:</b> {{ selected.effects }}</p>
      <p><b>Связи:</b> {{ selected.links }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue"

const selected = ref(null)

const nodes = ref([
  {
    id: 1,
    title: "ИИ и автоматизация",
    items: ["Генеративный ИИ", "Специализированный ИИ"],
    description: "AI автоматизирует процессы и меняет бизнес",
    drivers:
      "Рост мощности чипов, облака, дефицит кадров, персонализация",
    effects:
      "Автоматизация, новые сервисы, спрос на data-специалистов",
    links:
      "Связан с данными, безопасностью, энергией и рынком труда",
    top: "10%",
    left: "10%",
    color: "#4a90e2"
  },
  {
    id: 2,
    title: "Инфраструктура и данные",
    items: ["Кибербезопасность", "Экономика данных", "Web3"],
    description: "Фундамент цифровой экономики",
    drivers:
      "Рост цифровизации, стоимость атак, законы о данных",
    effects:
      "Платформы, монетизация данных, рост специалистов",
    links:
      "Обеспечивает ИИ, удаленку и облака",
    top: "10%",
    left: "65%",
    color: "#f5a623"
  },
  {
    id: 3,
    title: "Индустрия 4.0",
    items: ["IoT", "Роботизация"],
    description: "Цифровизация производства",
    drivers:
      "Сенсоры, 5G, давление на себестоимость",
    effects:
      "Автоматизация фабрик, новые роли инженеров",
    links:
      "Использует ИИ и влияет на рынок труда",
    top: "60%",
    left: "10%",
    color: "#9b9b9b"
  },
  {
    id: 4,
    title: "Будущее труда",
    items: ["Удаленная работа", "AR/VR"],
    description: "Новые форматы занятости",
    drivers:
      "Облака, глобальный рынок, гибкость",
    effects:
      "Удаленные команды, новые профессии",
    links:
      "Связан с ИИ и инфраструктурой",
    top: "70%",
    left: "40%",
    color: "#7ed321"
  },
  {
    id: 5,
    title: "Энергетика",
    items: ["Зеленые технологии", "Дата-центры"],
    description: "Устойчивое развитие",
    drivers:
      "Рост энергии, ESG, регулирование",
    effects:
      "Зеленые сервисы, новые инженеры",
    links:
      "Ограничивает рост ИИ и облаков",
    top: "50%",
    left: "70%",
    color: "#50e3c2"
  }
])

const select = (item) => {
  selected.value = item
}
</script>

<style>
.wrapper {
  position: relative;
  width: 100%;
  height: 100vh;
  background: #f5f5f5;
  font-family: Arial;
}

.center {
  position: absolute;
  top: 40%;
  left: 40%;
  width: 200px;
  height: 200px;
  background: #2c5aa0;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  font-weight: bold;
}

.node {
  position: absolute;
  width: 200px;
  padding: 10px;
  border-radius: 20px;
  color: white;
  cursor: pointer;
  transition: 0.2s;
}

.node:hover {
  transform: scale(1.05);
}

.panel {
  position: absolute;
  bottom: 0;
  width: 100%;
  background: white;
  padding: 20px;
  border-top: 2px solid #ccc;
}

@media (max-width: 768px) {
  .wrapper {
    height: auto;
    padding: 10px;
  }

  .center {
    position: static;
    margin: 0 auto 20px;
    width: 150px;
    height: 150px;
    font-size: 14px;
  }

  .node {
    position: static;
    width: 100%;
    margin-bottom: 10px;
  }

  .panel {
    position: static;
    margin-top: 20px;
  }
}
</style>