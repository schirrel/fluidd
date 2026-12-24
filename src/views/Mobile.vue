<template>
  <v-card>
    <v-tabs
      v-model="tab"
      fixed-tabs
    >
      <v-tabs-slider></v-tabs-slider>
      <v-tab
        v-for="item in items"
        :key="item.tab"
      >
        {{ item.label }}
        <v-icon> {{ item.icon }}</v-icon>
      </v-tab>
    </v-tabs>

    <v-tabs-items v-model="tab">
      <v-tab-item
        v-for="item in items"
        :key="item.tab"
      >
        <v-card flat>
          <v-card-text>
            <component :is="item.component" />
          </v-card-text>
        </v-card>
      </v-tab-item>
    </v-tabs-items>
  </v-card>
</template>

<script lang="ts">
import { Component, Mixins } from 'vue-property-decorator'
import AxisMoves from '@/components/widgets/mobile/AxisMoves.vue'
import ExtrusionAndTemp from '@/components/widgets/mobile/ExtrusionAndTemp.vue'
import PrinterStatusMobile from '@/components/widgets/mobile/PrinterStatusMobile.vue'
import StateMixin from '@/mixins/state'

@Component({
  components: {
    PrinterStatusMobile,
    AxisMoves,
    ExtrusionAndTemp
  }
})
export default class MobilePage extends Mixins(StateMixin) {
  items = [
    {
      tab: 'printing-into',
      label: 'Printing',
      icon: '$printer3d',
      component: PrinterStatusMobile
    },
    {
      tab: 'axis',
      label: 'Movement',
      icon: '$moves',
      component: AxisMoves
    },
    {
      tab: 'extruder',
      label: 'Extruder',
      icon: '$printer3dNozzle',
      component: ExtrusionAndTemp
    }
  ]
  tab = null
}
</script>
