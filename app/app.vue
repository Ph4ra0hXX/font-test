<template>
  <div class="menu-container">
    <h1>Monte seu Burguer</h1>
    <form @submit.prevent>
      <div class="section">
        <h2>Pão</h2>
        <label v-for="p in paes" :key="p">
          <input type="radio" name="pao" :value="p" v-model="burguer.pao" />
          {{ p }}
        </label>
      </div>
      <div class="section">
        <h2>Carne</h2>
        <label v-for="c in carnes" :key="c">
          <input type="radio" name="carne" :value="c" v-model="burguer.carne" />
          {{ c }}
        </label>
      </div>
      <div class="section">
        <h2>Adicionais</h2>
        <label v-for="a in adicionais" :key="a">
          <input type="checkbox" :value="a" v-model="burguer.adicionais" />
          {{ a }}
        </label>
      </div>
    </form>
    <div class="resumo">
      <h2>Seu Burguer:</h2>
      <p><strong>Pão:</strong> {{ burguer.pao || "Nenhum selecionado" }}</p>
      <p><strong>Carne:</strong> {{ burguer.carne || "Nenhum selecionado" }}</p>
      <p>
        <strong>Adicionais:</strong>
        <span v-if="burguer.adicionais.length">{{
          burguer.adicionais.join(", ")
        }}</span>
        <span v-else>Nenhum selecionado</span>
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import "./global.css";

const paes = ["Brioche", "Australiano", "Integral"];
const carnes = ["Bovina", "Frango", "Vegetariana"];
const adicionais = ["Queijo", "Bacon", "Alface", "Tomate", "Cebola", "Picles"];

const burguer = ref({
  pao: "",
  carne: "",
  adicionais: [],
});
</script>

<style scoped>
.menu-container {
  max-width: 500px;
  margin: 2rem auto;
  padding: 2rem;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}
.section {
  margin-bottom: 1.5rem;
}
label {
  display: block;
  margin-bottom: 0.5rem;
  cursor: pointer;
}
.resumo {
  margin-top: 2rem;
  background: #f7f7f7;
  padding: 1rem;
  border-radius: 8px;
}
</style>
