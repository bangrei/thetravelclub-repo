<template>
  <div class="page-skeleton" :class="variant">
    <div v-if="variant === 'details'" class="bone title"></div>
    <div v-if="variant === 'session'" class="bone title"></div>
    <div class="layout">
      <div class="media">
        <span class="bone image"></span>
        <div v-if="variant === 'session'" class="session-actions">
          <span class="bone counter"></span>
          <div class="action-row">
            <span class="bone button"></span>
            <span class="bone button wide"></span>
            <span class="bone button"></span>
          </div>
        </div>
      </div>
      <div class="panel">
        <template v-if="variant === 'details'">
          <span class="bone line"></span>
          <span class="bone line short"></span>
          <span class="bone line"></span>
          <span class="bone line short"></span>
          <span class="bone line"></span>
          <span class="bone price"></span>
          <span class="bone button cta"></span>
        </template>
        <template v-else>
          <div class="tabs">
            <span class="bone tab"></span>
            <span class="bone tab"></span>
          </div>
          <span class="bone field" v-for="n in 5" :key="n"></span>
        </template>
      </div>
    </div>
    <template v-if="variant === 'details'">
      <span class="bone section-title"></span>
      <div class="lower">
        <span class="bone map"></span>
        <div class="lines">
          <span class="bone line"></span>
          <span class="bone line"></span>
          <span class="bone line short"></span>
        </div>
      </div>
    </template>
  </div>
</template>

<script>
export default {
  name: "EventPageSkeleton",
  props: {
    variant: {
      type: String,
      default: "details",
    },
  },
};
</script>

<style scoped lang="scss">
.page-skeleton {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 20px;
  padding: 20px;
}

.bone {
  display: block;
  border-radius: 8px;
  background: linear-gradient(
    90deg,
    $secondary-color-20 25%,
    $secondary-color-10 37%,
    $secondary-color-20 63%
  );
  background-size: 400% 100%;
  animation: skeleton-shimmer 1.4s ease infinite;
  &:is(.title){
    margin-top: 50px;
  }
}

.crumbs {
  display: flex;
  margin-top: 50px;
  gap: 8px;
  .crumb {
    width: 72px;
    height: 14px;
    &.short {
      width: 96px;
    }
  }
}

.title {
  width: min(420px, 70%);
  height: 32px;
  margin-inline: 0;
}

.layout {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-top: 20px;
}

.media,
.panel,
.lines,
.session-actions {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.image {
  width: 100%;
  aspect-ratio: 5 / 3;
  border-radius: 20px;
}

.line {
  width: 100%;
  height: 16px;
  &.short {
    width: 62%;
  }
}

.price {
  width: 140px;
  height: 28px;
  margin-top: 8px;
}

.button {
  width: 100%;
  height: 40px;
  border-radius: 24px;
  &.cta {
    max-width: 220px;
    margin-top: 8px;
  }
  &.wide {
    flex: 1.4;
  }
}

.counter {
  width: 160px;
  height: 44px;
  border-radius: 24px;
  align-self: center;
}

.action-row {
  display: flex;
  gap: 12px;
}

.tabs {
  display: flex;
  gap: 8px;
}

.tab {
  width: 120px;
  height: 36px;
  border-radius: 12px 12px 0 0;
}

.field {
  width: 100%;
  height: 48px;
  border-radius: 12px;
}

.section-title {
  width: 180px;
  height: 28px;
  margin-top: 12px;
}

.lower {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.map {
  width: 100%;
  aspect-ratio: 5 / 3;
  border-radius: 16px;
}

@keyframes skeleton-shimmer {
  0% {
    background-position: 100% 0;
  }
  100% {
    background-position: 0 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .bone {
    animation: none;
  }
}

@media (min-width: 672px) {
  .page-skeleton {
    padding-inline: 60px !important;
  }
  .layout {
    flex-direction: row;
    gap: 24px;
  }
  .media {
    flex: 3;
    max-width: 60%;
    aspect-ratio: 5/3;
  }
  .details .media {
    max-width: 60%;
  }
  .session .media,
  .session .panel {
    flex: 1;
    max-width: none;
  }
  .panel {
    flex: 2;
    max-width: 40%;
    padding: 20px;
    border: 1px solid $secondary-color-20;
    border-radius: 24px;
    aspect-ratio: 5/3;
  }
  .session .panel {
    max-width: none;
    border: none;
    padding: 0;
  }
  .lower {
    flex-direction: row;
  }
  .map {
    flex: 1;
    aspect-ratio: 4 / 3;
  }
  .lines {
    flex: 1;
    justify-content: center;
  }
}

@media (min-width: 672px) and (max-width: 1024px) {
  .layout,
  .lower {
    flex-direction: column !important;
  }
  .media,
  .panel {
    aspect-ratio: 5/3;
    max-width: 100% !important;
  }
}
</style>
