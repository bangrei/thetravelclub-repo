<template>
  <div class="currencies-container">
    <div class="currency-area" @click="toggleOpen">
      <slot></slot>
      <i class="dropdown-icon material-icons-outlined">expand_more</i>
    </div>
    <div :class="['currency-list', {'opened': isOpen}]">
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
  name: "EventCurrencyDropdown",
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
      selectedCurrency: -1,
      isOpen: false,
    }
  },
  computed: {
    currencySymbol(){
      if(this.selectedCurrency > -1){
        let one = this.conversions.currencies.find((it) => it.id == this.selectedCurrency);
        if(one) return one.currencySymbol;
        return "";
      }
      return this.conversions.parentCurrency.currencySymbol
    }
  },
  watch: {
    selectedCurrency(val){
      this.$emit('onSelectedCurrency', val);
    }
  },
  methods: {
    toggleOpen(){
      this.isOpen = !this.isOpen;
    }
  },
  mounted(){
    let self = this;
    window.addEventListener('click', (e) => {
      if (e.target.closest(".currencies-container")) {
        return;
      }
      self.isOpen = false;
    })
  }
}
</script>
<style lang="scss" scoped>
.currencies-container {
  width: fit-content;
  position: relative;

  .dropdown-icon {
    font-size: 1.3em !important;
  }

  .currency-area {
    display: flex;
    gap: 4px;
    align-items: center;
    cursor: pointer;
    &:hover {
      opacity: 0.8;
    }
  }

  .currency-list {
    position: absolute;
    &:not(.opened){
      display: none;
    }
    &:is(.opened){
      top: 30px;
      background: $white;
      display: flex;
      flex-direction: column;
      gap: 10px;
      padding: 12px;
      border-radius: 10px;
      border: 1px solid $secondary-color-20;
    }

    .currency {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .currency-label {
      font-size: small;
      white-space: nowrap;
    }
  }
}
</style>