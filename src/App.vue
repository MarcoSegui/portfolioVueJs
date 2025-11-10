<script setup>
//JavaScript

    import NavBar from './components/NavBar.vue';
    import PersonalData from './components/PersonalData.vue';
    import EducationDegree from './components/EducationDegree.vue';
    import AboutMe from './components/AboutMe.vue';
    import MyProjects from './components/MyProjects.vue';
    import SoftwareHabilities from './components/SoftwareHabilities.vue';
    import ContactMe from './components/ContactMe.vue';

// Función para scroll al inicio
    const scrollToTop = () => {
      window.scrollTo({
        top: 0,
        behavior: 'smooth'
      });
    };

</script>


<template>

<!--HTML-->
  <heather>
    <!--Barra de navegacion-->
    <NavBar />
    <!--Datos personales-->
    <PersonalData />
  </heather>
  
  <main>
    <section id="sobreMi"><h2>Sobre mi</h2><AboutMe /></section>
    <section id="educacion"><h2>Educación - Cursos</h2><EducationDegree /></section>    
    <section id="proyectos"><h2>Proyectos personales</h2><MyProjects /></section>
    <section id="habilidades"><h2>Habilidades en programación</h2><SoftwareHabilities /></section>
    <section id="contacto"><h2>Contáctame</h2><ContactMe /></section>
  </main>

  <button class="floating-btn" @click="scrollToTop">
    ↑ Inicio
  </button>

  <footer>
    <!-- Footer estilo IDE -->
    <div class="ide-footer">
      <div class="ide-status">
        <span class="status-item">main</span>
        <span class="status-item">UTF-8</span>
        <span class="status-item">LF</span>
        <span class="status-item">JavaScript</span>
      </div>
      <div class="ide-terminal">
        <span class="prompt">&gt;</span>
        <span class="terminal-text">portfolioVue</span>
      </div>
    </div>

    <div class="footer-content">
      <img src='/src/assets/img/UTN.png' class="utn-img">
      <p>© 2025 Marco Seguí - Proyecto educativo Portfolio web con VueJs</p>
    </div>
  </footer>

</template>


<style scoped>
/* CSS */

  main  {
    font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
  }

  footer {
    display: flex;
    flex-direction: column;
    padding: 0;
    font-size: 1.3rem;
    position: relative;
  }

  .footer-content {
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 2rem;
    position: relative;
    background-color: var(--vt-c-indigo);
  }

  .utn-img {
    height: 5em;
    width: auto;
    object-fit: contain;
    position: absolute;
    left: 2rem;
  }

  p {
    margin: 0;
    color: white;
    text-align: center;
  }

  /* Footer estilo IDE */
  .ide-footer {
    background-color: #007acc;
    padding: 6px 15px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
    font-size: 0.85rem;
    border-top: 1px solid #1e8ad6;
  }

  .ide-status {
    display: flex;
    gap: 15px;
  }

  .status-item {
    color: #ffffff;
    cursor: default;
    opacity: 0.9;
  }

  .ide-terminal {
    display: flex;
    align-items: center;
    gap: 8px;
    color: #ffffff;
  }

  .prompt {
    color: #00ff00;
    font-weight: bold;
  }

  .terminal-text {
    color: #ffffff;
    opacity: 0.9;
  }

  /* Estilos del botón flotante */
  .floating-btn {
    position: fixed;
    bottom: 30px;
    right: 30px;
    background-color: #00a8e8;
    color: white;
    border: none;
    border-radius: 50px;
    padding: 12px 20px;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
    z-index: 1000;
    transition: all 0.3s ease;
  }

  .floating-btn:hover {
    background-color: #1f6db6;
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(0, 0, 0, 0.4);
  }


  @media (max-width: 768px) {
    .floating-btn {
      bottom: 20px;
      right: 20px;
      padding: 10px 16px;
      font-size: 0.9rem;
    }
    
    .footer-content {
      padding: 1.5rem;
    }
    
    .utn-img {
      height: 4em;
      left: 1rem;
    }
    
    .ide-status {
      gap: 10px;
      font-size: 0.8rem;
    }
  }

  @media (max-width: 480px) {
    .ide-status {
      display: none;
    }
    
    .ide-footer {
      justify-content: center;
    }
    
    .utn-img {
      position: static;
      margin-bottom: 1rem;
    }
    
    .footer-content {
      flex-direction: column;
    }
  }
  
</style>
