<template>
  <div id="app">
    <div class="app-wrapper">
      <div class="app-content" :style="scaleStyle">
        <navbar v-show="isNav"></navbar>
        <v-touch 
            v-on:swipeleft="onSwipeLeft" 
            v-on:swiperight="onSwipeRight" 
            :priority="1">
            <router-view></router-view>
          </v-touch>
      </div>
    </div>
  </div>
</template>
<script>
import navbar from './components/navBar.vue'
export default {
  data () {
    return {
      scale: 1,
      designWidth: 375,
      designHeight: 667
    }
  },
  computed: {
    isNav () {
      return this.$store.state.isNav
    },
    scaleStyle () {
      return {
        transform: `scale(${this.scale})`,
        transformOrigin: 'top left',
        width: this.designWidth + 'px',
        height: this.designHeight + 'px'
      }
    }
  },
  methods: {
    setHtmlFontSize () {
      const html = document.documentElement
      html.style.fontSize = (this.designWidth / 10) + 'px'
    },
    calculateScale () {
      const windowWidth = window.innerWidth
      const windowHeight = window.innerHeight
      const scaleX = windowWidth / this.designWidth
      const scaleY = windowHeight / this.designHeight
      this.scale = Math.min(scaleX, scaleY, 1)
    },
    onResize () {
      this.setHtmlFontSize()
      this.calculateScale()
    },
    onSwipeLeft () {
      let index = 1
      let next = ''
      if (this.$route.name != null ) {
        index = +this.$route.path[5]
        index < 3 ? next = '/main' + (index + 1):(next = '/main3')
        this.$router.push(next)
      }
    },
    onSwipeRight () {
      let index = 1
      let back = ''
      if (this.$route.name != null ) {
        index = +this.$route.path[5]
        index > 1 ? back = '/main' + (index - 1):(back = '/main1')
        this.$router.push(back)
      } else {
        this.$router.push('/main1')
      }
    }
  },
  components: {
    navbar
  },
  watch: {
    '$route' () {
      if (!this.$store.state.isNav) {
        this.$store.dispatch('isNav')
      }
    }
  },
  mounted () {
    setTimeout(() => {
      this.onResize()
    }, 500)
    window.addEventListener('resize', this.onResize)
  },
  beforeDestroy () {
    window.removeEventListener('resize', this.onResize)
  }
}
</script>
<style lang="stylus" rel="stylesheet/stylus">
*
  margin 0
  padding 0

html, body
  width 100vw
  height 100vh
  overflow hidden
  margin 0
  padding 0

#app
  width 100vw
  height 100vh
  overflow hidden

.app-wrapper
  width 100%
  height 100%
  display flex
  justify-content center
  align-items center
  background #f5f8fa

.app-content
  position relative
  overflow hidden
  background #fff
</style>
