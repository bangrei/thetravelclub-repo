<template>
  <div :class="['header-wrapper responsive-menu', {'flex-end': !overrideNavs}]">
    <div class="header-auth bordered" v-if="isGuestCustomer">
      <div class="auth-con desktop-view">
        <span @click="goSignup()" class="auth-btn active">Create account</span>
        <span @click="gotoPage('LoginPage')" class="auth-btn active">Login</span>
      </div>
    </div>
    <div class="auth-content desktop-view" v-else>
      <div class="nav-elems">
        <div class="nav-elem burger-menu desktop-view" @click="toggleDropdown">
          <span class="material-icons-outlined">account_circle</span>
        </div>
      </div>
      <div :class="['dropdown', { 'active': showDropdown }]">
        <div class="dropdown-overlay" @click="toggleDropdown"></div>
        <div class="dropdown-wrapper">
          <div class="dropdown-header">
            <div class="user-avatar" v-if="!isGuestCustomer">{{ avatarIcon(customerData?.firstName) }}</div>
            <div class="user-info" v-if="!isGuestCustomer">
              <span class="user-name">{{ customerData?.firstName }}</span>
              <span class="user-email">{{ customerData?.email }}</span>
            </div>
            <div class="close-dropdown" @click="toggleDropdown">&times;</div>
          </div>
          <div class="dropdown-body">
            <div class="dropdown-item" @click="gotoPage('Settings')">
              <div class="dropdown-li">
                <span class="material-icons-outlined">person</span>
                <span>Account Settings</span>
              </div>
              <span class="dropdown-nav-icon material-icons">chevron_right</span>
            </div>
            <div class="dropdown-item" @click="logout">
              <div class="dropdown-li">
                <span class="material-icons-outlined">logout</span>
                <span>Log out</span>
              </div>
              <span class="dropdown-nav-icon material-icons">chevron_right</span>
            </div>
          </div>
          <div class="dropdown-footer"></div>
        </div>
      </div>
    </div>
    <div class="auth-content mobile-view">
      <div class="nav-elems">
        <div class="nav-elem burger-menu mobile-view" @click="toggleDropdown">
          <span class="material-icons-outlined">menu</span>
        </div>
      </div>
      <div :class="['dropdown', { 'active': showDropdown }]">
        <div class="dropdown-overlay" @click="toggleDropdown"></div>
        <div class="dropdown-wrapper">
          <div class="dropdown-header">
            <div class="user-avatar" v-if="!isGuestCustomer">{{ avatarIcon(customerData?.firstName) }}</div>
            <div class="user-info" v-if="!isGuestCustomer">
              <span class="user-name">{{ customerData?.firstName }}</span>
              <span class="user-email">{{ customerData?.email }}</span>
            </div>
            <div class="close-dropdown" @click="toggleDropdown">&times;</div>
          </div>
          <div class="dropdown-body">
            <div class="dropdown-item" @click="goToElement($event, 'services')">
              <div class="dropdown-li">
                <!-- <span class="material-icons-outlined">settings</span> -->
                <span>Services</span>
              </div>
              <span class="dropdown-nav-icon material-icons">chevron_right</span>
            </div>
            <div class="dropdown-item" @click="gotoPage('ExperiencesAndEventsPage')">
              <div class="dropdown-li">
                <span>Experiences & Events</span>
              </div>
              <span class="dropdown-nav-icon material-icons">chevron_right</span>
            </div>
            <div class="dropdown-item" @click="gotoPage('PartnershipsPage')">
              <div class="dropdown-li">
                <span>Partnerships</span>
              </div>
              <span class="dropdown-nav-icon material-icons">chevron_right</span>
            </div>
            <div class="dropdown-item" @click="gotoPage('RewardsPage')">
              <div class="dropdown-li">
                <span>Rewards</span>
              </div>
              <span class="dropdown-nav-icon material-icons">chevron_right</span>
            </div>
            <div class="dropdown-item" @click="gotoPage('BulkOrdersPage')">
              <div class="dropdown-li">
                <span>Bulk Orders</span>
              </div>
              <span class="dropdown-nav-icon material-icons">chevron_right</span>
            </div>
            <div v-if="!isGuestCustomer" class="dropdown-item" @click="gotoPage('Settings')">
              <div class="dropdown-li">
                <span>Account Settings</span>
              </div>
              <span class="dropdown-nav-icon material-icons">chevron_right</span>
            </div>
            <div v-if="!isGuestCustomer" class="dropdown-item" @click="logout">
              <div class="dropdown-li">
                <span class="material-icons-outlined">logout</span>
                <span>Log out</span>
              </div>
              <span class="dropdown-nav-icon material-icons"
                >chevron_right</span
              >
            </div>
          </div>
          <div class="dropdown-footer"></div>
        </div>
      </div>
    </div>
  </div>
