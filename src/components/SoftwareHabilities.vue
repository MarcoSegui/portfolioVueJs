<script setup>

    import img1 from '/src/assets/imgIcon/js.svg';
    import img2 from '/src/assets/imgIcon/python.svg';
    import img3 from '/src/assets/imgIcon/html-css.svg';
    import img4 from '/src/assets/imgIcon/java.svg';
    import img5 from '/src/assets/imgIcon/sql.svg';
    import img6 from '/src/assets/imgIcon/react.svg';
    import img7 from '/src/assets/imgIcon/vue.svg';
    import img8 from '/src/assets/imgIcon/node.svg';
    import img11 from '/src/assets/imgIcon/git.svg';
    import img15 from '/src/assets/imgIcon/visual.svg';
    import img16 from '/src/assets/imgIcon/mongo.svg';
    import img17 from '/src/assets/imgIcon/mysql.svg';
    import img19 from '/src/assets/imgIcon/arg.svg';
    import img20 from '/src/assets/imgIcon/eeuu.svg';

    import { ref } from 'vue';

    const habilidades = ref([
        {
            id: 1, nombre: 'Lenguajes de Programación', habilidades: [
                { id: 1, nombre: 'JavaScript', nivel: 'Avanzado', icono: img1 },
                { id: 2, nombre: 'Python', nivel: 'Avanzado', icono: img2 },
                { id: 3, nombre: 'HTML/CSS', nivel: 'Avanzado', icono: img3 },
                { id: 4, nombre: 'Java', nivel: 'Avanzado', icono: img4 },
                { id: 5, nombre: 'SQL', nivel: 'Intermedio', icono: img5 }
            ]
        },
        {
            id: 2, nombre: 'Frameworks y Librerías', habilidades: [
                { id: 1, nombre: 'React.js', nivel: 'Intermedio', icono: img6 },
                { id: 2, nombre: 'Vue.js', nivel: 'Intermedio', icono: img7 },
                { id: 3, nombre: 'Node.js', nivel: 'Intermedio', icono: img8 }
            ]
        },
        {
            id: 3, nombre: 'Herramientas y Software', habilidades: [
                { id: 1, nombre: 'Git', nivel: 'Avanzado', icono: img11 },
                { id: 2, nombre: 'Visual Studio Code', nivel: 'Avanzado', icono: img15 }
            ]
        },
        {
            id: 4, nombre: 'Bases de Datos', habilidades: [
                { id: 1, nombre: 'MongoDB', nivel: 'Intermedio', icono: img16 },
                { id: 2, nombre: 'MySQL', nivel: 'Intermedio', icono: img17 }
            ]
        },
        {
            id: 5, nombre: 'Idiomas', habilidades: [
                { id: 1, nombre: 'Español', nivel: 'Nativo', icono: img19 },
                { id: 2, nombre: 'Inglés', nivel: 'Intermedio (B1)', icono: img20 }
            ]
        }
    ]);

</script>


<template>

    <div class="skills-contenedor">
        <div v-for="categoria in habilidades" :key="categoria.id" class="skills-categoria">
            <h3>{{ categoria.nombre }}</h3>
            <ul class="skills">
                <li v-for="habilidad in categoria.habilidades" :key="habilidad.id" class="skill">
                    <img :src="habilidad.icono" :alt="habilidad.nombre" class="skill-icon">
                    <div class="skill-info">
                        <span class="skill-nombre">{{ habilidad.nombre }}</span>
                        <span class="skill-nivel">{{ habilidad.nivel }}</span>
                    </div>
                </li>
            </ul>
        </div>
    </div>

</template>


<style scoped>

    .skills-contenedor {
        padding: 2rem;
    }

    .skills-categoria {
        margin-bottom: 2rem;
    }

    .skills-categoria h3 {
        margin-bottom: 1rem;
        font-size: 1.5em;
        color: aliceblue;
        font-weight: bold;
    }

    .skills {
        display: flex;
        flex-wrap: wrap;
        gap: 1.5rem;
        padding: 0;
        list-style: none;
    }

    .skill {
        display: flex;
        align-items: center;
        gap: 1rem;
        padding: 0.75rem;
        border-radius: 8px;
        background-color: rgba(255, 255, 255, 0.1);
        transition: background-color 0.3s ease;
    }

    .skill:hover {
        background-color: rgba(2, 151, 151, 0.3);
    }

    .skill-icon {
        width: 50px;
        height: 50px;
        object-fit: contain;
        flex-shrink: 0;
    }

    .skill-info {
        display: flex;
        flex-direction: column;
    }

    .skill-nombre, .skill-nivel {
        color: white;
        font-size: 1em;
    }

    .skill-nombre {
        font-weight: bold;
    }

</style>

