<template>
  <div id="app" v-cloak>
    <router-view v-slot="{ Component }" class="page">
      <transition name="page" mode="out-in">
        <component :is="Component" />
      </transition>
    </router-view>
  </div>
</template>

<script>
import content from "./data/content.js";

export default {
  name: "app",
  head() {
    const script = [];
    if (process.env.NODE_ENV === "production") {
      script.push({
        defer: true,
        src: "/_i/c.js",
        "data-website-id": "fed790a0-e633-4adb-9f4b-efb8e339047c",
      });
    }
    return {
      title: content.meta.title,
      titleTemplate: `%s // — ${content.meta.title}`,
      script,
    };
  },
  mounted() {
    document.dispatchEvent(new Event("custom-render-trigger"));
  },
};
</script>

<style lang="scss">
@use "scss/main";

#app {
  overflow: hidden;
  width: 100%;
  font-family: "Montserrat", sans-serif;
  font-weight: 400;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;

  .page {
    will-change: transform, opacity;
  }
}
</style>
