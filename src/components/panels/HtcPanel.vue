<template>
    <panel
        v-if="showPanel"
        :icon="mdiTools"
        title="HappyToolchanger"
        :collapsible="true"
        card-class="htc-panel">
        <template #buttons>
            <v-menu left offset-y :close-on-content-click="false">
                <template #activator="{ on, attrs }">
                    <v-btn icon tile v-bind="attrs" v-on="on">
                        <v-icon>{{ mdiDotsVertical }}</v-icon>
                    </v-btn>
                </template>
                <v-list dense>
                    <v-list-item>
                        <v-btn
                            small
                            class="w-100"
                            @click="doSend('HTC_SYNC_SPOOLMAN', 'htc_sync_spoolman')">
                            <v-icon left>{{ mdiRefresh }}</v-icon>
                            Sync Spoolman
                        </v-btn>
                    </v-list-item>
                    <v-list-item>
                        <v-btn small class="w-100" @click="showEditTtgDialog = true">
                            Edit TTG Map
                        </v-btn>
                    </v-list-item>
                    <v-list-item>
                        <v-btn small class="w-100" @click="showEditGroupsDialog = true">
                            Edit ES Groups
                        </v-btn>
                    </v-list-item>
                </v-list>
            </v-menu>
        </template>

        <v-card-text>
            <htc-status-bar />
            <htc-gate-overview @edit-gate="openEditGate" />
            <htc-ttg-map @edit-ttg="showEditTtgDialog = true" />
            <htc-endless-spool @edit-groups="showEditGroupsDialog = true" />
            <htc-sensor-status />
            <htc-statistics />
        </v-card-text>

        <htc-edit-gate-dialog v-model="showEditGateDialog" :gate-index="editGateIndex" />
        <htc-edit-ttg-dialog v-model="showEditTtgDialog" />
        <htc-edit-groups-dialog v-model="showEditGroupsDialog" />
    </panel>
</template>

<script lang="ts">
import { Component, Mixins } from 'vue-property-decorator'
import HtcMixin from '@/components/panels/Htc/HtcMixin'
import Panel from '@/components/ui/Panel.vue'
import HtcStatusBar from '@/components/panels/Htc/HtcStatusBar.vue'
import HtcGateOverview from '@/components/panels/Htc/HtcGateOverview.vue'
import HtcTtgMap from '@/components/panels/Htc/HtcTtgMap.vue'
import HtcEndlessSpool from '@/components/panels/Htc/HtcEndlessSpool.vue'
import HtcSensorStatus from '@/components/panels/Htc/HtcSensorStatus.vue'
import HtcStatistics from '@/components/panels/Htc/HtcStatistics.vue'
import HtcEditGateDialog from '@/components/panels/Htc/HtcEditGateDialog.vue'
import HtcEditTtgDialog from '@/components/panels/Htc/HtcEditTtgDialog.vue'
import HtcEditGroupsDialog from '@/components/panels/Htc/HtcEditGroupsDialog.vue'
import { mdiTools, mdiDotsVertical, mdiRefresh } from '@mdi/js'

@Component({
    components: {
        Panel,
        HtcStatusBar,
        HtcGateOverview,
        HtcTtgMap,
        HtcEndlessSpool,
        HtcSensorStatus,
        HtcStatistics,
        HtcEditGateDialog,
        HtcEditTtgDialog,
        HtcEditGroupsDialog,
    },
})
export default class HtcPanel extends Mixins(HtcMixin) {
    mdiTools = mdiTools
    mdiDotsVertical = mdiDotsVertical
    mdiRefresh = mdiRefresh

    showEditGateDialog = false
    showEditTtgDialog = false
    showEditGroupsDialog = false
    editGateIndex = 0

    get showPanel(): boolean {
        if (!this.klipperReadyForGui) return false
        return 'happy_toolchanger' in this.$store.state.printer
    }

    openEditGate(gateIndex: number) {
        this.editGateIndex = gateIndex
        this.showEditGateDialog = true
    }
}
</script>
