<template>
  <layout-variant-two :show-loading-screen="false">
    <template v-slot:header>
      <base-nav-secondary />
      <base-nav-content />
    </template>
    <template v-slot:body>
      <div class="events-content">
        <div class="container-2">
          <div class="homepage-banners-stack">
            <picture>
              <source :srcset="require('@/assets/images/ttc-homebanner-mobile-1.png')" media="(max-width: 671px)">
              <source :srcset="require('@/assets/images/TTC-homebanner2_1920x522.png')" media="(min-width: 672px)">
              <img :src="require('@/assets/images/TTC-homebanner2_1920x522.png')" alt="" style="width:100%; height:auto;">
            </picture>
            <picture>
              <source :srcset="homeBannerMobile.srcset" media="(max-width: 671px)" type="image/webp">
              <source :srcset="homeBannerDesktop.srcset" media="(min-width: 672px)" type="image/webp">
              <img :src="homeBannerDesktop.src" alt="" style="width:100%; height:auto;">
            </picture>
          </div>
        </div>
        <div class="white-smokey sand">
          <PartnersList/>
          <UpcomingEvents/>
          <div class="inline-content-wrapper">
            <h2>Discover exciting destinations</h2>
            <div class="inline-content stretch">
              <div class="inline-content-item">
                <p>
                  Parents and guardians have no shortage of enriching experiences and activities to enjoy in Karuizawa while the children are at summer camp. From culture and nature to shopping and gastronomy, the area offers a remarkable selection of world-class attractions: 
                </p><br/>
                <ul>
                  <li>Karuizawa Prince Shopping Plaza outlet mall with 250 stores</li>
                  <li>Hiroki Senju Museum</li>
                  <li>Shiraito Waterfall</li>
                  <li>“Swan Lake” Kumobaike Pond</li>
                  <li>Komoro Distillery tour</li>
                  <li>Anne Winery wine tasting</li>
                  <li>Kusatsu Onsen hot springs</li>
                </ul>
                <br/>
                <p>
                  Whether for leisure, discovery, or a quiet moment in nature, Karuizawa offers experiences that leave a lasting impression.
                </p><br/>
                <p>For more information, visit this link: Karuizawa Guide</p>
              </div>
              <div class="inline-content-image">
                <activities-carousel :images="banners"/>
              </div>
            </div>
          </div>
          <WhyContent/>
        </div>
        <div class="inline-content-wrapper bg-darker">
          <h2>Bulk Order</h2>
          <div class="inline-content stretch">
            <div class="inline-content-item">
              <b>
                Looking for The Travel Club products for your next giveaway?  
              </b><br/>
              <router-link to="/bulk-orders">Inquire Now</router-link>
              <p>
                Get exclusive discounts and personalize products when you order in bulk. Our flexible minimum order quantity is perfect for small or large scale events, corporate gifting, and more.</p>
            </div>
            <div class="inline-content-image">
              <activities-carousel :images="orderBanners"/>
            </div>
          </div>
        </div>
        <base-contact-us/>
      </div>
    </template>
  </layout-variant-two>
</template>

<script>
import LayoutVariantTwo from "@/components/layout/LayoutVariantTwo.vue";
import ActivitiesCarousel from "./components/ActivitiesCarousel.vue";
import PartnersList from "./components/PartnersList.vue";
import UpcomingEvents from "./components/UpcomingEvents.vue";
import WhyContent from "./components/WhyContent.vue";
import { responsiveImage } from "@/utils/responsiveImage";

