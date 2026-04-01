<script setup>
import { ref } from 'vue'

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref('+')
const resultado = ref(0)

function calcular() {
  const n1 = Number(numero1.value)
  const n2 = Number(numero2.value)
  
  if (operacao.value === '+') {
    resultado.value = n1 + n2
  } else if (operacao.value === '-') {
    resultado.value = n1 - n2
  } else if (operacao.value === '*') {
    resultado.value = n1 * n2
  } else if (operacao.value === '/') {
    if (n2 === 0) {
      resultado.value = 'Erro'
    } else {
      resultado.value = n1 / n2
    }
  }
}

  calcular() 
</script>

<template>
  <div class="container">
    <h1>Calculadora VueJS EBAC</h1>

    <input type="number" v-model="numero1" @input="calcular" />
    
    <select v-model="operacao" @change="calcular">

      <option value="+">Soma</option>
      <option value="-">Subtração</option>
      <option value="*">Multiplicação</option>
      <option value="/">Divisão</option>
    </select>
    <input type="number" v-model="numero2" @input="calcular" />
    <h2>Resultado: {{ resultado }}</h2>
  </div>
</template>

<style scoped>
  .container {
    display: flex;
    flex-direction: column;
    gap: 10px;
    width: 220;
    margin: 50px auto;
    text-align: center;
  }
</style>
