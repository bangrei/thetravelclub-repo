<template>
	<layout-variant-two :show-loading-screen="isProcessing" :active-menu-index="2">
        <template v-slot:header>
			<div class="slide-down">
                <base-nav-content/>
                <base-nav-secondary/>
			</div>
		</template>
		<template v-slot:body>
            <event-page-skeleton v-if="loading" variant="session"/>
            <base-empty-event-state v-else-if="isEmpty(eventDetails)"/>
            <div class="container" v-else>
                <div class="event-categories-wrapper">
                    <div class="event-categories">
                        <router-link class="category-link" to="/">
                            Home <i class="material-icons">chevron_right</i>
                        </router-link> 
                        <router-link class="category-link" :to="eventLink" v-if="session?.name">
                            {{ session?.name }}
                        </router-link>
                    </div>
                </div>
                <div class="event-layout">
                    <div :class="['event-layout-image', {'single-img': eventDetails?.banners.length == 1}]">
                        <div :class="['event-img', {'no-image': isEmpty(eventDetails?.banners)}]">
                            <img v-if="eventDetails?.banners.length == 1" :src="getImage(eventDetails?.banners[0].id)"/>
                            <event-details-carousel
                                v-else-if="eventDetails?.banners.length > 1"
                                :banners="eventDetails.banners" 
                            />
                        </div>
                        <div class="participant-counter">
                            <button @click="minus(null)"><i class="material-icons">remove</i></button>
                            <span class="pax">{{ numPax }}</span>
                            <button @click="plus(1)"><i class="material-icons">add</i></button>
                        </div>
                        <div class="event-navigator">
                            <button class="light left" @click="backTo"><i class="material-icons">chevron_left</i> Back</button>
                            <button class="middle">{{ totalAmount > 0 ? currency(totalAmount) : loading ? '...' : 'FREE' }}</button>
                            <button class="light right" @click="checkout">Checkout</button>
                        </div>
                    </div>
                    <div class="event-layout-content">
                        <div class="participant-container error" v-if="serverErrorMessage" v-html="serverErrorMessage"></div>
                        <div v-else class="participant-container">
                            <div class="participant-tabs">
                                <div 
                                    :class="['participant-tab-item', {'active': i == participantIndex}]" 
                                    v-for="(_, i) in participants" :key="i"
                                    @click.stop="participantIndex = i">
                                    <span>Participant {{ i + 1 }} </span>
                                    <span v-if="i > 0 || participants?.length > 1" @click.stop="minus(i)" class="material-icons remove-participant">close</span>
                                </div>
                            </div>
                            <div :class="['participant-content', {'bordered': participants[participantIndex]?.key}]">
                                <div class="participant-wrapper">
                                    <EventParticipant
                                        :customer="customer"
                                        :participantKey="participants[participantIndex]?.key"
                                        :index="participantIndex"
                                        :event-details="eventDetails"
                                        :session="session"
                                        v-model:participant="participants[participantIndex]">
                                    </EventParticipant>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
		</template>
	</layout-variant-two>
</template>

<script>
import LayoutVariantTwo from "@/components/layout/LayoutVariantTwo.vue";
import utility from "@/presentation/mixins/utility.js";
import { eventService } from "@/bloc/services";
import moment from 'moment-timezone';
import { isEmpty } from "lodash";
import EventDetailsCarousel from './components/EventDetailsCarousel.vue';
import EventParticipant from "./components/EventParticipant.vue";
import EventPageSkeleton from "./components/EventPageSkeleton.vue";

