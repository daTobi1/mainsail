<template>
    <v-dialog v-model="show" max-width="400" @keydown.esc="show = false">
        <v-card>
            <v-card-title>Edit Gate {{ gateIndex }}</v-card-title>
            <v-card-text>
                <v-text-field
                    v-model="form.color"
                    label="Color (Hex)"
                    placeholder="#FF0000"
                    dense
                    outlined
                    class="mb-2">
                    <template #prepend>
                        <span
                            class="htc-color-preview"
                            :style="{ backgroundColor: form.color || '#555' }" />
                    </template>
                </v-text-field>
                <v-text-field
                    v-model="form.material"
                    label="Material"
                    placeholder="ABS, PLA, PETG..."
                    dense
                    outlined
                    class="mb-2" />
                <v-text-field
                    v-model.number="form.temperature"
                    label="Temperature"
                    type="number"
                    suffix="°C"
                    dense
                    outlined
                    class="mb-2" />
                <v-text-field
                    v-model="form.name"
                    label="Filament Name"
                    dense
                    outlined
                    class="mb-2" />
                <v-text-field
                    v-model.number="form.spoolId"
                    label="Spool ID (0 = none)"
                    type="number"
                    dense
                    outlined />
            </v-card-text>
            <v-card-actions>
                <v-spacer />
                <v-btn text @click="show = false">Cancel</v-btn>
                <v-btn color="primary" text @click="save">Save</v-btn>
            </v-card-actions>
        </v-card>
    </v-dialog>
</template>

<script lang="ts">
import { Component, Mixins, Prop, Watch } from 'vue-property-decorator'
import HtcMixin from '@/components/panels/Htc/HtcMixin'

@Component
export default class HtcEditGateDialog extends Mixins(HtcMixin) {
    @Prop({ required: true }) readonly value!: boolean
    @Prop({ required: true }) readonly gateIndex!: number

    form = {
        color: '',
        material: '',
        temperature: 0,
        name: '',
        spoolId: 0,
    }

    get show(): boolean {
        return this.value
    }

    set show(val: boolean) {
        this.$emit('input', val)
    }

    @Watch('value')
    onOpen(val: boolean) {
        if (val) {
            this.form.color = this.gateColors[this.gateIndex] ?? ''
            this.form.material = this.gateMaterials[this.gateIndex] ?? ''
            this.form.temperature = this.gateTemperatures[this.gateIndex] ?? 0
            this.form.name = this.gateFilamentNames[this.gateIndex] ?? ''
            this.form.spoolId = this.gateSpoolIds[this.gateIndex] ?? 0
        }
    }

    save() {
        const parts = [`HTC_SET_GATE GATE=${this.gateIndex}`]
        parts.push(`COLOR=${this.form.color}`)
        parts.push(`MATERIAL=${this.form.material}`)
        parts.push(`TEMP=${this.form.temperature}`)
        parts.push(`NAME=${this.form.name}`)
        parts.push(`SPOOL_ID=${this.form.spoolId}`)
        this.doSend(parts.join(' '), 'htc_set_gate')
        this.show = false
    }
}
</script>

<style scoped>
.htc-color-preview {
    width: 20px;
    height: 20px;
    border-radius: 50%;
    border: 1px solid rgba(255, 255, 255, 0.3);
    display: inline-block;
}
</style>
