<script setup>

    import{ref} from 'vue';

        const saludo = ref('¡Hola! Mi nombre es Marco');
        const descripciones = ref([ 
            'Soy un desarrollador en formación con gran pasión por la programación. Actualmente curso la Tecnicatura Universitaria en Programación en la UTN - San Rafael, donde he completado exitosamente el primer año. Formo parte del grupo de estudio "Los Idos", colaborando activamente en proyectos que fortalecen mis habilidades técnicas y de trabajo en equipo.',
            'Mi journey en programación comenzó durante la pandemia, donde me dediqué intensivamente a profesionalizarme mediante cursos y aprendizaje autodidacta. Hoy busco mi primera experiencia laboral en el sector IT para aplicar mis conocimientos, contribuir con soluciones innovadoras y continuar mi crecimiento profesional en un entorno colaborativo.'
    ]);

    const clasesParrafos = ref(['parrafo1', 'parrafo2']);

</script>


<template>

    <div>
        <div class="container-img">
            <img src= '/src/assets/img/myPhoto.jpg' class="profile-img">            
        </div>
        <h1>{{ saludo }}
            <span class="busco-trabajo">Busco Trabajo</span>
        </h1>
        <p v-for="(descripcion, index) in descripciones" 
           :key="index" 
           :class="clasesParrafos[index]">
            {{ descripcion }}
        </p>
    </div>

</template>


<style scoped>

    h1 {
        font-size: 2.2rem;
        font-weight: 700;
        color:#f7976b;
        margin-bottom: 25px;
        display: flex;
        justify-content: space-between;
        align-items: center;
        flex-wrap: wrap;
        gap: 15px;
    }

    .busco-trabajo {
        background-color:#2f9958;
        color: white;
        padding: 8px 20px;
        border-radius: 4px;
        font-size: 1rem;
        font-weight: 600;
        white-space: nowrap;
    }

    .parrafo1   {
        color: rgb(204, 204, 204);
    }

    .parrafo2   {
        color: rgb(236, 204, 98);
    }    

    p {
    font-size: 1.2rem;
    font-weight: 600;
    margin-bottom: 1rem;
    }

    .profile-img {
    width: 180px;
    height: 180px;
    border-radius: 50%;
    border: 4px solid #00a8e8;
    object-fit: cover;
    transition: all 0.4s ease;
    }

    .container-img {
    height: 200px;
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
    margin-bottom: 20px;
    }

</style>