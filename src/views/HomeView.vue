<template>
  <div class="container">
    <h2 class="mb-4">📅 Agendamentos do Dia</h2>

    <template>
      <p><strong>Tela de Cadastro:</strong> {{ CadastroView }}</p>
      <nav>
        <RouterLink to="/about">Tela de Cadastro</RouterLink>
      </nav>
      <main>
        <RouterView />
      </main>
    </template>
    <!-- TODO [CRITÉRIO 4]:
      Use v-for para percorrer a lista de agendamentos e renderizar
      um componente AgendamentoCard para cada item.
      Não esqueça de passar o agendamento como prop e usar :key.
      https://vuejs.org/guide/essentials/list.html#v-for
      https://vuejs.org/guide/essentials/list.html#maintaining-state-with-key
    -->

    </div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
      <div class="col" v-for="agendamento in agendamentos" :key="agendamento.id">
        <AgendamentoCard :agendamento="agendamento" />

      </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from "vue";
import AgendamentoCard from "../components/AgendamentoCard.vue";
import type Agendamento from "../interfaces/Agendamento";
import {
  listarAgendamentos,
  criarAgendamento,
} from "../services/agendamentoService";
import CadastroView from "./CadastroView.vue";

// TODO [CRITÉRIO 3]:
// Crie uma variável reativa (ref) para armazenar a lista de agendamentos.

const agendamentos = ref<Agendamento[]>([]);

// TODO [CRITÉRIO 3 e 8]:
// Use onMounted para chamar a função que busca os agendamentos da API
// assim que a tela for carregada.
async function buscarAgendamentos() {
  const resposta = await listarAgendamentos();
  agendamentos.value = resposta;
}

onMounted(buscarAgendamentos);
</script>
