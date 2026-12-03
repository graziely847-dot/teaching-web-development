<script setup>
import { ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import ProjectCard from './components/ProjectCard.vue'
import AppFooter from './components/AppFooter.vue'
import SuggestionForm from './components/SuggestionForm.vue'

const interestTotal = ref(0)
const suggestionTotal = ref(0)
const lastSuggestion = ref(null)
const projects = [
  {
    label: 'Desafio inicial',
    title: 'Problema observado',
    description: 'Como tornar as informações do projeto mais claras para a comunidade?',
  },
  {
    label: 'Desafio complementar',
    title: 'Acesso à informação',
    description: 'Como facilitar o acesso da comunidade aos recursos do projeto?',
  },
]

function registerInterest() {
  interestTotal.value += 1
}

function registerSuggestion(suggestion) {
  suggestionTotal.value += 1
  lastSuggestion.value = suggestion
}
</script>

<template>
  <div class="page-shell">
    <AppHeader />

    <main>
      <section class="project-grid" aria-label="Cartões de interesse">
        <ProjectCard
          v-for="project in projects"
          :key="project.title"
          :label="project.label"
          :title="project.title"
          :description="project.description"
          @interest="registerInterest"
        />
      </section>

      <p class="interest-summary">
        Interesses registrados: <strong data-testid="interest-total">{{ interestTotal }}</strong>
      </p>

      <section class="suggestion-section" aria-labelledby="suggestion-heading">
        <h2 id="suggestion-heading">Propor uma melhoria</h2>
        <SuggestionForm @sugestao="registerSuggestion" />

        <div class="suggestion-summary" aria-live="polite">
          <p>
            Total de sugestões:
            <strong data-testid="suggestion-total">{{ suggestionTotal }}</strong>
          </p>
          <p>
            Última sugestão:
            <strong data-testid="suggestion-last-title">{{ lastSuggestion?.titulo || '' }}</strong>
          </p>
          <p data-testid="suggestion-last-description">{{ lastSuggestion?.descricao || '' }}</p>
        </div>
      </section>
    </main>

    <AppFooter />
  </div>
</template>

<style scoped>
.project-grid {
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(2, minmax(0, 1fr));
}

.interest-summary {
  margin: 16px 0 0;
  color: #316b47;
}

.suggestion-section {
  margin-top: 32px;
  padding-top: 24px;
  border-top: 1px solid #d9e2dc;
}

.suggestion-section h2 {
  margin: 0 0 16px;
  color: #123d27;
}

.suggestion-summary {
  margin-top: 16px;
  padding: 16px;
  background: #f4f7f5;
  border-left: 4px solid #1f8f3a;
}

.suggestion-summary p {
  margin: 6px 0;
}

@media (max-width: 600px) {
  .project-grid {
    grid-template-columns: 1fr;
  }
}
</style>

