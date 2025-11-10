<script setup>

    const enviarMensaje = (event) => {
        event.preventDefault();
        
        const formData = new FormData(event.target);
        const datos = Object.fromEntries(formData);
        
        // Preparar datos para el mailto
        const asunto = encodeURIComponent(datos.asunto || 'Contacto desde Portfolio');
        const cuerpo = encodeURIComponent(
            `Nombre: ${datos.nombre}\nEmail: ${datos.email}\nMensaje: ${datos.mensaje}`
        );
        
        // Abrir cliente de correo
        window.location.href = `mailto:marcosegui.utn@gmail.com?subject=${asunto}&body=${cuerpo}`;
        
        // Opcional: Resetear formulario después de enviar
        event.target.reset();
    };

</script>


<template>

    <section id="contacto" class="section">
        <div class="container">
            <h2>✉ Formulario de contacto</h2>
            <div class="contact-grid">
                <form class="tarjeta" @submit="enviarMensaje">
                    <div class="formulario">
                        <input type="text" name="nombre" placeholder="Nombre" required>
                    </div>
                    <div class="formulario">
                        <input type="email" name="email" placeholder="Email" required>
                    </div>
                    <div class="formulario">
                        <input type="text" name="asunto" placeholder="Asunto">
                    </div>
                    <div class="formulario">
                        <textarea name="mensaje" placeholder="Mensaje" rows="5" required></textarea>
                    </div>
                    <button type="submit" class="btn">Enviar mensaje</button>
                </form>
            </div>
        </div>
    </section>

</template>


<style scoped>

    .section {
        padding: 4rem 2rem;
    }

    .container {
        max-width: 800px;
        margin: 0 auto;
    }

    h2 {
        text-align: center;
        margin-bottom: 3rem;
        font-size: 1.5rem;
        color: #ce9178;
        font-weight: bold
    }

    .contact-grid {
        display: grid;
        grid-template-columns: 1fr;
        gap: 30px;
    }

    .tarjeta {
        background: rgba(255, 255, 255, 0.13);
        padding: 40px;
        border-radius: 10px;
        box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
    }

    .formulario {
        margin-bottom: 20px;
    }

    .formulario input,
    .formulario textarea {
        width: 100%;
        padding: 12px;
        border: 1px solid #dddddda8;
        border-radius: 5px;
        font-family: inherit;
        font-size: 1rem;
        transition: border-color 0.3s ease;
    }

    .btn {
        background-color: #00a8e8;
        color: white;
        padding: 12px 30px;
        border: none;
        border-radius: 5px;
        font-size: 1rem;
        cursor: pointer;
        transition: background-color 0.3s ease;
        width: 100%;
    }

    .btn:hover {
        background-color: #0090c5;
    }

</style>