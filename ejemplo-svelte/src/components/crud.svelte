<script lang="ts">
  // Definimos la estructura de cómo se verá una categoría (TypeScript)
  type Categoria = {
    id: number;
    nombre: string;
  };

  // 1. Nuestros datos reactivos iniciales ($state)
  let categorias = $state<Categoria[]>([
    { id: 1, nombre: 'Hardware' },
    { id: 2, nombre: 'Redes y Telecomunicaciones' },
    { id: 3, nombre: 'Desarrollo de Software' }
  ]);
  
  let nombreCategoria = $state(''); // Lo que el usuario escribe en el input
  let idEditando = $state<number | null>(null); // Para saber si estamos creando o editando

  // 2. Funciones del CRUD
  function guardarCategoria(event: Event) {
    event.preventDefault();
    if (!nombreCategoria.trim()) return; // Evitamos guardar textos vacíos

    if (idEditando !== null) {
      // UPDATE: Buscamos la categoría y actualizamos su nombre
      const index = categorias.findIndex(c => c.id === idEditando);
      if (index !== -1) {
        categorias[index].nombre = nombreCategoria; // ¡Svelte detecta este cambio directo!
      }
      idEditando = null; // Terminamos de editar
    } else {
      // CREATE: Creamos una nueva y la añadimos a la lista
      const nuevaCategoria = {
        id: Date.now(), // Generamos un ID rápido basado en la fecha actual
        nombre: nombreCategoria
      };
      categorias.push(nuevaCategoria); // Svelte 5 hace que el .push() actualice la pantalla
    }
    
    nombreCategoria = ''; // Limpiamos el input
  }

  function editarCategoria(cat: Categoria) {
    nombreCategoria = cat.nombre;
    idEditando = cat.id;
  }

  function eliminarCategoria(id: number) {
    // DELETE: Filtramos la lista para dejar todos menos el que queremos borrar
    categorias = categorias.filter(c => c.id !== id);
  }
</script>

<div class="tarjeta-crud">
  <h2>Gestión de Categorías (CRUD)</h2>

  <form class="formulario" onsubmit={guardarCategoria}>
    <input 
      type="text" 
      bind:value={nombreCategoria} 
      placeholder="Nombre de la categoría..." 
      required
    />
    <button type="submit" class={idEditando ? 'btn-editar' : 'btn-guardar'}>
      {idEditando ? 'Actualizar' : 'Añadir'}
    </button>
    
    <!-- Botón para cancelar la edición -->
    {#if idEditando !== null}
      <button type="button" class="btn-cancelar" onclick={() => { idEditando = null; nombreCategoria = ''; }}>
        Cancelar
      </button>
    {/if}
  </form>

  <!-- LEER (Lista de categorías) -->
  <ul class="lista-categorias">
    <!-- LA MAGIA DE SVELTE: El bloque {#each} para iterar sobre arreglos -->
    {#each categorias as categoria}
      <li>
        <span class="texto-categoria">{categoria.nombre}</span>
        <div class="acciones">
          <button class="btn-accion btn-editar-lista" onclick={() => editarCategoria(categoria)}>✏️</button>
          <button class="btn-accion btn-eliminar" onclick={() => eliminarCategoria(categoria.id)}>🗑️</button>
        </div>
      </li>
    {:else}
      <!-- Este bloque se muestra automáticamente si el arreglo está vacío -->
      <li class="vacio">No hay categorías. ¡Añade una!</li>
    {/each}
  </ul>
</div>

<style>
  .tarjeta-crud {
    max-width: 500px;
    margin: 0 auto;
    padding: 20px;
    background-color: #f9f9f9;
    border: 1px solid #ddd;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.05);
  }

  .formulario {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
  }

  input {
    flex-grow: 1;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 4px;
  }

  button {
    padding: 10px 15px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-weight: bold;
    color: white;
  }

  .btn-guardar { background-color: #10b981; }
  .btn-guardar:hover { background-color: #059669; }
  
  .btn-editar { background-color: #3b82f6; }
  .btn-editar:hover { background-color: #2563eb; }
  
  .btn-cancelar { background-color: #6b7280; }

  .lista-categorias {
    list-style: none;
    padding: 0;
    margin: 0;
  }

  .lista-categorias li {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: white;
    padding: 12px;
    border: 1px solid #eee;
    margin-bottom: 8px;
    border-radius: 4px;
  }

  .vacio {
    text-align: center;
    color: #666;
    font-style: italic;
    justify-content: center !important;
  }

  .acciones {
    display: flex;
    gap: 5px;
  }

  .btn-accion {
    padding: 5px 8px;
    font-size: 14px;
    border-radius: 4px;
  }

  .btn-editar-lista { background-color: transparent; color: black; border: 1px solid #ddd;}
  .btn-eliminar { background-color: #ef4444; }
  .btn-eliminar:hover { background-color: #dc2626; }
</style>