<script setup>

    import proyecto1 from '/src/assets/img/projectCine.jpg';
    import proyecto2 from '/src/assets/img/projectPokeNuzlocke.jpg';
    import proyecto3 from '/src/assets/img/projectHotel.jpg';

    import { ref } from 'vue';

    const misProyectos = ref([
        {
            id: 1,
            src: proyecto1,
            titulo: "Aplicación de Reservas y Compras de un Cine (2025)",
            descripcion: "Junto a mi grupo Los Idos, creamos una aplicación en Java con menú interactivo que permite seleccionar una pelicula, reservar asientos, elegir medio de pago y finalizar la compra. Aun esta en fase Alfa.",
            projectoLink: "https://federico-giglio.github.io/cine-los-idos/",
            githubLink: "https://github.com/federico-giglio/cine-los-idos.git"
        },
        {
            id: 2,
            src: proyecto2,
            titulo: "Aplicacion azarosa para elegir Pokemones (2023)",
            descripcion: "Diseñé y desarrollé una aplicacion en javaScript a modo de juego para poder elegir tu equipo pokemon totalmente aleatorio, concepto muy divertido y buscado en la época",
            projectoLink: "https://marcosegui.github.io/pokeNuzlocke/",
            githubLink: "https://github.com/MarcoSegui/pokeNuzlocke.git"
        },
        {
            id: 3,
            src: proyecto3,
            titulo: "Aplicación de Reservas para Hoteles (2022)",
            descripcion: "Construí una aplicacion en fase Beta con JavaScript para realizar reservas en un hotel",
            projectoLink: "https://marcosegui.github.io/SeguiMarco_20045_Proyecto/",
            githubLink: "https://github.com/MarcoSegui/SeguiMarco_20045_Proyecto.git"
        }
    ]);

</script>


<template>

    <div class="galeria">
        <div class="proyecto" v-for="proyecto in misProyectos" :key="proyecto.id">
            <img :src="proyecto.src" :alt="proyecto.titulo">
            <div class="proyecto-info">
                <h3>{{ proyecto.titulo }}</h3>
                <p>{{ proyecto.descripcion }}</p>
                <div class="proyecto-links">
                    <a :href="proyecto.projectoLink" class="btn-ver-mas" target="_blank" rel="noopener noreferrer">
                        Ver Proyecto
                    </a>
                    <a :href="proyecto.githubLink" class="github-link" target="_blank" rel="noopener noreferrer">
                        Ver Código en GitHub
                    </a>
                </div>
            </div>
        </div>
    </div>

</template>


<style scoped>

    .galeria {
        width: 100%;
        height: 100%;
        display: flex;
        flex-wrap: wrap;
        gap: 20px;
        padding: 20px;
        justify-content: center;
    }

    .proyecto {
        display: flex;
        flex-direction: column;
        border: 2px solid #ddd;
        border-radius: 8px;
        overflow: hidden;
        background-color: #f9f9f9;
        max-width: 222px;
        flex: 1 1 300px;
        min-height: 450px;
        position: relative;
    }

    .proyecto img {
        width: 100%;
        height: auto;
        display: block;
        border: 1px solid #000000;
    }

    .proyecto-info {
        padding: 15px;
        text-align: center;
        display: flex;
        flex-direction: column;
        flex-grow: 1;
    }

    .proyecto-info h3 {
        margin: 10px 0;
        font-size: 1.3em;
        color: #333;
    }

    .proyecto-info p {
        margin: 10px 0;
        font-size: 1em;
        color: #666;
        flex-grow: 1;
    }

    .proyecto-links {
        display: flex;
        flex-direction: column;
        gap: 10px;
        margin-top: auto;
    }

    .proyecto-links .btn-ver-mas {
        background-color: #007BFF;
        color: #fff;
        padding: 10px 15px;
        border-radius: 5px;
        text-decoration: none;
        transition: background-color 0.3s;
    }

    .proyecto-links .btn-ver-mas:hover {
        background-color: #0056b3;
    }

    .proyecto-links .github-link {
        color: #333;
        text-decoration: none;
        font-size: 0.9em;
    }

    .proyecto-links .github-link:hover {
        text-decoration: underline;
    }

</style>