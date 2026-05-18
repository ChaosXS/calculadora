<script setup>
import { reactive, computed } from 'vue';

// Estado reativo para armazenar os números e a operação
const estado = reactive({
    numero1: 0,
    numero2: 0,
    operacao: 'somar'
});

// Função computada que realiza o cálculo automaticamente ao alterar qualquer valor [1]
const resultado = computed(() => {
    const { numero1, numero2, operacao } = estado;
    const n1 = parseFloat(numero1) || 0;
    const n2 = parseFloat(numero2) || 0;

    switch (operacao) {
    case 'somar':
        return n1 + n2;
    case 'subtrair':
        return n1 - n2;
    case 'multiplicar':
      return n1 * n2;
    case 'dividir':
        return n2 !== 0 ? n1 / n2 : 'Erro (Divisão por zero)';
    default:
        return 0;
    }
});
</script>

<template>
    <div class="container">
    <h1>Calculadora Aritmética</h1>

    <div class="calculadora">
        <!-- Dois campos para inserir os números [1] -->
        <input 
        type="number" 
        v-model="estado.numero1" 
        placeholder="Primeiro número"
        />

        <!-- Campo do tipo select para escolher a operação [1] -->
        <select v-model="estado.operacao">
        <option value="somar">Somar (+)</option>
        <option value="subtrair">Subtrair (-)</option>
        <option value="multiplicar">Multiplicar (*)</option>
        <option value="dividir">Dividir (/)</option>
        </select>

        <input 
        type="number" 
        v-model="estado.numero2" 
        placeholder="Segundo número"
        />
    </div>

    <!-- O cálculo é exibido em tempo real [1] -->
    <div class="resultado">
        <h2>Resultado: {{ resultado }}</h2>
    </div>
    </div>
</template>

<style scoped>
    .container {
    max-width: 400px;
    margin: 50px auto;
    text-align: center;
    font-family: sans-serif;
    }
    .calculadora {
    display: flex;
    gap: 10px;
    justify-content: center;
    margin-bottom: 20px;
    }
    input, select {
    padding: 8px;
    border-radius: 4px;
    border: 1px solid #ccc;
    }
    .resultado {
    padding: 20px;
    background-color: #f4f4f4;
    border-radius: 8px;
    }
</style>