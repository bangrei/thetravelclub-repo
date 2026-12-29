<template>
  <layout-variant-two>
    <template v-slot:header>
      <base-nav-secondary />
      <base-nav-content />
    </template>
    <template v-slot:body>
      <div class="pr-container white-smokey">
        <div class="pr-banner">
          <base-responsive-image class="pr-image" name="receipt-storage-banner" alt="Insurance" sizes="100vw" loading="eager" />
          <base-responsive-image class="pr-image mobile-view" name="receipt-storage-thumbnail" alt="Insurance" sizes="100vw"
            loading="eager" />
          <div class="pr-banner-content">
            <div class="pr-banner-text short">Receipt storage, simplified.</div>
            <div class="pr-banner-text">
              Store your receipts safely to enjoy smooth, effortless warranty claims.
            </div>
          </div>
        </div>
        <div class="pr-content">
          <h1 class="receipt-header">The Travel Club Receipt Storage Process</h1>
          <div class="receipt-body">
            <ul>
              <li>
                <label for="">SAVE YOUR PROOF OF PURCHASE</label>
                <span>Keep your physical or digital receipt to confirm your purchase from an authorized The Travel Club store.</span>
              </li>
              <li>
                <label for="">UPLOAD YOUR RECEIPT</label>
                <span>Complete the form below with your purchase details and upload a photo of your receipt.</span>
              </li>
              <li>
                <label for="">CLAIM WHEN NEEDED</label>
                <span>Request your receipt for a warranty claim if a defect appears during your product’s warranty period.</span>
              </li>
            </ul>
            <b>IMPORTANT NOTES</b>
            <ul>
              <li class="dot">
                <span>Each brand sets its own warranty guidelines and coverage terms during the warranty period.</span>
              </li>
              <li class="dot">
                <span>
                  The Travel Club Receipt Storage Portal does not cover warranty claims outside the Philippines. 
                  We can only provide a copy of your receipt if needed for international assistance.
                </span>
              </li>
            </ul>
            <h2>Receipt Storage Form</h2>
            <iframe 
              aria-label="Receipt Storage" 
              src="https://app.formcrafts.com/tnvcsqc?iframe=true"></iframe>
          </div>
        </div>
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
ul {
  padding-inline: 20px;
  margin: 0;
  li {
    text-align: left;
    align-items: flex-start;
    justify-content: flex-start;
    &:not(.dot){
      list-style: decimal;
      &::marker {
        font-weight: 600;
      }
    }
    margin-bottom: 20px;
    label {
      display: block;
      font-weight: bold;
    }
  }
}
.pr-container {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 24px;
  align-items: flex-start;
  justify-content: flex-start;
}

.pr-banner {
  width: 100%;
  aspect-ratio: 5/3;
  background: black;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  overflow: hidden;

  &::before {
    position: absolute;
    left: 0;
    right: 0;
    bottom: 0;
    top: 0;
    content: "";
    z-index: 1;
    pointer-events: none;
    background: rgba(0, 0, 0, 0.4);
  }

  .pr-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    position: absolute;
    inset: 0;
    pointer-events: none;
    z-index: 0;
    &:not(.mobile-view) {
      display: none;
    }
  }

  .pr-banner-content {
    z-index: 2;
    width: 100%;
    height: 100%;
    max-width: 650px;
    margin-inline: auto;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 24px;
    color: $white;

    .pr-banner-text {
      font-size: 16px;
      display: block;
      margin-bottom: 24px;
      line-height: 28px;
      max-width: calc(100% - 50px);
      margin-inline: auto;
    }
  }
}

.pr-content {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: flex-start;
}
.receipt-header {
  margin-top: 48px;
  text-align: left;
  width: calc(100% - 40px);
  margin-inline: 20px;
  padding-bottom: 10px;
  border-bottom: 1px solid $secondary-color-50;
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
  display: block;
  height: 1817.12px;
  width: 500px;
  margin-inline: auto;
  max-width: 100%;
  border: 0;
  box-shadow: 0 0 0 .5px rgba(30, 30, 30, .1), 0px 1px 2px rgb(30, 30, 30, .08);
  border-radius: 3px;
}
@media (min-width:672px) {
  .pr-image {
    &:is(.mobile-view){
      display: none;
    }
    &:not(.mobile-view) {
      display: block !important;
    }
  }
  .receipt-body {
    padding-inline: 7%;
  }
  .receipt-header {
    width: calc(100% - 14%);
    margin-inline: 7%;
  }
  .pr-banner {
    .pr-banner-content {
      .pr-banner-text {
        font-size: 24px;
        line-height: 40px;
        max-width: 500px;
      }
    }
  }
}

@media (min-width: 672px) and (max-width: 1024px) {
  .pr-banner {
    aspect-ratio: 5/2;
  }
}

@media (min-width: 1025px) {
  .pr-banner {
    aspect-ratio: 5/1.5;
  }
}
</style>