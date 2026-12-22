<template>
    <div :class="['card', {'unavailable': !isAvailable}]">
        <div class="card-img" v-if="isAvailable" @click="clickEventDetails">
            <img v-if="item?.parent.banners.length == 1"
                alt="TTC event" 
                :src="getImage(item?.parent.banners[0].id)"/>
            <event-carousel v-if="item?.parent.banners.length > 1"
                className="square"
                :banners="item?.parent.banners"
            />
        </div>
        <div class="card-unavailable" v-else>
            <span class="material-icons-outlined">wrong_location</span>
            <span class="trip-info">Trip unavailable</span>
        </div>
        <div class="card-content">
            <div class="card-title" @click="clickEventDetails">{{ item.parent.name }}</div>
            <div class="card-inline">
                <span class="inline-text">🗓 {{ startDateDisplay }}</span>
            </div>
            <!-- <div class="card-inline">
                <span class="inline-icon material-icons-outlined">timer</span>
                <span class="inline-text">{{ timeDisplay }}</span>
            </div> -->
            <div class="card-inline" style="margin-top: 6px;">
                <span v-if="shortDescription" class="inline-text grayed" v-html="shortDescription"></span>
                <span v-else class="inline-text grayed">📍 {{ item?.location.string }}</span>
            </div>
            <div class="card-inline" v-if="item.ratingData?.reviewsList.length">
                <span class="inline-icon primary material-icons">star</span>
                <span class="inline-text primary">{{ item.ratingData?.ratingPoints }} from {{ item.ratingData?.reviewsList.length }} reviews</span>
            </div>
            <div class="card-price" v-if="item.price == 0">FREE</div>
            <div class="card-price" v-else-if="!conversions?.currencies?.length">{{ convertCurrency(item.price) }}</div>
            <event-currency-dropdown v-else
                :eventId="item.parent.id" 
                :conversions="conversions" 
                @onSelectedCurrency="onSelectedCurrency">
                <div class="card-price">{{ convertCurrency(item.price) }}</div>
            </event-currency-dropdown>
        </div>
    </div>
</template>

<script>
import utility from "@/presentation/mixins/utility.js";
import { isEmpty } from "lodash";
import moment from 'moment-timezone';
import EventCarousel from './EventCarousel.vue';
import EventCurrencyDropdown from "./EventCurrencyDropdown.vue";
export default {
    mixins: [utility],
    components: {
        EventCarousel,
        EventCurrencyDropdown,
    },
    props: {
        event: {
            type: Object,
            default: () => {}
        }
    },
    data() {
		return {
            isDesktop: false,
            item: null,
            selectedCurrency: -1,
		};
    },
    computed: {
        conversions() {
            return this.eventCurrencyOptions(this.item?.parent);
        },
        shortDescription(){
            let one = this.item.parent.extraFields.find((it) => it.property == 'shortDescription')
            if(one) return one.value;
            return '';
        },
        isHideRating(){
            return this.$store.getters.getHideRating == true;
        },
        registeredSessions() {
            if (isEmpty(this.item)) return 0;
            let reg = this.item.maxSpot - this.item.spotLeft;
            return reg;
        },
        eventYear() {
            if (isEmpty(this.item)) return;
            return moment.tz(this.item.startDate,'Asia/Singapore').format('YYYY');
        },
        startDateDisplay() {
            if (isEmpty(this.item)) return;
            if(this.item.multipleSessions) return 'Multiple schedule';
            const startDate = moment.tz(this.item.startDate,'Asia/Singapore').format('MMM DD, YYYY');
            const endDate = moment.tz(this.item.endDate,'Asia/Singapore').format('MMM DD, YYYY');
            if(startDate == endDate) return startDate;
            return `${startDate} - ${endDate}`;
        },
        timeDisplay() {
            if (isEmpty(this.item)) return;
            const startDate = moment.tz(this.item.startDate,'Asia/Singapore').format("HH:mm A");
            const day1 = moment.tz(this.item.startDate,'Asia/Singapore').format("ddd");
            const day2 = moment.tz(this.item.endDate,'Asia/Singapore').format("ddd");
            const endDate = moment.tz(this.item.endDate,'Asia/Singapore').format("HH:mm A");
            return `${startDate} - ${endDate} (${day1} - ${day2})`;
        },
        isAvailable(){
            if(!this.item) return false;
            let momente = moment();
            let today = moment.tz(momente, "Asia/Singapore").format("x");
            return this.item.endDate > today;
        }
    },
    methods: {
        convertCurrency(value) {
            if (this.selectedCurrency > -1) {
                let opt = this.conversions.currencies.find((x) => x.id == this.selectedCurrency);
                if (opt) return this.currency(opt.conversionRate * value, opt.currencySymbol);
            }
            return this.currency(value);
        },
        onSelectedCurrency(val) {
            this.selectedCurrency = val;
        },
        clickEventDetails() {
            // if(!this.isAvailable) return;
            this.$router.push({
                name: "EventDetails",
                params: {
                    eventId: this.item.parent.id
                },
            });
        },
        async initEvent(event) {
            if (!isEmpty(event)) {
                if (!isEmpty(event.parent.banners)) {
                    event.parent.banners.map((banner) => {
                        banner.image = this.getImage(banner.id);
                        return banner;
                    });
                    event.parent.banners.sort((a, b) => { return a.sortIndex - b.sortIndex });
                } else {
                    event.parent.banners = [];
                }
            }
            this.item = event;
            /*
            let ratingData = this.isHideRating == true ? null : await this.retrieveReviewRatings(event.parent.id);
            this.item.ratingData = ratingData;
            */
        },
        doClearBookings() {
            let bookings = this.$store.getters.getBooking;
            if (!isEmpty(bookings)) {
                bookings.forEach((booking) => {
                if (!isEmpty(booking.promoCodes)) {
                    let promoCodes = this.$store.getters.getPromoCodes;
                    promoCodes = promoCodes.filter((code) => {
                    return booking.promoCodes.indexOf(code) == -1;
                    });
                    this.$store.dispatch("setPromoCodes", promoCodes);
                }
                });
                this.$store.dispatch("clearBooking");
            }
            this.$store.dispatch("clearBooking");
        },
        bookEvent() {
            let params = {
                timeId: this.item.sessionTimeId,
            };
            if (!this.isLoggedIn()) {
                return this.$router.push({
                path: "/login",
                query: {
                    redirect: `/event/${params.timeId}`,
                },
                });
            }
            this.doClearBookings();
            this.$router.push({
                name: "BookEvent",
                params: params,
            });
        }
    },
    created() {
        this.isDesktop = window.innerWidth >= 672;
        this.initEvent(this.event);
        window.addEventListener('resize', () => {
            this.isDesktop = window.innerWidth >= 672;
        });
    },
}
</script>

