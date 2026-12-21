<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue';
import { FButton, FLoader, FSelectField, FStaticField, FTooltip } from '@fkui/vue';
import { hittaFaststalltStatus, useBekraftaBeslutStore } from '../stores/BekraftaBeslutStore';
import { fetchBeslutsdata } from '../utils/fetchBeslutsdata';
import { fetchReferensdata } from '../utils/fetchReferensdata';
import { bekraftaBeslut } from '../utils/bekraftaBeslut';
import { fetchUppgiftsbeskrivning } from '../utils/fetchUppgiftsbeskrivning';

// `authorization` är den inloggade handläggarens token från portalen (PORT-FR-03.6/03.7):
// hela Authorization-headervärdet, som skickas oförändrat på alla BFF-anrop. Deklarerad
// direkt på den exponerade komponenten — portalen skickar den bara till remotes som
// deklarerar den.
const { handlaggningId, authorization } = defineProps<{
  handlaggningId: string;
  authorization?: string | null;
}>();

const store = useBekraftaBeslutStore();
// Sätts innan onMounted hämtar data. Portalen monterar om komponenten när token byts;
// watch håller storen i takt om den inte skulle göra det.
watch(
  () => authorization,
  (value) => store.setAuthorization(value ?? null),
  { immediate: true },
);
const isInfoLoading = ref(true);
const isDescriptionFetched = ref(false);

const selectedAvslutstyp = ref('');
const selectedBeslutstyp = ref('');
const selectedBeslutsutfall = ref('');

function onAvslutstyp(value: string) {
  selectedAvslutstyp.value = value;
}
function onBeslutstyp(value: string) {
  selectedBeslutstyp.value = value;
}
function onBeslutsutfall(value: string) {
  selectedBeslutsutfall.value = value;
}

const beslutComplete = computed(
  () => !!selectedAvslutstyp.value && !!selectedBeslutstyp.value && !!selectedBeslutsutfall.value,
);

const faststalltSaknas = computed(
  () =>
    !isInfoLoading.value &&
    !store.error &&
    !hittaFaststalltStatus(store.yrkandestatusar),
);

const buttonDisabled = computed(
  () => store.submitting || store.bekraftad || !beslutComplete.value || faststalltSaknas.value,
);

function handleTooltipOpen() {
  if (!isDescriptionFetched.value && !store.descriptionLoading) {
    isDescriptionFetched.value = true;
    fetchUppgiftsbeskrivning();
  }
}

function formatDate(value?: string | null) {
  if (!value) return '';
  return value.includes('T') ? value.split('T')[0] : value;
}

// Fornamn/efternamn saknas när regeltjänsten inte fick svar från folkbokföringen.
const kundNamn = computed(() => {
  const kund = store.data?.kund;
  return [kund?.fornamn, kund?.efternamn].filter(Boolean).join(' ') || '-';
});

const KON_TEXT: Record<string, string> = { MAN: 'Man', KVINNA: 'Kvinna' };

function formatKon(kon?: string) {
  return (kon && KON_TEXT[kon]) || '-';
}

/** Tal med enhet, eller "-" när värdet saknas (0 är ett giltigt värde). */
function medEnhet(value: number | null | undefined, enhet: string) {
  return value === null || value === undefined ? '-' : `${value} ${enhet}`;
}

onMounted(async () => {
  isInfoLoading.value = true;
  // Storen delas med portalen och överlever ommontering: ett fel från en tidigare visning
  // (t.ex. saknad token före ny inloggning) ska inte ligga kvar.
  store.setError('');
  await Promise.all([fetchBeslutsdata(handlaggningId), fetchReferensdata()]);
  isInfoLoading.value = false;
});

onUnmounted(() => {
  store.setBekraftad(false);
  // Pinia delas med portalen, så token ska inte ligga kvar i storen när remoten är borta.
  store.setAuthorization(null);
});
</script>

