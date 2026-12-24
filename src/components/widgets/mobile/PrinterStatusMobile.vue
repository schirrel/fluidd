<template>
  <v-row>
    <v-col cols="9">
      <v-row justify="space-between">
        <v-col>
          <status-label
            label-width="200"
            :label="$t('app.general.table.header.print_duration')"
          >
            <span v-if="estimates.printDuration > 0">{{
              $filters.formatCounterSeconds(estimates.printDuration)
            }}</span>
          </status-label>
        </v-col>
        <v-col
          align-self="end"
          class="text-right"
        >
          <status-label
            label-width="200"
            :label="$t('app.general.table.header.estimated_time')"
          >
            <span v-if="estimates.slicerLeft > 0">{{
              $filters.formatCounterSeconds(estimates.slicerLeft)
            }}</span>
          </status-label>
        </v-col>
      </v-row>
      <v-progress-linear
        :height="24"
        :value="estimates.progress"
        color="primary"
      >
        {{ estimates.progress }}%
      </v-progress-linear>

      <v-row v-if="printerFile">
        <v-col
          v-if="printerFile.estimated_time"
          align-self="end"
          class="text-right"
        >
          <span class="px-4"> {{ $t('app.general.table.header.total_duration') }}: </span>
          <span>{{ $filters.formatCounterSeconds(printerFile.estimated_time) }}</span>
        </v-col>
      </v-row>

      <v-card-text>
        <v-row>
          <v-col align-self="center">
            <!-- Visible dependent on knowing the file, message or mdAndDown -->
            <v-row>
              <v-col>
                <status-label
                  v-if="filename !== ''"
                  :label="$t('app.general.label.file')"
                >
                  <span style="word-break: break-all">{{ filename }}</span>
                </status-label>
              </v-col>
            </v-row>
          </v-col>
          <v-col
            cols="auto"
            align-self="center"
            class="pa-0"
          >
            <v-btn
              text
              height="100%"
              @click="handleViewThumbnail"
            >
              <img
                class="print-thumb"
                :src="thumbnail"
              />
            </v-btn>
          </v-col>
        </v-row>
      </v-card-text>

      <file-preview-dialog
        v-model="filePreviewState.open"
        :filename="filePreviewState.filename"
        :src="filePreviewState.src"
        type="image/any"
        :width="filePreviewState.width"
      />

      <StatusControls />
    </v-col>
    <v-col cols="3">
      <PrinterStatusTempFan />
    </v-col>
  </v-row>
</template>

<script lang="ts">
import { Component, Mixins } from 'vue-property-decorator'
import FilePreviewDialog from '@/components/widgets/filesystem/FilePreviewDialog.vue'
import StatusLabel from '@/components/widgets/status/StatusLabel.vue'
import FilesMixin from '@/mixins/files'
import StateMixin from '@/mixins/state'
import ToolheadMixin from '@/mixins/toolhead'
import type { PrintInProgressLayout } from '@/store/config/types'
import type { AppFileWithMeta } from '@/store/files/types'
import type { TimeEstimates } from '@/store/printer/types'
import PrinterStatusTempFan from './PrinterStatusTempFan.vue'
import StatusControls from './StatusControls.vue'

@Component({
  components: {
    StatusLabel,
    StatusControls,
    FilePreviewDialog,
    PrinterStatusTempFan
  }
})
export default class PrinterStatusMobile extends Mixins(StateMixin, FilesMixin, ToolheadMixin) {
  filePreviewState: any = {
    open: false,
    filename: '',
    src: ''
  }

  get visible() {
    // Content is visible if;
    // We are printing or,
    // We have a message or,
    // We have a current filename or,
    // We have a thumbnail and are lgAndUp or,
    // Progress is visible and we're mdAndDown
    return (
      this.printerPrinting ||
      this.message ||
      this.printerFile != null ||
      this.thumbVisible ||
      this.progressVisible
    )
  }

  get progressVisible(): boolean {
    // Progress is visible if;
    // We are printing or,
    // We have a current filename
    return this.printerPrinting || this.filename !== ''
  }

  get overviewVisible(): boolean {
    // Overview is visible if;
    // We are not printing and,
    // We have a current filename
    return !this.printerPrinting && this.printerFile != null
  }

  get thumbVisible(): boolean {
    return this.printerFile != null && this.thumbnail != null
  }

  get printInProgressLayout(): PrintInProgressLayout {
    return this.$typedState.config.uiSettings.general.printInProgressLayout
  }

  get printerFile(): AppFileWithMeta | undefined {
    return this.$typedGetters['printer/getPrinterFile']
  }

  /**
   * Active filename in print_stats
   */
  get filename(): string {
    return this.$typedState.printer.printer.print_stats?.filename ?? ''
  }

  /**
   * M117 messaging
   */
  get message(): string {
    return this.$typedState.printer.printer.display_status?.message ?? ''
  }

  /**
   * Active thumbnail.
   */
  get thumbnail() {
    if (this.printerFile?.thumbnails) {
      const url = this.getThumbUrl(
        this.printerFile,
        'gcodes',
        this.printerFile.path,
        true,
        this.printerFile.modified
      )

      return url
    }
  }

  get liveVelocity(): number {
    return this.$typedState.printer.printer.motion_report?.live_velocity ?? 0
  }

  get liveExtruderVelocity(): number {
    return this.$typedState.printer.printer.motion_report?.live_extruder_velocity ?? 0
  }

  get liveFlow(): number {
    return (Math.PI / 4) * this.filamentDiameter ** 2 * this.liveExtruderVelocity
  }

  /**
   * Actual estimates for during a print.
   */
  get estimates(): TimeEstimates {
    return this.$typedGetters['printer/getTimeEstimates']
  }

  /**
   * The total estimated layer count.
   */
  get layers(): number {
    return this.$typedGetters['printer/getPrintLayers']
  }

  /**
   * Current estimated layer based on current z pos.
   */
  get layer(): number {
    return this.$typedGetters['printer/getPrintLayer']
  }

  get currentToolChange(): number {
    return this.$typedState.printer.printer?.AFC?.current_toolchange ?? 0
  }

  get totalToolChangeCount(): number {
    return this.$typedState.printer.printer?.AFC?.number_of_toolchanges ?? 0
  }

  /**
   * Filament used according to print stats.
   */
  get filamentUsed(): number {
    return this.$typedState.printer.printer.print_stats?.filament_used ?? 0
  }

  async handleViewThumbnail() {
    const printerFile = this.printerFile
    const thumb =
      printerFile &&
      this.getThumb(printerFile, 'gcodes', printerFile.path, true, printerFile.modified)

    if (thumb) {
      this.filePreviewState = {
        open: true,
        filename: printerFile.filename,
        src: thumb.url,
        width: thumb.width
      }
    }
  }
}
</script>

<style lang="scss" scoped>
.print-thumb {
  display: block;
  max-height: 110px;
  pointer-events: none;
}

.progress-button {
  width: 90px !important;
  height: 90px !important;
  border-radius: 50%;
  overflow: hidden;
}

.progress-button-image {
  width: 70px;
  height: 70px;
  object-fit: cover;
  border-radius: 50%;
  overflow: hidden;
  pointer-events: none;
}
</style>
