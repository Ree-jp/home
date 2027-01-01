<script lang="ts">
  import { page } from '$app/state';

  const SITE_URL = 'https://about.reesuke.com';

  let {
    title,
    description = '',
    type = 'website',
    image = '/images/icon.webp',
    largeImage = false,
    jsonLd
  }: {
    title: string;
    description?: string;
    type?: 'website' | 'article';
    image?: string;
    largeImage?: boolean;
    jsonLd?: Record<string, unknown>;
  } = $props();

  let url = $derived(`${SITE_URL}${page.url.pathname}`);
  let imageUrl = $derived(new URL(image, SITE_URL).href);
  // 記事タイトル等に script の閉じタグが含まれても壊れないように < をエスケープする
  let jsonLdTag = $derived(
    jsonLd
      ? `<script type="application/ld+json">${JSON.stringify(jsonLd).replace(/</g, '\\u003c')}<\/script>`
      : ''
  );
</script>

<svelte:head>
  <title>{title}</title>
  {#if description}
    <meta name="description" content={description} />
    <meta property="og:description" content={description} />
  {/if}
  <meta property="og:site_name" content="reesuke" />
  <meta property="og:locale" content="ja_JP" />
  <meta property="og:type" content={type} />
  <meta property="og:title" content={title} />
  <meta property="og:url" content={url} />
  <meta property="og:image" content={imageUrl} />
  <meta name="twitter:card" content={largeImage ? 'summary_large_image' : 'summary'} />
  <meta name="twitter:site" content="@reesuke_" />
  {@html jsonLdTag}
</svelte:head>
