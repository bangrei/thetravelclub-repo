<template>
  <div class="steps-content">
    <div class="steps-con">
      <div :class="['step-item', {'active': step.num == currentStep || isPreview}]" 
        v-for="(step, index) in steps" :key="step.num"
        @click="clickStep(step.num)"
        >
        <div class="step-selector" v-if="index == 0 && !isPreview">
          <i class="material-icons">radio_button_checked</i>
          <span class="selector-label">{{ step.numDispay }}</span>
        </div>
        <div class="step-selector" v-if="index > 0">
          <span v-if="index > 0" class="step-line"></span>
          <i class="material-icons" v-if="!isPreview">{{ stepIcon(step) }}</i>
          <span class="selector-label" v-if="!isPreview">{{ step.numDispay }}</span>
        </div>
        <div class="step-info">
          <span class="step-title">{{ step.title }}</span>
          <span class="step-desc">{{ stepInfo(step) }}</span>
        </div>
        <i class="material-icons" v-if="isPreview" @click="preview(step)">keyboard_arrow_down</i>
      </div>
      <button v-if="!isPreview" class="scroll-nav" type="button" @click="scrollRight">
        <i class="material-icons">chevron_right</i>
      </button>
    </div>

    <base-modal :show="showModal" :smallSize="true">
      <template v-slot:header v-if="previewStep == 3">
        <div class="modal-header">
          <span>
            <i class="material-icons-outlined">{{ previewIcon }}</i> 
            {{ previewHeader }}
          </span>
          <span class="material-icons-outlined close-btn" @click="closePreview()">close</span>
        </div>
      </template>
      <template v-slot:body>
        <div class="ev-card plain" v-if="[1,2,4].includes(previewStep)">
          <div class="ev-header-wrapper">
            <div class="ev-header">
              <i class="material-icons-outlined">{{ previewIcon }}</i>
              <span class="ev-header-title">
                {{ previewHeader }}
                <i class="material-icons-outlined close-btn" @click="closePreview()">close</i>
              </span>
            </div>
          </div>
          <div class="ev-body" v-if="previewStep == 1">
            <div class="ev-about">
              <img :src="eventBanner" v-if="eventBanner" :alt="eventDetails.name"/>
              <span>{{ eventDetails.name }}</span>
            </div>
            <span class="ev-title">{{ eventDateDisplay(selectedSession) }}</span>
            <span class="ev-subtitle">{{ eventTimes(selectedSession) }}</span>
            <span class="ev-subtitle">{{ eventDurations(selectedSession) }}</span>
            <br>
            <p class="ev-title">Location</p>
            <span class="ev-subtitle">{{ eventLocation }}</span>
            <span class="price-display">{{ priceDisplay }}</span>
          </div>
          <div class="ev-body" v-if="previewStep == 2">
            <div class="select-con" data-label="Total Adults*">
              <select>
                <option :value="pax">{{ pax }}</option>
              </select>
            </div>
            <br>
            <span>Are you participating?</span>
            <div class="radio-con active">
              <i class="material-icons-outlined radio-icon">
                radio_button_checked
              </i>
              <span v-if="isParticipating"><b>Yes</b>, I am participating.</span>
              <span v-else><b>No</b>, I'm not participating, but I'm the primary contact for this registration.</span>
            </div>
          </div>
          <div class="ev-body" v-if="previewStep == 4">
            <div :class="['input-con']" data-label="Name*">
              <input type="text" :value="emergencyContactName" readonly>
            </div>
            <div :class="['input-con']" data-label="Phone*">
              <input type="text" :value="emergencyContactPhone" readonly>
            </div>
            <div :class="['input-con']" data-label="Relation to Emergency Contact*">
              <input type="text" :value="emergencyContactRelation" readonly>
            </div>
          </div>
        </div>
        <div class="ev-cards" v-if="previewStep == 3">
          <div :class="['ev-card', {'folded': p.collapsed == true}]" 
            v-for="(p, i) in participants"
            :key="p.key">
            <div class="ev-header-wrapper">
              <div class="ev-header">
                <i class="material-icons-outlined">person</i>
                <span class="ev-header-title">
                  Participant {{ i + 1 }} 
                  <i class="material-icons" @click="toggleCollapse(i)">
                    {{ p.collapsed == true ? 'keyboard_arrow_up' : 'keyboard_arrow_down' }}
                  </i>
                </span>
              </div>
            </div>
            <div class="ev-body">
              <div :class="['input-con']" data-label="First Name*" data-sublabel="Required">
                <input type="text" :value="participants[i].participantFirstName" readonly>
              </div>
              <div :class="['input-con']" data-label="Last Name*" data-sublabel="Required">
                <input type="text" :value="participants[i].participantLastName" readonly>
              </div>
              <div :class="['input-con']" data-label="Email Address*" data-sublabel="Required">
                <input type="email" :value="participants[i].participantEmail" readonly>
              </div>
              <div :class="['input-con']" data-label="Phone Number*" data-sublabel="Required">
                <input type="text" :value="participants[i].participantPhone" readonly>
              </div>
              <div class="inputs" 
                v-for="(ai, ix) in p.additionalInfo"
                :key="ai.id">
                <div 
                  class="participant__form-input"
                  v-if="ai.fieldType == 'OPTION' && ai.optionType == 'RADIO'"
                >
                  <div class="participant__label">
                    <span>{{ ai.name }}</span>
                    <span v-if="ai.type == 'MANDATORY'" class="required">*</span>
                  </div>
                  <div class="radio-list left-radio">
                    <div
                      class="radio"
                      v-for="info in ai.fieldValues"
                      :key="info.id"
                    >
                      <input
                        :name="'participant' + i + '_' + ai.id + '_radio'"
                        type="radio"
                        :checked="info.checked == true" readonly disabled
                      />
                      <div class="radio-label" :class="{ inline: info.cost > 0 }">
                        <span>{{ info.value }}</span>
                        <span
                          class="checkbox-cost"
                          :class="{ 'active': info.checked }"
                          v-if="info.cost > 0"
                          >+{{ currency(info.cost) }}</span
                        >
                      </div>
                    </div>
                  </div>
                </div>
                <div 
                  class="participant__form-input"
                  v-else-if="ai.fieldType == 'OPTION' && ai.optionType == 'CHECKBOX'"
                >
                  <div
                    class="checkbox centered"
                    v-for="info in ai.fieldValues"
                    :key="info.id"
                  >
                    <input
                      type="checkbox"
                      :name="'participant' + i + '_' + ai.id + '_checkbox'"
                      :checked="info.checked == true" readonly disabled
                    />
                    <div
                      class="checkbox-label"
                      :class="{ inline: info.cost > 0 }"
                    >
                      <span>{{ info.value }}</span>
                      <span
                        class="checkbox-cost"
                        :class="{ 'active': info.checked }"
                        v-if="info.cost > 0"
                        >+{{ currency(info.cost) }}</span
                      >
                    </div>
                  </div>
                </div>
                <div v-else-if="ai.fieldType == 'TEXT'"
                  :class="['input-con']" 
                  :data-label="ai.name + (ai.type == 'MANDATORY' ? '*' : '')" 
                  :data-sublabel="ai.type == 'MANDATORY' ? 'Required' : ''"
                >
                  <input type="text" :value="participants[i].additionalInfo[ix].value" readonly>
                </div>
                <div v-else-if="ai.fieldType == 'NUMERIC'"
                  :class="['input-con']" 
                  :data-label="ai.name + (ai.type == 'MANDATORY' ? '*' : '')" 
                  :data-sublabel="ai.type == 'MANDATORY' ? 'Required' : ''"
                >
                  <input type="text" @keypress="isNumber($event)"
                    :value="participants[i].additionalInfo[ix].value" readonly>
                </div>
              </div>
            </div>
          </div>
        </div>
      </template>
    </base-modal>
  </div>
