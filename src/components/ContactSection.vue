<template>
  <section id="contact" class="contact">
    <h2>Contact</h2>
    <form @submit.prevent>
      <input type="text" placeholder="Your Name" />
      <input type="email" placeholder="Email" />
      <textarea placeholder="Message"></textarea>
      <button type="submit">Send</button>
    </form>
  </section>
</template>

<style scoped>
.contact {
  padding: 2rem;
  background: #f0f0f0;
}
form {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}
input, textarea {
  padding: 0.5rem;
  border: 1px solid #ccc;
  border-radius: 4px;
}
button {
  background: #4f46e5;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
}
</style>