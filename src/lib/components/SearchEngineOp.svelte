<script>
  let {
    title = "Antoine Phan",
    description = "Personal website and portfolio of Antoine Phan (@notkaramel).",
    canonical = "https://antoinephan.com",
  } = $props();
</script>

<svelte:head>
  <title>{title}</title>
  <meta name="description" content={description} />
  <link rel="canonical" href={canonical} />
</svelte:head>
