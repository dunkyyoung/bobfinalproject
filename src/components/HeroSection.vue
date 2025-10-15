<template>
  <section class="hero">
    <div class="text">
      <h1>Hello, I'm dunkyoung 👋</h1>
      <p>Frontend Developer for UI/UX design.</p>
      <button>Contact Me</button>
    </div>
    <img src="../assets/hero-photo.png" alt="Hero Image" />
  </section>
</template>

<style scoped>
.hero {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 3rem 2rem;
}
.text {
  max-width: 50%;
}
img {
  width: 300px;
  border-radius: 10px;
}
button {
  background: #2d25b3;
  color: rgb(0, 0, 0);
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
}
</style>