export default {
	name: "EventSessionDetails",
	mixins: [utility],
	components: {
        LayoutVariantTwo,
        EventDetailsCarousel,
        EventParticipant,
        EventPageSkeleton,
	},
	data() {
		return {
            loading: true,
            isDesktop: false,
            eventId: null,
            eventDetails: null,
            participants: [],
            numPax: 0,
            promoCode: "",
            isApplyingPromo: false,
            discounts: [],
            extraCharges: [],
            totalAmount: 0,
            participantIndex: -1,
            customer: null,
            isProcessing: false,
            serverErrorMessage: "",
		};
	},
    watch: {
        participants: {
            handler() {
                this.setTotalAmount();
            },
            deep: true
        },
        numPax(){
            this.setTotalAmount();
            this.$nextTick(() => {
                let pos = document.querySelector(".participant-tabs").offsetWidth;
                document.querySelector(".participant-tabs").scrollTo({left: pos, behavior: 'smooth'});
            })
        }
    },
    computed: {
        loadParticipant(){
            return !isEmpty(this.eventDetails) && !isEmpty(this.session) && this.participantIndex > -1;
        },
        session(){
            if(!this.eventDetails) return null;
            return this.eventDetails.sessions.find((sess) => sess.sessionTimeId == this.$route.params.sessionTimeId);
        },
        eventLink() {
            return `/events/${this.$route.params.eventId}`
        },
        spotsLeft() {
            if (isEmpty(this.session)) return 0;
            return parseFloat(this.session.spotLeft) - this.numPax;
        },
        categoryName(){
            let name = this.$route.params.category;
            switch(name){
                case "fitness-and-sport": return "Fitness & Sport"
                case "outdoor-and-trail": return "Outdoor & Trail"
                case "wellness-and-recovery": return "Wellness & Recovery"
            }
            return null;
        },

    },
    methods: {
        backTo(){
            let params = {...this.$route.params};
            delete params.sessionTimeId;
            this.$router.replace({
                name: "EventDetails",
                params: params
            })
        },
        async fetchCustomer(){
            if(!this.$store.getters.hasInited) await this.refreshMainData(true);
            this.customer = this.$store.getters.getCustomer;
        },
        async getEventDetails(){
            try {
                this.eventId = this.$route.params.eventId;
                let json = await eventService.getEvents();
                this.loading = false;
                if(!isEmpty(json) && !isEmpty(json.events)){
                    this.$store.dispatch("setEvents", json.events.filter((it) => {
                        return it.status == "ACTIVE";
                    }));
                }
                let events = this.$store.getters.getEvents;
                let event = events.find((it) => it.id == this.eventId);
                if(!event) return this.goTo('ErrorPage');
                if(!isEmpty(event.banners)) {
                    event.banners = event.banners.map((it) => {
                        it.image = this.getImage(it.id);
                        return it;
                    });
                    event.banners.sort((a, b) => { return a.sortIndex - b.sortIndex });
                }
                let momente = moment();
                let today = moment.tz(momente, "Asia/Singapore").format('YYYYMMDD');
                let todayMonth = parseInt(moment.tz(momente, "Asia/Singapore").format('YYYYMM'));
                let hiddenEvents = this.$store.getters.getHiddenEvents || [];
                let hideEvents = [...hiddenEvents, ...[parseInt(this.eventId)]];

                let sessions = event.sessions.filter((sess) => {
                    let xMonth = parseInt(moment.tz(sess.endDate, "Asia/Singapore").format("YYYYMM"));
                    return xMonth >= todayMonth;
                })?.map((sess) => {
                    let endDate = moment.tz(sess.endDate, "Asia/Singapore").format('YYYYMMDD');
                    sess.isExpired = parseInt(endDate) > parseInt(today) ? false : true;
                    return sess;
                }).sort((a, b) => { return a.startDate - b.startDate });
                event.sessions = sessions;

                let moreEvents = json?.events.filter((it) => {
                    let sMonth = parseInt(moment.tz(it.endDate, "Asia/Singapore").format("YYYYMM"));
                    let categoriesSlugs = it.categories.map((c) => this.slugName(c));
                    let res = !hideEvents.includes(it.id) && sMonth >= todayMonth && categoriesSlugs.indexOf(this.$route.params.category) > -1;
                    if (!isEmpty(it.sessions)) {
                        res = it.sessions.filter((sess) => {
                            let xMonth = parseInt(moment.tz(sess.endDate, "Asia/Singapore").format("YYYYMM"));
                            return sess.status == "ACTIVE" && xMonth >= todayMonth;
                        }).length > 0 && !hideEvents.includes(it.id) && sMonth >= todayMonth && categoriesSlugs.indexOf(this.$route.params.category) > -1;
                    }
                    return res;
                }).map((ev) => {
                    if (!isEmpty(ev.sessions)) {
                        ev.sessions.sort((a, b) => {
                            if (a.sortIndex == b.sortIndex) return a.startDate - b.startDate;
                            return a.sortIndex - b.sortIndex;
                        });
                    }
                    ev.spotLeft = 0;
                    ev.startDisplay = ev.sessions.length > 0 ? this.eventDate(ev.sessions[0].startDate, ev.sessions[0].endDate)  : this.eventDate(ev.startDate, ev.endDate);
                    ev.sessions.forEach((s) => {
                        ev.spotLeft += parseFloat(s.spotLeft);
                    });
                    ev.place = this.eventMorePlace(ev);
                    ev.price = ev.sessions.length > 0 ? ev.sessions[0].price : 0;
                    return ev;
                });
                event.moreEvents = moreEvents;
                this.eventDetails = event;
            } catch(err){
                this.showNotification("alert", "error_outline", `Something went wrong! ${err}`);
            } finally {
                console.log(this.eventDetails, this.session)
                if(!isEmpty(this.eventDetails) && !isEmpty(this.session)){
                    let pax = this.$store.getters.getParticipantCount;
                    console.log(pax)
                    if (!isEmpty(this.$store.getters.getBooking)) {
                        let currentBooking = this.$store.getters.getBooking;
                        const { quantity, participantsDetails, total, extraCharges, discounts} = currentBooking[0];
                        this.participants = participantsDetails;
                        this.totalAmount = total;
                        this.extraCharges = extraCharges;
                        this.discounts = discounts;
                        this.numPax = quantity;
                        if(pax > quantity){
                            this.plus(pax - quantity - 1);
                        } else if(pax > 0 && pax < quantity){
                            this.minus(null);
                        }
                    } else {
                        if(!pax) pax = 1;
                        this.plus(pax);
                        this.$nextTick(() => {
                            this.participants[0] = {
                                ...this.participants[0],
                                participantEmail: this.customer?.email,
                                participantPhone: this.customer?.phone,
                                participantFirstName: this.customer?.firstName,
                                participantLastName: this.customer?.lastName,
                            }
                        })
                    }
                    this.participantIndex = 0;
                }
                this.loading = false;
            }
        },
        randomNumber: function(max) {
			const chars = "0123456789";
			const charsLength = chars.length;
			let result = "";
			for(let i = 0; i < (max || 32); ++i) {
				result += chars.charAt(Math.floor(Math.random() * charsLength));
			}
			return result;
		},
        setFields() {
            let emergency = {
                emergencyContactName: "",
                emergencyContactPhone: "",
                emergencyContactRelation: "",
            };
            let fields = {
                key: this.randomNumber(10),
                participantEmail: "",
                participantPhone: "",
                participantFirstName: "",
                participantLastName: "",
                additionalInfo: [],
                collapsed: false,
                extraCharges: []
            };
            if (!isEmpty(this.eventDetails.customFields)) {
                this.eventDetails.customFields
                .sort((a, b) => a.sortIndex - b.sortIndex)
                .forEach((it) => {
                    let one = { value: "" };
                    let item = { ...it, ...one };
                    if (item.fieldValues) {
                    item.fieldValues = item.fieldValues.map((v) => {
                        return { ...v, ...{ checked: false, disabled: false } };
                    });
                    item.fieldValues.sort((a, b) => a.id - b.id);
                    }
                    fields.additionalInfo.push(item);
                });
            }
            if (this.eventDetails.isRequiredEmergencyContact) fields = { ...fields, ...emergency };
            return fields;
        },
        minus(index) {
            if (isEmpty(this.session)) return;
            if (this.numPax <= this.eventDetails.min) return this.showNotification("warning", "error_outline", "Minimum of " + this.eventDetails.min + " pax is required!");
            if (this.numPax == 1) return;
            if (!isEmpty(this.participants)) {
                let idx = this.participants.length - 1;
                if (index != null) {
                    idx = index;
                    if(index > 0) {
                        this.participantIndex = index -1;
                    } else {
                        this.participantIndex = 0;
                    }
                    this.$nextTick(() => this.participants.splice(index, 1));
                } else {
                    this.participants.splice(idx, 1);
                    if(this.participantIndex > 0){
                        this.participantIndex = this.participants.length -1;
                    }
                }
                if (!isEmpty(this.extraCharges)) {
                    let ex = this.extraCharges.findIndex((e) => e.participantIndex == idx);
                    if (ex >= 0) this.extraCharges.splice(ex, 1);
                }
                this.numPax--;
            }
        },
        plus() {
            let num =
                arguments.length > 0 && arguments[0] !== undefined
                ? arguments[0]
                : 1;
            if (num <= 0) return;
            if (isEmpty(this.session))
                return this.showNotification(
                    "alert",
                    "error_outline",
                    "Please select a session!"
                );
            if (this.spotsLeft == 0)
                return this.showNotification(
                    "alert",
                    "error_outline",
                    "Remaining 0 ticket!"
                );
            if (this.numPax >= this.eventDetails.max)
                return this.showNotification(
                    "warning",
                    "error_outline",
                    "Maximum of " + this.eventDetails.max + " pax is required!"
                );
            this.numPax += num;
            for (let i = 0; i < num; i++) {
                this.participants.push(this.setFields());
            }
            this.participantIndex = this.participants.length - 1;
        },
        setTotalAmount() {
            if (isEmpty(this.session)) {
                this.totalAmount = 0;
                this.discounts = [];
                this.extraCharges = [];
                return;
            }
            let price = this.numPax * parseFloat(this.session.price);
            let disc = 0;
            if (!isEmpty(this.discounts)) {
                for(let d in this.discounts){
                    disc += this.discounts[d].amount;
                }
            }
            if (!isEmpty(this.participants)) {
                let extras = [];
                for(let i in this.participants){
                    for(let x in this.participants[i].extraCharges){
                        price += this.participants[i].extraCharges[x].cost;
                        extras.push(this.participants[i].extraCharges[x]);
                    }
                }
                this.extraCharges = [...extras];
            }
            this.totalAmount = price - disc;
        },
        checkout(){
            if (this.isProcessing) return;
            if (this.numPax == 0) return;
            this.validateBooking((res) => {
                if (res.success) return this.bookNow();
                this.showNotification("alert", "error_outline", res.message);
            });
        },
        validateBooking() {
            let callback =
                arguments.length > 0 && arguments[0] !== undefined
                ? arguments[0]
                : function () {};
            let res = { success: true };
            let foundInvalid = this.invalidParticipants(false);
            if (!isEmpty(foundInvalid)) {
                this.participantIndex = foundInvalid[0].index;
                return callback({ success: false, message: foundInvalid[0].message });
            }
            return callback(res);
        },
        invalidParticipants() {
            let foundInvalid = [];
            this.participants.forEach((p, i) => {
                let no = i + 1;
                if (isEmpty(p.participantFirstName)) {
                foundInvalid.push({
                    index: i,
                    message: `First name of participant ${no} is required!`,
                });
                }
                if (isEmpty(p.participantLastName)) {
                foundInvalid.push({
                    index: i,
                    message: `Last name of participant ${no} is required!`,
                });
                }
                if (!this.isValidEmail(p.participantEmail)) {
                    foundInvalid.push({
                        index: i,
                        message: `Please input a valid email address of participant ${no} ${p.participantEmail}`,
                    });
                }
                if (!this.isValidPhone(p.participantPhone)) {
                    foundInvalid.push({
                        index: i,
                        message: `Please input a valid phone number of participant ${no} ${p.participantPhone}`,
                    });
                }
                let invalidInfo = p.additionalInfo?.filter((info) => {
                    let value = info.value.toString();
                    if (info.type == "MANDATORY" && info.fieldType == "OPTION") {
                        if (info.optionType == "CHECKBOX" || info.optionType == "RADIO") {
                            let valuesLength = info.fieldValues.filter(
                                (it) => it.checked
                            ).length;
                            if (valuesLength < info.minOptions) return true;
                            if (valuesLength > info.maxOptions) return true;
                        }
                    }
                    return info.type == "MANDATORY" && value == "";
                });
                if (!isEmpty(invalidInfo)) {
                    let msg = `${invalidInfo[0].name} of participant ${no}`;
                    if (
                        invalidInfo.type == "MANDATORY" &&
                        invalidInfo.fieldType == "OPTION"
                    ) {
                        if (
                        invalidInfo.optionType == "CHECKBOX" ||
                        invalidInfo.optionType == "RADIO"
                        ) {
                        let valuesLength = invalidInfo.fieldValues.filter(
                            (it) => it.checked
                        ).length;
                        if (valuesLength < invalidInfo.minOptions) {
                            msg = `${msg} min. of ${invalidInfo.minOptions} selection`;
                        }
                        if (valuesLength > invalidInfo.maxOptions) {
                            msg = `${msg}: max. of ${invalidInfo.minOptions} selection`;
                        }
                        }
                    }
                    foundInvalid.push({ index: i, message: `${msg} is required!` });
                }
                if (this.eventDetails.isRequiredEmergencyContact) {
                    if (isEmpty(p.emergencyContactName)) {
                        foundInvalid.push({
                            index: i,
                            message: `Emergency contact name is required!`,
                        });
                    }
                    if (isEmpty(p.emergencyContactPhone)) {
                        foundInvalid.push({
                            index: i,
                            message: `Emergency contact number is required!`,
                        });
                    }
                    if (!this.isValidPhone(p.emergencyContactPhone)) {
                        foundInvalid.push({
                            index: i,
                            message: `Please input a valid emergency contact number`,
                        });
                    }
                    if (isEmpty(p.emergencyContactRelation)) {
                        foundInvalid.push({
                            index: i,
                            message: `Relation to emergency contact is required!`,
                        });
                    }
                }
            });
            return foundInvalid;
        },
        async bookNow() {
            let accounts = this.getPaymentAccounts();
            /*
            let paymaya = accounts?.find((pm) => {
                return pm.type == "PAYMAYA";
            });
            */
            if (isEmpty(accounts)) {
                return this.showNotification(
                    "alert",
                    "error_outline",
                    "Payment method is unavailable!"
                );
            }

            let booking = this.generateBooking();
            console.log(booking);
            this.$store.dispatch("clearBooking");
            this.$store.dispatch("addToBooking", booking);
            if (!this.isLoggedIn()) {
                return this.$router.push({
                    path: "/login",
                    query: {
                        redirect: `/event/${this.$route.params.eventId}/booking/${this.$route.params.sessionTimeId}`,
                    },
                });
            }
            let self = this;
            this.isProcessing = true;
            try {
                this.checkoutEvent(
                    { booking: booking }, 
                    true, 
                    (res) => {
                        if (!res.success) {
                            this.isProcessing = false;
                            let msg = res.message || "Something went wrong!";
                            return self.showNotification("alert", "error_outline", msg);
                        }
                        if (!isEmpty(res.order)) {
                            self.discounts = res.order.discounts;
                            self.totalAmount = res.order.total;
                        }
                        booking = self.generateBooking();
                        self.$store.dispatch("clearBooking");
                        self.$store.dispatch("addToBooking", booking);
                        self.$router.push({ name: "CheckoutPage" });
                    }
                );
            } catch(err){
                this.showNotification("alert", "error_outline", `Something went wrong! ${err.message}`);
            }
        },
        resetOrderRequest() {
            let self = this;
            let order = self.$store.getters.getOrderRequest;
            if (!isEmpty(order)) {
                for (let n in order){
                    if (!isEmpty(order[n].promoCodes)) {
                        let parent = self.$store.getters.getPromoCodes;
                        let promoCodes = [];
                        for(let k in parent){
                            let codes = parent[k].filter((it) => !promoCodes.includes(it));
                            promoCodes = [...promoCodes, ...codes];
                        }
                        promoCodes = promoCodes.filter((code) => {
                            return (
                                order.promoCodes.indexOf(code) == -1 && code != self.promoCode
                            );
                        });
                        self.$store.dispatch("setPromoCodes", {
                            event: promoCodes
                        });
                    }
                }
                self.$store.dispatch("setOrderRequest", {});
                self.$store.dispatch("setCarts", []);
            }
        },
        generateBooking() {
            this.resetOrderRequest();
            let customer = this.$store.getters.getCustomer;
            let isParticipating = (() => {
                return this.participants.filter((p) => {
                    return p.participantFirstName == customer.firstName && p.participantLastName == customer.lastName && p.participantEmail == customer.email;
                })?.length > 0;
            })();
            if (!isParticipating) {
                customer = {
                    firstName: this.participants[0].participantFirstName,
                    lastName: this.participants[0].participantLastName,
                    email: this.participants[0].participantEmail,
                    phone: this.participants[0].participantPhone,
                };
            }
            if (!customer.lastName) customer.lastName = "null";
            let sess = {...this.session};
            sess.parent = this.eventDetails;

            let booking = {
                type: "TICKET",
                name: this.eventDetails.name,
                eventId: this.eventId,
                sessionId: sess.sessionId,
                sessionTimeId: sess.sessionTimeId,
                customer: customer,
                details: this.eventDetails,
                selectedSession: sess,
                quantity: this.numPax,
                price: parseFloat(sess.price),
                total: this.totalAmount,
                discounts: this.discounts,
                extraCharges: this.extraCharges,
                promoCode: this.promoCode,
                participantsDetails: this.participants,
                promoCodes: this.$store.getters.getPromoCodes || {},
                isParticipating: isParticipating,
                backParams: this.$route.params
            };
            booking.participants = booking.participantsDetails.map((p, ix) => {
                let pExtra = 0;
                if (!isEmpty(booking.participantsDetails[ix].extraCharges)) {
                    pExtra = booking.participantsDetails[ix].extraCharges.map((x) => x.cost).reduce((prev, next) => prev + next);
                }
                let part = {
                    participantFirstName: p.participantFirstName,
                    participantLastName: p.participantLastName,
                    participantEmail: p.participantEmail,
                    participantPhone: p.participantPhone,
                    additionalInfo: p.additionalInfo.map((info) => {
                        return `${info.name}: ${info.value}`;
                    }),
                    addOnAmount: pExtra,
                };
                if (this.eventDetails.isRequiredEmergencyContact) {
                    let emergency = {
                        emergencyContactName: p.emergencyContactName,
                        emergencyContactPhone: p.emergencyContactPhone,
                        emergencyContactRelation: p.emergencyContactRelation,
                    };
                    
                    part = { ...part, ...emergency };
                }
                return part;
            });
            return booking;
        },
    },
    async created(){
        try {
            let booking = this.$store.getters.getBooking;
            if(booking && booking?.length){
                this.customer = this.$store.getters.getCustomer;
                this.eventDetails = booking[0].details;
                this.participantIndex = 0;
                let self = this;
                this.$nextTick(() => {
                    self.numPax = booking[0].quantity;
                    self.participants = booking[0].participantsDetails;
                });
            } else {
                await this.fetchCustomer();
                await this.getEventDetails();
            }
        } catch(err) {
            this.serverErrorMessage = `Something went wrong! ${err}`;
            this.showNotification("alert", "error_outline", this.serverErrorMessage);
        } finally {
            this.loading = false;
        }
    }
};
</script>