export default {
  name: "EventsPage",
  components: {
    LayoutVariantTwo,
    ActivitiesCarousel,
    PartnersList,
    UpcomingEvents,
    WhyContent,
  },
  data() {
    return {
      banners: [],
      orderBanners: [],
      customer: {},
      loading: true,
      scrollTop: 0,
      isDesktop: false,
      isDestroyed: false,
      loadingData: false,
    };
  },
  computed: {
    homeBannerMobile() {
      return responsiveImage("ttc-homebanner-mobile-2");
    },
    homeBannerDesktop() {
      return responsiveImage("TTC-homebanner_1920x555");
    },
  },
  methods: {
    setBanners(){
      const activity = (name) => ({
        ...responsiveImage(name),
        alt: "Camp activity",
      });
      this.banners = [
				[
          activity("camp-activities-1"),
          require('@/assets/images/camp-activities-2.jpg'),
          require('@/assets/images/camp-activities-3.jpg'),
        ],
				[
          require('@/assets/images/camp-activities-4.jpg'),
          activity("camp-activities-5"),
				  activity("camp-activities-6"),
        ],
        [
          activity("camp-activities-7"),
          require('@/assets/images/camp-activities-8.jpg'),
          require('@/assets/images/camp-activities-9.jpg'),
        ],
        [
          activity("camp-activities-10"),
          require('@/assets/images/camp-activities-11.jpg'),
          activity("camp-activities-12"),
        ],
			];
      const souvenirSizes = "(max-width: 671px) 100vw, (max-width: 1024px) 50vw, 33vw";
      this.orderBanners = ["souvenir-1", "souvenir-2", "souvenir-3", "souvenir-4"].map((name) => ({
        ...responsiveImage(name),
        alt: "Souvenir",
        sizes: souvenirSizes,
      }));
    },
    resizeBannerHandler() {
      this.isDesktop = window.innerWidth >= 672;
    },
  },
  async created() {
    try {
      this.isDestroyed = false;
      this.loading = true;
      this.setBanners();
    } catch (error) {
      this.showNotification("alert", "error_outline", error);
    } finally {
      this.loading = false;
      this.resizeBannerHandler();
      window.addEventListener("resize", () => {
        this.resizeBannerHandler();
      });
    }
  },
  beforeUnmount() {
    this.isDestroyed = true;
  },
};
</script>

<style scoped lang="scss">
.white-smokey {
  &:not(.sand) {
    background: $white-smokey;
  }
  &:is(.sand){
    background: $sand;
  }
  padding-bottom: 24px;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: flex-start;
}
.social-links {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-inline: auto;
  width: fit-content;
  img {
    cursor: pointer;
  }
}
.video-banner {
  width: 100%;
  padding-bottom: 32px;
  video {
    width: 100%;
  }
}
.header-con {
  padding: 16px;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid $secondary-color-20;

  &.no-bordered {
    border-bottom-color: transparent !important;
  }

  .back-btn {
    color: $primary-color-100;
    cursor: pointer;
    font-size: 1.2em;
  }

  h1 {
    flex: 1;
    font-size: 1.2em;
    font-weight: bold !important;
    font-family: "Akzidenz Grotesk Super";
  }
}

.heading-5 {
  filter: drop-shadow(-2px -2px 6px $secondary-color-100);
  -webkit-filter: drop-shadow(-2px -2px 6px $secondary-color-100);
}

