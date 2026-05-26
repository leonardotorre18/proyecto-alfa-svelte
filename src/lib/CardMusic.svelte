<script>
  let { song } = $props()
</script>

<div class="px-3 py-2 flex items-center gap-2">
  <div class="w-10 h-10 rounded-full overflow-hidden">
    <img
      src={song.album.image.url}
      class="w-full h-full object-cover"
      alt=""
    >
  </div>
  <div>
    <p class="font-semibold">{song.title}</p>
    <p class="opacity-60 text-sm">{song.author.name}</p>
  </div>
</div>