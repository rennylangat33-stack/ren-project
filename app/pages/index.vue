<template>
  <div class="min-h-screen bg-gray-50 text-gray-800 p-8 flex items-center justify-center">
    <div class="max-w-2xl w-full bg-white shadow-xl rounded-2xl p-8 space-y-6">
      <header class="text-center space-y-2">
        <h1 class="text-4xl font-bold">Renny Langat 9</h1>
        <p class="text-gray-500">Front-End Developer</p>
      </header>

      <section class="space-y-4">
        <h2 class="text-2xl font-semibold border-b pb-2">Personal Information</h2>
        <ul class="space-y-2">
          <li><strong>Phone:</strong> 0712345678</li>
          <li><strong>Email:</strong> renny@45gmail.com</li>
          <li><strong>Date of Birth:</strong> 07.07.2004</li>
          <li><strong>Country:</strong> Kenya</li>
          <li><strong>Sex:</strong> Male</li>
        </ul>
      </section>

      <section class="space-y-4">
        <h2 class="text-2xl font-semibold border-b pb-2">About Me</h2>
        <p>
          I am a passionate front-end developer skilled in building modern, responsive user
          interfaces using Nuxt.js, Vue.js, and Tailwind CSS. I enjoy creating smooth and
          visually appealing web experiences.
        </p>
      </section>

      <footer class="text-center text-gray-500 text-sm pt-4 border-t">
        © {{ new Date().getFullYear() }} Renny Langat. All rights reserved.
      </footer>
    </div>
  </div>
</template>

<script setup>
// No specific logic needed for now
</script>

<style>
/* Custom styles can go here */
</style>