<template>
  <div>
    <f-static-field>
      <template #label>Bekräfta beslut</template>
      <template #tooltip>
        <f-tooltip
          screen-reader-text="Läs mer om uppgiften bekräfta beslut"
          header-tag="h2"
          @toggle="handleTooltipOpen"
        >
          <template #header>Läs mer om uppgiften "Bekräfta beslut"</template>
          <template #body>
            <span v-if="store.descriptionLoading">
              <f-loader
                :show="store.descriptionLoading"
                :delay="true"
                style="margin-top: 2rem !important; min-height: 6.25rem;"
              >
                Vänligen vänta
              </f-loader>
            </span>
            <span v-else-if="store.uppgiftsbeskrivning">
              {{ store.uppgiftsbeskrivning }}
            </span>
            <span v-else-if="store.descriptionError">Kunde inte hämta uppgiftsbeskrivningen.</span>
            <span v-else>Ingen beskrivning tillgänglig.</span>
          </template>
        </f-tooltip>
      </template>
    </f-static-field>

    <f-loader
      :show="isInfoLoading"
      :delay="true"
      style="margin-top: 7rem !important; min-height: 6.25rem;"
    >
      Vänligen vänta
    </f-loader>

    <p v-if="!isInfoLoading && !store.data && store.error" class="error-message">{{ store.error }}</p>

    <div v-if="!isInfoLoading && store.data" class="beslut-information">
      <f-static-field>
        <template #label><span>Kund</span></template>
        <template #default>
          <span>{{ kundNamn }}</span>
        </template>
      </f-static-field>

      <f-static-field>
        <template #label><span>Kön</span></template>
        <template #default><span>{{ formatKon(store.data.kund.kon) }}</span></template>
      </f-static-field>

      <f-static-field>
        <template #label><span>Organisation</span></template>
        <template #default>
          <span>{{ store.data.kund.anstallning?.organisationsnamn || '-' }}</span>
        </template>
      </f-static-field>

      <f-static-field>
        <template #label><span>Organisationsnummer</span></template>
        <template #default>
          <span>{{ store.data.kund.anstallning?.organisationsnummer || '-' }}</span>
        </template>
      </f-static-field>

      <f-static-field>
        <template #label><span>Arbetstid</span></template>
        <template #default>
          <span>{{ medEnhet(store.data.kund.anstallning?.arbetstid_procent, '%') }}</span>
        </template>
      </f-static-field>

      <f-static-field>
        <template #label><span>Anställningsdag</span></template>
        <template #default>
          <span>{{ formatDate(store.data.kund.anstallning?.anstallningsdag) || '-' }}</span>
        </template>
      </f-static-field>

      <f-static-field>
        <template #label><span>Sista anställningsdag</span></template>
        <template #default>
          <span>{{ formatDate(store.data.kund.anstallning?.sista_anstallningsdag) || '-' }}</span>
        </template>
      </f-static-field>

      <div
        v-for="ers in store.data.ersattning"
        :key="ers.ersattning_id"
        class="ersattning-rad"
      >
        <f-static-field>
          <template #label><span>Beslutsutfall</span></template>
          <template #default><span>{{ ers.beslutsutfall ?? '-' }}</span></template>
        </f-static-field>
        <f-static-field v-if="ers.beslutsutfall === 'NEJ' || ers.avslagsanledning">
          <template #label><span>Avslagsanledning</span></template>
          <template #default><span>{{ ers.avslagsanledning || 'Ej angiven' }}</span></template>
        </f-static-field>
        <f-static-field>
          <template #label><span>Period</span></template>
          <template #default>
            <span>{{ formatDate(ers.from) }} – {{ formatDate(ers.tom) }}</span>
          </template>
        </f-static-field>
        <f-static-field>
          <template #label><span>Omfattning</span></template>
          <template #default><span>{{ medEnhet(ers.omfattning_procent, '%') }}</span></template>
        </f-static-field>
        <f-static-field>
          <template #label><span>Belopp</span></template>
          <template #default><span>{{ medEnhet(ers.belopp, 'kr') }}</span></template>
        </f-static-field>
        <f-static-field>
          <template #label><span>Beräkningsgrund</span></template>
          <template #default><span>{{ medEnhet(ers.berakningsgrund, 'kr') }}</span></template>
        </f-static-field>
      </div>

      <template v-if="!faststalltSaknas">
        <f-select-field id="avslutstyp" :model-value="selectedAvslutstyp" @change="onAvslutstyp">
          <template #label>Avslutstyp</template>
          <option value="" disabled>Välj avslutstyp</option>
          <option v-for="item in store.avslutstyper" :key="item.id" :value="item.id">
            {{ item.namn }}
          </option>
        </f-select-field>

        <f-select-field id="beslutstyp" :model-value="selectedBeslutstyp" @change="onBeslutstyp">
          <template #label>Beslutstyp</template>
          <option value="" disabled>Välj beslutstyp</option>
          <option v-for="item in store.beslutstyper" :key="item.id" :value="item.id">
            {{ item.namn }}
          </option>
        </f-select-field>

        <f-select-field id="beslutsutfall" :model-value="selectedBeslutsutfall" @change="onBeslutsutfall">
          <template #label>Beslutsutfall</template>
          <option value="" disabled>Välj beslutsutfall</option>
          <option v-for="item in store.beslutsutfallstyper" :key="item.id" :value="item.id">
            {{ item.namn }}
          </option>
        </f-select-field>
      </template>

      <p v-if="store.error" class="error-message">{{ store.error }}</p>
      <p v-if="faststalltSaknas" class="error-message">
        Det är inte möjligt att bekräfta beslut eftersom referensdata saknas.
      </p>

      <f-button
        :key="String(buttonDisabled)"
        size="medium"
        variant="primary"
        :disabled="buttonDisabled"
        @click="bekraftaBeslut(handlaggningId, { avslutstyp: selectedAvslutstyp, beslutstyp: selectedBeslutstyp, beslutsutfall: selectedBeslutsutfall })"
      >
        {{ store.submitting ? 'Bekräftar...' : 'Bekräfta beslut' }}
      </f-button>
    </div>
  </div>
</template>

<style scoped>
.beslut-information {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-top: 1rem;
}

.ersattning-rad {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  padding: 1rem;
  border: 1px solid #e0e0e0;
  border-radius: 0.25rem;
}

.error-message {
  color: red;
  font-size: 0.875rem;
}
</style>
