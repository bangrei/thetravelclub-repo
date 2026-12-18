<template>
  <div class="person-form">
    <div class="session-info" v-if="showForm">
      <span class="event-title">{{ eventDetails?.name }} {{ session?.name }}</span>
      <span class="session-price">{{ session?.price > 0 ? currency(session?.price) : 'FREE' }}</span>
      <div v-if="session?.description" class="retain-text" v-html="session?.description"></div>
    </div>
    <div class="participant-form" v-if="showForm">
      <span class="session-title">Participant Information</span>
      <div :class="['input-con']" data-label="First Name*" data-sublabel="Required">
        <input type="text" v-model="participantFirstName" @input="updatePerson('participantFirstName')">
      </div>
      <div :class="['input-con']" data-label="Last Name*" data-sublabel="Required">
        <input type="text" v-model="participantLastName" @input="updatePerson('participantLastName')">
      </div>
      <div :class="['input-con']" data-label="Email Address*" data-sublabel="Required">
        <input type="email" v-model="participantEmail" @input="updatePerson('participantEmail')">
      </div>
      <div :class="['input-con']" data-label="Phone Number*" data-sublabel="Required">
        <input type="text" v-model="participantPhone" @input="updatePerson('participantPhone')">
      </div>
      <span class="session-title" v-if="person.additionalInfo?.length">Customize</span>
      <div class="inputs" 
        v-for="(ai, ix) in person.additionalInfo"
        :key="participantKey + '_' + ai.id">
        <div 
          class="participant__form-input"
          v-if="ai.fieldType == 'OPTION' && ai.optionType == 'RADIO'">
          <div class="participant__label">
            <div class="retain-text" v-html="ai.name"></div>
            <div v-if="ai.type == 'MANDATORY'" class="required">*</div>
          </div>
          <div class="radio-list left-radio">
            <div
              class="radio"
              v-for="(info, n) in ai.fieldValues"
              :key="participantKey + '_' + info.id">
              <input
                :name="'participant_' + participantKey + '_' + ai.id + '_radio'"
                type="radio"
                :checked="info.checked == true"
                @change="radioAdditionalInfo($event, index, ix, n)"
              />
              <div class="radio-label" :class="{'inline': info.cost > 0 }">
                <span class="retain-text" v-html="info.value"></span>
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
          v-else-if="ai.fieldType == 'OPTION' && ai.optionType == 'CHECKBOX'">
          <span class="retain-text" v-html="ai.name"></span>
          <div
            :class="['checkbox centered', {'unselectable': info.disabled }]"
            v-for="(info, n) in ai.fieldValues"
            :key="participantKey + '_' + info.id">
            <input
              type="checkbox"
              :name="'participant_' + participantKey + '_' + ai.id + '_checkbox'"
              :checked="info.checked == true"
              :disabled="info.disabled"
              @change="checkListAdditionalInfo($event, index, ix, n)"
            />
            <div
              class="checkbox-label"
              :class="{ inline: info.cost > 0 }">
              <span class="retain-text" v-html="info.value"></span>
              <span
                class="checkbox-cost"
                :class="{ 'active': info.checked }"
                v-if="info.cost > 0"
              >+{{ currency(info.cost) }}</span>
            </div>
          </div>
        </div>
        <div v-else-if="ai.fieldType == 'TEXT'"
          :class="['input-con', 'has-html']">
          <div class="input-label retain-text" v-html="ai.name + (ai.type == 'MANDATORY' ? '*' : '')"></div>
          <div class="input-sublabel" v-html="ai.type == 'MANDATORY' ? 'Required' : ''"></div>
          <input type="text" v-model="person.additionalInfo[ix].value">
        </div>
        <div v-else-if="ai.fieldType == 'NUMERIC'"
          :class="['input-con', 'has-html']">
          <div class="input-label retain-text" v-html="ai.name + (ai.type == 'MANDATORY' ? '*' : '')"></div>
          <div class="input-sublabel" v-html="ai.type == 'MANDATORY' ? 'Required' : ''"></div>
          <input type="text" @keypress="isNumber($event)" v-model="person.additionalInfo[ix].value">
        </div>
      </div>
      <span class="session-title" v-if="eventDetails.isRequiredEmergencyContact">In case of Emergency</span>
      <div class="inputs" v-if="eventDetails.isRequiredEmergencyContact">
        <div :class="['input-con']" data-label="Emergency Contact Name*" data-sublabel="Required">
          <input type="text" v-model="emergencyContactName" @input="updatePerson('emergencyContactName')">
        </div>
        <div :class="['input-con']" data-label="Emergency Contact Number*" data-sublabel="Required">
          <input type="text" v-model="emergencyContactPhone" @input="updatePerson('emergencyContactPhone')">
        </div>
        <div :class="['input-con']" data-label="Relation to Emergency Contact*" data-sublabel="Required">
          <input type="text" v-model="emergencyContactRelation" @input="updatePerson('emergencyContactRelation')">
        </div>
      </div>
    </div>
  </div>
