<script lang="ts">
  import Contador from './components/ejemplo.svelte';
  import Login from './components/login.svelte';
  import Crud from './components/crud.svelte';

  let vistaActual = 'ejemplo'; // Vista por defecto

  function cambiarVista(nuevaVista: string) {
    vistaActual = nuevaVista;
  }
</script>

<main>
  <h1>Presentación Svelte - Grupo 4</h1>
  
  <nav>
    <button onclick={() => cambiarVista('ejemplo')}>Ejemplo Sencillo</button>
    <button onclick={() => cambiarVista('login')}>Login</button>
    <button onclick={() => cambiarVista('crud')}>CRUD Categorías</button>
  </nav>

  <div class="contenedor-vista">
    {#if vistaActual === 'ejemplo'}
      <Contador />
    {:else if vistaActual === 'login'}
      <Login />
    {:else if vistaActual === 'crud'}
      <Crud />
    {/if}
  </div>
</main>

<style>
  main {
    max-width: 800px;
    margin: 0 auto;
    font-family: Arial, sans-serif;
  }
  nav {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
    justify-content: center;
  }
  nav button {
    padding: 10px 15px;
    cursor: pointer;
    background-color: #333;
    color: white;
    border: none;
    border-radius: 4px;
  }
  nav button:hover {
    background-color: #ff3e00; /* Naranja de Svelte */
  }
  .contenedor-vista {
    padding: 20px;
    border: 2px dashed #ccc;
    border-radius: 8px;
  }
</style>