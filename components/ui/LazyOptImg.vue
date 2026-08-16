<template>
    <div class="w-6 rounded">
        <NuxtImg
            :src="optimizedSrc"
            format="webp"
            alt="Lazy loading image"
            loading="lazy"
        />
    </div>
</template>
<script setup lang="ts">
const props = defineProps({
    src: {
        type: String,
        required: true,
    },
})

// Notion image URLs look like
// https://www.notion.so/image/<url-encoded-image-url>?table=block&id=...&cache=v2
// Passing them straight to Nuxt Image would encode the already encoded
// path once more, so resolve the original image URL before passing it on.
const optimizedSrc = computed(() => {
    try {
        const url = new URL(props.src)
        if (
            url.hostname === 'www.notion.so' &&
            url.pathname.startsWith('/image/')
        ) {
            return decodeURIComponent(url.pathname.slice('/image/'.length))
        }
    } catch {
        // Not a valid URL, use the src as-is
    }
    return props.src
})
</script>
