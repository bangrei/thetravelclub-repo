<template>
  <layout-variant-two>
    <template v-slot:header>
      <base-nav-secondary />
      <base-nav-content />
    </template>
    <template v-slot:body>
      <div class="pr-container">
        <div class="pr-banner">
          <base-responsive-image
            class="pr-image"
            name="insurance"
            alt="Insurance"
            sizes="100vw"
            loading="eager"
          />
          <div class="pr-banner-content">
            <div class="pr-banner-text short">Travel is unpredictable. Your response shouldn't be.</div>
            <div class="pr-banner-text">
              Safeguard your trip with The Travel Club’s trusted insurance providers.
            </div>
          </div>
        </div>
        <div class="pr-content">
          <a :href="registerLink" class="button" target="_blank">Register Here <i class="material-icons-outlined">launch</i></a>
          <div class="pr-title">Pioneer Insurance</div>
          <InsuranceItem :image="pioneerImage" :items="pioneerItems"/>
          <base-contact-us/>
        </div>
      </div>
    </template>
  </layout-variant-two>
</template>
<script>
import LayoutVariantTwo from "@/components/layout/LayoutVariantTwo.vue";
import InsuranceItem from "./components/InsuranceItem.vue";
export default {
  name: "PersonalizationPage",
  components: {
    LayoutVariantTwo,
    InsuranceItem,
  },
  data(){
    return {
      pioneerImage: 'pioneer-insurance',
      pioneerItems: [
        `Travel insurance isn’t everyone’s priority, but it might as well be.`,
        `Baggage loss, flight delays, trip cancellations, and even travel accidents resulting in medical treatments can definitely ruin any traveler’s much awaited adventure. It can also be time consuming and stress-inducing to navigate unforeseen circumstances when they happen. "Unforeseen" does not have to mean "unprepared".`,
        `SafeTrip by Pioneer Insurance clarifies what’s covered, so you don’t have to wait for the chaos to make decisions for you`,
        `Stay insured and get your trip back on track.`
      ],
      registerLink: "https://products.pioneer.com.ph/PrimerGroup/Gfz96737O2kLWMdQxttX8M4dnFy9e7e4bHtVxEQwlV8l2OxQJhOBT6paz9REMk3rKw1KzbNHJvSewzunTpoLyw"
    }
  }
}
</script>
<style scoped lang="scss">
.pr-container {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 24px;
  align-items: flex-start;
  justify-content: flex-start;
  background: $sand;
}
.pr-banner {
  width: 100%;
  aspect-ratio: 5/4;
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
    background: rgba(0,0,0,0.4);
  }
  .pr-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    position: absolute;
    inset: 0;
    pointer-events: none;
    z-index: 0;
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
      font-size: 20px;
      display: block;
      margin-bottom: 24px;
      line-height: 28px;
    }
  }
}
.pr-content {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: flex-start;
  button,
  .button {
    text-decoration: none;
    cursor: pointer;
    outline: none;
    padding: 8px 24px;
    border-radius: 999px;
    background: $yellow-main;
    color: $secondary-color-80;
    border: 1px solid transparent;
    display: flex;
    align-items: center;
    font-weight: bold;
    gap: 8px;
    width: fit-content;
    margin-inline: auto;
    margin-block: 24px;
    &:hover {
      color: $yellow-main;
      background: $secondary-color-80;
    }
  }
}
.pr-title {
  font-size: 22px;
  line-height: 30px;
  font-weight: bold;
  padding-inline: 24px;
  margin-top: 24px;
}
.pr-grid-container {
  width: 100%;
  display: flex;
  max-width: 100%;
  overflow-x: auto;
  gap: 24px;
  padding: 24px;
}
.pr-grid-item {
  min-width: 150px;
  max-width: 150px;
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  .pr-grid-icon {
    width: fit-content;
    margin-inline: auto;
    font-size: 5em;
  }
  .pr-grid-title {
    font-weight: bold;
    font-size: 16px;
    line-height: 22px;
    text-align: center;
  }
}
.pr-body {
  width: 100%;
  padding: 24px;
}
@media (min-width: 672px) and (max-width: 1024px) {
  .pr-banner {
    aspect-ratio: 16/9;
  }
}
@media (min-width: 1025px) {
  .pr-banner {
    aspect-ratio: 5/1.5;
  }
}
@media (min-width: 672px) {
  .pr-banner {
    .pr-banner-content {
      padding-inline: 7% !important;
    }
  }
  .pr-title {
    padding-inline: 7%;
  }
  .pr-grid-container {
    padding: 32px 7%;
    justify-content: center;
    gap: 60px;
  }
  .pr-body {
    padding-inline: 7%;
  }
}
</style>