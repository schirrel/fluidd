<template>
  <v-row v-if="klippyReady">
    <v-col
      v-for="item in heaters"
      :key="item.key"
      class="d-flex mb-2"
    >
      <v-icon :color="getColor(item.name)"> {{ getIcon(item.name) }}</v-icon>
      <div v-if="item.temperature != null && !item.disconnected">
        <span class="px-2 text-h4"> {{ item.temperature.toFixed(1) }}<small>°C</small> </span>
        <small class="d-block text-caption"
          >{{ $t('app.chart.label.target') }} {{ item.target }} °C</small
        >
      </div>
      <span v-else> - </span>
    </v-col>
    <v-col
      v-for="item in fans"
      :key="item.key"
      class="text-h4"
    >
      <v-icon :color="getColor(item.name)"> {{ getIcon(item.name) }}</v-icon>
      <span class="px-2">{{ Number(item.speed * 100).toFixed() }}%</span>
    </v-col>
  </v-row>
</template>

<script lang="ts">
import { Component, Mixins } from 'vue-property-decorator'
import StateMixin from '@/mixins/state'
import type { Fan, Heater } from '@/store/printer/types'

@Component({})
export default class PrinterStatusTempFan extends Mixins(StateMixin) {
  icons = {
    heater_bed: '$bedHeader',
    extruder: '$fire',
    fan: '$fan'
  }

  colors = {
    heater_bed: 'orange',
    extruder: 'red',
    fan: 'blue'
  }
  get heaters(): Heater[] {
    return this.$typedGetters['printer/getHeaters']
  }

  get fans(): Fan[] {
    return this.$store.getters['printer/getOutputs'](['fan'])
  }

  get items() {
    return [...this.heaters, ...this.fans]
  }

  getIcon(name: string) {
    return this.icons[name as keyof typeof this.icons]
  }
  getColor(name: string) {
    return this.colors[name as keyof typeof this.icons]
  }
}
</script>
