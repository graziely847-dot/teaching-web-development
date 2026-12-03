<script setup>
import { ref } from 'vue'

const emit = defineEmits(['sugestao'])
const titulo = ref('')
const descricao = ref('')
const tituloErro = ref('')
const descricaoErro = ref('')
const sucesso = ref('')

function validarTitulo(value) {
  if (!value) return 'Informe um título.'
  if (value.length < 5) return 'O título deve ter pelo menos 5 caracteres.'
  if (value.length > 60) return 'O título deve ter no máximo 60 caracteres.'
  return ''
}

function validarDescricao(value) {
  if (!value) return 'Informe uma descrição.'
  if (value.length < 15) return 'A descrição deve ter pelo menos 15 caracteres.'
  if (value.length > 300) return 'A descrição deve ter no máximo 300 caracteres.'
  return ''
}

function editarTitulo() {
  tituloErro.value = ''
  sucesso.value = ''
}

function editarDescricao() {
  descricaoErro.value = ''
  sucesso.value = ''
}

function enviarSugestao() {
  const tituloNormalizado = titulo.value.trim()
  const descricaoNormalizada = descricao.value.trim()

  tituloErro.value = validarTitulo(tituloNormalizado)
  descricaoErro.value = validarDescricao(descricaoNormalizada)

  if (tituloErro.value || descricaoErro.value) {
    sucesso.value = ''
    return
  }

  emit('sugestao', {
    titulo: tituloNormalizado,
    descricao: descricaoNormalizada,
  })

  titulo.value = ''
  descricao.value = ''
  tituloErro.value = ''
  descricaoErro.value = ''
  sucesso.value = 'Sugestão registrada nesta sessão.'
}

function limparFormulario() {
  titulo.value = ''
  descricao.value = ''
  tituloErro.value = ''
  descricaoErro.value = ''
  sucesso.value = ''
}
</script>

<template>
  <form
    data-testid="suggestion-form"
    @submit.prevent="enviarSugestao"
  >
    <div class="field">
      <label for="suggestion-title">Título da sugestão</label>
      <input
        id="suggestion-title"
        v-model="titulo"
        data-testid="title-input"
        type="text"
        :aria-invalid="tituloErro ? 'true' : 'false'"
        :aria-describedby="tituloErro ? 'title-error' : undefined"
        @input="editarTitulo"
      >
      <p
        v-if="tituloErro"
        id="title-error"
        data-testid="title-error"
        class="field-error"
      >
        {{ tituloErro }}
      </p>
    </div>

    <div class="field">
      <label for="suggestion-description">Descrição da sugestão</label>
      <textarea
        id="suggestion-description"
        v-model="descricao"
        data-testid="description-input"
        rows="4"
        :aria-invalid="descricaoErro ? 'true' : 'false'"
        :aria-describedby="descricaoErro ? 'description-error' : undefined"
        @input="editarDescricao"
      ></textarea>
      <p
        v-if="descricaoErro"
        id="description-error"
        data-testid="description-error"
        class="field-error"
      >
        {{ descricaoErro }}
      </p>
    </div>

    <div class="form-actions">
      <button type="submit" data-testid="submit-suggestion">Registrar sugestão</button>
      <button type="button" data-testid="clear-suggestion" @click="limparFormulario">
        Limpar
      </button>
    </div>

    <p
      v-if="sucesso"
      data-testid="suggestion-success"
      class="success"
      role="status"
    >
      {{ sucesso }}
    </p>
  </form>
</template>

<style scoped>
form {
  display: grid;
  gap: 16px;
}

.field {
  display: grid;
  gap: 8px;
}

label {
  color: #123d27;
  font-weight: 700;
}

input,
textarea {
  width: 100%;
  padding: 12px;
  color: #1f2933;
  font: inherit;
  border: 1px solid #8aa095;
  border-radius: 4px;
}

input:focus-visible,
textarea:focus-visible,
button:focus-visible {
  outline: 3px solid #f3c623;
  outline-offset: 3px;
}

.field-error {
  margin: 0;
  color: #9e2419;
  font-weight: 700;
}

.form-actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.form-actions button {
  padding: 12px 18px;
  font-weight: 700;
  border-radius: 4px;
}

.form-actions button[type='submit'] {
  color: #ffffff;
  background: #005c2e;
  border: 1px solid #005c2e;
}

.form-actions button[type='button'] {
  color: #123d27;
  background: #ffffff;
  border: 1px solid #316b47;
}

.success {
  margin: 0;
  color: #123d27;
  font-weight: 700;
}
</style>
