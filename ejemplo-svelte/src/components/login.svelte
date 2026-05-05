<script lang="ts">
  let correo = $state('');
  let password = $state('');
  let mensaje = $state('');
  let esError = $state(false);

  // 2. Función que simula la validación del Login
  function iniciarSesion(event: Event) {
    // Evitamos que la página se recargue (comportamiento por defecto de los formularios)
    event.preventDefault();

    // Simulamos que verificamos en una base de datos
    if (correo === 'admin@gmail.com' && password === '1234') {
      mensaje = '¡Inicio de sesión exitoso! Bienvenido.';
      esError = false;
    } else {
      mensaje = 'Error: Credenciales incorrectas. ';
      esError = true;
    }
  }
</script>

<div class="tarjeta-login">
  <h2>Iniciar Sesión</h2>
  
  <!-- Escuchamos el evento submit del formulario -->
  <form onsubmit={iniciarSesion}>
    
    <div class="grupo-input">
      <label for="correo">Correo electrónico:</label>
      <!-- LA MAGIA DE SVELTE: bind:value conecta el input con la variable 'correo' automáticamente -->
      <input 
        type="email" 
        id="correo" 
        bind:value={correo} 
        placeholder="ejemplo@correo.com" 
        required 
      />
    </div>

    <div class="grupo-input">
      <label for="password">Contraseña:</label>
      <input 
        type="password" 
        id="password" 
        bind:value={password} 
        placeholder="••••" 
        required 
      />
    </div>

    <button type="submit">Ingresar</button>
  </form>

  <!-- Si hay un mensaje, lo mostramos en pantalla -->
  {#if mensaje}
    <!-- Usamos una clase dinámica: si esError es true, se aplica la clase 'alerta-error' -->
    <div class="alerta" class:alerta-error={esError}>
      {mensaje}
    </div>
  {/if}
</div>

<style>
  .tarjeta-login {
    max-width: 350px;
    margin: 0 auto;
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  }
  
  .grupo-input {
    margin-bottom: 15px;
    text-align: left;
  }

  label {
    display: block;
    margin-bottom: 5px;
    font-weight: bold;
    font-size: 14px;
  }

  input {
    width: 100%;
    padding: 8px;
    border: 1px solid #ccc;
    border-radius: 4px;
    box-sizing: border-box; /* Para que el padding no desborde */
  }

  button {
    width: 100%;
    padding: 10px;
    background-color: #ff3e00;
    color: white;
    border: none;
    border-radius: 4px;
    font-size: 16px;
    cursor: pointer;
  }

  button:hover {
    background-color: #e03600;
  }

  .alerta {
    margin-top: 15px;
    padding: 10px;
    background-color: #d4edda;
    color: #155724;
    border-radius: 4px;
    font-size: 14px;
  }

  /* Esta clase se aplica condicionalmente desde el HTML */
  .alerta-error {
    background-color: #f8d7da;
    color: #721c24;
  }
</style>