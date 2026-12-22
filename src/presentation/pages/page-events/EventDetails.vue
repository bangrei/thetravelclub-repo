<template>
	<layout-variant-two :show-loading-screen="false">
        <template v-slot:header>
			<div class="slide-down">
                <base-nav-content/>
                <base-nav-secondary/>
			</div>
		</template>
		<template v-slot:body>
            <event-page-skeleton v-if="loading" variant="details"/>
            <div ref="container" class="container" v-else-if="!isEmpty(eventDetails)">
                <div class="event-categories-wrapper">
                    <h2 class="event-title">{{ eventDetails?.name }}</h2>
                </div>
                <div class="event-layout">
                    <div :class="['event-layout-image', carouselLayout, {'single-img': eventDetails?.banners.length == 1} ]">
                        <div :class="['event-img', {'no-image': isEmpty(eventDetails?.banners)}]">
                            <img v-if="eventDetails?.banners.length == 1" :src="getImage(eventDetails?.banners[0].id)"/>
                            <event-details-carousel
                                v-else-if="eventDetails?.banners.length > 1"
                                :banners="eventDetails?.banners" 
                            />
                        </div>
                    </div>
                    <div class="event-layout-content">
                        <div class="rating-info">
                            <div class="rating-info-mark">
                                <div class="rating-info-mark-wrapper">
                                    <div class="rating-value" v-if="ratingPoints > 0">
                                        {{ ratingPointsDisplay }}
                                    </div>
                                    <div class="rating-stars">
                                        <div 
                                            class="rating-star" 
                                            v-for="(rs,rx) in ratingStars" :key="rx">
                                            <div 
                                                class="rating-star-half"
                                                :class="{'selected': rs.rated > 0}">
                                                <span class="star-odd material-icons">star</span>
                                            </div>
                                            <div 
                                                class="rating-star-half"
                                                :class="{'selected': rs.rated > 1}">
                                                <span class="star-even material-icons">star</span>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                <span class="review-anchor" v-if="reviewsList.length">{{ reviewsList.length }} reviews</span>
                                <div class="review-anchor" v-else>
                                    Be the first person to review this event. 
                                    <span style="cursor:pointer;"><b @click="clickReview">Click here</b></span>
                                </div>
                            </div>
                            <div class="session-location">
                                <span class="session-location-title">Schedule</span>
                                <span class="session-location-address">{{ eventDetailsInfo?.period }}</span>
                            </div>
                            <div class="session-location" v-if="selectedSession">
                                <span class="session-location-title">Location</span>
                                <span class="session-location-address">{{ selectedSession.location.string }}</span>
                            </div>
                            <div class="session-location">
                                <span class="session-location-title">Slots</span>
                                <span class="session-location-address">{{ eventDetailsInfo?.spots ? 'Available' : 'Unavailable' }}</span>
                            </div>
                            <div class="start-price-content">
                                <div class="start-price-info">
                                    <span class="start-price-label" v-if="eventDetailsInfo?.spots">{{ eventDetailsInfo.priceDisplay.sublabel }}</span>
                                    
                                    <event-currency-dropdown v-if="conversions?.currencies?.length && eventDetailsInfo?.spots" :conversions="conversions"
                                        :eventId="'event_' + eventDetails.id" @onSelectedCurrency="onSelectedCurrency">
                                        <span class="start-price-value">{{ eventDetailsInfo.priceDisplay.label }}</span>
                                    </event-currency-dropdown>
                                    <span class="start-price-value" v-else-if="eventDetailsInfo?.spots">{{ eventDetailsInfo.priceDisplay.label }}</span>
                                    <span class="start-price-value" v-else>Coming soon</span>
                                </div>
                                <small v-if="eventDetailsInfo?.spots">
                                    <i>*Eligible discount applied at checkout</i>
                                </small>
                            </div>
                            <button @click="scrollToSessions"
                                type="button" 
                                :class="['book-session', {'disabled': !eventDetailsInfo?.spots}]"
                            >Book a session</button>
                        </div>
                    </div>
                </div>
                <div class="activity">
                    <div class="event-desc-wrapper show-all" v-if="eventDetails?.description">
                        <div class="event-desc" ref="eventDesc" v-html="eventDetails.description"></div>
                        <div class="see-more" style="display:none;" v-if="eventDescOverflow">
                            <span @click="showDescAll = !showDescAll" class="see-more-text">...see {{ showDescAll ? 'less' : 'more' }}</span>
                        </div>
                    </div>
                    <div class="event-title">Itinerary</div>
                    <div class="activity-content">
                        <div :class="['map-content', {'full-map': !itineraryList?.length}]">
                            <iframe
                                :src="mapUrl"
                                width="100%"
                                height="450"
                                style="border:0;width:100%;aspect-ratio: inherit;"
                                loading="lazy"
                                allowfullscreen></iframe>
                        </div>
                        <div class="activity-wrapper" v-if="itineraryList?.length">
                            <base-accordion 
                                :accordionTitle="faq.title" 
                                v-for="faq in itineraryList"
                                :key="faq.id">
                                <div v-html="faq.body"></div>
                            </base-accordion>
                        </div>
                    </div>
                </div>
                <div class="activity" v-if="activities?.length">
                    <div class="event-title">Activities</div>
                    <div class="activity-content">
                        <div class="activity-wrapper">
                            <div class="custom__block flex">
                                <div :class="['custom__block__item start',{'column': !block.body}]" v-for="block in activities" :key="block.id">
                                    <div :class="['custom__block__item__content',{'start': block.image}]">
                                        <div class="custom__block__item__title" v-html="block.title"></div>
                                        <div class="custom__block__item__body" v-html="block.body"></div>
                                    </div>
                                    <div class="custom__block__image" v-if="block.image">
                                        <img :src="getImage(block.image, 'width=100')" :alt="block.title" />
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="activity" v-if="inclusions?.length > 0">
                    <div class="event-title">Inclusions</div>
                    <div class="activity-content">
                        <div class="activity-wrapper">
                            <div class="custom__block inline">
                                <div 
                                    :class="['custom__block__item', {'with-icon': !field.image, 'with-image': field.image != null}]" 
                                    v-for="field in inclusions"
                                    :key="field.id">
                                    <img v-if="field.image" :src="getImage(field.image, 'width=100')" width="50" height="50" :alt="field.title"/>
                                    <div class="custom__block__item__content">
                                        <div class="custom__block__item__title retain-text font-bold" v-html="field.title"></div>
                                        <div class="custom__block__item__body" v-html="field.body"></div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="activity" v-if="guidelines?.length">
                    <div class="event-title">Guidelines</div>
                    <div class="activity-content">
                        <div class="activity-wrapper masonry">
                            <div class="custom__block">
                                <div class="custom__block__item masonry start with-dot" 
                                    v-for="block in guidelinesSplit.odd"
                                    :key="block.id">
                                    <div :class="['custom__block__item__content', { 'start': block.image }]">
                                        <div class="custom__block__item__title" v-html="block.title"></div>
                                        <div class="custom__block__item__body" v-html="block.body"></div>
                                    </div>
                                    <div class="custom__block__image" v-if="block.image">
                                        <img :src="getImage(block.image, 'width=100')" :alt="block.title" />
                                    </div>
                                </div>
                            </div>
                            <div class="custom__block">
                                <div class="custom__block__item masonry start with-dot" v-for="block in guidelinesSplit.even"
                                    :key="block.id">
                                    <div :class="['custom__block__item__content', { 'start': block.image }]">
                                        <div class="custom__block__item__title" v-html="block.title"></div>
                                        <div class="custom__block__item__body" v-html="block.body"></div>
                                    </div>
                                    <div class="custom__block__image" v-if="block.image">
                                        <img :src="getImage(block.image, 'width=100')" :alt="block.title" />
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="schedule__list">
                    <div class="schedule__list__title">Schedule Availability</div>
                    <div class="schedule__list__filter" v-if="sessionsList?.length">
                        <div class="schedule-filter">
                            <input v-model="filterDate" type="date" placeholder="Select date"/>
                        </div>
                        <div class="schedule-filter selection">
                            <select name="sortedBy" v-model="sortSchedule">
                                <option value="Date">Date</option>
                                <option value="Package">Package</option>
                                <option value="Availability">Availability</option>
                            </select>
                            <div class="sort-by-text">
                                <i class="material-icons sort-icon">swap_vert</i>
                                <span class="sort-label">Sort by: </span>
                                <span v-if="sortSchedule">{{ sortSchedule }}</span>
                            </div>
                        </div>
                    </div>
                    <div class="schedule__list__grid grid-header" v-if="sessionsList?.length">
                        <div>Number of Participants</div>
                        <div>Date</div>
                        <div class="date-range">
                            <span>Start Time</span>
                            <span>End Time</span>
                        </div>
                        <div>Package</div>
                        <div>Slots</div>
                        <div></div>
                    </div>
                    <div v-else class="schedule__list__empty">
                        <i class="material-icons">search</i>
                        <span>Coming soon</span>
                    </div>
                    <div 
                        :class="['schedule__list__grid', {'active': sess.sessionTimeId == selectedSession?.sessionTimeId}]"
                        v-for="sess in filteredSessions"
                        :key="sess.id">
                        <div class="sess-actions desktop">
                            <div class="participants-actions">
                                <button @click="addParticipants(-1, sess)">
                                    <span class="material-icons">remove</span>
                                </button>
                                <span class="participants-counter">{{ sess.sessionTimeId == selectedSession?.sessionTimeId ? participantsCount : 0 }}</span>
                                <button @click="addParticipants(1, sess)">
                                    <span class="material-icons">add</span>
                                </button>
                            </div>
                        </div>
                        <div>{{ startDateFormat(sess) }}</div>
                        <div class="date-range">
                            <span>{{ startTimeFormat(sess) }}</span>
                            <span class="date-separator">-</span>
                            <span>{{ endTimeFormat(sess) }}</span>
                        </div>
                        <div>
                            <span class="sess-price" v-if="sess.price == 0">FREE</span>
                            <event-currency-dropdown v-else-if="conversions?.currencies?.length"
                                :conversions="conversions"
                                :eventId="'session_'+sess.id"
                                @onSelectedCurrency="onSelectedCurrency">
                                <span class="sess-price">{{ convertCurrency(sess.price) }}</span>
                            </event-currency-dropdown>
                            <span class="sess-price with-node" v-else>{{ convertCurrency(sess.price) }}</span>
                            <span>{{ sess.name }}</span>
                        </div>
                        <div v-if="sess.isExpired">Unavailable</div>
                        <div v-else-if="sess.showSpots">
                            {{ sess.spotLeft }} slot{{ sess.spotLeft > 1 ? 's' : '' }} 
                            <span class="text-mobile">available</span>
                        </div>
                        <div class="available-text" v-else>
                            {{ sess.spotLeft > 0 ? 'Available' : 'Unavailable' }}
                        </div>
                        <div class="sess-actions mobile">
                            <div class="participants-actions">
                                <span class="text-mobile">Participants:</span>
                                <button @click="addParticipants(-1, sess)">
                                    <span class="material-icons">remove</span>
                                </button>
                                <span class="participants-counter">{{ sess.sessionTimeId == selectedSession?.sessionTimeId ? participantsCount : 0 }}</span>
                                <button @click="addParticipants(1, sess)">
                                    <span class="material-icons">add</span>
                                </button>
                            </div>
                            <button v-if="!sess.isExpired" @click="regSession(sess)"
                                type="button" 
                                :class="['reg-button', {'disabled': !(sess.spotLeft > 0) || sess.isExpired, 'unselected': sess.spotLeft > 0 && sess.sessionTimeId !== selectedSession?.sessionTimeId}]">
                                {{ sess.spotLeft > 0 ? 'Register' : 'Fully booked' }}
                            </button>
                        </div>
                    </div>
                </div>
                <div class="activity" v-if="faqList?.length">
                    <div class="event-title">F.A.Q</div>
                    <div class="activity-content">
                        <div class="activity-wrapper">
                            <base-accordion :accordionTitle="faq.title" v-for="faq in faqList" :key="faq.id">
                                <div v-html="faq.body"></div>
                            </base-accordion>
                        </div>
                    </div>
                </div>

                <div id="reviews" class="rating-reviews" v-if="isLoggedIn">
                    <h3 class="reviews-headline">Customer Reviews</h3>
                    <div class="reviews-summary">
                        <div class="summary-rating">
                            <div class="summary-point">
                                <div class="point-rate">{{ (ratingPoints || 0).toFixed(1) }}</div>
                                <div class="point-max">/5</div>
                            </div>
                            <div class="rating-stars">
                                <div class="rating-star" 
                                    v-for="(rs,rx) in ratingStars" :key="rx">
                                    <div 
                                        class="rating-star-half"
                                        :class="{'selected': rs.rated > 0}"
                                    ><span class="star-odd material-icons">star</span></div>
                                    <div 
                                        class="rating-star-half"
                                        :class="{'selected': rs.rated > 1}"
                                    ><span class="star-even material-icons">star</span></div>
                                </div>
                            </div>
                            <div class="review-button" @click="clickReview">Submit a review</div>
                        </div>
                        <div class="summary-charts">
                            <div class="chart-item" v-for="chart in reviewCharts" :key="chart.stars">
                                <div class="chart-stars">
                                    <span class="chart-star material-icons" 
                                        v-for="n in 5" :key="n"
                                        :class="{'fill': n <= chart.stars}"
                                    >star</span>
                                </div>
                                <div class="chart-bar">
                                    <div class="chart-bar-wrapper">
                                        <div class="chart-bar-fill" :style="{'width': chart.percentage + '%'}"></div>
                                    </div>
                                    <span class="chart-label">{{ chart.totalReviewed }}</span>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="reviews-list" v-if="reviewsList.length > 0">
                        <div class="btn-filter" @click="toggleFilter">
                            <span class="material-icons">swap_vert</span>
                            <span class="sort-label">Sort by:</span>
                            <span class="sort-by">{{ sortedByDisplay }}</span>
                        </div>
                        <div class="sort-list" v-if="showFilter">
                            <div class="sort-item" 
                                v-for="sort in sortedList" 
                                :key="sort.key"
                                @click="sortByClicked(sort)"
                            >
                                {{ sort.name }}
                            </div>
                        </div>
                        <div class="review-card" v-for="review in reviewsList" :key="review.id">
                            <div class="reviewer">
                                <div class="reviewer-icon material-icons">person</div>
                                <span class="reviewer-name">{{ review.customer.firstName }} {{ review.customer.lastName }}</span>
                            </div>
                            <div class="review-title-wrapper">
                                <div class="rating-stars">
                                    <span class="rating-star material-icons" 
                                        v-for="(star, ix) in review.stars" :key="ix"
                                    >
                                        <div 
                                            class="rating-star-half"
                                            :class="{'selected': star.rated > 0}"
                                        ><span class="star-odd material-icons">star</span></div>
                                        <div 
                                            class="rating-star-half"
                                            :class="{'selected': star.rated > 1}"
                                        ><span class="star-even material-icons">star</span></div>
                                    </span>
                                </div>
                                <div class="review-title">{{ review.title }}</div>
                            </div>
                            <div class="review-date">Reviewed on {{ review.createdDate }}</div>
                            <div class="review-attachments" v-if="review.image1 || review.image2 || review.image3">
                                <img v-if="review.image1" 
                                    :src="getImage(review.image1, true)" 
                                    :alt="review.image1"
                                    @click="zoomImage(review.image1)"
                                />
                                <img v-if="review.image2" 
                                    :src="getImage(review.image2, true)" 
                                    :alt="review.image2"
                                    @click="zoomImage(review.image2)"
                                />
                                <img v-if="review.image3" 
                                    :src="getImage(review.image3, true)" 
                                    :alt="review.image3"
                                    @click="zoomImage(review.image3)"
                                />
                            </div>
                            <div class="review-content" v-html="review.content"></div>
                        </div>
                    </div>
                </div>
                <div class="activity" v-if="!isEmpty(eventDetails.moreEvents)">
                    <div class="event-title">Upcoming Events</div>
                    <div class="activity-content">
                        <div class="activity-wrapper">
                            <event-card 
                                v-if="!isEmpty(eventDetails.moreEvents)" 
                                :events="eventDetails.moreEvents" 
                                :selectedCategory="category"
                            ></event-card>
                        </div>
                    </div>
                </div>
            </div>
            <base-empty-event-state v-else/>
            
            <base-modal :show="writeReview">
                <template v-slot:header>
                    <div class="modal-header header-flex justify-between">
                        <h3>Create Review</h3>
                        <span class="close-btn material-icons-outlined" @click="closeReview()">close</span>
                    </div>
                </template>
                <template v-slot:body>
                    <div class="modal-body">
                        <div class="review-form">
                            <div class="review-field">
                                <div class="label">Overall rating</div>
                                <div class="input rating-stars">
                                    <div class="rating-star" 
                                        v-for="n in 5" 
                                        :key="n"
                                    >
                                        <div 
                                            class="rating-star-half"
                                            :class="{'selected': ((n * 2) -1) <= reviewFields.rating}"
                                            @click="reviewFields.rating = ((n * 2) -1)"
                                        ><span class="star-odd material-icons">star</span></div>
                                        <div 
                                            class="rating-star-half"
                                            :class="{'selected': (n * 2) <= reviewFields.rating}"
                                            @click="reviewFields.rating = n * 2"
                                        ><span class="star-even material-icons">star</span></div>
                                    </div>
                                </div>
                            </div>
                            <div class="review-field">
                                <div class="label">
                                    Add photo(s)<br/>
                                    <small class="sublabel">Reviews with images are more helpful than text alone.</small>
                                </div>
                                <div class="input images">
                                    <div class="input-file" v-if="allowMoreUpload">
                                        <span class="file-icon material-icons">add</span>
                                        <input ref="imageFile" type="file" accept="image/*" @change="uploadImage($event)"/>
                                    </div>
                                    <div class="input-file static" v-for="(img,ix) in reviewFields.images" :key="img.file">
                                        <span v-if="!img.loading" class="file-remove material-icons" @click="removeImage(ix)">close</span>
                                        <span v-if="img.loading" class="loading-text">Uploading...</span>
                                        <img v-else :src="getImage(img.file, true)" :alt="img.file">
                                    </div>
                                </div>
                            </div>
                            <div class="review-field">
                                <div class="label">Add a headline</div>
                                <div class="input">
                                    <input type="text" v-model="reviewFields.headline">
                                </div>
                            </div>
                            <div class="review-field">
                                <div class="label">Add written review</div>
                                <div class="input">
                                    <textarea v-model="reviewFields.content"></textarea>
                                </div>
                            </div>
                        </div>
                        <div class="review-actions">
                            <div class="review-action lite" @click="closeReview()">Cancel</div>
                            <div class="review-action" @click="submitReview">Submit</div>
                        </div>
                    </div>
                </template>
            </base-modal>

            <base-modal :show="clickedImage">
                <template v-slot:header>
                    <div class="modal-header header-flex justify-between">
                        <h3>&nbsp;</h3>
                        <span class="close-btn material-icons-outlined" @click="skipZoom()">close</span>
                    </div>
                </template>
                <template v-slot:body>
                    <div class="modal-body ratio-square">
                        <div v-if="clickedImage.loading">Loading...</div>
                        <img :src="clickedImage.url" :alt="clickedImage.url">
                    </div>
                </template>
            </base-modal>
		</template>
	</layout-variant-two>
