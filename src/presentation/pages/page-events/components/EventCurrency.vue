<template>
  <div class="currencies-container">
    <div class="currency-list">
      <div class="currency">
        <input :name="'currency_'+eventId" type="radio" :value="-1" v-model="selectedCurrency">
        <div class="currency-label">
          <span v-html="conversions.parentCurrency.currencyName"></span>
        </div>
      </div>
      <div class="currency" v-for="curr in conversions.currencies" :key="curr.id">
        <input :name="'currency_' + eventId" type="radio" :value="curr.id" v-model="selectedCurrency">
        <div class="currency-label">
          <span v-html="curr.currencyName"></span>
        </div>
      </div>
    </div>
  </div>
</template>
<script>
export default {
  name: "EventCurrency",
  props: {
    conversions: {
      type: Object,
      default: () => {}
    },
    eventId: {
      type: String,
      default: "-1"
    }
  },
  data(){
    return {
      selectedCurrency: -1
    }
  },
  watch: {
    selectedCurrency(val){
      this.$emit('onSelectedCurrency', val);
    }
  }
}
</script>
<style lang="scss" scoped>
.currencies-container {
  width: 100%;
  max-width: 300px;
  margin-left: auto;

  .currency-list {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    justify-content: flex-end;

    .currency {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .currency-label {
      font-size: small;
    }
  }
}
</style>