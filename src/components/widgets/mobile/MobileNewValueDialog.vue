<template>
  <app-dialog
    v-model="open"
    :title="item.label"
    max-width="480"
    @save="handleSave"
  >
    <v-card-text class="pa-0">
      <app-setting :title="$t('app.chart.label.target')">
        <app-text-field
          v-model.number="targetValue"
          type="number"
          autofocus
          dense
          filled
          hide-details="auto"
          :rules="[$rules.required, $rules.numberValid, $rules.numberGreaterThan(0)]"
          :suffix="suffix"
        />
      </app-setting>
    </v-card-text>
  </app-dialog>
</template>

<script lang="ts">
import { Component, Vue, VModel, Prop, Watch } from 'vue-property-decorator'

@Component({})
export default class MobileNewValueDialog extends Vue {
  targetValue = 100

  @VModel({ type: Boolean })
  open?: boolean

  @Prop({ type: Object, required: true })
  readonly item!: {
    value: number
    label: string
    isTemperature: boolean
  }

  @Prop({ type: Number, required: true })
  readonly itemValue!: number

  get suffix(): string {
    return this.item.isTemperature ? '°C' : '%'
  }

  @Watch('itemValue', { deep: true, immediate: true })
  onItemChange(newValue: number) {
    if (!this.item.isTemperature) {
      this.targetValue = Math.ceil(newValue * 100)
      return
    }
    this.targetValue = Number(newValue.toFixed(1))
  }

  handleSave() {
    this.$emit('save', this.item, this.targetValue)
    this.open = false
  }
}
</script>
