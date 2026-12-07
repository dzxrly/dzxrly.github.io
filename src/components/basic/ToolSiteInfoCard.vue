<script setup lang="ts">
import { type PropType } from 'vue';
import { type ToolsSites } from 'src/interface/tools-sites';
import { useI18n } from 'vue-i18n';
import type { SiteLocale } from 'src/site/navigation';

const { locale } = useI18n<{ message: never }, SiteLocale>();

const props = defineProps({
  toolSiteInfo: {
    type: Object as PropType<ToolsSites>,
    required: true,
  },
});
</script>

<template>
  <div class="tool-site-info-card-wrapper full-width q-pa-sm">
    <a
      class="non-selectable"
      style="display: block"
      :href="props.toolSiteInfo.siteUrl"
      target="_blank"
      rel="noopener noreferrer"
      referrerpolicy="strict-origin-when-cross-origin"
    >
      <q-card
        class="tool-site-info-card expressive-card full-width rounded-borders column relative-position"
        v-ripple
      >
        <q-card-section class="col-grow">
          <div class="expressive-card-heading">
            <h3 class="expressive-card-title">{{ props.toolSiteInfo.siteName[locale] }}</h3>
            <span class="card-arrow" aria-hidden="true"><q-icon name="open_in_new" /></span>
          </div>
          <p
            class="expressive-card-text q-my-md"
            style="max-lines: 2 !important; text-overflow: ellipsis"
          >
            {{ props.toolSiteInfo.siteDesc[locale] }}
          </p>
        </q-card-section>
      </q-card>
    </a>
  </div>
</template>

<style scoped lang="sass">
.tool-site-info-card-wrapper
  max-width: 400px
  width: min(100%, 400px)
  min-width: 0

  .tool-site-info-card
    cursor: pointer
    min-height: 10rem

@media (max-width: 599px)
  .tool-site-info-card-wrapper
    padding-left: 0
    padding-right: 0
</style>
