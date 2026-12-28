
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
			<!-- <div class="pagination__custom">
				<pagination />
			</div> -->
			<div class="thumbnail-img-pagination" ref="thumbnailPagination">
				<navigation>
					<template #next><span class="carousel__icon material-icons-outlined md-24">chevron_right</span></template>
					<template #prev><span class="carousel__icon material-icons-outlined md-24">chevron_left</span></template>
				</navigation>
				<button v-for="(content, index) in contents" :key="index" class="thumbnail-item"
					:class="{ active: currentSlide === index }" @click="goToSlide(index)">
					<img :src="content.image" :alt="`Thumbnail ${index}`" />
				</button>
			</div>
		</template>
	</carousel>
</template>

<script>
import utility from "@/presentation/mixins/utility.js";
import { isEmpty } from "lodash";
import { reactive, ref } from "vue";
import { Carousel, Slide, Navigation } from 'vue3-carousel';
import 'vue3-carousel/dist/carousel.css';

export default {
	name: "EventDetailsCarousel",
	mixins: [utility],
	components: {
		Carousel,
		Slide,
		// Pagination,
		Navigation,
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
		},
		currentSlide() {
			this.$nextTick(() => {
				requestAnimationFrame(() => {
					this.scrollActiveThumbnailIntoView();
				});
			});
		}
	},
	methods: {
		goToSlide(index) {
      this.currentSlide = index;
      if (this.$refs.carousel) {
        this.$refs.carousel.slideTo(index);
      }
    },
		preventNavFocusScroll(event) {
			event.preventDefault();
		},
		bindNavButtons() {
			const container = this.$refs.thumbnailPagination;
			if (!container) return;
			container.querySelectorAll(".carousel__prev, .carousel__next").forEach((btn) => {
				btn.addEventListener("mousedown", this.preventNavFocusScroll);
			});
		},
		unbindNavButtons() {
			const container = this.$refs.thumbnailPagination;
			if (!container) return;
			container.querySelectorAll(".carousel__prev, .carousel__next").forEach((btn) => {
				btn.removeEventListener("mousedown", this.preventNavFocusScroll);
			});
		},
		scrollActiveThumbnailIntoView() {
			const container = this.$refs.thumbnailPagination;
			if (!container) return;
			const thumbs = container.querySelectorAll(".thumbnail-item");
			const activeThumb = thumbs[this.currentSlide];
			if (!activeThumb) return;

			const prevBtn = container.querySelector(".carousel__prev");
			const nextBtn = container.querySelector(".carousel__next");
			const inset = 40;
			const leftInset = (prevBtn?.offsetWidth || 0) + inset;
			const rightInset = (nextBtn?.offsetWidth || 0) + inset;
			const containerRect = container.getBoundingClientRect();
			const thumbRect = activeThumb.getBoundingClientRect();
			const visibleLeft = containerRect.left + leftInset;
			const visibleRight = containerRect.right - rightInset;

			if (thumbRect.left < visibleLeft) {
				container.scrollBy({
					left: thumbRect.left - visibleLeft,
					behavior: "smooth",
				});
			} else if (thumbRect.right > visibleRight) {
				container.scrollBy({
					left: thumbRect.right - visibleRight,
					behavior: "smooth",
				});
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
	mounted() {
		this.$nextTick(() => {
			this.bindNavButtons();
			this.scrollActiveThumbnailIntoView();
		});
	},
	beforeUnmount() {
		this.isDestroyed = true;
		this.unbindNavButtons();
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
		max-height: 520px;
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
		.carousel-img {
			min-height: 500px;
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

	.thumbnail-img-pagination {
		:deep(.carousel__prev),
		:deep(.carousel__next) {
			position: sticky !important;
			top: auto !important;
			transform: none !important;
			z-index: 2;
			flex-shrink: 0;
			margin: 0;
			background: transparent;
		}

		:deep(.carousel__prev) {
			left: 8px !important;
			right: auto !important;
			order: -1;
		}

		:deep(.carousel__next) {
			left: auto !important;
			right: 8px !important;
			order: 1;
			margin-left: auto;
		}
		:deep(.carousel-icon){
			background: $yellow-main;
			min-width: 30px;
			max-width: 30px;
			min-height: 30px;
			max-height: 30px;
		}

		.thumbnail-item {
			order: 0;
		}
	}
</style>