<style scoped lang="scss">
.card {
    background: transparent;
    height: 100%;
    min-height: 400px;
    width: 100%;
    min-width: 300px;
    display: flex;
    gap: 16px;
    flex-direction: column;
    border-radius: 24px;
    border: 1px solid $secondary-color-20;
    line-height: normal;
    &:is(.unavailable){
        background: $secondary-color-30;
    }
    .card-img {
        border-radius: 24px 24px 0 0;
        overflow: hidden;
        aspect-ratio: 5/3;
        background: $secondary-color-20;
        img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
    }
    .card-content {
        flex: 1;
        width: 100%;
        color: $secondary-color-100;
        display: flex;
        flex-direction: column;
        gap: 4px;
        padding: 16px;
        background: $white;
        border-radius: 0 0 24px 24px;
        .card-inline {
            display: flex;
            align-items: flex-start;
            gap: 8px;
            min-height: 16px;
            .inline-icon {
                font-size: 1em !important;
                color: $secondary-color-70;
                margin-top: 3px;
                &.primary {
                    color: $primary-color-100;
                }
            }
            .inline-text {
                font-size: 1em;
                color: $secondary-color-100;
                text-align: left;
                overflow: hidden;
                text-overflow: ellipsis;
                display: -webkit-box;
                -webkit-box-orient: vertical;
                overflow: hidden;
                -webkit-line-clamp: 3;
                line-clamp: 3;
                &.primary {
                    color: $primary-color-100;
                }
                &.grayed {
                    color: $secondary-color-70;
                    font-size: 0.9em;
                }
            }
        }

        .card-buttons {
            width: 100%;
            display: flex;
            flex-direction: row;
            gap: 12px;
            .card-btn {
                flex: 1;
                padding-inline: 16px;
                padding-block: 6px;
                border-radius: 20px;
                background: $secondary-color-100;
                color: $white;
                border: 1px solid transparent;
                cursor: pointer;
                font-weight: bold;
                font-size: small;
                text-align: center;
                &:hover{
                    filter: opacity(0.7);
                }
                &.lite {
                    color: $secondary-color-100;
                    background: $white;
                    border-color: $secondary-color-100;
                }
            }
        }

        .card-more-title {
            color: $primary-color-50;
            font-weight: bold;
            text-align: center;
        }

        .card-subtitle {
            color: $primary-color-100;
            font-size: 10pt;
            line-height: 14px;
            font-weight: bold;
            text-align: left;
            text-transform: uppercase;
        }
        .card-title {
            line-height: 22px;
            font-weight: bold;
            width: 100%;
            display: block;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: break-spaces;
            color: $secondary-color-100;
            text-align: left;
            max-height: 70px;
            cursor: pointer;
        }
        .card-price {
            font-weight: bold;
            display: block;
            padding: 10px 0;
            color: $secondary-color-100;
            font-size: 1.2em;
            line-height: 20px;
            text-align: left;
        }
        .card-desc {
            color: $secondary-color-100;
            font-size: 10pt;
            line-height: 14px;
            text-align: left;
        }
        .card-note {
            font-size: 10pt;
            line-height: 16px;
            color: $secondary-color-100;
            text-align: left;
            white-space: break-spaces;
            max-height: 32px;
            display: block;
            width: 100%;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        .card-footnote {
            font-size: 10pt;
            line-height: 14px;
            color: $secondary-color-100;
            display: flex;
            align-items: center;
            &.blue {
                color: $info-light;
            }

            .material-icons {
                font-size: 1.4em;
            }

            * + * {
                margin-left: 4px;
            }
        }
    }
}
.rating-legend {
    display: flex;
    gap: 4px;
    padding: 6px 0;
    .rating-star {
        color:  $primary-color-100;
        font-size: 1.1em !important;
    }
    .rating-points {
        font-size: 1em;
        font-weight: bold;
        color: $primary-color-100;
    }
    .rating-total-reviewers {
        color: $secondary-color-50;
        padding: 0 6px;
        font-size: 0.9em;
    }
}
.card-unavailable {
    width: 100%;
    aspect-ratio: 5/3;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    gap: 16px;
    color: $white;
    .material-icons,
    .material-icons-outlined {
        font-size: 6em !important;
    }
    .trip-info {
        font-weight: bold;
        text-transform: uppercase;
    }
}
@media (min-width: 672px) and (max-width: 1024px) {
    .card {
        min-width: inherit !important;
        max-width: 100% !important;
    }
}
</style>