</template>

<script>
import { eventService } from "@/bloc/services";
import LayoutVariantTwo from "@/components/layout/LayoutVariantTwo.vue";
import { getEunoiaCustomerDetails } from "@/connector/v4/customerConnector";
import utility from "@/presentation/mixins/utility.js";
import { isEmpty } from "lodash";
import moment from 'moment-timezone';
import EventCard from './components/EventCard.vue';
import EventDetailsCarousel from './components/EventDetailsCarousel.vue';
import EventPageSkeleton from "./components/EventPageSkeleton.vue";
import EventCurrencyDropdown from "./components/EventCurrencyDropdown.vue";

export default {
	name: "EventDetails",
	mixins: [utility],
	components: {
        LayoutVariantTwo,
        EventCard,
        EventDetailsCarousel,
        EventPageSkeleton,
        EventCurrencyDropdown,
	},
	data() {
		return {
            selectedCurrency: -1,
            loading: false,
            isDesktop: false,
            category: "",
            eventName: null,
            eventId: null,
            sessionId: null,
            eventDetails: null,
            showMore: false,
            eventDescOverflow: false,
            showDescAll: false,
            eventsMore: [],
            sessionIndex: 0,
            loadingReview: false,
            reviewsList: [],
            reviewCharts: [],
            totalRatings: 0,
            ratingStars: [],
            ratingPoints: 0,
            writeReview: false,
            reviewFields: {
                rating: 0,
                images: [],
                headline: "",
                content: "",
            },
            uploadingImage: false,
            submittingReview: false,
            customer: null,
            sortBy: {
                recent: {
                    clicked: true,
                    selected: true,
                    name: "Recent",
                },
                highToLow: {
                    clicked: false,
                    selected: false,
                    name: "High to Low",
                },
                LowToHigh: {
                    clicked: false,
                    selected: false,
                    name: "Low to High",
                },
            },
            showFilter: false,
            clickedImage: null,
            selectedSession: null,
            participantsCount: 1,
            carouselLayout: 'square',
            sortSchedule: 'Date',
            filterDate: '',
		};
	},
    watch: {
        sessionIndex(val) {
            if (!(val >= 0)) return;
            if (isEmpty(this.segments)) return;
            let segment = this.segments[val];
            if (isEmpty(segment.items)) {
                return;
            }
            this.selectedSession = segment.items[0];
        }
    },
    computed: {
        conversions(){
            return this.eventCurrencyOptions(this.eventDetails);
        },
        ratingPointsDisplay(){
            const points = Number(this.ratingPoints);
            if (!Number.isFinite(points)) return '0.0';
            return points.toFixed(1);
        },
        itineraryKeys() {
            let one = null;
            if (!this.selectedSession?.extraFields?.length) {
                let session = null;
                for (let i = 0; i < this.eventSessions.length; i++) {
                    for (let n = 0; n < this.eventSessions[i].items.length; n++) {
                        if (this.eventSessions[i].items[n].extraFields?.length > 0) {
                            session = this.eventSessions[i].items[n];
                            break;
                        }
                    }
                }
                if(session) one = session.extraFields?.find((it) => it.property.toLowerCase() == 'itinerary');
            } else {
                one = this.selectedSession?.extraFields?.find((it) => it.property.toLowerCase() == 'itinerary');
            }
            if (!one) return [];
            let keys = one?.value ? one.value.split(',').map((it) => it.trim()).filter((it) => it != '' || it != null) : [];
            return keys?.map((it) => it.toLowerCase());
        },
        itineraryList() {
            if (!this.selectedSession) {
                let session = null;
                for (let i = 0; i < this.eventSessions.length; i++) {
                    for (let n = 0; n < this.eventSessions[i].items.length; n++) {
                        if (this.eventSessions[i].items[n].faq?.length > 0) {
                            session = this.eventSessions[i].items[n];
                            break;
                        }
                    }
                }
                if (!session) return []
                return session.faq?.filter((f) => this.itineraryKeys?.includes(f.title.toLowerCase()));
            }
            if (this.itineraryKeys?.length) {
                return this.selectedSession.faq?.filter((f) => this.itineraryKeys.includes(f.title.toLowerCase()))
            }
            return [];
        },
        totalBookingAmount() {
            if (isEmpty(this.selectedSession)) return 0;
            return this.participantsCount * this.selectedSession.price;
        },
        currentCategory(){
            switch(this.category){
                case "fitness-and-sport":
                    return [{id: 0, name: "Fitness & Sport"}]
                case "outdoor-and-trail":
                    return [{id: 0, name: "Outdoor & Trail"}]
                case "wellness-and-recovery":
                    return [{id: 0, name: "Wellness & Recovery"}]
            }
            return [{id: 0, name: "Adventures & Activities"}];
        },
        eventCategories() {
            if (isEmpty(this.eventDetails)) return [];
            let categories = this.eventDetails.eventCategories;
            if (categories) {
                categories.sort((a, b) => {
                    if (a.sortIndex == b.sortIndex) return a.id - b.id;
                    return a.sortIndex - b.sortIndex;
                });
            }
            return categories.filter((cate) => {
                let categorySlugs = cate.name.replace(/[^a-zA-Z0-9 ]/g, '').split(' ')?.filter((it) => it !== "").map((it) => it.toLowerCase()).join('-');
                return categorySlugs == this.category;
            });
        },
        allowMoreUpload() {
            return this.reviewFields.images.length < 3;
        },
        sortedByDisplay(){
            let theOne = null;
            for(var key in this.sortBy){
                if(this.sortBy[key].clicked) theOne = this.sortBy[key];
            }
            return theOne.name;
        },
        sortedList(){
            let items = [];
            for(var key in this.sortBy){
                let it = this.sortBy[key];
                it.key = key;
                items.push(it);
            }
            return items;
        },
        mapUrl(){
            let url = 'https://maps.google.com/maps?t=&z=15&ie=UTF8&iwloc=&output=embed';
            if(!this.selectedSession) return url;
            return `${url}&q=${encodeURIComponent(this.selectedSession.location.string)}`;
        },
        inclusions(){
            let keys = this.extraFieldAsKeys(['inclusions']);
            if(!keys?.length) return [];
            keys = keys.map((it) => it.toLowerCase());
            return this.eventDetails.customBlocks.filter((it) => {
                return keys.includes(it.title.toLowerCase());
            })
        },
        activities(){
            let keys = this.extraFieldAsKeys(['activities']);
            keys = keys.map((it) => it.toLowerCase());
            return this.eventDetails.customBlocks.filter((it) => {
                return keys.includes(it.title.toLowerCase());
            })
        },
        guidelines(){
            let keys = this.extraFieldAsKeys(['inclusions','activities']);
            if(!keys?.length) return this.eventDetails.customBlocks;
            keys = keys.map((it) => it.toLowerCase());
            return this.eventDetails.customBlocks.filter((it) => !keys.includes(it.title.toLowerCase()))
        },
        guidelinesSplit(){
            let odd = [];
            let even = [];
            for(let i = 0; i < this.guidelines.length;i++){
                if((i+1) % 2 == 0) even.push(this.guidelines[i]);
                else odd.push(this.guidelines[i])
            }
            return {odd, even};
        },
        customFields(){
            if(!this.eventDetails?.customFields?.length) return [];
            let fields = [];
            for(let i = 0; i < this.eventDetails.customFields?.length; i++){
                let values = this.eventDetails.customFields[i].fieldValues;
                if(values?.filter((v) => (v.cost || 0) > 0 ).length){
                    fields.push(this.eventDetails.customFields[i])
                }
            }
            return fields;
        },
        faqList(){
            if (!this.selectedSession) {
                let session = null;
                for(let i = 0; i<this.eventSessions.length;i++){
                    for(let n = 0; n < this.eventSessions[i].items.length;n++){
                        if(this.eventSessions[i].items[n].faq?.length > 0){
                            session = this.eventSessions[i].items[n];
                            break;
                        }
                    }
                }
                if(!session) return []
                return session.faq?.filter((f) => !this.itineraryKeys?.includes(f.title.toLowerCase()));
            }
            if (this.itineraryKeys?.length) {
                return this.selectedSession.faq?.filter((f) => !this.itineraryKeys.includes(f.title.toLowerCase()))
            }
            return this.selectedSession?.faq || [];
        },
        eventSessions(){
            return this.eventDetails?.sessions;
        },
        filteredSessions(){
            if(!this.sessionsList?.length) return [];
            let sessions = [...this.sessionsList];
            switch(this.sortSchedule){
                case 'Date':
                    sessions?.sort((a,b) => {
                        return moment(a.startDate).format('x') - moment(b.startDate).format('x')
                    });
                    break;
                case 'Package':
                    sessions?.sort((a,b) => a.price - b.price);
                    break;
                case 'Availability':
                    sessions?.sort((a,b) => a.spotLeft - b.spotLeft);
                    break;
            }
            if(this.filterDate){
                return sessions.filter((sess) => {
                    return moment.tz(sess.startDate, 'Asia/Singapore').format('YYYY-MM-DD') == this.filterDate;
                })
            }
            return sessions;
        },
        sessionsList(){
            if(!this.eventDetails) return [];
            if(!this.eventDetails.sessions?.length) return [];
            let sessions = [];
            for(let i = 0; i < this.eventDetails.sessions.length; i++){
                for(let n =0; n < this.eventDetails.sessions[i].items.length; n++){
                    //if(this.eventDetails.sessions[i].items[n].isExpired) continue;
                    sessions.push(this.eventDetails.sessions[i].items[n]);
                }
            }
            return sessions?.sort((a,b) => {
                return moment(a.startDate).format('x') - moment(b.startDate).format('x')
            });
        },
        eventDetailsInfo(){
            if(!this.sessionsList?.length) return { startPrice: 0, period: 'Unavailable', spots: false};
            let sessions = [];
            let startPrice = 0;
            let spots = false;
            for(let i = 0; i < this.sessionsList.length; i++){
                if(this.sessionsList[i].isExpired) continue;
                sessions.push(this.sessionsList[i]);
                if(startPrice == 0) {
                    startPrice = this.sessionsList[i].price;
                }
                if(this.sessionsList[i].spotLeft > 0){
                    spots = true;
                }
                if(this.sessionsList[i].price <= 0) continue;
                if(this.sessionsList[i].price < startPrice){
                    startPrice = this.sessionsList[i].price;
                }
            }
            if(!sessions?.length) return { startPrice: 0, period: 'Unavailable', spots: false};
            let prices = Array.from(new Set(sessions.map((ss) => parseFloat(ss.price))));
            let minPrice = Math.min(...prices);
            let maxPrice = Math.max(...prices);
            let period = (() => {
                if(sessions.length > 0){
                    const sess = sessions.sort((a,b) => a.startDate - b.startDate);
                    const hasShowSpotsDisabled = sessions.some((ss) => !ss.showSpots);
                    if(hasShowSpotsDisabled) return 'Open Schedule';
                    return this.eventDate(sess[0].startDate, sess[0].endDate)
                }
                return this.eventDate(this.eventDetails.startDate, this.eventDetails.endDate);
            })();
            let priceDisplay = (() => {
                if(minPrice == maxPrice) {
                    if(minPrice > 0) return {label: this.convertCurrency(minPrice), sublabel: 'Starting at'};
                    return {label: 'FREE', sublabel: ''};
                }
                if(minPrice > 0){
                    return {label: this.convertCurrency(minPrice), sublabel: 'Starting at'}
                }
                return {label: 'FREE & Paid Sessions', sublabel: ''}
            })();

            return { startPrice, priceDisplay, period, spots }
        },
        eventPlace(){
            let address = this.eventDetails.location;
            if(!address) return "";
            return address.string;
        },
        eventStore(){
            return this.eventDetails.parent.name;
        },
        eventDesc(){
            if(this.showMore && !isEmpty(this.eventDetails.description)) {
                let desc = this.eventDetails.description.substring(0,200);
                let lastString = desc.substring(desc.length - 1);
                if(desc != this.eventDetails.description){
                    if(lastString !== " "){
                        let lastIdx = this.eventDetails.description.substring(200).indexOf(" ");
                        if(lastIdx != -1) desc = this.eventDetails.description.substring(0, 200 + lastIdx);
                    }
                    desc += "...";
                }
                return desc.split('\r\n').join('<br/>');
            }
            return this.eventDetails.description.split('\r\n').join('<br/>');
        },
        filterEventsMore(){
            if(isEmpty(this.eventsMore)) return [];
            let events = [];
            this.eventsMore.forEach((event) => {
                if(event.store.id != this.storeId && event.name == this.eventName) {
                    if(events.length < 3) events.push(event);
                }
            });
            this.eventsMore.forEach((event) => {
                if(event.store.id == this.storeId && event.name != this.eventName) {
                    if(events.length < 3) events.push(event);
                }
            });
            this.eventsMore.forEach((event) => {
                if(event.store.id != this.storeId && event.name != this.eventName) {
                    if(events.length < 3) events.push(event);
                }
            });
            return events;
        },
        availableSegments(){
            let count = 0;
            if(isEmpty(this.segments)) return 0;
            this.segments.forEach((it) =>{
                if(isEmpty(it.items)) return;
                it.items.forEach(() => {
                    count += 1;
                });
            });
            return count;
        },
        segments() {
            if(isEmpty(this.eventDetails)) return [];
            if(isEmpty(this.eventDetails.sessions)) return [];
            let arr = [];
            let segs = [];
            this.eventDetails.sessions.forEach((it) =>{
                if(isEmpty(it.items)) return;
                it.items.forEach((item) => {
                    let month = moment.tz(item.startDate, 'Asia/Singapore').format("MMM YYYY");
                    if (isEmpty(segs[month])) segs[month] = { name: month, items: [] }
                    segs[month].items.push(item);
                    segs[month].items.sort((a, b) => { return a.startDate - b.startDate });
                });
            });
            for(var m in segs){
                arr.push(segs[m]);
            }
            return arr;
        },
        availableMoreSegments(){
            let count = 0;
            if(isEmpty(this.moreSegments)) return 0;
            this.moreSegments.forEach((it) =>{
                if(isEmpty(it.items)) return;
                it.items.forEach(() => {
                    count += 1;
                });
            });
            return count;
        },
        moreSegments(){
            if(isEmpty(this.eventDetails)) return [];
            let events = this.eventDetails.moreEvents;
            if(isEmpty(events)) return [];
            let arr = [];
            let segs = [];
            let momente = moment();
            let today = moment.tz(momente, "Asia/Singapore").format('x');
            let todayYear = moment.tz(momente, "Asia/Singapore").format('YYYY');
            
            events.forEach((event) => {
                let sessions = event.sessions.filter((sess) => {
                    return sess.startDate >= today;
                }).sort((a,b) => { return a.sessionTimeId - b.sessionTimeId });
                
                if(isEmpty(sessions)) return;
                let children = [];
                let child = [];
                sessions.forEach((s) => {
                    if(isEmpty(child[s.sessionId])) {
                        child[s.sessionId] = {name: s.name, items: []}
                    }
                    child[s.sessionId].items.push(s);
                });
                for(var sessionId in child){
                    children.push(child[sessionId]);
                }

                children.forEach((it) =>{
                    if(isEmpty(it.items)) return;
                    it.items.forEach((item) => {
                        let month = moment.tz(item.startDate,'Asia/Singapore').format("MMMM");
                        let year = moment.tz(item.startDate,'Asia/Singapore').format("YYYY");
                        if(year != todayYear) month = moment.tz(item.startDate,'Asia/Singapore').format("MMMM YYYY");
                        if(item.endDate > today) {
                            if(isEmpty(segs[month])) segs[month] = {name: month, items: []}
                            let loc = false;
                            let one = segs[month].items.find((o) => {
                                if(o.location && item.location) loc = o.location.string == item.location.string;
                                return o.startDate == item.startDate && o.endDate == item.endDate && loc;
                            });
                            if(one) return;
                            segs[month].items.push(item);
                        }
                    });
                });
                for(var m in segs){
                    arr.push(segs[m]);
                }
            });
            
            return arr;
        },
        displayMore(){
            if(isEmpty(this.eventDetails)) return false;
            if(isEmpty(this.eventDetails.description)) return false;
            return this.eventDetails.description.length > 200;
        },
        isSelectedSessionExpired() {
            return !isEmpty(this.selectedSession) && this.selectedSession.isExpired;
        },
        bookSessionLink(){
            let link = "";
            if(this.eventDetails?.extraFields) {
                for(let i =0; i < this.eventDetails?.extraFields.length; i++){
                    if(this.eventDetails?.extraFields[i].property == "bookSessionLink"){
                        link = this.eventDetails?.extraFields[i].value;
                    }
                }
            }
            return link;
        }
    },
    methods: {
        extraFieldAsKeys(props) {
            if (!this.eventDetails?.extraFields?.length) return [];
            let one = this.eventDetails?.extraFields?.filter((it) => props.includes(it.property.toLowerCase()));
            if (!one) return [];
            let keys = [];
            for(let i =0; i < one.length;i++){
                let k = one[i]?.value ? one[i].value.split(',').map((it) => it.trim()).filter((it) => it != '' || it != null) : [];
                if(k) keys = [...keys, ...k];
            }
            return keys?.map((it) => it.toLowerCase());
        },
        convertCurrency(value){
            if(this.selectedCurrency > -1){
                let opt = this.conversions.currencies.find((x) => x.id == this.selectedCurrency);
                if(opt) return this.currency(opt.conversionRate * value, opt.currencySymbol);
            }
            return this.currency(value);
        },
        onSelectedCurrency(val){
            this.selectedCurrency = val;
        },
        startTimeFormat(sess){
            return `${moment.tz(sess.startDate,'Asia/Singapore').format('H:mmA')}`
        },
        endTimeFormat(sess){
            return `${moment.tz(sess.endDate,'Asia/Singapore').format('H:mmA')}`
        },
        startDateFormat(sess){
            let fromM = parseInt(moment.tz(sess.startDate, 'Asia/Singapore').format('YYYYMM'));
            let toM = parseInt(moment.tz(sess.endDate, 'Asia/Singapore').format('YYYYMM'));
            let fromD = parseInt(moment.tz(sess.startDate, 'Asia/Singapore').format('YYYYMMDD'));
            let toD = parseInt(moment.tz(sess.endDate, 'Asia/Singapore').format('YYYYMMDD'));
            if(fromM != toM) {
                return `${moment.tz(sess.startDate,'Asia/Singapore').format('MMM DD')} - ${moment.tz(sess.endDate,'Asia/Singapore').format('MMM DD, YYYY')}`
            }
            if(fromD != toD){
                return `${moment.tz(sess.startDate,'Asia/Singapore').format('MMM DD')} - ${moment.tz(sess.endDate,'Asia/Singapore').format('DD, YYYY')}`
            }
            return `${moment.tz(sess.startDate,'Asia/Singapore').format('MMM DD, YYYY')}`
        },
        regSession(sess){
            if(this.eventDetails.externalLink){
                return window.location.href = this.eventDetails.externalLink;
            }
            if(!sess?.spotLeft || sess.isExpired) return;
            if(sess.sessionTimeId !== this.selectedSession?.sessionTimeId) return;
            this.$store.dispatch("setParticipantCount", this.participantsCount);
            if (!isEmpty(this.$store.getters.getBooking)) {
                let currentBooking = this.$store.getters.getBooking;
                if(currentBooking[0].sessionTimeId != sess.sessionTimeId){
                    this.$store.dispatch("clearBooking");
                }
            }
            this.$router.push({
                name: "EventSessionDetails",
                params: {
                    ...this.$route.params,
                    sessionTimeId: sess.sessionTimeId
                }
            });
        },
        scrollToSessions(){
            if(this.bookSessionLink){
                return window.location.href = this.bookSessionLink;
            }
            let el = document.querySelector('.schedule__list');
            if(!el) return;
            window.scrollTo({
                top: el.getBoundingClientRect().top + window.scrollY - (window.innerHeight / 2) + (el.offsetHeight / 2),
                behavior: 'smooth'
            });
        },
        forceLogin() {
            this.$router.push({
                path: '/login',
                query: {
                    redirect: `/event/${this.$route.params.eventId}`
                }
            });
        },
        emitParticipants(num) {
            this.participantsCount = num;
        },
        addParticipants(num, sess) {
            if(!sess?.spotLeft || sess.isExpired) return;
            if (!this.selectedSession) {
                if(num < 1) return;
                this.selectedSession = sess;
                this.participantsCount = 1;
                return;
            }
            if(this.selectedSession.sessionTimeId !== sess.sessionTimeId){
                if(num < 1) return;
                this.selectedSession = sess;
                this.participantsCount = 1;
                return;
            }
            let count = this.participantsCount += num;
            if (this.selectedSession.spotLeft < count) {
                count = this.selectedSession.spotLeft;
                this.showNotification("alert", "error_outline", "Exceeding the available spots is not allowed!");
            }
            if (count < 1) count = 1;
            this.participantsCount = count;
        },
        zoomImage(imageId) {
            let imgUrl = this.getImage(imageId);
            let img = new Image();
            this.clickedImage = { loading: true, url: null };
            img.onload = img.onerror = () => {
                this.clickedImage = { loading: false, url: imgUrl };
            }
            img.src = imgUrl;
        },
        skipZoom() {
            this.clickedImage = null;
        },
        toggleFilter() {
            this.showFilter = !this.showFilter;
        },
        sortByClicked(item){
            for(var s in this.sortBy){
                this.sortBy[s].clicked = false;
            }
            this.sortBy[item.key].clicked = true;
            this.toggleFilter();
            if (isEmpty(this.reviewsList)) return;
            this.reviewsList.sort((a, b) => {
                if (this.sortBy.recent.clicked) return b.id - a.id;
                if (this.sortBy.highToLow.clicked) return b.rating - a.rating;
                if (this.sortBy.LowToHigh.clicked) return a.rating - b.rating;
            });
        },
        closeReview() {
            if (this.uploadingImage) return;
            this.writeReview = false;
            this.reviewFields = {
                rating: 0,
                images: [],
                headline: "",
                content: "",
            }
        },
        removeImage(index) {
            this.reviewFields.images.splice(index, 1);
        },
        async submitReview() {
            if (this.uploadingImage) return;
            if (!this.reviewFields.headline) {
                return this.showNotification("alert", "error_outline", "Review title is required!");
            }
            if (!this.reviewFields.content) {
                return this.showNotification("alert", "error_outline", "Review content is required!");
            }
            if(!(this.reviewFields.rating > 0)) return this.showNotification("alert", "error_outline", "Rating is required!");
            let customer = this.$store.getters.getCustomer;
            let params = {
                title: this.reviewFields.headline,
                content: this.reviewFields.content,
                rating: this.reviewFields.rating,
                customerId: customer.eunoiaId
            }
            if (this.reviewFields.images.length > 0) {
                this.reviewFields.images.forEach((it, ix) => {
                    params[`image${ix + 1}`] = it.file
                });
            }
            this.submittingReview = true;
            let res = await eventService.submitEventReview(params, this.eventDetails.id);
            this.submittingReview = false;
            let message = "Thank you for your feedback!";
            if (!res.success) message = res.message || "Something went wrong! Unable to submit your rating & review.";
            this.showNotification(res.success ? "success" : "alert", "error_outline", message);
            this.closeReview();
        },
        async uploadImage(event) {
            if (!event.target.files) {
                return;
            }
            let image = event.target.files[0];
            this.$refs.imageFile.value = null;
            this.uploadingImage = true;
            this.reviewFields.images.push({
                loading: true,
                file: null,
            });
            let index = this.reviewFields.images.length - 1;
            let res = await eventService.uploadEventReviewImage(image);
            this.uploadingImage = false;
            this.reviewFields.images[index].loading = false;
            if (!res.success) {
                this.reviewFields.images.pop();
                return this.showNotification("alert", "error_outline", res.message || "Something went wrong! Unable to upload image");
            }
            this.reviewFields.images[index].file = res.imageId;
        },
        async clickReview() {
            if (!this.isLoggedIn()) {
                return this.forceLogin();
            }
            this.customer = this.$store.getters.getCustomer;
            let res = await getEunoiaCustomerDetails();
            if (res.success && !isEmpty(res.customer)) {
				this.customer.eunoiaId = res.customer.id;
			}
            this.writeReview = true;
        },
        async setReviewRatings() {
            let res = await this.retrieveReviewRatings(this.eventDetails.id);
            this.reviewsList = res.reviewsList;
            this.totalRatings = res.totalRatings;
            this.ratingPoints = Number(res.ratingPoints);
            this.ratingStars = res.ratingStars;
            this.reviewCharts = res.reviewCharts;
        },
        clearBookings(){
            let bookings = this.$store.getters.getBooking;
            if(!isEmpty(bookings)){
                let parentPromoCodes = this.$store.getters.getPromoCodes || {};
                let promoCodes = {};
                for(let k in parentPromoCodes) {
                    if(k == "event") continue;
                    promoCodes[k] = parentPromoCodes[k];
                };
                this.$store.dispatch("setPromoCodes", promoCodes);
                this.$store.dispatch("clearBooking");
            }
            this.$store.dispatch("clearBooking");
        },
        booking() {
            if (!this.isLoggedIn()) {
                return this.forceLogin();
            }
            this.clearBookings();
            let params = {
                eventId: this.eventId
            }
            this.$router.push({
                name: "EventBooking",
                params: params,
            });
        },
        eventMorePlace(event){
            if(isEmpty(event.sessions)) return "";
            return event.sessions[0].location.string;
        },
        eventMoreDesc(event){
            if(event.desc && event.desc.length > 60) {
                let desc = event.desc.substring(0,60);
                let lastString = desc.substring(desc.length - 1);
                if(desc != event.desc){
                    if(lastString !== " "){
                        let lastIdx = event.desc.substring(60).indexOf(" ");
                        if(lastIdx != -1) desc = event.desc.substring(0, 60 + lastIdx);
                    }
                    desc += "...";
                }
                return desc;
            }
            return event.desc;
        },
        eventMonth(a, b){
            let fromM = moment.tz(a,'Asia/Singapore').format('YYYYMM');
            let toM = moment.tz(b, 'Asia/Singapore').format('YYYYMM');
            if(fromM != toM) {
                return `${moment.tz(a,'Asia/Singapore').format('MMM YYYY')} - ${moment.tz(b,'Asia/Singapore').format('MMM YYYY')}`;
            }
            return moment.tz(a,'Asia/Singapore').format("MMM");
        },
        eventDate(a, b) {
            let thisYear = moment.tz(moment(), 'Asia/Singapore').format('YYYY');
            let fromY = moment.tz(a,'Asia/Singapore').format('YYYY');
            let toY = moment.tz(b,'Asia/Singapore').format('YYYY');

            let fromM = moment.tz(a,'Asia/Singapore').format('YYYYMM');
            let toM = moment.tz(b, 'Asia/Singapore').format('YYYYMM');
            
            let fromD = moment.tz(a,'Asia/Singapore').format('DDMM');
            let toD = moment.tz(b, 'Asia/Singapore').format('DDMM');
            
            if (fromM != toM) {
                if(fromY == toY){
                    if(fromY == thisYear){
                        return `${moment.tz(a,'Asia/Singapore').format('MMM DD')} - ${moment.tz(b,'Asia/Singapore').format('MMM DD')}`
                    }
                    return `${moment.tz(a,'Asia/Singapore').format('MMM DD')} - ${moment.tz(b,'Asia/Singapore').format('DD MMM, YYYY')}`;
                }
                if(fromY == thisYear){
                    return `${moment.tz(a,'Asia/Singapore').format('MMM DD')} - ${moment.tz(b,'Asia/Singapore').format('MMM DD, YYYY')}`;
                }
                return `${moment.tz(a,'Asia/Singapore').format('MMM DD, YYYY')} - ${moment.tz(b,'Asia/Singapore').format('MMM DD, YYYY')}`;
            }
            if (fromD == toD) {
                if(fromY == toY){
                    if(fromY == thisYear){
                        return `${moment.tz(a,'Asia/Singapore').format('MMM DD')}`;
                    }
                    return `${moment.tz(a,'Asia/Singapore').format('MMM DD')} - ${moment.tz(b,'Asia/Singapore').format('YYYY')}`;
                }
                return `${moment.tz(a,'Asia/Singapore').format('MMM DD, YYYY')}}`;
            }
            if(fromY == toY){
                if(fromY == thisYear){
                    return `${moment.tz(a,'Asia/Singapore').format('MMM DD')}-${moment.tz(b,'Asia/Singapore').format('DD')}`;
                }
                return `${moment.tz(a,'Asia/Singapore').format('MMM DD')} - ${moment.tz(b,'Asia/Singapore').format('DD, YYYY')}`;
            }
            return `${moment.tz(a,'Asia/Singapore').format('MMM DD, YYYY')} - ${moment.tz(b,'Asia/Singapore').format('MMM DD, YYYY')}`;
        },
        eventDays(d){
            let fromM = moment.tz(d.startDate,'Asia/Singapore').format('YYYYMM');
            let toM = moment.tz(d.endDate, 'Asia/Singapore').format('YYYYMM');
            let minute1 = moment.tz(d.startDate,'Asia/Singapore').format("mm");
            let minute2 = moment.tz(d.endDate,'Asia/Singapore').format("mm");
            let format1 = minute1 == "00" ? "h A" : "h.mm A";
            let format2 = minute2 == "00" ? "h A" : "h.mm A";
            if(fromM !== toM){
                return moment.tz(d.startDate,'Asia/Singapore').format(`ddd ${format1}`) + " - " + moment.tz(d.endDate,'Asia/Singapore').format(`ddd ${format2}`);
            }
            let fromD = moment.tz(d.startDate,'Asia/Singapore').format('DD');
            let toD = moment.tz(d.endDate, 'Asia/Singapore').format('DD');
            if(fromD == toD){
                return moment.tz(d.startDate,'Asia/Singapore').format(`ddd ${format1}`) + " - " + moment.tz(d.endDate,'Asia/Singapore').format(format2);
            }
            return moment.tz(d.startDate,'Asia/Singapore').format(`ddd ${format1}`) + " - " + moment.tz(d.endDate,'Asia/Singapore').format(`ddd ${format2}`);
        },
        eventDurations(d){
            let durations = [];
            let milliseconds = Math.abs(parseInt(d.endDate) - parseInt(d.startDate));
            let sec = milliseconds/ 1000;
            let mm = Math.floor(sec / 60);
            let hh = Math.floor(mm / 60);
            let day = Math.floor(hh / 24);
            if(day >= 1) {
                hh = hh % 24;
                durations.push(`${day}d`);
            }
            if(hh >= 1) {
                mm = mm % 60;
                durations.push(`${hh}h`);
            }
            if(mm >= 1) durations.push(`${mm}min`);
            return durations.join(' ');
        },
        registeredSpot(event){
            if(isEmpty(event.sessions)) return 0;
            let reg = 0;
            event.sessions.forEach((s) => {
                reg += (s.maxSpot - s.spotLeft)
            });
            return reg;
        },
        async getEventDetails() {
            this.loadingReview = true;
            let json = await eventService.getEvents();
            this.loading = false;
            this.eventsMore = [];

            if(!isEmpty(json) && !isEmpty(json.events)){
                let events = json.events.filter((it) => {
                    return it.status == "ACTIVE";
                });
                this.$store.dispatch("setEvents", events);
            }

            let events = this.$store.getters.getEvents;
            let parent = events.find((it) => {
                return it.id == this.eventId;
            });
            if(isEmpty(parent)) return this.goTo('ErrorPage');
            let momente = moment();
            let today = moment.tz(momente, "Asia/Singapore").format('YYYYMMDD');
            let todayMonth = parseInt(moment.tz(momente, "Asia/Singapore").format('YYYYMM'));
            let hiddenEvents = this.$store.getters.getHiddenEvents || [];
            let hideEvents = [...hiddenEvents, ...[parseInt(this.eventId)]];
            let moreEvents = events.filter((it) => {
                let sMonth = parseInt(moment.tz(it.endDate, "Asia/Singapore").format("YYYYMM"));
                let categoriesSlugs = it.categories.map((c) => c.replace(/[^a-zA-Z0-9 ]/g, '').split(' ')?.filter((c) => c !== "").map((c) => c.toLowerCase()).join('-'))
                let res = !hideEvents.includes(it.id) && sMonth >= todayMonth && categoriesSlugs.indexOf(this.category) > -1;
                if (!isEmpty(it.sessions)) {
                    res = it.sessions.filter((sess) => {
                        let xMonth = parseInt(moment.tz(sess.endDate, "Asia/Singapore").format("YYYYMM"));
                        return sess.status == "ACTIVE" && xMonth >= todayMonth;
                    }).length > 0 && !hideEvents.includes(it.id) && sMonth >= todayMonth && categoriesSlugs.indexOf(this.category) > -1;
                }
                return res;
            }).map((ev) => {
                let activeSessions = [];
                if (!isEmpty(ev.sessions)) {
                    ev.sessions.sort((a, b) => {
                        if (a.sortIndex == b.sortIndex) return a.startDate - b.startDate;
                        return a.sortIndex - b.sortIndex;
                    });
                    activeSessions = ev.sessions.filter((ss) => {
                        let endMonth = parseInt(moment.tz(ss.endDate, "Asia/Singapore").format("YYYYMM"));
                        return ss.status == "ACTIVE" && endMonth >= todayMonth;
                    });
                    ev.hasActiveSessions = activeSessions.length > 0;
                }
                let prices = Array.from(new Set(activeSessions.map((ss) => parseFloat(ss.price))));
                let minPrice = Math.min(...prices);
                let maxPrice = Math.max(...prices);
                ev.spotLeft = 0;
                ev.startDisplay = (() => {
                    if(ev.sessions.length > 0){
                        const sess = ev.sessions.sort((a,b) => a.startDate - b.startDate);
                        if(ev.sessions.some((ss) => !ss.showSpots)) return 'Open Schedule';
                        return this.eventDate(sess[0].startDate, sess[0].endDate)
                    }
                    return this.eventDate(ev.startDate, ev.endDate);
                })();
                ev.sessions.forEach((s) => {
                    ev.spotLeft += parseFloat(s.spotLeft);
                });
                ev.place = this.eventMorePlace(ev);
                ev.price = minPrice;
                ev.maxPrice = maxPrice;
                return ev;
            });
            let sessions = parent.sessions?.map((sess) => {
                let endDate = moment.tz(sess.endDate, "Asia/Singapore").format('YYYYMMDD');
                sess.isExpired = parseInt(endDate) > parseInt(today) ? false : true;
                return sess;
            }).sort((a, b) => { return a.startDate - b.startDate });

            let children = [];
            if (!isEmpty(sessions)) {
                if (sessions.length == 1) this.selectedSession = sessions.find((ss) => !ss.isExpired);
                let child = [];
                sessions.forEach((s) => {
                    if(isEmpty(child[s.sessionId])) {
                        child[s.sessionId] = {name: s.name, items: []}
                    }
                    child[s.sessionId].items.push(s);
                });
                for(var sessionId in child){
                    children.push(child[sessionId]);
                }
            }
            if(!isEmpty(parent.banners)) {
                parent.banners = parent.banners.map((it) => {
                    it.image = this.getImage(it.id);
                    return it;
                });
                parent.banners.sort((a, b) => { return a.sortIndex - b.sortIndex });
            }
            
            parent.sessions = children;
            parent.moreEvents = moreEvents;
            this.eventDetails = parent;
            this.updateEventDescOverflow();
            this.showMore = false;
            if (!isEmpty(parent.description)) this.showMore = parent.description.length > 200;

            if(isEmpty(this.eventDetails)) {
                return this.goTo('ErrorPage');
            }
            let currentBooking = this.$store.getters.getBooking;
            if (!isEmpty(currentBooking) && !isEmpty(this.eventDetails.sessions)) {
                currentBooking = currentBooking[0];
                this.selectedSession = currentBooking.selectedSession;
                this.participantsCount = currentBooking.quantity;
            } else if (!isEmpty(this.eventDetails.sessions)) {
                let seg = this.sessionsList.find((ss) => !ss.isExpired);
                if (seg) this.selectSession(seg);
            }
            this.setReviewRatings();
            // }
            setTimeout(() => {
                this.resizeImageHandler();
            }, 20);
            /*
            if(!isEmpty(sessions)){
                this.goTo('EventsPage');
            }
            let obj = null;
            if(!isEmpty(sessions)){
                delete parent.sessions;
                obj = sessions[0];
                this.showMore = false;
                if(!isEmpty(obj.description)) this.showMore = obj.description.length > 200;
                obj.parent = parent;
                obj.sessions = sessions;
                obj.more = [];
                if(!isEmpty(moreSessions)){
                    moreSessions.forEach((s) => {
                        let idx = obj.more.findIndex((it) => {
                            return it.details.sessionId == s.sessionId;
                        });
                        if(idx == -1){
                            obj.more.push({
                                details: s,
                                sessions: [s]
                            });
                        } else {
                            obj.more[idx].sessions.push(s);
                        }
                    });
                }
                this.eventDetails = obj;
            }
            */
        },
        getImage(image, small){
            if(!image) return "";
            let size = image;
            if(small) size = image + "?width=500";
            else size = image + "?width=800";
            return this.$store.getters.cloudinaryURL + size;
        },
        readMore(){
            this.showMore = !this.showMore;
        },
        goToBack(){
            this.$router.push({name: "EventsPage"});
        },
        selectSession(session){
            this.selectedSession = session;
        },
        updateCarouselLayout() {
            let wid = window.innerWidth;
            let carouselLayout = 'potrait';
            if (wid >= 672) carouselLayout = 'square';
            if (wid > 672 && wid < 1024) carouselLayout = 'potrait';
            this.carouselLayout = carouselLayout;
        },
        updateEventDescOverflow() {
            this.$nextTick(() => {
                this.checkEventDescOverflow();
                const el = this.$refs.eventDesc;
                if (!el) return;
                el.querySelectorAll('img').forEach((img) => {
                    if (img.complete) return;
                    img.addEventListener('load', () => this.checkEventDescOverflow(), { once: true });
                    img.addEventListener('error', () => this.checkEventDescOverflow(), { once: true });
                });
                if (document.fonts?.ready) {
                    document.fonts.ready.then(() => {
                        if (this._isDestroyed) return;
                        this.checkEventDescOverflow();
                    });
                }
            });
        },
        checkEventDescOverflow() {
            const el = this.$refs.eventDesc;
            if (!el || !el.clientWidth) {
                this.eventDescOverflow = false;
                return;
            }
            const clone = el.cloneNode(true);
            clone.setAttribute('aria-hidden', 'true');
            clone.style.position = 'absolute';
            clone.style.visibility = 'hidden';
            clone.style.pointerEvents = 'none';
            clone.style.height = 'auto';
            clone.style.maxHeight = 'none';
            clone.style.overflow = 'visible';
            clone.style.display = 'block';
            clone.style.webkitLineClamp = 'unset';
            clone.style.webkitBoxOrient = 'unset';
            clone.style.width = `${el.clientWidth}px`;
            el.parentNode.appendChild(clone);
            const overflowing = clone.scrollHeight > el.clientHeight + 1;
            clone.remove();
            this.eventDescOverflow = overflowing;
        }
    },
	async created() {
        try {
            let self = this;
			this.loading = true;
            this.isDesktop = window.innerWidth >= 672;
            this.updateCarouselLayout();
            window.addEventListener("resize", () => {
                self.isDesktop = window.innerWidth >= 672;
                self.updateCarouselLayout();
                self.checkEventDescOverflow();
            });
            document.addEventListener("mousedown", (event) => {
                let sorter = document.querySelector(".sort-list");
                if(sorter && sorter.contains(event.target)) return;
                if (this.showFilter) this.showFilter = false;
            });
            if (!this.$store.getters.hasInited) await this.refreshMainData(true);
            if(!isEmpty(this.$route.params)) {
                this.eventName = this.$route.params.eventName;
                this.eventId = this.$route.params.eventId;
                /*
                this.sessionId = this.$route.params.sessionId;
                */
                this.category = this.$route.params.category;
                await this.getEventDetails();
            }
		} catch (error) {
			this.showNotification("alert", "error_outline", error);
		} finally {
            this.loading = false;
        }
	},
};
</script>

