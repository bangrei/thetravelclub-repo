<template>
  <div class="upcoming-events-container">
    <div class="upcoming-events-nav">
      <h2 class="upcoming-events-title" v-if="events?.length">Your next travel awaits</h2>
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
    this.initEvents();
  }
}
</script>
<style scoped lang="scss">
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
  padding-block: 32px;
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
  .upcoming-events-nav {
    padding-inline: 7%;
  }
  .upcoming-events {
    padding-inline: 7%;
    flex-direction: row;
    overflow-x: auto;
  }
}
@media (min-width: 672px) and (max-width:1024px) {
  .upcoming-events {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
  }
}
</style>