<template>
  <div class="modal" ref="modal">
    <div class="modal-backdrop" ref="backdrop">
      <a class="hide-zoom" ref="hide" title="Close zoom" @click="close">
        <span class="icon"><AppIcon name="zoom-out" /></span>
      </a>
      <div class="modal-contents" v-html="htmlContent" ref="contents"></div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'InggoModal',
  data() {
    return { htmlContent: '' };
  },
  props: {
    contents: { type: [String, Object, null], default: null },
  },
  watch: {
    contents(newContent) {
      if (newContent) {
        this.htmlContent = newContent;
        this.$nextTick(() => {
          const active = this.$refs.contents.getElementsByClassName('is-active');
          if (active.length == 0) return;
          let scrollTo = active.length * -24;
          for (let i = 0; i < active.length; i++) scrollTo += active[i].offsetTop;
          // On narrow screens the fixed unzoom button overlaps the text column,
          // so land the active item just below the button instead.
          const btn = this.$refs.hide.getBoundingClientRect();
          const col = this.$refs.contents.getBoundingClientRect();
          if (btn.left < col.right) scrollTo -= btn.bottom;
          this.$refs.modal.scrollTop = scrollTo;
        });
      }
    },
  },
  methods: {
    close() { this.$store.commit('closeModal'); },
  },
};
</script>
