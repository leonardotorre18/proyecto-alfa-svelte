<script lang="ts">
	import "./layout.css";
	import favicon from "$lib/assets/favicon.svg";
	  import Icon from "@iconify/svelte";

	let { children } = $props();
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>

<header>
	<nav class="flex justify-between px-16 py-4 items-center">
		<div class="flex gap-8">
			<div class="text-lg font-bold flex items-center gap-1">
				<Icon icon="boxicons:thunder-filled" />
				Alfa
			</div>
			<div class="flex gap-3 font-semibold text-gray-400">
				<a href="/">Inicio</a>
				<a href="/games">Juegos</a>
				<a href="/events">Eventos</a>
			</div>
		</div>

		<div>
			<a href="/login">
				<button class="bg-cyan-400 px-4 py-2 uppercase text-gray-950 font-semibold">
					Iniciar Sesión
				</button>
			</a>
		</div>
	</nav>
</header>

{@render children()}

<footer class="px-16 py-8 space-y-3">
	<div class="flex">
		<div class="flex-1">
			<h2 class="text-lg font-bold">Alfa</h2>
			<p class="text-gray-400">
				The premier destination for competitive gaming, live broadcasts, and
				pro-player statistics.
			</p>
		</div>
		<div class="flex-1 flex gap-3 justify-end font-semibold text-gray-400">
			<a href="/">Inicio</a>
			<a href="/games">Juegos</a>
			<a href="/events">Eventos</a>
		</div>
	</div>
	<p>© 2024 ALFA. ALL RIGHTS RESERVED.</p>
</footer>
