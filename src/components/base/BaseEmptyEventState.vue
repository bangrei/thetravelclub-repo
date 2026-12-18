<template>
  <div class="empty-wrapper">
    <img :src="require('@/assets/images/feed-empty-state.png')"/>
    <label>Hmm... nothing turned up</label>
    <span>No activities match your search. Stay updated for the upcoming events.</span>
  </div>
</template>
<script>
export default {
  name: "BaseEmptyEventState",
}
</script>
<style scoped lang="scss">
.empty-wrapper {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 16px;
  align-items: center;
  padding: 24px;
  img {
    max-width: 160px;
    width: 100%;
    margin-inline: auto;
  }
  label {
    font-family: 'Akzidenz Grotesk Regular', sans-serif;
    font-size: 24px;
    line-height: 38px;
    font-weight: 600;
  }
  span {
    font-family: "Akzidenz Grotesk Regular" !important;
  }
}
</style>