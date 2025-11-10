<script setup>

  import  {ref}   from 'vue';

  const navegacion = ref([
      {id:1, nombre:'Sobre Mi', enlace: '#sobreMi'},
      {id:2, nombre:'Educacion', enlace: '#educacion'},
      {id:3, nombre:'Proyectos', enlace: '#proyectos'},
      {id:4, nombre:'Habilidades', enlace: '#habilidades'},
      {id:5, nombre:'Contacto', enlace: '#contacto'}
  ]);

</script> 


<template>

  <nav class = "navbar">
    
    <div class="navbar-menu">
      <ul>
        <a v-for="(nav, index) in navegacion" :key="nav.nombre" :href="nav.enlace" class="nav-item">
          {{ nav.nombre }}
          <span v-if="index < navegacion.length - 1" class="separator">|</span>
        </a>   
      </ul>
    </div>

    <!-- Header estilo IDE -->
    <div class="ide-header">
      <div class="ide-menu">
        <span class="menu-item">File</span>
        <span class="menu-item">Edit</span>
        <span class="menu-item">Selection</span>
        <span class="menu-item">View</span>
        <span class="menu-item">Go</span>
        <span class="menu-item">Run</span>
        <span class="menu-item">Terminal</span>
        <span class="menu-item">Help</span>
      </div>
      <div class="ide-title">
        <span class="prompt">&gt;</span>
        <span class="title-text">portfolioVue</span>
      </div>
    </div>
  </nav>

</template>


<style scoped>

  .navbar {
    background-color: var(--vt-c-indigo);
    color: #fff;
    padding: 0;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  }

  .navbar-menu {
    padding: 0.5rem 1rem;
    font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
  }

  .navbar-menu ul {
    display: flex;
    justify-content: space-between;
    list-style: none;
    padding: 0;
    margin: 0;
    width: 100%;
  }

  .nav-item {
    color: #fff;
    text-decoration: none;
    margin-right: 0;
    font-weight: 700;
    display: flex;
    align-items: center;
    gap: 3rem;
  }

  .separator {
    color: rgba(255, 255, 255, 0.5);
    font-weight: 300;
  }

  a {
    border-radius: 5px;
    text-decoration: none;
    transition: 0.4s;
    padding: 8px 16px;
    font-weight: 700;
  }

  a:hover {
    background-color: #00a8e8;
  }

  /* Header estilo IDE */
  .ide-header {
    background-color: #2d2d2d;
    padding: 8px 15px;
    border-top: 1px solid #404040;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
    font-size: 0.9rem;
  }

  .ide-menu {
    display: flex;
    gap: 20px;
  }

  .menu-item {
    color: #cccccc;
    cursor: default;
    transition: color 0.2s;
  }

  .menu-item:hover {
    color: #ffffff;
  }

  .ide-title {
    display: flex;
    align-items: center;
    gap: 8px;
    color: #00d4aa;
  }

  .prompt {
    color: #00d4aa;
    font-weight: bold;
  }

  .title-text {
    color: #ffffff;
  }

</style>