.events-content {
  width: 100%;
  height: 100%;
  display: block;
  position: relative;

  .text-content {
    width: 100%;
    margin-inline: auto;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    text-align: left;
    padding: 24px;
    line-height: 1.5;

    .inline-content {
      padding-inline: 0 !important;
    }

    h1 {
      font-size: 28pt;
      line-height: 1.2 !important;
    }

    p {
      padding: 20px 0;
    }
  }

  .block-content {
    width: 100%;
    padding-inline: 24px;
    padding-block: 48px;
    border-top: 1px solid $secondary-color-20;
    display: flex;
    flex-direction: column;
    gap: 10px;
    line-height: 22px;
    background: $sand;
  }
  .newsletter-input {
    width: 100%;
    max-width: 650px;
    margin-inline: auto;
    height: 50px;
    border-radius: 999px;
    border: 1px solid $gold-dark;
    padding-inline: 24px;
  }
  .inline-content-wrapper {
    padding: 32px 24px;
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    justify-content: flex-start;
    gap: 24px;
    &:is(.bg-darker){
      padding: 100px 24px;
      background: $yellow-darker;
    }
  }
  .inline-content {
    width: 100%;
    display: flex;
    gap: 24px;
    flex-direction: column;
    line-height: 1.5;
    text-align: left;
    button, a {
      border-radius: 999px;
      padding: 8px 32px;
      border: none;
      background: $sand;
      color: $secondary-color-90;
      cursor: pointer;
      width: fit-content;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-block: 16px;
      text-transform: uppercase;
      font-weight: bold;
      text-decoration: none;
      outline: none;
      &:hover {
        opacity: 0.7;
      }
    }
    &.stretch {
      .inline-content-item {
        max-width: 100% !important;
      }
      .inline-content-image {
        max-width: 100%;
        gap: 16px;
        img {
          flex: 1;
          min-width: 300px;
          max-width: 300px;
          height: 100%;
          aspect-ratio: 4/3;
          overflow: hidden;
          object-fit: cover;
        }
      }
    }
  }
  .inline-content-item {
    flex: 1;
  }
  .inline-content-image {
    width: 100%;
    max-width: 500px;
    display: flex;
    img {
      flex: 1;
      aspect-ratio: 4/3;
      overflow: hidden;
      object-fit: cover;
    }
  }

  .container-1 {
    width: 100%;
    min-width: 100%;
    height: 100%;
    max-height: 540px;
    text-align: left;
    display: flex;
    flex-direction: column;
    background: $secondary-color-90;
    background-image: url("@/assets/images/event-bg-new.jpeg");
    background-position: center;
    background-size: cover;

    .back-btn {
      color: $white;
      padding: 24px;
      cursor: pointer;
    }

    .top-content {
      max-width: 450px;
      margin: 0 auto;
      padding: 24px;
      flex: 3;
      overflow: hidden;
      overflow-y: auto;
      width: 100%;
      color: $white;

      h1 {
        text-align: left;
        font-size: 2em;
        line-height: 1.4;
        font-family: "Akzidenz Grotesk Super";

        & + * {
          font-size: 1.2em;
          line-height: 1.4;
          width: 100%;
          display: block;
          margin-top: 16px;
        }
      }
    }
  }

  .container-2 {
    width: 100%;
    text-align: left;
    display: flex;
    flex-direction: column;
    background: $secondary-color-90;
    color: $white;
    position: relative;
    overflow: hidden;
    .homepage-banners-stack {
      width: 100%;
      display: flex;
      flex-direction: column;
      img {
        width: 100%;
        height: auto;
        object-fit: cover;
      }
    }

    &.show-background {
      min-width: 100%;
      background-image: url("@/assets/images/homepage-banner.jpg");
      background-position: center;
      background-size: cover;
      aspect-ratio: 16/9;
      max-height: 500px;
      overflow: hidden;
    }

    .top-content {
      padding: 0 24px;
      display: none;

      h1 {
        width: 100%;
        text-align: left;
        font-size: 1.6em;
        line-height: 1.4;
        font-weight: bolder;

        & + * {
          font-size: 1.2em;
          line-height: 1.4;
          width: 100%;
          display: block;
          margin-top: 16px;
        }
      }
    }

    .backdrop-content {
      display: none;
      padding: 0 24px;
      padding-top: 24px;
      height: 250px;
      backdrop-filter: blur(5px);
      -webkit-backdrop-filter: blur(5px);
    }
  }

  .main-content {
    padding: 0 !important;
    position: relative;
    &.empty {
      margin-top: 0 !important;
    }

    .feeds {
      margin-top: auto;
      width: 100%;

      .feeds-content {
        padding: 0 24px;
        display: flex;
        width: 100%;
        overflow-x: auto;
        align-items: center;
        justify-content: flex-start;
        background: $primary-color-100;
        position: relative;

        &.centered {
          justify-content: center !important;
        }

        .feed {
          padding: 24px 0;
          cursor: pointer;
          font-size: 1rem;
          line-height: 0.875rem;
          letter-spacing: 0.025rem;
          position: relative;
          display: flex;
          align-items: center;
          color: $white;

          .material-icons {
            font-size: 16px;
          }

          .feed-label {
            font-weight: bold;
            white-space: nowrap;
          }

          * + * {
            margin-left: 8px;
          }

          & + .feed {
            margin-left: 32px;
          }

          &.active {
            &::before {
              content: "";
              position: absolute;
              width: 100%;
              height: 2px;
              left: 0px;
              right: 0px;
              margin: 0 auto;
              bottom: 12px;
              background-color: $white;
              transition: all 0.5s;
              z-index: 10;
              animation: tabslide 0.35s ease-in-out;
              -webkit-animation: tabslide 0.35s ease-in-out;
            }
          }
        }
      }
    }
  }

  .container-3 {
    width: 100%;
    padding: 32px 0px;
    padding-bottom: 80px;

    h1 {
      width: 100%;
      text-align: left;
      font-size: 1.5em;
      line-height: 1.4;
      padding: 0 24px;
      font-weight: bolder !important;
      color: $secondary-color-50;

      & + * {
        font-size: 1.2em;
        line-height: 1.4;
        width: 100%;
        margin-top: 16px;
      }
    }

    .why {
      width: 100%;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 26px;
      overflow: hidden;
      overflow-x: auto;
      padding: 0 24px;

      .why-item {
        width: 100%;
        min-width: 200px;
        background: $secondary-color-10;
        padding: 12px 24px;
        border-radius: 10px;

        .why-img {
          width: 100px;
          height: 100px;
          margin: 0 auto;

          img {
            object-fit: cover;
          }
        }

        .why-content {
          padding-top: 24px;
          text-align: left;

          .why-title {
            font-weight: bold;
            color: $secondary-color-90;
            font-size: 0.8em;
          }

          .why-note {
            font-size: 0.6em;
            color: $secondary-color-60;
          }
        }
      }
    }

    & + * {
      margin-top: 40px;
    }
  }

  .cards {
    padding-top: 0px;
  }
}

