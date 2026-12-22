
<template>
	<carousel 
		ref="carousel" 
		:transition="1000" 
		:wrap-around="true" 
		:autoplay="0"
		v-model="currentSlide">
		<slide v-for="content in contents" :key="content.index">
			<img :class="['carousel-img', className]" :alt="content.id" :src="content.image"/>
		</slide>
		<template #addons v-if="contentLength > 1">
			<!-- <navigation>
				<template #next><span class="carousel__icon material-icons-outlined md-32">chevron_right</span></template>
				<template #prev><span class="carousel__icon material-icons-outlined md-32">chevron_left</span></template>
			</navigation> -->
			<!-- <div class="pagination__custom">
				<pagination />
			</div> -->
			<div class="thumbnail-img-pagination">
				<button
					v-for="(content, index) in contents"
					:key="index"
					class="thumbnail-item"
					:class="{ active: currentSlide === index }"
					@click="goToSlide(index)">
					<img
						:src="content.image"
						:alt="`Thumbnail ${index}`"
					/>
				</button>
			</div>
		</template>
	</carousel>
</template>

<script>
import utility from "@/presentation/mixins/utility.js";
import { isEmpty } from "lodash";
import { reactive, ref } from "vue";
import { Carousel, Slide } from 'vue3-carousel';
import 'vue3-carousel/dist/carousel.css';

export default {
	name: "EventDetailsCarousel",
	mixins: [utility],
	components: {
		Carousel,
		Slide,
		// Pagination,
		// Navigation,
	},
    props: {
		banners: {
			type: Array,
			default: () => []
		},
		className: {
			type: String,
			default: ""
        },
        square: {
			type: Boolean,
			default: false
		},
	},
	data() {
		return {
			contents: null,
			currentContent: null,
			currentSlide: 0,
			isDesktop: true,
			slidesPerView: 1,
			autoPlayTimer: 2000,
			isDestroyed: false,
		};
	},
	computed: {
		contentLength(){
			let num = this.contents.length;
			let perView = this.slidesPerView;
			let len = Math.ceil(num/perView);
			if(num % perView > 0) len += 1;
			return len;
		}
	},
	watch: {
		autoPlayTimer(val) {
			if (this.isDestroyed) return;
			if (!this.$refs.carousel) return;
			this.$refs.carousel.data.config.autoplay = val;
			this.$refs.carousel.restartCarousel();
		}
	},
	methods: {
		goToSlide(index) {
      this.currentSlide = index;
      if (this.$refs.carousel) {
        this.$refs.carousel.slideTo(index);
      }
    },
		resizeBannerHandler(){
      this.isDesktop = window.innerWidth >= 672;
			this.slidesPerView = 1;
    },
	},
	async created() {
		try {
			this.contents = ref(this.banners);
			this.currentContent = reactive({});
			if (!isEmpty(this.contents)) this.currentContent.value = this.contents[0];
			if (this.contentLength <= 1) this.autoPlayTimer = 0;
			if (this.manualSlide == true) this.autoPlayTimer = 0;
			window.addEventListener("resize",  this.resizeBannerHandler);
      setTimeout(() => {
				this.resizeBannerHandler();
      }, 500);
		} catch (error) {
			console.log(error);
		}
	},
	beforeUnmount() {
		this.isDestroyed = true;
	}
};
</script>

<style scoped lang="scss">
	.pagination {
		&__custom {
			display: flex;
			align-items: center;
			justify-content: center;
			gap: 8px;
			margin: 0px auto;
            position: absolute;
            left: 0;
            right: 0;
            bottom: 0;
            padding: 10px 0;
		}
		&__main {
			display: flex;
			align-items: center;
			z-index: 2;

			.carousel__pagination {
				margin: 0;
				width: 100%;
			}
		}
		&__icon {
			color: $white;
			cursor: pointer;
			z-index: 2;

			&.active {
				opacity: 0.6;
				cursor: auto;
			}
		}
	}
	.swiper {
		height: 200px !important;
		&.custom-swiper {
			height: auto !important;
		}
	}
	@keyframes fadein {
		0% {
			opacity: 0;
		}

		100% {
			opacity: 1;
		}
	}

	.landing-swipper-con {
		z-index: 1;
	}

	.carousel-img {
		width: 100%;
		object-fit: contain;
		object-position: top;
		aspect-ratio: 4/3;
	}

	.progress-con {
		padding: 16px 0;
	}

	.swiper {
		height: 100%;
	}
	@media (min-width: 672px) {
		.progress-con {
			padding: 16px 7% !important;
		}
	}
	@media (max-width: 672px) {
		.swiper {
			&.custom-swiper {
				height: 400px !important;

				img {
					height: 100%;
					width: auto;
					margin: auto;
				}
			}
		}
	}
</style>
