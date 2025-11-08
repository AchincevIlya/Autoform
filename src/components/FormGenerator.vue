<script setup>
import { reactive, watch } from 'vue'

const props = defineProps({
  schema: { type: Object, required: true },
  modelValue: { type: Object, required: true }
})
const emit = defineEmits(['update:modelValue'])

const formData = reactive({ ...props.modelValue })
const errors = reactive({})

watch(formData, (val) => emit('update:modelValue', val), { deep: true })

const validateField = (field, value) => {
  const empty = value === '' || value === null || value === undefined || value === false
  if (field.required && empty) return 'Поле обязательно'
  if (field.minLength && typeof value === 'string' && value.length < field.minLength)
    return `Минимум ${field.minLength} символов`
  if (field.pattern && typeof value === 'string' && !new RegExp(field.pattern).test(value))
    return 'Неверный формат'
  return ''
}

const validateForm = () => {
  let ok = true
  props.schema.fields.forEach(f => {
    const err = validateField(f, formData[f.model])
    errors[f.model] = err
    if (err) ok = false
  })
  return ok
}

const onInput = (field) => {
  errors[field.model] = validateField(field, formData[field.model])
}

const handleSubmit = () => {
  if (validateForm()) {
    alert('Данные отправлены!')
    console.log('Отправляем:', JSON.parse(JSON.stringify(formData)))
  }
}

const initialValues = JSON.parse(JSON.stringify(props.modelValue))

const resetForm = () => {
  Object.keys(initialValues).forEach((key) => {
    formData[key] = initialValues[key]
  })
  Object.keys(errors).forEach((key) => {
    errors[key] = ''
  })
}

</script>

<template>
  <form @submit.prevent="handleSubmit" class="autoform">
    <div
      v-for="field in schema.fields"
      :key="field.model"
      class="autoform__field"
    >
      <label v-if="field.type !== 'checkbox'" class="autoform__label">{{ field.label }}</label>

      <input
        v-if="['text','email','password'].includes(field.type)"
        :type="field.type"
        v-model="formData[field.model]"
        :required="field.required"
        class="autoform__input"
        @input="onInput(field)"
      />

      <select
        v-else-if="field.type === 'select'"
        v-model="formData[field.model]"
        :required="field.required"
        class="autoform__select"
        @change="onInput(field)"
      >
        <option disabled value="">Выберите...</option>
        <option v-for="opt in field.options" :key="opt" :value="opt">
          {{ opt }}
        </option>
      </select>

      <label
        v-else-if="field.type === 'checkbox'"
        class="autoform__checkbox-label"
      >
        <input
          type="checkbox"
          v-model="formData[field.model]"
          class="autoform__checkbox"
          @change="onInput(field)"
        />
        {{ field.label }}
      </label>

      <p v-if="errors[field.model]" class="autoform__error">
        {{ errors[field.model] }}
      </p>
    </div>


    <button type="submit" class="autoform__submit">Отправить</button>
    <button type="button" class="autoform__reset" @click="resetForm">Сбросить</button>
    
  </form>
</template>

<style scoped>

.autoform {
  display: flex;
  flex-direction: column;
  gap: 18px;
  max-width: 420px;
  margin: 40px auto;
  padding: 28px;
  border-radius: 12px;
  background: #ffffff;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
  font-family: "Inter", system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
}

.autoform__field {
  display: flex;
  flex-direction: column;
}

.autoform__label {
  font-weight: 600;
  margin-bottom: 6px;
  color: #222;
}

.autoform__input,
.autoform__select {
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 15px;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.autoform__input:focus,
.autoform__select:focus {
  border-color: #42b983;
  box-shadow: 0 0 0 3px rgba(66, 185, 131, 0.2);
  outline: none;
}

.autoform__checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #333;
}

.autoform__error {
  color: #e63946;
  font-size: 13px;
  margin-top: 4px;
}

/* Кнопка отправки */
.autoform__submit {
  padding: 12px;
  background: #42b983;
  color: #fff;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.25s ease;
}

.autoform__submit:hover {
  background: #36936d;
  transform: translateY(-2px);
}

/* Кнопка сброса */
.autoform__reset {
  padding: 12px;
  background: #42b983;
  color: #fff;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.25s ease;
}

.autoform__reset:hover {
  background: #36936d;
  transform: translateY(-2px);
}
</style>

