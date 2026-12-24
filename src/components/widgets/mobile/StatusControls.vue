<template>
  <v-row v-if="printerPrinting">
    <v-col cols="12">
      <app-btn-collapse-group>
        <app-btn
          :loading="hasWait($waits.onPrintCancel)"
          :disabled="hasWait([$waits.onPrintCancel, $waits.onPrintResume, $waits.onPrintPause])"
          small
          class="me-1 my-1"
          @click="cancelPrint"
        >
          <v-icon
            small
            left
          >
            $cancelled
          </v-icon>
          <span>{{ $t('app.general.btn.cancel') }}</span>
        </app-btn>

        <pause-resume-btn
          @pause="pausePrint"
          @resume="resumePrint"
          @pauseAtLayer="showPauseAtLayerDialog = true"
        />
      </app-btn-collapse-group>
    </v-col>
  </v-row>
</template>

<script lang="ts">
import { Component, Mixins } from 'vue-property-decorator'
import ExcludeObjectsDialog from '@/components/widgets/exclude-objects/ExcludeObjectsDialog.vue'
import JobHistoryItemStatus from '@/components/widgets/history/JobHistoryItemStatus.vue'
import PauseResumeBtn from '@/components/widgets/status/PauseResumeBtn.vue'
import StateMixin from '@/mixins/state'

@Component({
  components: {
    JobHistoryItemStatus,
    ExcludeObjectsDialog,
    PauseResumeBtn
  }
})
export default class StatusControls extends Mixins(StateMixin) {
  showExcludeObjectDialog = false
  showPauseAtLayerDialog = false

  get filename(): string {
    return this.$typedState.printer.printer.print_stats?.filename ?? ''
  }

  get supportsHistoryComponent(): boolean {
    return this.$typedGetters['server/componentSupport']('history')
  }

  get hasExcludeObjectParts(): boolean {
    return this.$typedGetters['printer/getHasExcludeObjectParts']
  }

  resetFile() {
    this.sendGcode('SDCARD_RESET_FILE')
  }
}
</script>
