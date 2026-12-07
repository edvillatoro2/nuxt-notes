<template>
  <div class="auth">
    <section class="auth-form">
      <div class="auth-brand">Notes</div>

      <div>
        <h1 class="auth-title">Log in</h1>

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
              autocomplete="current-password"
              placeholder="Your password"
              :aria-invalid="!!passwordError"
              :aria-describedby="passwordError ? 'password-error' : undefined"
            />
            <p v-if="passwordError" id="password-error" class="field-error" role="alert">
              {{ passwordError }}
            </p>
          </div>

          <button :disabled="loading" class="btn btn-solid btn-lg">
            {{ loading ? 'Logging in…' : 'Log in' }}
          </button>
        </form>
      </div>

      <NuxtLink to="/register" class="auth-switch">
        No account yet? <span>Create one</span>
      </NuxtLink>
    </section>

    <aside class="auth-aside" aria-hidden="true">
      <div class="wordmark">Notes</div>
    </aside>
  </div>
</template>

<script setup lang="ts">
// definePageMeta({
//   middleware: 'auth'
// })

const email = ref('')
const password = ref('')
const duplicateError = ref('')
const emailError = ref('')
const passwordError = ref('')
const successMessage = ref('')
const loading = ref(false)

const { fetchUser } = useAuth()

const submit = async () => {
  duplicateError.value = ''
  emailError.value = ''
  passwordError.value = ''
  successMessage.value = ''

  if (!email.value) {
    emailError.value = 'Email is required.'
    return
  }

  if (!password.value) {
    passwordError.value = 'Password is required.'
    return
  }

  loading.value = true

  try {
    await $fetch('/api/auth/login', {
      method: 'POST',
      body: {
        email: email.value,
        password: password.value
      }
    })

    // 🔑 Hydrate auth state immediately
    await fetchUser(true)

    successMessage.value = 'Login successful!'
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
  } finally {
    // re-enable the button after a failed attempt
    loading.value = false
  }
}
</script>
