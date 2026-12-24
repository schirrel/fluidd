<template>
  <v-row>
    <v-col cols="12">
      <v-card-text>
        <tool-change-commands />

        <v-row
          justify="space-between"
          align="start"
        >
          <v-col class="controls-wrapper">
            <extruder-selection v-if="hasMultipleExtruders" />
            <toolhead-control-cross v-if="toolheadControlStyle === 'cross'" />
            <toolhead-control-bars v-else-if="toolheadControlStyle === 'bars'" />
            <toolhead-control-circle v-else-if="toolheadControlStyle === 'circle'" />
          </v-col>

          <v-col class="controls-wrapper">
            <toolhead-position />
            <extruder-moves v-if="!printerPrinting && hasExtruder" />
            <z-height-adjust />
          </v-col>
        </v-row>
      </v-card-text>

      <extruder-steppers />
    </v-col>
  </v-row>
</template>

<script lang="ts">
import { Component, Mixins } from 'vue-property-decorator'
import ExtruderMoves from '@/components/widgets/toolhead/ExtruderMoves.vue'
import ExtruderSelection from '@/components/widgets/toolhead/ExtruderSelection.vue'
import ExtruderStats from '@/components/widgets/toolhead/ExtruderStats.vue'
import ExtruderSteppers from '@/components/widgets/toolhead/ExtruderSteppers.vue'
import PressureAdvanceAdjust from '@/components/widgets/toolhead/PressureAdvanceAdjust.vue'
import SpeedAndFlowAdjust from '@/components/widgets/toolhead/SpeedAndFlowAdjust.vue'
import ToolChangeCommands from '@/components/widgets/toolhead/ToolChangeCommands.vue'
import ToolheadControlBars from '@/components/widgets/toolhead/ToolheadControlBars.vue'
import ToolheadControlCircle from '@/components/widgets/toolhead/ToolheadControlCircle.vue'
import ToolheadControlCross from '@/components/widgets/toolhead/ToolheadControlCross.vue'
import ToolheadPosition from '@/components/widgets/toolhead/ToolheadPosition.vue'
import ZHeightAdjust from '@/components/widgets/toolhead/ZHeightAdjust.vue'
import StateMixin from '@/mixins/state'
import ToolheadMixin from '@/mixins/toolhead'
import type { ToolheadControlStyle } from '@/store/config/types'

@Component({
  components: {
    ToolheadControlCross,
    ToolheadControlBars,
    ToolheadControlCircle,
    ExtruderMoves,
    ExtruderSelection,
    ToolheadPosition,
    ZHeightAdjust,
    SpeedAndFlowAdjust,
    PressureAdvanceAdjust,
    ExtruderStats,
    ExtruderSteppers,
    ToolChangeCommands
  }
})
export default class AxisMoves extends Mixins(StateMixin, ToolheadMixin) {
  get showPressureAdvance(): boolean {
    return this.activeExtruder?.pressure_advance !== undefined
  }

  get toolheadControlStyle(): ToolheadControlStyle {
    return this.$typedState.config.uiSettings.general.toolheadControlStyle
  }
}
</script>

<style lang="scss" scoped>
.controls-wrapper {
  min-width: 380px !important;
  max-width: 450px !important;
}
</style>