<style scoped lang="scss">
.container {
    width: 100%;
    display: flex;
    flex-direction: column;
    padding-block: 20px;
    gap: 20px;
    .event-categories-wrapper {
        margin-top: 50px;
        padding-inline: 20px;
        display: flex;
        flex-direction: column;
        gap: 10px;
        &:is(.loading){
            opacity: 0;
        }
    }
    .event-categories {
        display: flex;
        align-items: center;
        gap: 4px;
        flex-wrap: wrap;
        & * {
            color: $secondary-color-90;
            text-decoration: none;
        }
        .category-link {
            color: $secondary-color-70 !important;
            display: flex;
            align-items: center;
            i {
                color: $secondary-color-60 !important;
                font-size: 1em !important;
                margin-top: 3px;
            }
        }
        .category-item {
            font-family: 'Akzidenz Grotesk Regular', sans-serif;
            margin-top: 3px;
        }
    }
}
@keyframes processingAnim {
    0% { 
        width: 0;
        background: linear-gradient(90deg, $yellow-main 0%, $secondary-color-20);
    }
    100% { 
        width: 100%;
        background: linear-gradient(90deg, $yellow-main 100%, $secondary-color-20);
    }
}
@-webkit-keyframes processingAnim {
    0% {
        width: 0;
        background: linear-gradient(90deg, $yellow-main 0%, $secondary-color-20);
    }
    100% { 
        width: 100%;
        background: linear-gradient(90deg, $yellow-main 100%, $secondary-color-20);
    }
}
.event-layout {
    width: 100%;
    display: flex;
    flex-direction: column-reverse;
    gap: 60px;
    padding: 20px;
    .event-layout-content{
        width: 100%;
        display: flex;
        flex-direction: column;
        gap: 20px;
        max-width: 100%;
        overflow: hidden;
    }
    .event-layout-image {
        width: 100%;
        display: flex;
        flex-direction: column;
        gap: 40px;
        overflow: hidden;
        border-radius: 24px 24px 0 0;
        .event-img {
            width: 100%;
            aspect-ratio: 1/1;
            display: none;
            &:is(.no-image){
                background: $secondary-color-20;
            }
        }
        &:is(.single-img) {
            .event-img {
                aspect-ratio: 5/3 !important;
                width: 100%;
                border-radius: 20px;
                background: $secondary-color-20;
                border: 1px solid $secondary-color-20;
            }
            img {
                width: 100%;
                aspect-ratio: inherit;
                object-fit: contain;
            }
        }
    }
}
.participant-counter {
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 20px;
    button {
        border: none;
        outline: none;
        display: flex;
        align-items: center;
        justify-content: center;
        cursor: pointer;
        border-radius: 8px;
    }
    .pax {
        font-family: 'Akzidenz Grotesk Regular', sans-serif;
    }
}
.event-navigator {
    width: 100%;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    button {
        border: none;
        outline: none;
        display: flex;
        align-items: center;
        justify-content: center;
        cursor: pointer;
        white-space: nowrap;
        border-radius: 999px;
        background: $yellow-main;
        border: 1px solid transparent;
        color: $secondary-color-70;
        padding: 8px 32px;
        font-family: 'Akzidenz Grotesk Regular', sans-serif;
        &:hover {
            background: $gold-dark;
        }
        &:is(.light){
            border-color: $yellow-main;
            background: $white;
            color: $gold-dark;
            &:hover {
                border-color: $gold-dark;
                color: $gold-dark;
            }
        }
        &:is(.left){
            grid-row-start: 2;
        }
        &:is(.right){
            grid-row-start: 2;
        }
        &:is(.middle){
            grid-column-end: 3;
            grid-column-start: 1;
            min-width: 250px;
        }
    }
}
.participant-container {
    width: 100%;
    max-width: 700px;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    .participant-tabs {
        width: fit-content;
        max-width: 100%;
        display: flex;
        align-items: center;
        overflow: hidden;
        overflow-x: auto;
        border-radius: 12px 12px 0 0;
        background: $secondary-color-20;
        .participant-tab-item {
            padding: 8px 24px;
            color: $secondary-color-80;
            font-family: 'Akzidenz Grotesk Regular', sans-serif;
            cursor: pointer;
            white-space: nowrap;
            width: fit-content;
            display: flex;
            align-items: center;
            gap: 4px;
            position: relative;
            .remove-participant {
                display: none;
            }
            &:is(.active){
                border-radius: 12px 12px 0 0;
                background: $yellow-main;
                color: $secondary-color-70;
                padding-right: 40px;
                .remove-participant {
                    font-size: 14px !important;
                    width: 20px;
                    height: 20px;
                    display: flex;
                    align-items: center;
                    justify-content: center;
                    position: absolute;
                    top: 2px;
                    right: 2px;
                }
            }
        }
    }
    .participant-content {
        border: 1px solid transparent;
        border-radius: 0 0 20px 20px;
        aspect-ratio: 1/1;
        overflow: hidden;
        min-width: fit-content;
        max-width: 100%;
        display: flex;
        flex-direction: column;
        &:is(.bordered){
            border-color: $yellow-main;
        }
    }
    .participant-wrapper {
        width: 100%;
        max-width: 100%;
        overflow: hidden;
        height: 100%;
        display: flex;
    }
    &:is(.loading) {
        aspect-ratio: 5/3;
        position: relative;
        .participant-tabs{
            border-radius: 0 !important;
            background: transparent !important;
            padding: 0 20px;
            &::before {
                content: "Loading";
                font-family: 'Akzidenz Grotesk Regular', sans-serif;
                display: flex;
                align-items: center;
                justify-content: center;
                width: 100%;
                max-width: 250px;
                text-align: center;
                position: absolute;
                margin: auto;
                height: 40px;
                top: 35%;
                left: 0;
                right: 0;
                z-index: 2;
            }
        }
        .participant-wrapper{
            position: relative;
            overflow: hidden;
            width: 100%;
            max-width: 250px;
            margin: auto;
            height: 16px;
            border-radius: 16px;
            display: flex;
            justify-content: center;
            align-items: center;
            background: $secondary-color-20;
            &::before {
                position: absolute;
                content: "";
                display: flex;
                align-items: center;
                justify-content: center;
                border-radius: 16px;
                color: $white;
                margin: 0 auto;
                height: 16px;
                bottom: 0;
                left: 0;
                transition: all 1s;
                -webkit-transition: all 1s;
                animation: processingAnim 1s ease-in-out infinite;
                -webkit-animation: processingAnim 1s ease-in-out infinite;
                z-index: 1;
            }
            &::after {
                display: flex;
                align-items: center;
                justify-content: center;
                position: absolute;
                left: 0;
                right: 0;
                top: 0;
                bottom: 0;
                margin: auto;
                content: "";
                z-index: 2;
                background: linear-gradient(90deg, $secondary-color-20, transparent);
            }
        }
    }
    &:is(.error){
        aspect-ratio: 5/3;
        position: relative;
    }
}

@media(min-width: 672px){
    .event-categories-wrapper {
        padding-inline: 60px !important;
    }
    .event-layout {
        display: grid;
        gap: 20px;
        grid-template-columns: 1fr 1fr;
        padding-inline: 60px !important;
        .event-layout-image {
            min-width: 100%;
            .event-img {
                display: block;
            }
        }
    }
    .event-navigator {
        display: flex;
        align-items: center;
        justify-content: center;
        flex-wrap: wrap;
    }
}
@media(min-width: 672px) and (max-width: 768px){
    .event-layout {
        gap: 60px !important;
        display: flex !important;
        flex-direction: column-reverse;
        .event-layout-image {
            min-width: unset !important;
            .event-img {
                display: none !important;
            }
        }
    }
}
@media(min-width: 768px) and (max-width: 1180px){
    .event-navigator {
        display: grid !important;
        grid-template-columns: 1fr 1fr !important;
    }
}
</style>