<script setup>
import { ref } from 'vue'
import FormGenerator from './components/FormGenerator.vue'

const formSchema = {
  fields: [
    { type: 'text', label: 'Имя', model: 'name', required: true },
    { type: 'email', label: 'Email', model: 'email', required: true },
    { type: 'password', label: 'Пароль', model: 'password', required: true, minLength: 6 },
    { type: 'select', label: 'Роль', model: 'role', options: ['Админ', 'Пользователь'], required: true },
    { type: 'checkbox', label: 'Согласен с условиями', model: 'terms', required: true }
  ]
}

const formData = ref({
  name: '',
  email: '',
  password: '',
  role: '',
  terms: false
})
</script>

<template>
  <div style="padding: 30px">
    <h1>Динамическая автоформа</h1>
    <FormGenerator :schema="formSchema" v-model="formData" />
  </div>
</template>

<style scoped>
h1 {
  text-align: center;
  margin-top: 30px;
  font-size: 28px;
  font-weight: 700;
  color: #222;
  font-family: "Inter", system-ui, sans-serif;
}
</style>