<style scoped lang="scss">
    .event-desc-wrapper {
        position: relative;
        width: 100%;
        .event-desc {
            text-align: left;
            transition: all 0.3s ease-in-out;
            -webkit-transition: all 0.3s ease-in-out;
        }
        .see-more {
            line-height: normal;
            color: $gold-dark;
            .see-more-text {
                cursor: pointer;
                width: fit-content;
                display: block;
                text-align: left;
            }
        }
        &:is(.show-all){
            text-align: left !important;
        }
        &:not(.show-all){
            .see-more {
                position: absolute;
                inset-block-end: 0;
                inset-inline-end: 0;
                width: 100%;
                background: linear-gradient(to right, transparent, $white 60%);
                .see-more-text {
                    text-align: right !important;
                    margin-left: 60%;
                }
            }
            .event-desc {
                line-height: normal;
                display: -webkit-box;
                overflow: hidden;
                text-overflow: ellipsis;
                line-clamp: 3;
                -webkit-line-clamp: 3;
                -webkit-box-orient: vertical;
                max-height: 3lh;
            }
        }
    }
    .schedule__list {
        width: 100%;
        display: flex;
        flex-direction: column;
        gap: 20px;
        padding-inline: 20px;
        padding-top: 48px;
        padding-bottom: 60px;
        text-align: left;
        min-height: 400px;
        &__title {
            font-weight: bold;
            color: $gold-dark;
            font-size: 24px;
            line-height: 38px;
            letter-spacing: 0px;
            width: 100%;
            text-align: left;
        }
        &__grid {
            display: grid;
            gap: 20px;
            align-items: center;
            padding-inline: 20px;
            &:is(.grid-header){
                display: none;
            }
            &:not(.grid-header){
                background: $white;
                padding-block: 20px;
                border-radius: 12px;
                box-shadow: 0 2px 8px rgba(0, 0, 0, 0.33);
                -webkit-box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
                border: 1px solid transparent;
                &:is(.active){
                    border-color: $yellow-main;
                }
                .sess-price {
                    font-size: 16px;
                    font-weight: bold;
                    display: inline;
                    &:is(.with-node){
                        &::after {
                            content: "";
                            min-width: 4px;
                            min-height: 4px;
                            background: $secondary-color-50;
                            display: inline-block;
                            max-width: 4px;
                            margin-inline: 8px;
                            border-radius: 50%;
                            margin-block: 3px;
                        }
                    }
                }
                .sess-actions {
                    &:is(.desktop){
                        display: none;
                    }
                    &:is(.mobile){
                        display: flex;
                        align-items: center;
                        justify-content: space-between;
                        gap: 16px;
                        width: 100%;
                    }
                }
                .reg-button {
                    width: fit-content;
                    margin-left: auto;
                    border: none;
                    outline: none;
                    padding: 6px 24px;
                    border-radius: 999px;
                    background: $secondary-color-80;
                    color: $white;
                    font-weight: bold;
                    cursor: pointer;
                    &:is(.disabled){
                        background: $secondary-color-30;
                        pointer-events: none;
                    }
                    &:is(.unselected) {
                        background: $secondary-color-50;
                        pointer-events: none;
                    }
                }
            }
            .text-mobile {
                display: inline-block;
            }
            .date-range {
                display: flex;
                width: 100%;
                align-items: center;
                .date-separator {
                    width: fit-content !important;
                    display: block;
                    padding-inline: 4px;
                }
            }
            .available-text {
                font-size: 0.85em;
                padding: 4px 16px;
                border-radius: 999px;
                background: $yellow-main;
                width: fit-content;
            }
        }
        &__empty {
            width: 100%;
            aspect-ratio: 5/1;
            gap: 10px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            font-size: 22px;
            font-weight: bold;
            color: $secondary-color-50;
            i {
                font-size: 3em !important;
                color: $secondary-color-50;
            }
        }
        &__filter {
            width: 100%;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 24px;
            padding-bottom: 20px;
            padding-top: 10px;
            .schedule-filter {
                border-radius: 999px;
                border: 1px solid $secondary-color-50;
                overflow: hidden;
                padding: 4px 12px;
                display: flex;
                align-items: center;
                font-size: 14px;
                i {
                    font-size: 17px !important;
                }
                input {
                    border: none;
                    outline: none;
                    background: transparent;
                }
                &:is(.selection) {
                    position: relative;
                    gap: 8px;
                    white-space: nowrap;
                    cursor: pointer;
                    .sort-icon {
                        z-index: 2;
                    }
                    select {
                        background: transparent;
                        appearance: none;
                        -webkit-appearance: none;
                        -moz-appearance: none;
                        padding-right: 60px;
                        border: none;
                        outline: none;
                        position: absolute;
                        padding-left: 40px;
                        left: 0;
                        right: 0;
                        z-index: 1;
                    }
                    .sort-by-text {
                        pointer-events: none;
                        height: 100%;
                        right: 0;
                        background: #f5f5f5 !important;
                        display: flex;
                        align-items: center;
                        gap: 6px;
                        z-index: 2;
                    }
                }
            }
        }
    }
    .participants-actions {
        display: flex;
        gap: 10px;
        align-items: center;
        button {
            display: flex;
            align-items: center;
            justify-content: center;
            min-width: 30px;
            min-height: 30px;
            max-width: 30px;
            max-height: 30px;
            border-radius: 50%;
            background: $secondary-color-20;
            border: none;
            cursor: pointer;
            font-weight: bold;
            font-size: 10px !important;
        }
        .participants-counter {
            font-weight: bold;
            font-size: 17px;
            line-height: 24px;
            // background: $dark-color-7;
            // border-bottom: 2px solid $dark-color-8;
            // min-width: 36px;
            min-height: 36px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
    }
    .start-price-content {
        display: flex;
        flex-direction: column;
        justify-content: end;
        align-items: end;
        width: 100%;
        margin-top: auto;
        .start-price-info {
            display: flex;
            gap: 8px;
            align-items: baseline;
            flex-wrap: wrap;
        }
        .start-price-label {
            font-size: 16px;
        }
        .start-price-value {
            font-weight: bold;
            font-size: 30px;
        }
    }
    .book-session {
        cursor: pointer;
        width: 100%;
        padding: 10px 24px;
        border-radius: 999px;
        background: $yellow-main;
        color: $secondary-color-70;
        font-weight: bold;
        text-decoration: none;
        text-align: center;
        margin-top: 24px;
        border: none;
        &:is(.disabled){
            pointer-events: none;
            background: $secondary-color-30;
        }
    }
    .activity {
        width: 100%;
        padding-inline: 20px;
        display: flex;
        flex-direction: column;
        gap: 20px;
        margin-bottom: 20px;
    }
    .activity-content {
        width: 100%;
        display: flex;
        flex-direction: column;
        gap: 20px;
        .map-content {
            flex: 1;
            aspect-ratio: 5/3;
            height: fit-content;
            overflow: hidden;
            border: 1px solid $secondary-color-20;
            border-radius: 24px;
        }
        .activity-wrapper {
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
    }
    .custom__block {
        width: 100%;
        display: flex;
        flex-direction: column;
        gap: 20px;
        &:is(.flex) {
            display: flex;
            gap: 20px;
            justify-content: space-between;
        }
        &__item {
            width: fit-content;
            display: inline-flex;
            gap: 12px;
            align-items: baseline;
            &:not(.with-icon) {
                &:not(.with-image)::before {
                    content: "";
                    min-width: 8px;
                    min-height: 8px;
                    border-radius: 50%;
                    background: $secondary-color-80;
                    margin-top: 6px;
                }
            }
            &:is(.with-icon) {
                align-items: flex-start;
                gap: 8px !important;
                &::before {
                    content: "done";
                    color: $gold-dark;
                    min-width: 25px;
                    min-height: 25px;
                    background: transparent;
                    font-family: "Material Icons Outlined";
                    font-weight: normal;
                    font-style: normal;
                    font-size: 20px;
                    letter-spacing: normal;
                    text-transform: none;
                    display: inline-block;
                    white-space: nowrap;
                    word-wrap: normal;
                    direction: ltr;
                    text-rendering: optimizeLegibility;
                    -webkit-font-smoothing: antialiased;
                }
                &:is(.radio-block) {
                    &::before {
                        content: "radio_button_checked" !important;
                    }
                }
            }
            &:is(.with-image){
                align-items: flex-start !important;
                img {
                    min-width: 50px;
                    max-width: 50px;
                    min-height: 50px;
                    max-height: 50px;
                    object-fit: contain;
                }
            }
            &:is(.start){
                gap: 20px;
                display: flex;
                align-items: flex-start !important;
                width: 100%;
                &:not(.with-dot){
                    flex-direction: column;
                    &::before {
                        display: none;
                    }
                }
            }
            &__content {
                width: fit-content;
                display: inline;
                gap: 4px;
                &:is(.start){
                    max-width: 650px;
                    overflow: hidden;
                }
            }
            &__title {
                font-weight: bold;
                text-align: left;
            }
            &__body {
                text-align: left;
            }
        }
        &__image {
            width: 100%;
            img {
                width: inherit;
                object-fit: contain;
                object-position: left;
            }
        }
    }
    .modal-header h3 {
        font-weight: bold;
    }
    .event-layout {
        width: 100%;
        display: flex;
        flex-direction: column;
        gap: 20px;
        padding: 20px;
        .event-layout-content{
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        .event-layout-image {
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 20px;
            overflow: hidden;
            border-radius: 20px 20px 0 0;
            overflow: hidden;
            align-items: center;
            justify-content: center;
            &:is(.single-img) {
                width: 100%;
                border-radius: 20px;
                background: $secondary-color-20;
                border: 1px solid $secondary-color-20;
                img {
                    width: 100%;
                    aspect-ratio: inherit;
                    object-fit: contain;
                }
            }
        }
    }
    .coming-soon {
        width: 100%;
        padding: 24px;
        background: $secondary-color-10;
        display: flex;
        align-items: center;
        justify-content: center;
        max-width: 600px;
        margin-inline: auto;
        font-weight: bold;
    }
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
                font-weight: bold;
                margin-top: 3px;
            }
        }

        .event-title {
            font-weight: bold;
            font-size: 24px;
            line-height: 38px;
            letter-spacing: 0px;
            display: flex;
            justify-content: space-between;
            position: relative;
            gap: 32px;
            width: 100%;
            text-align: left;
            color: $gold-dark;
            .material-icons,
            .material-icons-outlined {
                right: 16px;
            }
        }
        .rating-info {
            display: flex;
            flex-direction: column;
            align-items: flex-start;
            justify-content: flex-start;
            text-align: left;
            flex-wrap: wrap;
            gap: 16px;
            height: 100%;
            .rating-info-mark {
                display: flex;
                flex-direction: column;
                width: 100%;
            }
            .rating-info-mark-wrapper {
                display: flex;
                align-items: center;
                gap: 4px;
                font-weight: bold;
                .rating-value {
                    color: $secondary-color-100;
                    font-size: 22px;
                    line-height: 22px;
                    letter-spacing: 0px;
                }
                .rating-icon {
                    color: $primary-color-60;
                    font-size: 24px !important;
                    line-height: 1;
                    display: flex;
                    align-items: center;
                    justify-content: center;
                }
                .rating-stars {
                    display: flex;
                    align-items: center;
                }
            }
            .review-anchor {
                text-decoration: none;
                color: $secondary-color-80;
            }
            .session-location {
                display: flex;
                flex-direction: column;
                .session-location-title {
                    font-weight: normal;
                    color: $secondary-color-80;
                }
                .session-location-address {
                    font-weight: bold;
                }
                .material-icons {
                    font-size: 1.1em;
                    color: $primary-color-60;
                }
            }
        }

        .event-img {
            width: 100%;
            aspect-ratio: inherit;
            overflow: hidden;
            &.no-image {
                background: $secondary-color-20;
                display: flex;
                align-items: center;
                justify-content: center;
                aspect-ratio: 5/3 !important;
                min-height: 100%;
                &::before {
                    content: "No image";
                    color: $secondary-color-50;
                }
            }

            img {
                width: 100%;
                aspect-ratio: inherit;
                object-fit: cover;
            }
        }

        .sessions-con {
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 24px;
        }

        .event-content {
            width: 100%;
            padding-inline: 20px;
            .event-content-block {
                width: 100%;
                padding: 20px;
                background: $primary-color-10;
                border-radius: 10px;
                text-align: left;
            }

            .event-label {
                font-weight: bold;
                font-size: 1em;
                text-align: left;

                &.bold {
                    font-weight: bold;
                }

                & + .event-label {
                    margin-top: 30px;
                }
                & + .event-note {
                    margin-top: 10px;
                }
            }

            .event-note {
                font-size: 1em;

                &.note-bold {
                    font-weight: bold;
                }

                & + .event-label {
                    margin-top: 30px;
                }

                .see-more {
                    margin-top: 4px;
                    color: $primary-color-60;
                    cursor: pointer;
                    width: fit-content;
                }
            }

            .event-footnote {
                font-size: 0.8em;
                color: $secondary-color-50;

                &.dark {
                    color: $secondary-color-90;
                    font-weight: normal;
                }

                & + .footnote {
                    margin-top: 8px;
                }
            }
        }
    }

    .event-label-more {
        font-size: 24px;
        line-height: 38px;
        color: $gold-dark;
        display: flex;
        justify-content: center;
        align-items: center;
        padding-inline: 24px;

        &.bold {
            font-weight: bold;
        }
    }

    .cards {
        display: flex;
        width: 100%;
        overflow-x: auto;
        position: relative;
        padding-inline: 24px;
        padding-top: 0 !important;
        padding-bottom: 24px !important;

        .card {
            border-radius: 5px;
            background: $white;
            min-width: 200px;
            max-width: 200px;
            overflow: hidden;
            cursor: pointer;
            -webkit-box-shadow: 1px 0px 10px rgba(0, 0, 0, 0.1);
            -moz-box-shadow: 1px 0px 10px rgba(0, 0, 0, 0.1);
            -o-box-shadow: 1px 0px 10px rgba(0, 0, 0, 0.1);
            box-shadow: 1px 0px 10px rgba(0, 0, 0, 0.1);

            .card-img {
                width: 100%;
                height: 100px;
                background: $secondary-color-20;

                img {
                    width: 100%;
                    height: 100%;
                    object-fit: cover;
                }
            }

            .card-content {
                padding: 16px;
                color: $secondary-color-90;
                text-align: left;

                .card-more-title {
                    color: $primary-color-60;
                    font-weight: bold;
                    text-align: center;
                }

                .card-subtitle {
                    color: $primary-color-60;
                    font-size: 0.8em;
                }

                .card-title {
                    font-weight: bold;
                    color: $secondary-color-100;
                    max-height: calc(2em + 5px);
                    overflow: hidden;
                    white-space: normal;
                    word-break: break-all;
                }
                .card-desc {
                    color: $secondary-color-90;
                    font-size: 0.9em;
                }
                .card-note {
                    font-size: 0.8em;
                    color: $secondary-color-50;
                    white-space: nowrap;
                    display: block;
                    overflow: hidden;
                    text-overflow: ellipsis;
                }
                .card-footnote {
                    font-size: 0.7em;
                    color: $secondary-color-90;
                    display: flex;
                    align-items: center;

                    .material-icons {
                        font-size: 1.4em;
                    }

                    * + * {
                        margin-left: 4px;
                    }
                }
            }

            & + * {
                margin-left: 26px;
            }
        }
    }

    .segment {
        width: fit-content;
        display: flex;
        flex-direction: column;
        gap: 16px;

        &__container {
            display: flex;
            flex-direction: column;
            gap: 16px;
            width: 100%;
        }
        &__title {
            font-size: 1.4em;
            color: $primary-color-60;
            width: 100%;
            padding: 12px 24px;
            font-weight: bold;
            text-align: center;
        }
        &__tabs {
            width: 100%;
            display: flex;
            flex-direction: row;
            gap: 24px;
            overflow: hidden;
            overflow-x: auto;
            position: relative;

            &.centered {
                justify-content: center;
            }
        }
        &__tab {
            width: fit-content;
            color: $secondary-color-60;
            white-space: nowrap;
            position: relative;
            cursor: pointer;
            padding-bottom: 8px;
            font-weight: bold;
            &.active {
                color: $primary-color-60;

                &::before {
                    content: "";
                    position: absolute;
                    left: 0;
                    bottom: 0px;
                    width: 100%;
                    height: 2px;
                    background: $primary-color-60;
                }
            }
        }
        &__content {
            width: 100%;
            display: none;

            &.active {
                display: flex;
                flex-wrap: wrap;
                gap: 24px;
            }
        }

        &__wrapper {
            width: 100%;
            background: $secondary-color-10;
            border-radius: 8px;
            border: 1px solid transparent;
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 8px;
            position: relative;
            cursor: pointer;
            &.active {
                background: transparent;
                border-color: $primary-color-60;
                .material-icons-outlined {
                    color: $primary-color-60;
                }
            }

            .label {
                &__info {
                    display: flex;
                    gap: 8px;
                    align-items: center;
                    justify-content: space-between;
                    flex-wrap: wrap;
                    &__wrapper {
                        display: flex;
                        align-items: center;
                        gap: 16px;
                    }

                    &__part {
                        display: flex;
                        flex-direction: column;

                        &.right {
                            align-items: flex-end;
                        }

                        .price {
                            color: $secondary-color-70;
                            font-weight: bold;
                        }
                        .spots {
                            color: $success-green;
                        }
                        .sold-out {
                            color: $primary-color-70;
                            font-weight: bold;
                            opacity: 0.7;
                        }
                        .book-btn {
                            background: $primary-color-60;
                            color: $white;
                            border-radius: 16px;
                            padding: 6px 24px;
                            cursor: pointer;
                            width: fit-content;
                            font-weight: bold;
                        }
                    }
                }
                &__date {
                    text-transform: uppercase;
                    font-size: 13px;
                    line-height: 20px;
                    color: $secondary-color-60;
                    text-align: left;
                }
                &__time {
                    color: $secondary-color-80;
                    font-weight: bold;
                    text-align: left;
                }
                &__price {
                    color: $secondary-color-80;
                    font-weight: bold;
                    text-align: left;
                    font-size: 13px;
                    line-height: 20px;
                }
                &__icon {
                    font-size: 1.3em;
                }
            }
        }
    }

    .participants {
        width: 100%;
        display: flex;
        flex-direction: column;
        gap: 24px;
        .participants-wrapper {
            overflow: hidden;
            display: flex;
            flex-direction: column;
            gap: 16px;
        }
        .participants-label {
            text-align: left;
            font-weight: bold;
            font-size: 15px !important;
            font-weight: normal !important;
        }
    }

    .rating-reviews {
		width: 100%;
		display: flex;
		flex-direction: column;
		gap: 8px;
		padding: 20px;
		.reviews-headline {
            font-weight: bold;
            color: $gold-dark;
            font-size: 24px;
            line-height: 38px;
            letter-spacing: 0px;
            width: 100%;
            text-align: left;
		}
        .reviews-summary {
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 24px;
            padding-bottom: 24px;
            border-bottom: 1px solid $secondary-color-20;
            .summary-rating {
                flex: 1;
                display: flex;
                flex-direction: column;
                gap: 16px;
                .summary-point {
                    display: flex;
                    justify-content: center;
                    line-height: 1;
                    .point-rate {
                        font-weight: bold;
                        font-size: 3em;
                    }
                    .point-max {
                        padding-top: 6px;
                        color: $secondary-color-50;
                        font-size: 2.5em;
                    }
                }
                .rating-stars {
                    width: 100%;
                    display: flex;
                    align-items: center;
                    justify-content: center;
                    .rating-star {
                        display: flex;
                        align-items: center;
                        justify-content: center;
                        width: 45px !important;
                        height: 45px !important;
                        gap: 0 !important;
                        .star-odd {
                            font-size: 1.8em !important;
                        }
                        .star-even {
                            font-size: 1.8em !important;
                        }
                    }
                }
                .review-button {
                    padding: 12px 32px;
                    cursor: pointer;
                    background: $yellow-main;
                    border-radius: 999px;
                    color: $secondary-color-70;
                    width: fit-content;
                    margin-inline: auto;
                    font-weight: bold;
                    &:hover {
                        opacity: 0.7;
                    }
                }
            }
            .summary-charts {
                flex: 1;
                display: flex;
                flex-direction: column;
                gap: 8px;
                .chart-item {
                    display: flex;
                    gap: 16px;
                    width: 100%;
                    align-items: center;
                    .chart-stars {
                        display: flex;
                        align-items: center;
                        .chart-star {
                            color: $secondary-color-20;
                            &.fill {
                                color: $yellow-main !important;
                            }
                        }
                    }
                    .chart-bar {
                        flex: 1;
                        display: flex;
                        align-items: center;
                        justify-content: space-between;
                        width: 100%;
                        gap: 12px;
                        .chart-bar-wrapper {
                            width: 85%;
                            height: 16px;
                            background: $secondary-color-20;
                            .chart-bar-fill {
                                height: 100%;
                                background: orange;
                            }
                        }
                        .chart-label {
                            text-align: right;
                        }
                    }
                }
            }
        }
        .reviews-list {
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 24px;
            padding-bottom: 24px;
            position: relative;

            .btn-filter {
                display: flex;
                align-items: center;
                gap: 4px;
                padding: 6px 12px;
                border-radius: 24px;
                border: 1px solid $secondary-color-20;
                width: fit-content;
                cursor: pointer;
                * {
                    white-space: nowrap;
                }
                .sort-by {
                    color: $secondary-color-50;
                }
            }
            .sort-list {
                position: absolute;
                left: 0;
                top: 32px;
                border: 1px solid $secondary-color-20;
                border-radius: 4px;
                display: flex;
                flex-direction: column;
                gap: 12px;
                background: $white;
                width: 120px;
                z-index: 1000;
                overflow: hidden;
                .sort-item {
                    background: $white;
                    width: 100%;
                    cursor: pointer;
                    padding: 16px;
                    & + .sort-item { padding-top: 0 !important;}
                    &:hover { opacity: 0.7;}
                }
            }
            .review-card {
                display: flex;
                flex-direction: column;
                gap: 10px;
                & + * {
                    padding-top: 16px;
                    border-top: 1px solid $secondary-color-20;
                }
                .reviewer {
                    display: flex;
                    align-items: center;
                    gap: 8px;
                    .reviewer-icon {
                        width: 35px;
                        height: 35px;
                        border-radius: 50%;
                        background: $secondary-color-20;
                        color: $secondary-color-50;
                        display: flex;
                        align-items: center;
                        justify-content: center;
                    }
                }
                .review-title-wrapper {
                    width: 100%;
                    display: flex;
                    gap: 16px;
                    align-items: center;
                    .review-title {
                        font-weight: bold;
                    }
                }
                .review-date {
                    font-size: 0.9em;
                    color: $secondary-color-60;
                }
                .review-attachments {
                    width: calc(100% + 48px);
                    display: flex;
                    align-items: flex-start;
                    gap: 24px;
                    overflow: hidden;
                    overflow-x: auto;
                    padding: 24px;
                    transform: translateX(-24px);
                    -webkit-transform: translateX(-24px);
                    img {
                        width: 200px;
                        aspect-ratio: 3/4;
                        object-fit: contain;
                        border: 1px solid $secondary-color-20;
                        border-radius: 8px;
                        cursor: pointer;
                        &:hover { opacity: 0.7;}
                    }
                }
            }
        }
	}

    .justify-between {
        justify-content: space-between;
    }
    .close-btn { 
        cursor: pointer;
        color: $primary-color-60;
    }
    .review-actions {
        width: 100%;
        display: flex;
        align-items: center;
        justify-content: flex-end;
        gap: 24px;
        padding-bottom: 32px;
        .review-action {
            padding: 8px 24px;
            cursor: pointer;
            background: $secondary-color-90;
            color: $white;
            border: 1px solid transparent;
            font-weight: bold;
            &.lite {
                border-color: $secondary-color-90;
                color: $secondary-color-90;
                background: transparent;
            }
        }
    }
    .review-form {
        width: 100%;
        display: flex;
        flex-direction: column;
        gap: 16px;
        .review-field {
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 8px;
                text-align: left;
            .label {
                font-weight: bold;
            }
            .sublabel {
                color: $secondary-color-70;
                font-weight: normal !important;
            }
            .input {
                width: 100%;
                text-align: left;
                &.images {
                    display: flex;
                    align-items: center;
                    gap: 24px;
                }
                input:not([type="file"]) {
                    width: 100%;
                    border-radius: 8px;
                    padding: 6px;
                    border: 1px solid $secondary-color-20;
                    outline: none;
                    color: $secondary-color-60;

                    &:is([readonly]) {
                        background: $secondary-color-10;
                        cursor: not-allowed;
                    }

                    &:not([readonly]):focus {
                        border-color: $secondary-color-40;
                        color: $secondary-color-90;
                    }
                }
                &.rating-stars {
                    gap: 4px;
                }
                .rating-star {
                    cursor: pointer;
                    font-size: 1.7em !important;
                    width: 40px;
                    &:hover {
                        opacity: 0.6;
                    }
                    .rating-star-half {
                        .star-odd {
                            font-size: 1.5em !important;
                        }
                        .star-even {
                            font-size: 1.5em !important;
                        }
                    }
                }
                textarea {
                    border-radius: 8px;
                    height: 75px;
                    border: 1px solid $secondary-color-20;
                    padding: 6px;
                    outline: none;
                    width: 100%;
                    &:focus {
                        border: 1px solid $secondary-color-40;
                    }
                }
                .input-file {
                    width: 120px;
                    aspect-ratio: 1/1;
                    position: relative;
                    background: $secondary-color-10;
                    border-radius: 8px;
                    border: 1px dashed $secondary-color-60;
                    display: flex;
                    align-items: center;
                    justify-content: center;
                    position: relative;
                    &:not(.static) {
                        cursor: pointer;
                    }
                    &:hover {
                        opacity: 0.7;
                    }
                    .file-icon {
                        color: $secondary-color-50;
                        font-size: 2.5em !important;
                    }
                    .file-remove {
                        position: absolute;
                        top: -10px;
                        right: -10px;
                        cursor: pointer;
                        width: 25px;
                        height: 25px;
                        border-radius: 50%;
                        background: $white;
                        display: flex;
                        align-items: center;
                        justify-content: center;
                        color: $primary-color-60;
                        font-size: 0.9em;
                        border: 1px solid $primary-color-60;
                    }
                    .loading-text {
                        color: $secondary-color-50;
                        font-size: 0.8em;
                    }
                    input:is([type="file"]) {
                        opacity: 0;
                        width: 100%;
                        height: 100%;
                        position: absolute;
                        top: 0;
                        bottom: 0;
                        left: 0;
                        right: 0;
                        cursor: pointer;
                    }
                }
            }
        }
    }
    .rating-stars {
        display: flex;
        align-items: center;
    }
    .rating-star {
        color: $secondary-color-20;
        overflow: hidden;
        position: relative;
        display: flex;
        width: 25px;
        font-size: 1.5em;
        .rating-star-half {
            display: block;
            width: 50%;
            height: 100%;
            overflow: hidden;
            &.selected {
                color: $yellow-main !important;
            }
            .star-odd {
                transform: translateX(0%);
                -webkit-transform: translateX(0%);
            }
            .star-even {
                transform: translateX(-50%);
                -webkit-transform: translateX(-50%);
            }
        }
        .rating-star-full {
            color: $yellow-main;
        }
    }
    .rating-legend {
        display: flex;
        gap: 4px;
        align-items: center;
        padding: 16px 0;
        .rating-star-full {
            color:  $primary-color-60;
        }
        .rating-points {
            padding-top: 2px;
            font-size: 1.2em;
            font-weight: bold;
            color: $primary-color-60;
        }
        .rating-total-reviewers {
            color: $secondary-color-80;
            text-decoration: underline;
            padding: 0 6px;
        }
    }
    .ratio-square {
        width: 100%;
        aspect-ratio: 1 / 1;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 0 !important;
        img {
            max-width: 100%;
            display: block;
            height: 100%;
            object-fit: contain;
        }
    }
    .booking-section {
        width: 100%;
        background: $white;
        display: flex;
        align-items: center;
        justify-content: space-between;
        transition: all 0.3s linear;
        -webkit-transition: max-height 0.5s linear;
        -webkit-box-shadow: 1px -3px 5px rgba(0, 0, 0, 0.1);
        -moz-box-shadow: 1px -3px 5px rgba(0, 0, 0, 0.1);
        -o-box-shadow: 1px -3px 5px rgba(0, 0, 0, 0.1);
        box-shadow: 1px -3px 5px rgba(0, 0, 0, 0.1);
        max-height: 0;
        overflow: hidden;
        &.active {
            max-height: 100% !important;
        }
        .booking-amount {
            font-size: 1.5em;
            font-weight: bold;
        }
        .booking-button {
            flex: 1;
            outline: none;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            border: none;
            border-radius: 24px;
            background: $primary-color-60;
            padding: 8px 22px;
            color: $white;
            font-weight: bold;
            text-align: center;
            cursor: pointer;
            height: 42px;
            font-size: 17px;
            line-height: 26px;
            white-space: nowrap;
            overflow: hidden;
            .divider {
                width: 7px;
                height: 7px;
                border-radius: 50%;
                background: $white;
            }
            &.lite {
                border: 1px solid $primary-color-60;
                color: $primary-color-60;
                background: $white;
                pointer-events: none;
            }
        }
    }

    @media(min-width: 672px){
        .event-categories-wrapper {
            padding-inline: 60px !important;
        }
        .schedule__list {
            padding-inline: 60px !important;
            &__grid {
                grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr;
                &:is(.grid-header){
                    font-weight: bold;
                    display: grid !important;
                    padding-inline: 12px;
                }
                &:not(.grid-header){
                    padding-inline: 12px;
                    padding-block: 12px;
                }
                .sess-actions {
                    &:is(.desktop){
                        display: block !important;
                    }
                    &:is(.mobile){
                        .participants-actions {
                            display: none !important;
                        }
                    }
                }
                .text-mobile {
                    display: none;
                }
                .date-range {
                    display: flex;
                    width: 100%;
                    align-items: center;
                    gap: 20px;
                    * {
                        width: 90px;
                    }
                    .date-separator {
                        display: none;
                    }
                }
                .available-text {
                    font-size: 1em;
                    padding: 0;
                    border-radius: 0;
                    background: transparent;
                }
            }
        }
        .activity {
            padding-inline: 60px !important;
        }
        .activity-content {
            flex-direction: row !important;
            .map-content {
                &:is(.full-map){
                    aspect-ratio: 5/1.5 !important;
                }
            }
        }
        .custom__block {
            width: 100%;
            display: grid;
            row-gap: 20px;
            column-gap: 48px;
            &:is(.inline){
                grid-template-columns: 1fr 1fr 1fr 1fr;
            }
            &:not(.inline){
                grid-template-columns: 1fr 1fr;
            }
            &:is(.cols){
                display: flex !important;
                flex-direction: column !important;
            }
            &__item {
                &:is(.start){
                    gap: 20px;
                    display: inline-flex !important;
                    align-items: flex-start !important;
                    &:not(.column){
                        flex-direction: row !important;
                    }
                }
            }
            &__image {
                max-width: 400px;
                margin-left: auto;
                margin-top: 24px;
            }
        }
        .activity-wrapper {
            &:is(.masonry) {
                display: grid;
                gap: 40px;
                grid-template-columns: 1fr 1fr;
                .custom__block {
                    display: flex !important;
                    flex-direction: column !important;
                }
            }
        }
        .event-layout {
            flex-direction: row !important;
            justify-content: space-between;
            padding-inline: 60px !important;
            .event-layout-image {
                flex: 3;
                max-width: 60%;
            }
            .event-layout-content {
                flex: 2;
                max-width: 40%;
                padding: 20px;
                border-radius: 24px;
                border: 1px solid $gold-dark;
            }
        }
        .container {
            .event-img {
                &.custom-carousel {
                    border: 1px solid #ececec;
                }
            }
        }
        .cards {
            padding-left: 0px !important;
        }
        .event-label-more {
            padding-top: 20px;
        }
        .event-content-block {
            max-width: calc(100% - 40px);
        }
        .participants {
            padding-inline: 0 !important;
            gap: 40px;
            display: flex;
            flex-direction: column;
            .booking-section {
                padding-inline: 0;
                background: transparent !important;
                position: unset !important;
                -webkit-box-shadow: none !important;
                -moz-box-shadow: none !important;
                -o-box-shadow: none !important;
                box-shadow: none !important;
            }
        }
        .rating-reviews {
            padding-inline: 60px !important;
            .reviews-summary {
                flex-direction: row !important;
                align-items: flex-end;
                .summary-rating {
                    .summary-point,
                    .rating-stars {
                        justify-content: flex-start;
                    }
                    .review-button {
                        margin-inline: 0;
                    }
                }
            }
		}
    }
    @media(max-width: 672px){
        .segment {
            &__wrapper {
                .label {
                    &__info {
                        &__part {
                            .book-btn {
                                padding: 5px 15px;
                                font-size: 0.9em;
                            }
                        }
                    }
                }
            }
        }
        .book-session {
            &:is(.disabled){
                display: none;
            }
            &:not(.disabled){
                border: 1px solid $white;
                box-shadow: 0 2px 8px $white;
                position: fixed;
                left: 20px;
                right: 20px;
                max-width: calc(100% - 40px);
                bottom: 20px;
                z-index: 10;
            }
        }
    }
    @media(min-width: 672px) and (max-width: 1024px){
        .activity-content {
            flex-direction: column !important;
        }
        .custom__block {
            &:is(.inline){
                grid-template-columns: 1fr 1fr !important;
            }
            &__item {
                &:is(.start){
                    display: flex !important;
                    flex-direction: column !important;
                }
                &__content {
                    &:is(.start){
                        max-width: 100% !important;
                    }
                }
            }
        }
        .schedule__list {
            &__grid {
                grid-template-columns: 1fr !important;
                gap: 8px !important;
                padding-inline: 20px !important;
                &:is(.grid-header){
                    display: none !important;
                }
                .sess-actions {
                    &:is(.desktop){
                        display: none !important;
                    }
                    &:is(.mobile){
                        display: flex !important;
                        .participants-actions {
                            display: flex !important;
                        }
                    }
                }
                .text-mobile {
                    display: inline-block !important;
                }
                .date-range {
                    width: fit-content !important;
                    gap: 0px !important;
                    * {
                        width: fit-content !important;
                    }
                    .date-separator {
                        width: fit-content !important;
                        display: block;
                        padding-inline: 4px;
                    }
                }
                .available-text {
                    font-size: 0.85em !important;
                    padding: 4px 16px !important;
                    border-radius: 999px !important;
                    background: $yellow-main !important;
                }
            }
        }
        .event-layout {
            flex-direction: column !important;
            .event-layout-image {
                max-width: 100% !important;
            }
            .event-layout-content {
                max-width: 100% !important;
            }
        }
        .book-session {
            &:is(.disabled){
                display: none;
            }
            &:not(.disabled){
                position: fixed;
                left: 120px;
                right: 20px;
                max-width: 350px;
                bottom: 20px;
                z-index: 100;
                margin-inline: auto;
                border: 1px solid $white;
                box-shadow: 0 2px 8px $white;
            }
        }
    }
</style>