</template>
<script>
import utility from "@/presentation/mixins/utility.js";
import { isEmpty } from "lodash";
export default {
  name: "EventParticipant",
  mixins: [utility],
  props: {
    customer: {
      type: Object,
      default: () => {}
    },
    participant: {
      type: Object,
      default: () => {}
    },
    eventDetails: {
      type: Object,
      default: () => {}
    },
    session: {
      type: Object,
      default: () => {}
    },
    index: {
      type: Number,
      default: 0
    },
    participantKey: {
      type: String,
      default: ''
    }
  },
  emits: ['update:participant'],
  data(){
    return {
      person: {},
      participantFirstName: "",
      participantLastName: "",
      participantEmail: "",
      participantPhone: "",
      emergencyContactName: "",
      emergencyContactPhone: "",
      emergencyContactRelation: "",
    }
  },
  computed: {
    showForm(){
      return !isEmpty(this.person);
    }
  },
  watch: {
    person: {
      handler(val) {
        let self = this;
        this.debounceAction(() => {
          self.$emit('update:participant', val)
        }, 500);
      },
      deep: true
    },
    participant: {
      handler(val) {
        this.person = Object.assign({}, val);
        this.participantFirstName = this.person?.participantFirstName;
        this.participantLastName = this.person?.participantLastName;
        this.participantEmail = this.person?.participantEmail;
        this.participantPhone = this.person?.participantPhone;
        this.emergencyContactName = this.person?.emergencyContactName;
        this.emergencyContactPhone = this.person?.emergencyContactPhone;
        this.emergencyContactRelation = this.person?.emergencyContactRelation;
      },
      deep: true
    }
  },
  methods: {
    updatePerson(field){
      let self = this;
      this.person[field] = this[field];
      const commit = this.debounceAction(() => {
        self.$emit('update:participant', self.person)
      }, 100);
      commit();
    },
    debounceAction(fn, delay){
      let timer;
      return (...args) => {
        clearTimeout(timer);
        timer = setTimeout(() => {
          fn(...args)
        }, delay);
      }
    },
    isNumber(evt) {
      evt = evt ? evt : window.event;
      var charCode = evt.which ? evt.which : evt.keyCode;
      if (charCode > 31 && (charCode < 48 || charCode > 57)) {
        evt.preventDefault();
        return;
      }
      return true;
    },
    radioAdditionalInfo(event, i, ix, n) {
      const isChecked = event.target.checked;
      let parent = {...this.person.additionalInfo[ix]};
      let info = parent.fieldValues[n];
      parent.fieldValues.forEach((it) => {
        it.checked = it.id == info.id ? isChecked : false;
        if (
          this.person.extraCharges &&
          this.person.extraCharges.findIndex((ex) => {
            return ex.id == it.id && ex.participantIndex == i;
          }) >= 0
        ) {
          this.person.extraCharges.splice(
            this.person.extraCharges.findIndex((ex) => {
              return ex.id == it.id && ex.participantIndex == i;
            }),
            1
          );
        }
      });
      parent.fieldValues[n].checked = true;
      parent.value = info.value;
      let pExtra = this.person.extraCharges.find((ex) => {
        return ex.id == info.id && ex.participantIndex == i;
      });
      if (Math.abs(info.cost) > 0 && !pExtra) {
        let extra = parent.fieldValues[n];
        extra.parent = parent;
        extra.participantIndex = i;
        this.person.extraCharges.push(extra);
      }
      this.person.additionalInfo[ix] = parent;
      // this.setTotalAmount();
    },
    isCheckBoxDisabled(ix, n) {
      if (!this.person) return false;
      let info = this.person.additionalInfo[ix].fieldValues[n];
      if(!info) return false;
      let selectedValues = this.person.additionalInfo[ix].fieldValues
        .filter((it) => {
          return it.checked;
        })
        .map((it) => {
          return it.id;
        });
      return (
        selectedValues.indexOf(info.id) == -1 &&
        selectedValues.length >=
          this.person.additionalInfo[ix].maxOptions
      );
    },
    checkListAdditionalInfo(event, i, ix, n) {
      const isChecked = event.target.checked;
      let parent = {...this.person.additionalInfo[ix]};
      let info = parent.fieldValues[n];
      if(!info) return;
      parent.fieldValues[n].checked = isChecked;
      let infoIndex = this.person.extraCharges.findIndex(
        (ex) => ex.id == info.id && ex.participantIndex == i
      );
      if (!isChecked) {
        if (this.person.extraCharges && infoIndex >= 0) {
          this.person.extraCharges.splice(infoIndex, 1);
        }
      } else {
        if(Math.abs(info?.cost) > 0 && infoIndex == -1) {
          info.checked = true;
          info.parent = parent;
          info.participantIndex = i;
          this.person.extraCharges.push(info);
        }
      }
      let selectedValues = parent.fieldValues.filter((it) => it.checked == true );
      parent.value = selectedValues.map((it) => it.value).join(",");
      let values = parent.fieldValues.filter((it) => it.checked == true );
      let ids = values.map((p) => p.id.toString());
      parent.fieldValues.forEach((it) => {
        if(values.length >= parent.maxOptions && !ids.includes(it.id.toString())) {
          it.disabled = true;
        } else {
          it.disabled = false;
        }
      });
      this.person.additionalInfo[ix] = parent;
      // this.setTotalAmount();
    },
  }
}
</script>
<style lang="scss" scoped>
.participant-form {
  width: 100%;
  display: flex;
  flex-direction: column;
}
.session-info {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 20px;
  .session-price {
    font-size: 20px;
  }
}
.session-title {
  font-family: 'Akzidenz Grotesk Regular', sans-serif;
  margin-block: 20px;
  display: block;
  font-size: 18px;
}
.person-form {
  padding: 20px;
  min-width: 100%;
  width: 100%;
  display: flex;
  flex-direction: column;
  min-height: 100%;
  max-height: 100%;
  overflow: hidden;
  overflow-y: auto;
  text-align: left;
  scrollbar-width: thin;
  scrollbar-color: $yellow-main #f1f1f1;
  &::-webkit-scrollbar {
    width: 10px !important;
  }
  &::-webkit-scrollbar-track {
    background: #f1f1f1;
    border-radius: 5px;
  }
  &::-webkit-scrollbar-thumb {
    background: $yellow-main;
    border-radius: 5px;
  }
  &::-webkit-scrollbar-thumb:hover {
    background: darken($yellow-main, 10%);
  }
}
.event-title {
  font-family: 'Akzidenz Grotesk Regular', sans-serif;
  font-size: 24px;
  line-height: 38px;
  letter-spacing: 0px;
  display: flex;
  justify-content: space-between;
  position: relative;
  gap: 32px;
  width: 100%;
  text-align: left;
  font-weight: normal !important;
  .material-icons,
  .material-icons-outlined {
    right: 16px;
  }
}
.inputs {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 16px;

  .participant {
    width: 100%;
    &__form-input {
      width: 100%;
      display: flex;
      flex-direction: column;
      gap: 8px;

      &.disabled {
        //pointer-events: none;

        input {
          background: $secondary-color-10;
        }
      }
    }

    &__label {
      font-weight: 400;
      display: flex;

      .required {
        padding: 0 4px;
        color: red;
        font-family: 'Akzidenz Grotesk Regular', sans-serif;
        font-size: x-large;
        height: fit-content;
      }
    }
    &__input {
      width: 100%;

      input {
        border-radius: 6px;
        border: 1px solid $secondary-color-20;
        padding: 8px 16px;
        outline: none;
        width: 100%;

        &:focus {
          border: 1px solid $secondary-color-40;
        }
      }

      textarea {
        border-radius: 6px;
        row: 3;
        border: 1px solid $secondary-color-20;
        padding: 8px 16px;
        outline: none;
        width: 100%;

        &:focus {
          border: 1px solid $secondary-color-40;
        }
      }
    }
  }
}
</style>