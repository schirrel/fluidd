<template>
  <v-row>
    <v-col cols="12">
      <v-row>
        <v-col>
          <v-list dense>
            <v-list-item-group color="primary">
              <v-list-item
                v-for="(item, i) in items"
                :key="i"
                @click="handleItemClick(item)"
              >
                <v-list-item-content>
                  <v-row
                    no-gutters
                    dense
                  >
                    <v-col
                      cols="2"
                      class="text-center"
                    >
                      <v-row
                        no-gutters
                        dense
                      >
                        <v-col>
                          <v-icon :color="getColor(item.name)"> {{ getIcon(item.name) }}</v-icon>
                        </v-col>
                      </v-row>
                      <v-row
                        no-gutters
                        dense
                      >
                        <v-col>
                          <small>{{ item.label }} </small>
                        </v-col>
                      </v-row>
                    </v-col>
                    <v-col
                      cols="8"
                      align="center"
                      justify="center"
                    >
                      <span class="text-h4">{{ item.formated }}</span>
                    </v-col>
                    <v-col cols="2" align-self="center" justify="center">
                      <span
                        v-if="item.target && notOnTarget(item)"
                      >
                        <v-icon
                          x-small
                          class="ml-2"
                        >
                          $right
                        </v-icon>
                        {{ item.target }}</span
                      >
                    </v-col>
                  </v-row>
                </v-list-item-content>
              </v-list-item>
            </v-list-item-group>
          </v-list>
        </v-col>
        <v-col>
          <v-row dense>
            <v-col
              v-for="(tool, index) of availableTools"
              :key="index"
              cols="6"
            >
              <app-btn
                v-if="tool.name !== '-'"
                :key="tool.name"
                :disabled="tool.disabled || (tool.wait && hasWait(tool.wait))"
                @click="runFilamentMacro(tool)"
              >
                <app-icon :loading="tool.wait && hasWait(tool.wait)">
                  {{ tool.icon || '$tools' }}
                </app-icon>
                {{ tool.label || tool.name }}
              </app-btn>
            </v-col>
          </v-row>
          <v-row>
            <v-col>
              <extruder-moves />
            </v-col>
          </v-row>
        </v-col>
      </v-row>
      <mobile-new-value-dialog
        v-if="newValueDialog.open"
        v-model="newValueDialog.open"
        :item="newValueDialog.item"
        :item-value="newValueDialog.itemValue"
        @save="updateValue"
      />
    </v-col>
  </v-row>
</template>

<script lang="ts">
import consola from 'consola'
import { Component, Mixins } from 'vue-property-decorator'
import ExtruderMoves from '@/components/widgets/toolhead/ExtruderMoves.vue'
import StateMixin from '@/mixins/state'
import ToolheadMixin from '@/mixins/toolhead'
import type { Macro } from '@/store/macros/types.ts'
import type { Extruder, Fan, Heater } from '@/store/printer/types'
import { encodeGcodeParamValue } from '@/util/gcode-helpers'
import MobileNewValueDialog from './MobileNewValueDialog.vue'

type Item = {
  value: number
  label: string
  formated: string
  isTemperature: boolean
  target: number
  speed?: number
  prettyName?: string
  name: string
  temperature?: number
}

type Tool = {
  name: string
  label?: string
  disabled?: boolean
  wait?: string
  icon?: string
}

@Component({
  components: {
    MobileNewValueDialog,
    ExtruderMoves
  }
})
export default class ExtrusionAndTemp extends Mixins(StateMixin, ToolheadMixin) {
  newValueDialog: any = {
    item: null,
    itemValue: null,
    open: false
  }

  icons = {
    heater_bed: '$bedHeader',
    extruder: '$printer3dNozzle',
    fan: '$fan',
    hotend_fan: '$fan'
  }

  colors = {
    heater_bed: 'orange',
    extruder: 'red',
    fan: 'blue',
    hotend_fan: 'yellow'
  }

  get heaters(): Heater[] {
    return this.$typedGetters['printer/getHeaters']
  }

  get fans(): Fan[] {
    return [
      ...this.$store.getters['printer/getOutputs'](['temperature_fan']),
      ...this.$store.getters['printer/getOutputs'](['fan']),
      ...this.$store.getters['printer/getOutputs'](['temperature_fan']),
      ...this.$store.getters['printer/getOutputs'](['controller_fan']),
      // ...this.$store.getters['printer/getOutputs'](['heater_fan'])
    ]
  }