</template>
<script>
import utility from "@/presentation/mixins/utility.js";
import moment from "moment-timezone";
import { isEmpty } from "lodash";
export default {
  name: "EventSteps",
  mixins: [utility],
  props: {
    emergencyContactName: {
      type: String,
      default: "",
    },
    emergencyContactPhone: {
      type: String,
      default: "",
    },
    emergencyContactRelation: {
      type: String,
      default: "",
    },
    participants: {
      type: Array,
      default: () => []
    },
    eventDetails: {
      type: Object,
      default: () => {}
    },
    selectedSession: {
      type: Object,
      default: () => {}
    },
    currentStep: {
      type: Number,
      default: 1,
    },
    pax: {
      type: Number,
      default: 1
    },
    priceDisplay: {
      type: String,
      default: ""
    },
    isParticipating: {
      type: Boolean,
      default: false,
    },
    isRequiredEmergencyContact: {
      type: Boolean,
      default: false,
    },
    isPreview: {
      type: Boolean,
      default: false,
    },
    isStep2Valid: {
      type: Boolean,
      default: false,
    },
    isStep3Valid: {
      type: Boolean,
      default: false,
    },
    isStep4Valid: {
      type: Boolean,
      default: false,
    },
  },
  data() {
    return {
      steps: [],
      stepNum: 1,
      previewStep: 0,
      showModal: false,
    }
  },
  computed: {
    previewIcon() {
      if (this.previewStep == 1) return "local_activity";
      if (this.previewStep == 2) return "groups";
      if (this.previewStep == 3) return "person";
      return "";
    },
    previewHeader() {
      let step = this.steps.find((s) => s.num == this.previewStep);
      return step?.title;
    },
    eventBanner() {
      if (isEmpty(this.eventDetails)) return "";
      if (isEmpty(this.eventDetails.banners)) return "";
      return `${this.$store.getters.cloudinaryURL}${this.eventDetails.banners[0].id}?width=300`;
    },
    eventLocation() {
      if (isEmpty(this.selectedSession)) return "";
      if (isEmpty(this.selectedSession.location)) return "";
      return this.selectedSession.location.string;
    },
  },
  methods: {
    toggleCollapse(i) {
      this.$emit('toggle-collapse', i);
    },
    eventTimes(d) {
      let minute1 = moment.tz(d.startDate,'Asia/Singapore').format("mm");
      let minute2 = moment.tz(d.endDate,'Asia/Singapore').format("mm");
      let format1 = minute1 == "00" ? "h A" : "h.mm A";
      let format2 = minute2 == "00" ? "h A" : "h.mm A";
      return (
        moment.tz(d.startDate, "Asia/Singapore").format(format1) +
        " - " +
        moment.tz(d.endDate, "Asia/Singapore").format(format2)
      );
    },
    eventDateDisplay(d) {
      return moment.tz(d.startDate, "Asia/Singapore").format("dddd, MMM DD, YYYY");
    },
    eventDurations(d) {
      let durations = [];
      let milliseconds = Math.abs(parseInt(d.endDate) - parseInt(d.startDate));
      let sec = milliseconds / 1000;
      let mm = Math.floor(sec / 60);
      let hh = Math.floor(mm / 60);
      let day = Math.floor(hh / 24);
      if (day >= 1) {
        hh = hh % 24;
        durations.push(`${day}d`);
      }
      if (hh >= 1) {
        mm = mm % 60;
        durations.push(`${hh}h`);
      }
      if (mm >= 1) durations.push(`${mm}min`);
      return durations.join(" ");
    },
    preview(step) {
      this.previewStep = step.num;
      this.showModal = true;
    },
    closePreview() {
      this.showModal = false;
    },
    scrollRight() {
			let target = document.querySelector('.steps-con');
			target.scrollLeft += 100;
		},
    nextStep() {
      this.scrollRight();
      this.$emit('next-step');
    },
    clickStep(num) {
      this.$emit('set-step', num);
    },
    stepInfo(step) {
      let num = step.num;
      switch (num) {
        case 1: return this.priceDisplay;
        case 2: return this.isStep2Valid ? `${this.pax} participants` : "* Required";
        case 3: return this.isStep3Valid ? 'Details are completed' : '* Required'
        case 4: return this.isStep4Valid ? 'Completed' : "* Required";
      }
      return "* Required";
    },
    stepIcon(step) {
      let num = step.num;
      let icon = "radio_button_checked";
      switch (num) {
        case 2:
          if (this.isStep2Valid) icon = "task_alt";
          break;
        case 3:
          if (this.isStep3Valid) icon = "task_alt";
          break;
        case 4:
          if (this.isStep4Valid) icon = "task_alt";
          break;
      }
      return icon;
    }
  },
  created() {
    this.stepNum = this.currentStep;
    this.steps = [
      {
        num: 1,
        numDispay: "01",
        title: "Registration Summary",
      },
      {
        num: 2,
        numDispay: "02",
        title: "Who's Going?",
      },
      {
        num: 3,
        numDispay: "03",
        title: "About Participants",
      },
    ];
    if (this.isRequiredEmergencyContact) {
      this.steps.push({
        num: 4,
        numDispay: "04",
        title: "Emergency Contact",
      });
    }
  }
};
</script>
<style scoped lang="scss">
.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.ev-cards {
  padding: 24px;
  height: 100%;
  max-height: 500px;
  overflow: hidden;
  overflow-y: auto;
}
.close-btn {
  cursor: pointer;
}
.scroll-nav {
  position: sticky;
  right: 12px;
  height: 35px;
  width: 35px;
  margin-block: auto;
  border-radius: 50%;
  background: $white;
  border: none;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.33);
  -webkit-box-shadow: 0 2px 8px rgba(0, 0, 0, 0.33);
  outline: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  .material-icons,
  .material-icons-outlined {
    color: $yellow-main;
  }
}
.steps-content {
  display: flex;
  flex-direction: column;
}
.steps-con {
  width: 100%;
  display: flex;
  gap: 10px;
  overflow: hidden;
  overflow-x: auto;
  position: relative;
  .step-item {
    padding-bottom: 16px;
    display: flex;
    gap: 16px;
    align-items: center;
    cursor: pointer;
    opacity: 0.2;
    &:hover {
      opacity: 0.4;
    }
    &.active {
      opacity: 1 !important;
    }
  }
  .step-line {
    width: 20px;
    height: 4px;
    background: $yellow-main;
  }
  .step-selector {
    display: flex;
    align-items: center;
    gap: 4px;
    .material-icons,
    .material-icons-outlined {
      color: $yellow-main;
    }
    .selector-label {
      margin-top: 6px;
      font-size: 24px;
      line-height: 38px;
      font-weight: bold;
      white-space: nowrap;
    }
  }
  .step-info {
    display: flex;
    flex-direction: column;
    white-space: nowrap;
    align-items: flex-start;
  }
  .step-title {
    font-weight: bold;
    font-size: 15px;
    line-height: 22px;
    white-space: nowrap;
  }
  .step-desc {
    color: $secondary-color-60;
    font-size: 0.8em;
    white-space: nowrap;
  }
}
</style>