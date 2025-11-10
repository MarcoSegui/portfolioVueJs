<script setup>

    import linkedin from '/src/assets/imgIcon/linkedin_icon.svg';
    import instagram from '/src/assets/imgIcon/instagram_icon.svg';
    import github from '/src/assets/imgIcon/github_icon.svg';
    import cv from '/src/assets/imgIcon/cv_resume_icon.svg';

    const title = 'Marco Antonio Seguí';
    const descripcion = 'Técnico Universitario en Programación';
    const residencia = 'Mendoza, Argentina';
    const presentacion = 'Bienvenido a mi portfolio personal de proyectos educativos';
    const redesSociales = [
        { id: 1, name: 'linkedin', src: linkedin, url: 'www.linkedin.com/in/marco-antonio-segui-2ab2a3248' },
        { id: 2, name: 'Instagram', src: instagram, url: 'https://www.instagram.com/marco.segui' },
        { id: 3, name: 'github', src: github, url: 'https://github.com/MarcoSegui' },
        { id: 4, name: 'curriculum', src: cv, url: 'none' },
    ];
    const telefono = '+54 9 261 623 XXXX';

</script>


<template>

  <section class="datos-personales">
    <div class="card">

      <!-- Línea 1 -->
      <div class="code-line">
        <span class="line-number">1</span>
        <span class="code-keyword">const</span>
        <span class="code-text-name">name</span>
        <span class="code-operator"> = </span>
        <span class="code-string">{{title}}</span>
        <span class="code-operator">;</span>
      </div>
      
      <!-- Línea 2 (empy)-->
      <div class="code-line">
        <span class="line-number">2</span>
      </div>
      
      <!-- Línea 3 -->
      <div class="code-line">
        <span class="line-number">3</span>
        <span class="code-text">console</span>
        <span class="code-operator">.</span>
        <span class="code-function">log</span>
        <span class="code-operator">(</span>
        <span class="code-string">{{descripcion}}</span>
        <span class="code-operator">)</span>
        <span class="code-operator">;</span>
        <span class="code-comment"> //A futuro</span>
      </div>
      
      <!-- Línea 4 (empy)-->
      <div class="code-line">
        <span class="line-number">4</span>
      </div>
      
      <!-- Línea 5 -->
      <div class="code-line">
        <span class="line-number">5</span>
        <span class="code-comment">/* {{presentacion}} */</span>
      </div>

      <!-- Línea 6 (empy)-->
      <div class="code-line">
        <span class="line-number">6</span>
      </div>

      <ul class="container-lista">
        <li v-for="red in redesSociales" :key="red.id">
          <a :href="red.url"><img class="icon-redsocial" :src="red.src" width="35rem" :alt="red.name"></a>
        </li>
      </ul>
      <h3>☎ Mi Teléfono personal: {{ telefono }}</h3>
      <h4>{{ residencia }}</h4>
    </div>
  </section>

</template>


<style scoped>

    .card {
        background-color: #1e1e1e;
        border-radius: 8px;
        padding: 25px;
        margin: 10px;
        font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
        color: #d4d4d4;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
    }

    .code-line {
        display: flex;
        align-items: center;
        margin-bottom: 6px;
        line-height: 1.6;
        font-size: 1.6rem;
    }

    .line-number {
        color: #6e7681;
        margin-right: 20px;
        font-size: 1.5rem;
        min-width: 35px;
        text-align: right;
        user-select: none;
    }

    .code-keyword {
        color: #569cd6;
        font-weight: normal;
        margin-right: 8px;
    }

    .code-text {
        color: #9cdcfe;
    }

    .code-text-name {
        color: #9cdcfe;
        margin-right: 8px;
    }

    .code-string {
        color: #ce9178;
        margin-left: 8px;
    }

    .code-operator {
        color: #d4d4d4;
    }

    .code-function {
        color: #dcdcaa;
    }

    .code-comment {
        color: #6a9955;
        font-style: italic;
        margin-left: 8px;
    }

    .container-lista {
        display: flex;
        justify-content: center;
        list-style: none;
        padding: 25px 0 0 0;
        margin: 25px 0 0 0;
        border-top: 1px solid #2d2d2d;
    }

    .icon-redsocial {
        align-items: center;
        background-color: aliceblue;
        border-radius: 50%;
        padding: 2px;
        margin: 5px;
        box-shadow: 0 0 5px rgba(95, 124, 205, 0.934);
    }

    .icon-redsocial:hover {
        background-color: rgb(28, 41, 52);
        box-shadow: 0 0 5px rgba(251, 249, 249, 0.934);
    }

    h3, h4 {
        font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
        color: #d4d4d4;
        text-align: center;
        margin: 12px 0;
        font-size: 1.1rem;
    }

    h3 {
        font-weight: normal;
    }

    h4 {
        font-weight: normal;
    }

</style>