  get items(): Item[] {
    return [...this.heaters, ...this.fans].map((item: any) => {
      const isTemperature = item.temperature !== undefined
      const value = item.temperature ?? item.speed ?? 0
      return {
        ...item,
        label: item.prettyName ?? item.name,
        value,
        formated: isTemperature
          ? `${Number(value).toFixed(1)} °C`
          : `${Number(value * 100).toFixed()}%`,
        isTemperature
      } as Item
    })
  }

  get loadFilamentMacro(): Macro | undefined {
    return this.$typedGetters['macros/getMacroByName']('LOAD_FILAMENT', 'FILAMENT_LOAD', 'M701')
  }

  get unloadFilamentMacro(): Macro | undefined {
    return this.$typedGetters['macros/getMacroByName']('UNLOAD_FILAMENT', 'FILAMENT_UNLOAD', 'M702')
  }

  get cleanNozzleMacro(): Macro | undefined {
    return this.$typedGetters['macros/getMacroByName'](
      'CLEAN_NOZZLE',
      'NOZZLE_CLEAN',
      'WIPE_NOZZLE',
      'NOZZLE_WIPE',
      'G12'
    )
  }

  get availableTools() {
    const tools: Tool[] = []

    const loadFilamentMacro = this.loadFilamentMacro

    if (loadFilamentMacro) {
      tools.push({
        name: loadFilamentMacro.name.toUpperCase(),
        label:
          loadFilamentMacro.name.toLowerCase() === 'm701'
            ? `M701 (${loadFilamentMacro.description || this.$t('app.general.label.load_filament')})`
            : undefined,
        icon: '$loadFilament',
        disabled: this.extruderDisconnected
      })
    }

    const unloadFilamentMacro = this.unloadFilamentMacro

    if (unloadFilamentMacro) {
      tools.push({
        name: unloadFilamentMacro.name.toUpperCase(),
        label:
          unloadFilamentMacro.name.toLowerCase() === 'm702'
            ? `M702 (${unloadFilamentMacro.description || this.$t('app.general.label.unload_filament')})`
            : undefined,
        icon: '$unloadFilament',
        disabled: this.extruderDisconnected
      })
    }

    const cleanNozzleMacro = this.cleanNozzleMacro

    if (cleanNozzleMacro) {
      tools.push({
        name: cleanNozzleMacro.name.toUpperCase(),
        label:
          cleanNozzleMacro.name.toLowerCase() === 'g12'
            ? `G12 (${cleanNozzleMacro.description || this.$t('app.general.label.clean_nozzle')})`
            : undefined,
        icon: '$cleanNozzle'
      })
    }
    return tools
  }
  get activeExtruder(): Extruder | undefined {
    return this.$typedGetters['printer/getActiveExtruder']
  }
  runFilamentMacro(tool: Tool) {
    if (this.extruderDisconnected || !this.activeExtruder) {
      return
    }
    if (!this.extruderReady && this.activeExtruder) {
      this.setHeaterTargetTemp('extruder', this.activeExtruder.min_extrude_temp)
    }
    this.$nextTick(() => {
      this.sendGcode(tool.name, tool.wait)
    })
  }

  setHeaterTargetTemp(heater: string, target: number) {
    this.sendGcode(
      `SET_HEATER_TEMPERATURE HEATER=${encodeGcodeParamValue(heater)} TARGET=${target}`
    )
  }

  setFanTargetTemp(fan: string, target: number) {
    target = Math.ceil(target * 2.55)
    this.sendGcode(`M106 S${target}`, `${this.$waits.onSetFanSpeed}${fan}`)
  }
  updateValue(item: Item, targetValue: string) {
    if (item.isTemperature) {
      this.setHeaterTargetTemp(item.name, Number(targetValue))
      return;
    }
    this.setFanTargetTemp(item.name, Number(targetValue))
  }
  notOnTarget(item: Item) {
    const target = item.target ?? 0
    if (!target) {
      return false
    }
    const percentageChange = (target / Number(item.value)) * 100 - 100
    return percentageChange >= 10
  }
  handleItemClick(item: Item) {
    this.newValueDialog = {
      item,
      itemValue: item.value,
      open: true
    }
  }
  getIcon(name: string) {
    return this.icons[name as keyof typeof this.icons]
  }
  getColor(name: string) {
    return this.colors[name as keyof typeof this.icons]
  }
}
</script>
