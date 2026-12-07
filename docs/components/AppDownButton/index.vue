<template>
  <div class="flex items-center justify-center px-[12px]">
    <ElButton
      style="--el-button-hover-link-text-color: var(--vp-c-brand-1)"
      :link="isLink"
      round
      class="self-center"
      @click="down"
      >{{ title }}</ElButton
    >
  </div>
</template>

<script setup lang="ts">
  import { ElButton } from 'element-plus'
  import { computed } from 'vue'
  import { detectOperatingSystem, trackEvent } from '../../utils/analytics'

  const props = defineProps<{
    i18n: 'en' | 'zh' | 'es' | 'vi'
    isLink?: boolean
  }>()

  const title = computed(() => {
    return props?.i18n === 'zh' ? '下载' : props?.i18n === 'es' ? 'Descargar' : props?.i18n === 'vi' ? 'Tải xuống' : 'Download'
  })

  const down = () => {
    const os = detectOperatingSystem()
    let downloadUrl = ''

    switch (os) {
      case 'Windows':
        downloadUrl =
          'https://github.com/xpf0000/FlyEnv/releases/download/v4.21.2/FlyEnv-Setup-4.21.2.exe'
        break
      case 'MacOS_X86':
        downloadUrl = 'https://github.com/xpf0000/FlyEnv/releases/download/v4.21.2/FlyEnv-4.21.2.dmg'
        break
      case 'MacOS_ARM64':
        downloadUrl =
          'https://github.com/xpf0000/FlyEnv/releases/download/v4.21.2/FlyEnv-4.21.2-arm64.dmg'
        break
      default:
        const url = window.location.href.includes('/zh/')
          ? '/zh/guide/getting-started'
          : window.location.href.includes('/es/')
            ? '/es/guide/getting-started'
            : '/guide/getting-started'
        trackEvent('download_click', { os, target: url, release_file: '' })
        window.location.href = url
        return
    }

    const releaseFile = downloadUrl.substring(downloadUrl.lastIndexOf('/') + 1)
    trackEvent('download_click', { os, target: downloadUrl, release_file: releaseFile })

    // Create an invisible a element and trigger download
    const link = document.createElement('a')
    link.href = downloadUrl
    // link.target = '_blank'
    link.download = releaseFile
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    trackEvent('download_start', { os, target: downloadUrl, release_file: releaseFile })
  }
</script>
