<template>
  <div class="mb-3">
    <label class="form-label">Nome do cliente</label>
    <input
      type="text"
      class="form-control"
      v-model="form.nomeCliente"
      required
    ></input>
    <div class="mb-3">
          <label class="form-label">Serviço</label>
          <textarea
            class="form-control"
            rows="3"
            v-model="form.servico"
            required
          ></textarea>
        </div>
        <div class="mb-3">
          <label class="form-label">Data</label>
          <input
            type="date"
            class="form-control"
            v-model="form.data"
            required
          ></input>
        </div>
        <div class="mb-3">
          <label class="form-label">Hora</label>
          <input
            type="time"
            class="form-control"
            v-model="form.hora"
            required
          ></input>
        </div>
        <div class="mb-3">
          <label class="form-label">Barbeiro</label>
          <input
            type="text"
            class="form-control"
            v-model="form.barbeiro"
            required
          ></input>
        </div>
        </div>
        <button class="btn btn-primary" @click="cadastrarAgendamento">
          Cadastrar
        </button>

  <!-- TODO [CRITÉRIO 11 e 12]:
      Monte o formulário de cadastro com os campos:
        - clienteNome (text)
        - servico (text)
        - data (date)
        - hora (time)
        - barbeiro (text)
      Use v-model em cada campo para fazer o binding com os dados reativos.
      O botão de envio deve chamar a função "cadastrarAgendamento"
      https://getbootstrap.com/docs/5.3/forms/overview/#overview
      https://vuejs.org/guide/essentials/forms.html#basic-usage
    -->
</template>

<script setup lang="ts">
// Importar criarAgendamento do agendamentoService
// TODO [CRITÉRIO 3 e 11]:
// Crie um objeto reativo (ref) com os campos do formulário de cadastro

import { ref } from "vue";
import { criarAgendamento } from "@/services/agendamentoService";
import type Agendamento  from "@/interfaces/Agendamento";
import router from "@/router";

const form = ref({} as Agendamento);


// TODO [CRITÉRIO 10]:
// Implemente a função "cadastrarAgendamento".
// Ela deve:
// 1. Chamar criarAgendamento() passando os dados do formulário
// 2. Adicionar o agendamento retornado pela API à lista local
// 3. Limpar os campos do formulário após o envio
// 4. Redirecionar para a lista de agendamentos
async function cadastrarAgendamento() {
    const novoAgendamento = await criarAgendamento(form.value);
    form.value = novoAgendamento;

  router.push("/agendamentos");
}
  // Implemente aqui
</script>
