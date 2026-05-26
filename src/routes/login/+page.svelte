<main>
  <section class=" relative overflow-hidden px-16 py-8">
    <div>
      <img
        src="/login-background.png"
        class="absolute top-0 left-0 -z-10 w-full h-full opacity-80"
        alt=""
      />
      
    </div>
    <div class="max-w-xl mx-auto bg-gray-950/70 p-8 backdrop-blur-xs">
      <div class="text-center">
        <h1 class=" text-3xl font-semibold text-cyan-400 uppercase">
          Reino Neón
        </h1>
        <p>Identifícate para comenzar</p>
      </div>
      <form action="">
        <div class="space-y-5">
          <div class="flex flex-col gap-2">
            <label for="email" class="uppercase text-cyan-400 font-semibold"
              >Correo</label
            >
            <input
              type="email"
              name="email"
              id="email"
              placeholder="username@example.com"
              class="border-2 border-gray-400 px-4 py-1.5"
            />
          </div>
          <div class="flex flex-col gap-2">
            <label for="password" class="uppercase text-cyan-400 font-semibold"
              >Contraseña</label
            >
            <input
              type="password"
              name="password"
              placeholder="********"
              class="border-2 border-gray-400 px-4 py-1.5"
            />
          </div>
          <div class="flex justify-end">
            <p>¿Olvidaste tu contraseña?</p>
          </div>
          <button
            type="submit"
            class="bg-cyan-400 px-4 py-2 uppercase text-gray-950 font-semibold mx-auto block"
            >Iniciar Sesión</button
          >
        </div>
      </form>

      <div class="text-center mt-6">
        <p>Si no tienes cuenta puedes <a href="/" class="text-cyan-400">registrarte aquí</a></p>
      </div>
    </div>
  </section>
</main>