@keyframes tabslide {
  0% {
    width: 0;
  }

  100% {
    width: 100%;
  }
}

@-webkit-keyframes tabslide {
  0% {
    width: 0;
  }

  100% {
    width: 100%;
  }
}
.event-accordion {
  width: 100%;
  display: flex;
  flex-direction: column;
  padding: 24px 0;
  .accordion-header {
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    position: relative;
    padding-inline: 24px;
    &::before {
      width: 100%;
      margin-inline: auto;
      height: 1px;
      content: "";
      border-bottom: 1px solid $primary-color-20;
      position: absolute;
      left: 0;
      right: 0;
      bottom: -12px;
    }
    .accordion-header-title {
      font-weight: bold;
      font-size: 1.2em;
    }
    .accordion-toggle {
      color: $secondary-color-90;
      cursor: pointer;
    }
  }
  .accordion-content {
    width: 100%;
    max-height: 0;
    overflow: hidden;
    transition: all 0.25s ease-in;
    -webkit-transition: all 0.25s ease-in;
    display: flex;
    flex-direction: column;
    gap: 32px;
    overflow: hidden;
    padding-inline: 24px;
    opacity: 0;
    &.opened {
      padding-block: 24px;
      max-height: 10000px;
      min-height: 400px;
      opacity: 1;
    }
  }
}
.events-wrapper {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 32px;
  overflow: hidden;
}
.events-block {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 24px;
  padding-inline: 24px;
}
@media (min-width: 672px) {
  .text-content {
    padding-inline: 7% !important;
    .inline-content-wrapper {
      padding-inline: 0 !important;
    }
  }
  .feeds-content {
    padding-inline: 7% !important;
  }
  .block-content {
    padding-inline: 7% !important;
  }
  .inline-content-wrapper {
    padding-inline: 7% !important;
  }
  .inline-content {
    flex-direction: row !important;
    &.stretch {
      .inline-content-item {
        flex: 1;
      }
      .inline-content-image {
        flex: 2 !important;
        max-width: 100%;
      }
    }
  }
  .inline-content-image {
    max-width: 50%;
  }
  .user-dropdown {
    right: 7% !important;
    top: 80px !important;
  }

  .container-1 {
    padding: 32px 7% !important;
  }

  .container-2 {
    .top-content {
      padding: 32px 7% !important;
    }
  }

  .main-content {
    .feeds {
      .feeds-content {
        padding: 0 7% !important;

        .feed {
          .feed-label {
            font-size: 1.2em !important;
          }
        }
      }

      .cards {
        padding-inline: 7% !important;
      }
    }
  }

  .container-3 {
    padding: 32px 7% !important;

    .why,
    h1 {
      padding: 0 !important;
    }
  }

  .top-content {
    h1 {
      font-size: 2em !important;
    }
  }
  .event-accordion {
    .accordion-content {
      flex-direction: row;
      overflow-x: auto;
      padding-inline: 0 !important;
    }
    .accordion-header {
      padding-inline: 0 !important;
    }
  }
  .events-wrapper {
    flex-direction: row;
    overflow-x: auto;
    padding-inline: 0 !important;
  }
  .events-block {
    padding-inline: 0 !important;
  }
}

