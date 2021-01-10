vite.config.js for vite v.2 
 
```
export default defineConfig({
  build: {
    rollupOptions: {
      external: ['text-encoding', '@peculiar/webcrypto'],
    },
  },
  optimizeDeps: {
    include: [
      'vue',
      'gun',
      'gun/gun',
      'gun/sea',
      'gun/sea.js',
      'gun/lib/promise',
      'gun/lib/then',
      'gun/lib/webrtc',
      'gun/lib/load',
      'gun/lib/radix',
      'gun/lib/rindexed',
      'gun/lib/open',
    ],
  },
}
```