<template>
  <div :class="['upcoming-events-container', {'active': events?.length}]">
    <div class="events-loading-container" v-if="loadingArray?.length">
      <div class="events-loading-header">
        <div class="events-loading-title bone"></div>
        <div class="events-loading-nav bone"></div>
      </div>
      <div class="events-loading-shimmer">
        <div class="event-loading-card" v-for="n in loadingArray" :key="n">
          <div class="event-loading-image bone"></div>
          <div class="event-loading-line bone"></div>
          <div class="event-loading-line bone short"></div>
          <div class="event-loading-line bone"></div>
          <div class="event-loading-line bone short"></div>
        </div>
      </div>
    </div>
    <div class="upcoming-events-nav" v-if="events?.length">
      <h2 class="upcoming-events-title">Your next travel awaits</h2>
      <router-link to="/experiences-and-accommodation">See more <i class="material-icons">chevron_right</i></router-link>
    </div>
    <div class="upcoming-events">
      <SessionCard
        v-for="(sess, index) in events"
        :key="index + '_' + sess.sessionTimeId"
        :event="sess"
      />
    </div>
  </div>
</template>
<script>
import { eventService } from "@/bloc/services";
import { isEmpty } from "lodash";
import moment from "moment-timezone";
import SessionCard from "./SessionCard.vue";
export default {
  name: "UpcomingEvents",
  components: {
    SessionCard,
  },
  data(){
    return {
      events: [],
      loading: true
    }
  },
  computed: {
    loadingArray(){
      if(this.loading){
        return Array.from({ length: 4 }, (_, index) => index);
      }
      return [];
    }
  },
  methods: {
    async initEvents() {
      try {
        this.events = [];
        let json = await eventService.getEvents();
        const hiddenEvents = this.$store.getters.getHiddenEvents || [];
        if (!isEmpty(json) && !isEmpty(json.events)) {
          let momente = moment();
          let today = moment.tz(momente, "Asia/Singapore").format("x");
          let events = json.events.filter((it) => {
            return (
              it.status == "ACTIVE" && !hiddenEvents.includes(it.id)
            );
          });
          if (!isEmpty(events)) {
            events.sort((a, b) => {
              return a.sortIndex - b.sortIndex && a.startDate - b.startDate;
            });
            let sessions = [];
            for(let n = 0; n < events.length; n++){
              let ev = events[n];
              let sess = ev.sessions?.map((s) => ({ 
                ...s,
                parent: ev,
                availability: s.endDate > today ? 1 : 0,
                multipleSessions: ev.sessions?.length > 1
              }));
              let activeSessions = sess?.filter((it) => it.availability > 0);
              if (activeSessions?.length > 0) {
                sessions.push(activeSessions[0]);
              } else if(sess?.length > 0) {
                sessions.push(sess[0]);
              }
            }
            sessions?.sort((a,b) => b.availability - a.availability);
            this.events = sessions?.slice(0, Math.min(sessions.length, 4));
          }
          this.$store.dispatch("setEvents", events);
        }
      } catch(err){
        console.log(err);
      } finally {
        this.loading = false;
      }
    },
  },
  created() {
    if (this.$store.getters.hasInited) {
      this.initEvents();
      return;
    }
    const unwatch = this.$watch(
      () => this.$store.getters.hasInited,
      (hasInited) => {
        if (hasInited) {
          unwatch();
          this.initEvents();
        }
      }
    );
  }
}
</script>
<style scoped lang="scss">
@keyframes shimmer {
  0% {
    background-position: 100% 0;
  }
  100% {
    background-position: 0 0;
  }
}

@-webkit-keyframes shimmer {
  0% {
    background-position: 100% 0;
  }
  100% {
    background-position: 0 0;
  }
}
.bone {
  background: linear-gradient(90deg,
      $secondary-color-40 25%,
      $secondary-color-30 37%,
      $secondary-color-40 63%);
  background-size: 400% 100%;
  animation: shimmer 1.4s ease infinite;
  -webkit-animation: shimmer 1.4s ease infinite;
}
@media (prefers-reduced-motion: reduce) {
  .bone {
    animation: none;
  }
}
.events-loading-container {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 20px;
  padding-inline: 20px;
  .events-loading-header {
    padding-top: 30px;
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 20px;
    .events-loading-title {
      width: 350px;
      max-width: 100%;
      height: 28px;
      border-radius: 999px;
    }
    .events-loading-nav {
      width: 120px;
      height: 16px;
      border-radius: 999px;
    }
  }
  .events-loading-shimmer {
    display: grid;
    gap: 20px;
  }
  .event-loading-card {
    border-radius: 24px 24px 0 0;
    display: flex;
    flex-direction: column;
    gap: 12px;
    overflow: hidden;
    .event-loading-image {
      width: 100%;
      aspect-ratio: 4/3;
    }
    .event-loading-line {
      width: 100%;
      border-radius: 999px;
      height: 14px;
      &:is(.short){
        max-width: 150px;
      }
    }
  }
}
.upcoming-events-nav {
  width: 100%;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
  justify-content: space-between;
  a {
    outline: none;
    text-decoration: none;
    color: $secondary-color-80;
    display: flex;
    align-items: center;
    font-weight: 600;
    font-size: 15px;
  }
  .material-icons, .material-icons-outlined {
    font-size: 1.1em;
    margin-top: 2px;
  }
}
.upcoming-events-container {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 24px;
  align-items: flex-start;
  justify-content: flex-start;
  background: $sand;
  &:is(.active){
    padding-block: 32px;
  }
}
.upcoming-events-nav {
  padding-inline: 24px;
}
.upcoming-events {
  width: 100%;
  max-width: 100%;
  overflow-x: auto;
  display: flex;
  flex-direction: column;
  gap: 24px;
  padding-inline: 24px;
  padding-bottom: 16px;
}
@media (min-width: 672px) {
  .upcoming-events-nav,
  .events-loading-container {
    padding-inline: 7%;
  }
  .upcoming-events {
    padding-inline: 7%;
    flex-direction: row;
    overflow-x: auto;
  }
  .events-loading-shimmer {
    grid-template-columns: 1fr 1fr 1fr 1fr;
  }
}
@media (min-width: 672px) and (max-width:1024px) {
  .upcoming-events {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
  }
  .events-loading-shimmer {
    grid-template-columns: 1fr 1fr !important;
  }
}
</style>