</template>
<script>
import { goTo } from '../../presentation/mixins/utility';
import { isEmpty } from "lodash";
export default {
  name: "WidgetAuth",
  props: {
    customer: {
      type: Object,
      default: () => {}
    },
    isGuestCustomer: {
      type: Boolean,
      default: true
    },
    flexEnd: {
      type: Boolean,
      default: false
    },
  },
  data(){
    return {
      showDropdown: false,
      customerData: this.customer
    }
  },
  computed: {
    countCart() {
      let carts = this.$store.getters.getCarts.length || 0;
      if (carts > 0) return carts;
      let booking = this.$store.getters.getBooking;
      return !isEmpty(booking) ? 1 : 0;
    },
  },
  methods: {
    async goToElement(event, elementId) {
      this.showDropdown = false;
      event.preventDefault();
      const onHome = this.$route.name === "EventsPage" || this.$route.path === "/";
      if (!onHome) {
        await this.$router.push({ name: "EventsPage" });
      }
      await this.$nextTick();
      // Router scrollBehavior resets the window after this tick.
      setTimeout(() => this.scrollToElement(elementId), 0);
    },
    scrollToElement(elementId, attempt = 0) {
      const target = document.getElementById(elementId);
      if (!target) {
        if (attempt < 30) {
          requestAnimationFrame(() => this.scrollToElement(elementId, attempt + 1));
        }
        return;
      }
      const scroller = this.getScrollParent(target);
      const nav = document.querySelector(".sd-header .header-con");
      let headerOffset = 0;
      if (scroller === window && nav) {
        headerOffset = nav.getBoundingClientRect().height;
      }
      const top = (scroller === window
        ? target.getBoundingClientRect().top + window.scrollY
        : scroller.scrollTop + target.getBoundingClientRect().top - scroller.getBoundingClientRect().top
      ) - headerOffset;
      scroller.scrollTo({ top: Math.max(0, top), behavior: "smooth" });
    },
    getScrollParent(element) {
      let parent = element.parentElement;
      while (parent) {
        const overflowY = window.getComputedStyle(parent).overflowY;
        const canScroll = parent.scrollHeight > parent.clientHeight + 1;
        if ((overflowY === "auto" || overflowY === "scroll") && canScroll) return parent;
        parent = parent.parentElement;
      }
      return window;
    },
    logout(){
      this.$emit('logout');
    },
    toggleDropdown() {
      this.showDropdown = !this.showDropdown;
      if (!this.showDropdown) return;
      this.customerData = this.$store.getters.getCustomer;
    },
    goSignup() {
      this.$router.push({
        name: "LoginPage",
        params: {
          signup: true,
        },
      });
    },
    goLogin() {
      this.$router.push({
        name: "LoginPage"
      });
    },
    gotoPage(page){
      return goTo(page);
    },
    avatarIcon(name){
      if (!name) return "";
      let names = name.split(" ");
      let items = [];
      for (var n in names) {
        items.push(names[n].substring(0, 1));
      }
      return items.join("");
    }
  }
}
</script>
<style scoped lang="scss">
.cart-elem {
  cursor: pointer;
  position: relative;
  color: $white;
  text-decoration: none;
}
.cartitem-count {
  position: absolute;
  top: -5px;
  right: -5px;
  width: 15px;
  height: 15px;
  border-radius: 50%;
  background: red;
  color: $white;
  font-size: 0.6em !important;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0;
  font-weight: bold;
}
.responsive-menu {
  display: flex;
}
.auth-content {
  display: flex;
  flex-direction: row;
  gap: 8px;
  align-items: center;
  .nav-elems {
    display: flex;
    align-items: center;
    gap: 24px;
    .nav-elem {
      color: $white;
      cursor: pointer;
      height: 70px;
      border-radius: 50%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      position: relative;
      &:hover {
        color: $primary-color-90;
      }
      &.active {
        color: $primary-color-100;
        .nav-label {
          font-weight: bold;
        }
      }
      &.burger-menu {
        height: 100%;
        padding-block: 10px;
      }
      & span {
        font-size: 1.8em !important;
      }
      .nav-label {
        font-size: 0.7em !important;
      }
      .cart-count {
        position: absolute;
        top: 15px;
        right: -5px;
        width: 15px;
        height: 15px;
        border-radius: 50%;
        background: red;
        font-weight: bold;
        color: $white;
        font-size: 0.6em !important;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 0;
      }
    }
  }
  .dropdown {
    position: fixed;
    top: 0;
    bottom: 0;
    right: 0;
    height: 100%;
    color: $secondary-color-90;
    z-index: 10;
    width: 100%;
    display: flex;
    pointer-events: none;
    .dropdown-overlay {
      max-height: 0%;
      height: 100%;
      width: 100%;
      flex: 1;
      overflow: hidden;
    }
    .dropdown-wrapper {
      transition: all 0.2s ease-in-out;
      overflow: hidden;
      width: 0%;
      max-width: 600px;
      height: 100%;
      display: flex;
      flex-direction: column;
      background: $white;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.33);
      -webkit-box-shadow: 0 2px 8px rgba(0, 0, 0, 0.33);
      .dropdown-header {
        width: 100%;
        display: flex;
        align-items: center;
        padding-inline: 24px;
        height: 100px;
        gap: 16px;
        border-bottom: 1px solid $primary-color-20;
        position: relative;
        overflow: hidden;
        .user-avatar {
          pointer-events: none;
          width: 40px;
          height: 40px;
          display: flex;
          align-items: center;
          justify-content: center;
          border-radius: 50%;
          background: $gold-dark;
          color: $white;
          font-weight: bolder;
          font-size: 1.5em;
        }
        .user-info {
          pointer-events: none;
          display: flex;
          flex-direction: column;
          align-items: flex-start;
          color: $gold-dark;
          .user-name {
            font-weight: bolder;
          }
          .user-email {
            font-size: 0.8em;
          }
        }
        & + * {
          margin-top: 60px;
        }
        .close-dropdown {
          cursor: pointer;
          position: absolute;
          top: 32px;
          right: 24px;
          font-size: 2em;
          color: $secondary-color-60;
          display: flex;
          align-items: center;
          justify-content: center;
        }
      }
      .dropdown-body {
        display: flex;
        flex-direction: column;
        flex: 3;
        height: calc(100% - 200px);
        overflow: hidden;
        overflow-y: auto;
        .dropdown-item {
          padding-inline: 24px;
          padding-block: 16px;
          cursor: pointer;
          display: flex;
          align-items: center;
          justify-content: space-between;
          position: relative;
          gap: 8px;
          &:hover {
            background: $primary-color-10;
          }
          & + .dropdown-item {
            border-top: 1px solid $secondary-color-10;
          }
          .dropdown-li {
            display: flex;
            align-items: center;
            gap: 8px;
          }
          .dropdown-nav-icon {
            color: $primary-color-70;
          }
        }
      }
      .dropdown-footer {
        border-top: 1px solid $primary-color-20;
        padding-inline: 24px;
        color: $white;
        height: 100px;
        overflow: hidden;
      }
    }
    &.active {
      pointer-events: inherit !important;
      .dropdown-overlay {
        max-height: 100%;
        background: $primary-color-20;
        filter: blur(2px);
        -webkit-filter: blur(2px);
        -moz-filter: blur(2px);
        -o-filter: blur(2px);
      }
      .dropdown-wrapper {
        flex: 2;
      }
    }
  }
}
.desktop-view {
  display: none;
}
.mobile-view {
  display: flex;
}
@media (min-width: 672px) {
  .desktop-view {
    display: flex;
    position: relative;
  }
  .mobile-view {
    display: none;
  }
}
@media (min-width: 672px) and (max-width: 1024px) {
  .desktop-view {
    display: none !important;
  }
  .mobile-view {
    display: flex !important;
  }
}
</style>