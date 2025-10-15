<template>
  <section id="projects" class="projects">
    <h2>Projects</h2>
    <div class="project-cards">
      <div class="card" v-for="i in 3" :key="i">
        <h3>Project {{ i }}</h3>
        <p>Short project description...</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.projects {
  padding: 2rem;
}
.project-cards {
  display: flex;
  gap: 1rem;
}
.card {
  background: #eee;
  padding: 1rem;
  border-radius: 6px;
  flex: 1;
}
</style>