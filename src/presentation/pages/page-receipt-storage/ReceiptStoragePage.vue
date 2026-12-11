<template>
  <layout-variant-two>
    <template v-slot:header>
      <base-nav-secondary />
      <base-nav-content />
    </template>
    <template v-slot:body>
      <h1 class="receipt-header">Receipt Storage</h1>
      <div class="receipt-body">
        <h2>The Travel Club Receipt Portal</h2>
        <p>Our products are made to exacting standards so you are assured of great travels ahead. However, if any product turns out to have a defect during its warranty period, we aim to make the warranty-claiming process as convenient as possible.</p>
        <p>For a smoother journey of warranty claims, kindly save your in-store and online receipt as proof of purchase. As we require proof of payment when processing a warranty claim, this will verify that your purchase was made at an authorized Travel Club store.</p>
        <p>Keep in mind that each brand provides different warranty guidelines for products purchased. This receipt storage portal does not cover warranty claims outside the Philippines but we can help you provide a copy of the receipt if needed.</p>
        <p>Please upload 1 item for multiple bags/ luggage transactions.</p>
        <iframe 
          aria-label="Receipt Storage" 
          src="https://app.formcrafts.com/tnvcsqc?iframe=true"></iframe>
      </div>
    </template>
  </layout-variant-two>
</template>
<script>
import LayoutVariantTwo from "@/components/layout/LayoutVariantTwo.vue";
export default {
  name: "ReceiptStoragePage",
  components: {
    LayoutVariantTwo
  }
}
</script>
<style scoped lang="scss">
.receipt-header {
  margin-top: 48px;
  text-align: center;
}
.receipt-body {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: flex-start;
  gap: 20px;
  padding-inline: 20px;
  padding-block: 40px;
  p {
    text-align: left;
    line-height: normal;
  }
}
iframe {
  display:block;
  height:1817.12px;
  width:500px;
  max-width:100%;
  border:0;
  box-shadow: 0 0 0 .5px rgba(30, 30, 30, .1), 0px 1px 2px rgb(30, 30, 30, .08);
  border-radius:3px;
}
@media (min-width:672px) {
  .receipt-body {
    padding-inline: 7%;
  }
}
</style>