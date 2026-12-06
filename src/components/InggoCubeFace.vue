<template>
  <section :class="faceClass" :id="faceID">
    <CubeControls
      :current-face="face.faceClass"
      @set-face="faceChanged"
    />
    <div
      :class="{
        'face-content-container': true,
        'is-overflowed': showZoom,
        'is-currently-shown': isVisible,
      }"
      ref="container"
    >
      <div class="face-contents">
        <!-- On mobile the buttons leave the (3D-transformed) cube and pin to
             the top-right of the viewport; on desktop they stay on the face.
             Teleported into .app-container (not body) so the gallery and
             zoom modal, which live in the same stacking context, cover them. -->
        <Teleport to=".app-container" defer :disabled="!isMobile">
          <div
            v-if="!overlayOpen && (!isMobile || isVisible)"
            :class="{ 'face-actions': true, 'is-mobile': isMobile }"
          >
            <a
              v-if="isVisible && hasGalleryImages"
              class="show-gallery"
              title="View images"
              @click="openGallery"
            >
              <span class="icon"><AppIcon name="photo" /></span>
            </a>
            <a v-if="showZoom" class="show-zoom" title="Zoom" @click="toggleZoom">
              <span class="icon"><AppIcon name="zoom-in" /></span>
            </a>
          </div>
        </Teleport>
        <transition name="fade">
          <component
            ref="contents"
            v-show="!modalActive"
            :is="currentView"
            :content="content"
            :overflow="showZoom"
            :is-visible="isVisible"
            @toggle-zoom="toggleZoom"
            @content-displayed="contentDisplayed"
          />
        </transition>
      </div>
    </div>
    <transition name="cover">
      <div class="face-cover" v-if="faceContents.cover" v-show="!isVisible">
        <div class="face-cover-bg">
          <h2>
            <span class="icon" v-if="faceContents.icon">
              <AppIcon :name="faceContents.icon" />
            </span>
            {{ faceContents.name }}
          </h2>
        </div>
      </div>
    </transition>
  </section>
</template>

<script>
import CubeControls from './InggoCubeControls.vue';
import ContentBio from './InggoContentBio.vue';
import ContentWork from './InggoContentWork.vue';
import ContentEducation from './InggoContentEduc.vue';
import ContentPortfolio from './InggoContentFolio.vue';
import ContentSkills from './InggoContentSkills.vue';
import ContentLinks from './InggoContentLinks.vue';

export default {
  name: 'InggoCubeFace',
  emits: ['face-loaded', 'set-face'],
  components: {
    CubeControls,
    'content-bio': ContentBio,
    'content-work': ContentWork,
    'content-education': ContentEducation,
    'content-portfolio': ContentPortfolio,
    'content-skills': ContentSkills,
    'content-links': ContentLinks,
  },
  props: {
    face: {
      type: Object,
      default: () => ({ faceClass: 'front', showCover: false }),
    },
  },
  data() {
    return { isMobile: false, mobileQuery: null };
  },
  mounted() {
    // Mirrors the stylesheet's breakpoint: desktop is min-width 601 AND min-height 601.
    this.mobileQuery = window.matchMedia('(max-width: 600px), (max-height: 600px)');
    this.isMobile = this.mobileQuery.matches;
    this.mobileQuery.addEventListener('change', this.onMobileChange);
  },
  beforeUnmount() {
    this.mobileQuery?.removeEventListener('change', this.onMobileChange);
  },
  computed: {
    currentView() { return 'content-' + this.faceID; },
    faceClass() {
      const classes = { 'is-visible': this.isVisible };
      classes[this.face.faceClass] = true;
      return classes;
    },
    faceID() { return this.faceContents['content-type']; },
    isVisible() { return this.face.faceClass == this.$store.state.visibleFace; },
    faceContents() { return this.$store.state.faceContents[this.face.faceClass]; },
    content() { return this.faceContents.content; },
    modalActive() { return this.$store.state.modalContents; },
    overlayOpen() { return !!this.modalActive || this.$store.state.galleryActive; },
    showZoom() { return this.$store.state.faceContents[this.face.faceClass].showZoom; },
    hasGalleryImages() { return this.$store.state.galleryImages.length > 0; },
  },
  methods: {
    onMobileChange(e) { this.isMobile = e.matches; },
    contentDisplayed(payload) { this.$emit('face-loaded', payload); },
    toggleZoom() { this.$store.commit('setModal', this.$refs.contents.$el.innerHTML); },
    openGallery() { this.$store.commit('openGallery'); },
    faceChanged(payload) { this.$emit('set-face', payload); },
  },
};
</script>
