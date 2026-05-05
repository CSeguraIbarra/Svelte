<script>
  // En Svelte 5 usamos el "Rune" $state para crear una variable reactiva.
  // Si esta variable cambia, la pantalla se actualiza sola.
  let contador = $state(0);

  function incrementar() {
    contador += 1;
  }
</script>

<!-- Nuestro HTML (La Vista) -->
<div class="tarjeta">
  <h2>Ejemplo Sencillo: Contador</h2>
  <p>El botón ha sido presionado {contador} veces</p>
  
  <!-- Fíjate lo fácil que es llamar a la función en el evento onclick -->
  <button onclick={incrementar}>
    Sumar +1
  </button>
</div>

<!-- Nuestros Estilos (Solo afectan a este componente, no rompen el resto de la web) -->
<style>
  .tarjeta {
    padding: 20px;
    border: 1px solid #ccc;
    border-radius: 8px;
    text-align: center;
  }
  button {
    background-color: #ff3e00; /* Color oficial de Svelte */
    color: white;
    padding: 10px 20px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
  }
</style>