@media (max-width: 670px) {
  .events-content {
    .text-content {
      width: 100%;

      h1 {
        font-size: 20pt;
        line-height: 30px;
      }

      p {
        padding: 20px 0;
      }
    }
  }
}
@media (min-width: 672px) and (max-width: 1024px) {
  .inline-content {
    flex-direction: column !important;
  }
}

.feeds {
  display: flex;
  width: 100%;
  overflow-x: auto;
  align-items: center;
  justify-content: flex-start;
  position: relative;
  padding-inline: 24px;
  max-width: 1709px;
  margin: 0 auto;

  .feed {
    padding: 24px 0;
    cursor: pointer;
    font-size: 0.75rem;
    line-height: 0.875rem;
    letter-spacing: 0.025rem;
    position: relative;
    display: flex;
    align-items: center;

    .material-icons {
      font-size: 16px;
    }

    .feed-label {
      white-space: nowrap;
    }

    * + * {
      margin-left: 8px;
    }

    & + .feed {
      margin-left: 32px;
    }

    &.points {
      padding: 24px 8px;

      &::before {
        content: "";
        position: absolute;
        left: 0;
        right: 0;
        top: 0;
        bottom: 12px;
        z-index: -1;
        background: linear-gradient(
          90deg,
          $secondary-color-50,
          $secondary-color-20
        );
        color: $secondary-color-80;
      }

      .feed-label {
        border-radius: 8px;
        padding: 6px 24px;
        background: $white;
        color: $secondary-color-70;
      }
    }

    &.active {
      color: $primary-color-100;
      &::before {
        content: "";
        position: absolute;
        width: 100%;
        height: 3px;
        left: 0px;
        bottom: 12px;
        background-color: $primary-color-100;
        transition: all 0.5s;
        z-index: 2;
      }
    }
  }
}

.nudge-card-con {
  display: flex;
  justify-content: center;
  flex-direction: column;
  gap: 16px;
  padding: 16px;
  width: 100%;

  .nudge-column {
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  &.blurred-data {
    .nudge-card {
      filter: blur(2px);
      -webkit-filter: blur(2px);
      -moz-filter: blur(2px);
      -o-filter: blur(2px);
    }
  }
}

@media (min-width: 672px) {
  .feeds {
    padding: 0 7% !important;
  }
  .nudge-card-con {
    display: flex;
    justify-content: unset !important;
    flex-direction: row;
    padding: 16px 7% !important;
    flex-wrap: wrap;

    /*
			&::after {
				content: "";
				flex-grow: 999;
			}
			*/

    .nudge-column {
      flex-basis: 30%;
      flex-grow: 1;
      display: flex;
      gap: 1.2em;
      flex-direction: column;
    }
  }
}
</style>
