<template>
  <div class="auth">
    <section class="auth-form">
      <div class="auth-brand">Notes</div>

      <div>
        <h1 class="auth-title">Create<br />account</h1>

        <p v-if="duplicateError" class="notice" role="alert">{{ duplicateError }}</p>
        <p v-if="successMessage" class="notice notice-ok" role="status">{{ successMessage }}</p>

        <form class="auth-fields" novalidate @submit.prevent="submit">
          <div class="field">
            <label for="email">Email</label>
            <input
              id="email"
              v-model="email"
              type="email"
              name="email"
              autocomplete="email"
              placeholder="you@example.com"
              :aria-invalid="!!emailError"
              :aria-describedby="emailError ? 'email-error' : undefined"
            />
            <p v-if="emailError" id="email-error" class="field-error" role="alert">
              {{ emailError }}
            </p>
          </div>

          <div class="field">
            <label for="password">Password</label>
            <input
              id="password"
              v-model="password"
              type="password"
              name="password"
              autocomplete="new-password"
              placeholder="At least 8 characters"
              :aria-invalid="!!passwordError"
              :aria-describedby="passwordError ? 'password-error' : undefined"
            />
            <p v-if="passwordError" id="password-error" class="field-error" role="alert">
              {{ passwordError }}
            </p>
          </div>

          <button class="btn btn-solid btn-lg">Create account</button>
        </form>
      </div>

      <NuxtLink to="/login" class="auth-switch"> Already registered? <span>Log in</span> </NuxtLink>
    </section>

    <aside class="auth-aside" aria-hidden="true">
      <div class="wordmark">Notes</div>
    </aside>
  </div>
</template>

<script setup lang="ts">
const email = ref('')
const password = ref('')
const duplicateError = ref('')
const emailError = ref('')
const passwordError = ref('')
const successMessage = ref('')

const submit = async () => {
  duplicateError.value = ''
  emailError.value = ''
  passwordError.value = ''
  successMessage.value = ''

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

  if (!email.value || !emailRegex.test(email.value)) {
    emailError.value = 'Please enter a valid email address.'
    return
  }

  if (password.value.length < 8) {
    passwordError.value = 'Password must be at least 8 characters long'
    return
  }

  try {
    await $fetch('/api/auth/register', {
      method: 'POST',
      body: {
        email: email.value,
        password: password.value
      }
    })

    successMessage.value = 'Registration successful!'
    await navigateTo('/', { replace: true })
  } catch (err: any) {
    const message = err.data?.statusMessage || 'An error occurred'
    if (message.toLowerCase().includes('email')) {
      emailError.value = message
    } else if (message.toLowerCase().includes('password')) {
      passwordError.value = message
    } else {
      duplicateError.value = message
    }
  }
}
</script>
