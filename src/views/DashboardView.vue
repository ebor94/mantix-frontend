<template>
  <MainLayout>
    <div class="space-y-6">

      <!-- Header y KPIs (Este Mes) ocultados a pedido -->
      <!--
      <div class="card">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="text-xl font-bold text-gray-900">Dashboard de Mantenimiento</h2>
            <p class="text-sm text-gray-500 mt-1">Indicadores y estadísticas en tiempo real</p>
          </div>

          <div class="flex items-center space-x-3">
            <select v-model="periodoSeleccionado" @change="handleCambioPeriodo" class="input text-sm">
              <option value="trimestral">Este Trimestre</option>
              <option value="semanal">Esta Semana</option>
              <option value="mensual">Este Mes</option>
              <option value="anual">Este Año</option>
            </select>

            <select v-model="sedeSeleccionada" @change="handleCambioSede" class="input text-sm">
              <option :value="null">Todas las Sedes</option>
              <option v-for="sede in sedes" :key="sede.id" :value="sede.id">
                {{ sede.nombre }}
              </option>
            </select>
          </div>
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
        <KPICard title="Cumplimiento" :value="parseFloat(indicadorGlobal?.porcentaje_cumplimiento || 0)" suffix="%"
          icon="ChartBarIcon" color="blue" :subtitle="subtituloCumplimiento" />
        <KPICard title="Mantenimientos Programados" :value="indicadorGlobal?.total_programados || 0" icon="CalendarIcon"
          color="green" :subtitle="`${indicadorGlobal?.total_ejecutados || 0} ejecutados`" />
        <KPICard title="Atrasados" :value="indicadorGlobal?.total_atrasados || 0" icon="ExclamationTriangleIcon"
          color="red" :subtitle="periodoLabel" />
      </div>
      -->


      <!-- Cumplimiento por Trimestre -->
      <div class="card">
        <div class="flex items-center justify-between mb-4">
          <div>
            <h3 class="text-lg font-semibold text-gray-900">Cumplimiento por Trimestre</h3>
            <p class="text-sm text-gray-500 mt-1">
              (Ejecutados / Programados) × 100 · Año {{ anioSeleccionado }}
            </p>
          </div>
          <select v-model.number="anioSeleccionado" @change="handleCambioAnio" class="input text-sm">
            <option v-for="y in aniosDisponibles" :key="y" :value="y">{{ y }}</option>
          </select>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          <button
            type="button"
            v-for="t in cumplimientoTrimestres"
            :key="t.trimestre"
            @click="toggleTrimestre(t.trimestre)"
            class="relative text-left bg-white border rounded-xl p-5 hover:shadow-md transition-all focus:outline-none focus:ring-2 focus:ring-primary-400"
            :class="trimestreActivo === t.trimestre
              ? 'border-primary-500 ring-2 ring-primary-200 shadow-md'
              : 'border-gray-200'"
          >
            <div class="flex items-center justify-between mb-3">
              <span class="text-sm font-semibold text-gray-700">{{ t.trimestre }}</span>
              <span class="text-xs text-gray-500">{{ labelTrimestre(t.trimestre) }}</span>
            </div>

            <div class="text-3xl font-bold mb-2" :class="getPercentageColor(t.porcentaje_cumplimiento)">
              {{ parseFloat(t.porcentaje_cumplimiento || 0).toFixed(1) }}%
            </div>

            <div class="w-full bg-gray-200 rounded-full h-2 mb-3">
              <div
                class="h-2 rounded-full transition-all"
                :class="getProgressBarColor(t.porcentaje_cumplimiento)"
                :style="{ width: Math.min(100, t.porcentaje_cumplimiento || 0) + '%' }"
              ></div>
            </div>

            <div class="flex items-center justify-between text-xs text-gray-600">
              <span>Programados: <strong class="text-gray-900">{{ t.programados }}</strong></span>
              <span>Ejecutados: <strong class="text-green-600">{{ t.ejecutados }}</strong></span>
            </div>

            <div class="mt-3 text-xs text-primary-600 font-medium">
              {{ trimestreActivo === t.trimestre ? 'Ocultar detalle ▲' : 'Ver detalle ▼' }}
            </div>
          </button>
        </div>

        <!-- Panel de desglose por categoría -->
        <div v-if="trimestreActivo" class="mt-6 border-t border-gray-200 pt-6">
          <div class="flex items-center justify-between mb-4">
            <div>
              <h4 class="text-base font-semibold text-gray-900">
                Desglose por categoría · {{ trimestreActivo }} {{ labelTrimestre(trimestreActivo) }} · {{ anioSeleccionado }}
              </h4>
              <p class="text-xs text-gray-500 mt-1">
                Mantenimientos del trimestre agrupados por categoría de equipo.
              </p>
            </div>
            <button
              @click="trimestreActivo = null"
              class="text-gray-400 hover:text-gray-600 transition-colors"
              title="Cerrar"
            >
              <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>

          <div v-if="desgloseLoading" class="text-center py-10 text-sm text-gray-500">
            Cargando desglose...
          </div>

          <div v-else-if="desgloseTrimestre.data && desgloseTrimestre.data.length > 0"
               class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <!-- Tabla -->
            <div class="overflow-x-auto">
              <table class="min-w-full divide-y divide-gray-200 text-sm">
                <thead class="bg-gray-50">
                  <tr>
                    <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase">Categoría</th>
                    <th class="px-4 py-2 text-center text-xs font-medium text-gray-500 uppercase">Progr.</th>
                    <th class="px-4 py-2 text-center text-xs font-medium text-gray-500 uppercase">Ejec.</th>
                    <th class="px-4 py-2 text-center text-xs font-medium text-gray-500 uppercase">%</th>
                  </tr>
                </thead>
                <tbody class="bg-white divide-y divide-gray-200">
                  <tr v-for="c in desgloseTrimestre.data" :key="c.categoria_id" class="hover:bg-gray-50">
                    <td class="px-4 py-2 text-gray-900">{{ c.nombre_categoria }}</td>
                    <td class="px-4 py-2 text-center">{{ c.programados }}</td>
                    <td class="px-4 py-2 text-center text-green-600 font-semibold">{{ c.ejecutados }}</td>
                    <td class="px-4 py-2 text-center font-bold" :class="getPercentageColor(c.porcentaje_cumplimiento)">
                      {{ parseFloat(c.porcentaje_cumplimiento).toFixed(1) }}%
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>

            <!-- Gráfico de barras -->
            <div class="h-80">
              <BarChart :data="desgloseChartData" :options="desgloseChartOptions" />
            </div>
          </div>

          <div v-else class="text-center py-10 text-sm text-gray-500">
            Sin datos para este trimestre.
          </div>
        </div>
      </div>

      <!-- Análisis trimestral (ICONTEC) -->
      <div class="card">
        <div class="flex items-center justify-between mb-6">
          <div class="flex items-center space-x-3">
            <div class="p-2 bg-indigo-50 rounded-lg">
              <svg class="h-6 w-6 text-indigo-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
              </svg>
            </div>
            <div>
              <h3 class="text-lg font-semibold text-gray-900">Análisis trimestral</h3>
              <p class="text-sm text-gray-500">Explicación del cierre de cada trimestre para auditoría ICONTEC</p>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div
            v-for="cierre in cierresTrimestre"
            :key="cierre.trimestre"
            class="border border-gray-200 rounded-xl p-4 bg-gray-50"
          >
            <div class="flex items-center justify-between mb-2">
              <div class="flex items-center space-x-2">
                <span class="text-sm font-bold text-gray-900">Q{{ cierre.trimestre }}</span>
                <span class="text-xs text-gray-500">{{ labelTrimestre('Q' + cierre.trimestre) }} · {{ cierre.anio }}</span>
              </div>
              <button
                @click="abrirEditorAnalisis(cierre)"
                class="text-xs text-indigo-600 hover:text-indigo-700 font-medium"
              >
                {{ cierre.analisis ? 'Editar' : 'Agregar análisis' }}
              </button>
            </div>

            <p v-if="cierre.analisis" class="text-sm text-gray-700 whitespace-pre-line mb-2">
              {{ cierre.analisis }}
            </p>
            <p v-else class="text-sm italic text-gray-400 mb-2">
              Sin análisis registrado.
            </p>

            <div v-if="cierre.usuario || cierre.updated_at" class="text-xs text-gray-500 pt-2 border-t border-gray-200 flex items-center justify-between">
              <span v-if="cierre.usuario">Firmado por: <strong class="text-gray-700">{{ cierre.usuario.nombre_completo }}</strong></span>
              <span v-else></span>
              <span v-if="cierre.updated_at">{{ formatearFecha(cierre.updated_at) }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Modal edición de análisis trimestral -->
      <div
        v-if="analisisEdit"
        class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4"
        @click.self="analisisEdit = null"
      >
        <div class="bg-white rounded-2xl shadow-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto">
          <div class="px-6 py-4 border-b border-gray-200 flex items-center justify-between">
            <div>
              <h3 class="text-lg font-bold text-gray-900">
                Análisis Q{{ analisisEdit.trimestre }} · {{ analisisEdit.anio }}
              </h3>
              <p class="text-xs text-gray-500">Explicá el resultado del trimestre para la auditoría ICONTEC</p>
            </div>
            <button @click="analisisEdit = null" class="text-gray-400 hover:text-gray-600">
              <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>

          <div class="p-6 space-y-4">
            <textarea
              v-model="analisisEdit.analisis"
              rows="8"
              maxlength="5000"
              placeholder="Describí qué pasó en este trimestre: logros, atrasos, causas, acciones correctivas, compromisos con proveedores..."
              class="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-400 resize-y"
            ></textarea>
            <div class="flex items-center justify-between">
              <span class="text-xs text-gray-500">{{ (analisisEdit.analisis || '').length }} / 5000</span>
              <div class="space-x-2">
                <button @click="analisisEdit = null" class="btn-secondary">Cancelar</button>
                <button @click="guardarAnalisis" :disabled="guardandoAnalisis" class="btn-primary">
                  {{ guardandoAnalisis ? 'Guardando...' : 'Guardar' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Gráficos "Cumplimiento por Sede/Categoría - Este Mes" ocultos a pedido -->
      <!--
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <ChartCard :title="`Cumplimiento por Sede - ${periodoLabel}`">
          <BarChart v-if="indicadoresPorSede && indicadoresPorSede.length > 0" :data="cumplimientoSedeChartData"
            :options="barChartOptions" />
          <EmptyState v-else title="No hay datos" description="No se encontraron datos de cumplimiento por sede"
            icon="chart" />
        </ChartCard>

        <ChartCard :title="`Cumplimiento por Categoría - ${periodoLabel}`">
          <DoughnutChart v-if="indicadoresPorCategoria && indicadoresPorCategoria.length > 0"
            :data="cumplimientoCategoriaChartData" :options="doughnutChartOptions" />
          <EmptyState v-else title="No hay datos" description="No se encontraron datos por categoría" icon="chart" />
        </ChartCard>
      </div>
      -->


      <!-- Tabla "Detalle de Cumplimiento por Sede" ocultada a pedido -->
      <!--
      <div class="card">
        <h3 class="text-lg font-semibold text-gray-900 mb-4">
          Detalle de Cumplimiento por Sede - {{ periodoLabel }}
        </h3>

        <div v-if="indicadoresPorSede && indicadoresPorSede.length > 0" class="overflow-x-auto">
          <table class="min-w-full divide-y divide-gray-200">
            <thead class="bg-gray-50">
              <tr>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Sede</th>
                <th class="px-6 py-3 text-center text-xs font-medium text-gray-500 uppercase tracking-wider">Programados</th>
                <th class="px-6 py-3 text-center text-xs font-medium text-gray-500 uppercase tracking-wider">Ejecutados</th>
                <th class="px-6 py-3 text-center text-xs font-medium text-gray-500 uppercase tracking-wider">Atrasados</th>
                <th class="px-6 py-3 text-center text-xs font-medium text-gray-500 uppercase tracking-wider">Cumplimiento</th>
              </tr>
            </thead>
            <tbody class="bg-white divide-y divide-gray-200">
              <tr v-for="sede in indicadoresPorSede" :key="sede.id" class="hover:bg-gray-50 transition-colors">
                <td class="px-6 py-4 whitespace-nowrap">
                  <div class="flex items-center">
                    <div class="h-10 w-10 flex-shrink-0 bg-primary-100 rounded-lg flex items-center justify-center">
                      <span class="text-primary-600 font-bold text-sm">{{ sede.codigo_sede }}</span>
                    </div>
                    <div class="ml-4">
                      <div class="text-sm font-medium text-gray-900">{{ sede.nombre_sede }}</div>
                    </div>
                  </div>
                </td>
                <td class="px-6 py-4 whitespace-nowrap text-center text-sm text-gray-900">{{ sede.total_programados }}</td>
                <td class="px-6 py-4 whitespace-nowrap text-center text-sm text-green-600 font-semibold">{{ sede.total_ejecutados }}</td>
                <td class="px-6 py-4 whitespace-nowrap text-center text-sm text-red-600">{{ sede.total_atrasados }}</td>
                <td class="px-6 py-4 whitespace-nowrap text-center">
                  <div class="flex items-center justify-center space-x-2">
                    <div class="w-full max-w-xs bg-gray-200 rounded-full h-2">
                      <div class="h-2 rounded-full transition-all"
                        :class="getProgressBarColor(sede.porcentaje_cumplimiento)"
                        :style="{ width: sede.porcentaje_cumplimiento + '%' }"></div>
                    </div>
                    <span class="text-sm font-bold" :class="getPercentageColor(sede.porcentaje_cumplimiento)">
                      {{ parseFloat(sede.porcentaje_cumplimiento).toFixed(1) }}%
                    </span>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <EmptyState v-else title="No hay datos" description="No se encontraron datos de cumplimiento por sede"
          icon="building" />
      </div>
      -->


      <!-- Resto del contenido existente: Solicitudes, Actividad Reciente, Mantenimientos de Hoy -->
      <!-- ... (mantén todo lo que ya tienes) ... -->

    </div>



    <!-- Loader -->
    <Loader :loading="loading" />
    <MantenimientosFiltroFechas />
  </MainLayout>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { useDashboardStore } from '@/stores/dashboard'
import { useMantenimientosStore } from '@/stores/mantenimientos'
import api from '@/services/api'
import MainLayout from '@/components/common/MainLayout.vue'
import KPICard from '@/components/dashboard/KPICard.vue'
import ChartCard from '@/components/dashboard/ChartCard.vue'
import Loader from '@/components/common/Loader.vue'
import Badge from '@/components/common/Badge.vue'
import EmptyState from '@/components/common/EmptyState.vue'
import { Bar as BarChart, Doughnut as DoughnutChart } from 'vue-chartjs'
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale,
  ArcElement
} from 'chart.js'
import MantenimientosFiltroFechas from '../components/mantenimientos/MantenimientosFiltroFechas.vue'

// Registrar componentes de Chart.js
ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale, ArcElement)

const dashboardStore = useDashboardStore()
const mantenimientosStore = useMantenimientosStore()

const {
  loading,
  indicadorGlobal,
  indicadoresPorSede,
  indicadoresPorCategoria,
  periodoSeleccionado: periodoStore,
  sedeSeleccionada: sedeStore,
  cumplimientoTrimestres,
  desgloseTrimestre,
  desgloseLoading,
  cierresTrimestre
} = storeToRefs(dashboardStore)

const { mantenimientosHoy } = storeToRefs(mantenimientosStore)

// Estados locales
const periodoSeleccionado = ref('mensual')
const sedeSeleccionada = ref(null)
const sedes = ref([])

const anioSeleccionado = ref(new Date().getFullYear())
const aniosDisponibles = computed(() => {
  const actual = new Date().getFullYear()
  return [actual + 4, actual + 3, actual + 2, actual + 1, actual, actual - 1, actual - 2, actual - 3]
})

const labelTrimestre = (q) => {
  const labels = { Q1: 'Ene - Mar', Q2: 'Abr - Jun', Q3: 'Jul - Sep', Q4: 'Oct - Dic' }
  return labels[q] || ''
}

const handleCambioAnio = async () => {
  trimestreActivo.value = null
  await Promise.all([
    dashboardStore.fetchCumplimientoTrimestres(anioSeleccionado.value),
    dashboardStore.fetchCierresTrimestre(anioSeleccionado.value)
  ])
}

// Análisis de cierre trimestral
const analisisEdit = ref(null)
const guardandoAnalisis = ref(false)

const abrirEditorAnalisis = (cierre) => {
  analisisEdit.value = {
    anio: cierre.anio,
    trimestre: cierre.trimestre,
    analisis: cierre.analisis || ''
  }
}

const guardarAnalisis = async () => {
  if (!analisisEdit.value) return
  const texto = (analisisEdit.value.analisis || '').trim()
  if (!texto) return
  guardandoAnalisis.value = true
  try {
    const porcentajeActual = cumplimientoTrimestres.value.find(
      t => Number(String(t.trimestre).replace('Q', '')) === analisisEdit.value.trimestre
    )?.porcentaje_cumplimiento ?? null
    await dashboardStore.guardarCierreTrimestre({
      anio: analisisEdit.value.anio,
      trimestre: analisisEdit.value.trimestre,
      analisis: texto,
      cumplimiento_registrado: porcentajeActual != null ? Number(porcentajeActual) : null
    })
    analisisEdit.value = null
  } finally {
    guardandoAnalisis.value = false
  }
}

const formatearFecha = (iso) => {
  if (!iso) return ''
  const d = new Date(iso)
  if (isNaN(d.getTime())) return ''
  return d.toLocaleString('es-CO', { day: '2-digit', month: '2-digit', year: 'numeric', hour: '2-digit', minute: '2-digit' })
}

// Drill-down del trimestre
const trimestreActivo = ref(null)

const toggleTrimestre = async (trimestre) => {
  if (trimestreActivo.value === trimestre) {
    trimestreActivo.value = null
    return
  }
  trimestreActivo.value = trimestre
  await dashboardStore.fetchDesgloseTrimestre(anioSeleccionado.value, trimestre)
}

const desgloseChartData = computed(() => {
  const rows = desgloseTrimestre.value?.data || []
  return {
    labels: rows.map(r => r.nombre_categoria),
    datasets: [
      {
        label: 'Programados',
        data: rows.map(r => r.programados),
        backgroundColor: 'rgba(59, 130, 246, 0.7)',
        borderRadius: 4
      },
      {
        label: 'Ejecutados',
        data: rows.map(r => r.ejecutados),
        backgroundColor: 'rgba(34, 197, 94, 0.8)',
        borderRadius: 4
      }
    ]
  }
})

const desgloseChartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { position: 'bottom' }
  },
  scales: {
    y: { beginAtZero: true, ticks: { precision: 0 } }
  }
}

const subtituloCumplimiento = computed(() => {
  if (!indicadorGlobal.value) return 'Cargando...'
  const { total_ejecutados, total_programados } = indicadorGlobal.value
  return `${total_ejecutados || 0} de ${total_programados || 0} mantenimientos`
})

// ✅ Computed para label del período
const periodoLabel = computed(() => {
  const labels = {
    //diario: 'Hoy',
    semanal: 'Esta Semana',
    mensual: 'Este Mes',
    trimestral: 'Este Trimestre',
    anual: 'Este Año'
  }
  return labels[periodoSeleccionado.value] || 'Este Mes'
})

// ✅ Computed para datos del gráfico de barras (sedes)
const cumplimientoSedeChartData = computed(() => {
  if (!indicadoresPorSede.value || indicadoresPorSede.value.length === 0) {
    return { labels: [], datasets: [] }
  }

  // ✅ Eliminar duplicados: mantener solo el más reciente por sede_id
  const sedesUnicas = indicadoresPorSede.value.reduce((acc, sede) => {
    const existe = acc.find(s => s.sede_id === sede.sede_id)
    if (!existe) {
      acc.push(sede)
    } else {
      // Si ya existe, mantener el más reciente (mayor id)
      const index = acc.findIndex(s => s.sede_id === sede.sede_id)
      if (sede.id > acc[index].id) {
        acc[index] = sede
      }
    }
    return acc
  }, [])

  return {
    labels: sedesUnicas.map(s => s.codigo_sede || `Sede ${s.sede_id}`),
    datasets: [
      {
        label: 'Cumplimiento %',
        data: sedesUnicas.map(s => parseFloat(s.porcentaje_cumplimiento)),
        backgroundColor: sedesUnicas.map(s =>
          getChartBarColor(parseFloat(s.porcentaje_cumplimiento))
        ),
        borderColor: 'rgba(0, 135, 92, 1)',
        borderWidth: 2,
        borderRadius: 8
      }
    ]
  }
})

// ✅ Computed para datos del gráfico de dona (categorías)
const cumplimientoCategoriaChartData = computed(() => {
  if (!indicadoresPorCategoria.value || indicadoresPorCategoria.value.length === 0) {
    return { labels: [], datasets: [] }
  }

  // ✅ Eliminar duplicados por categoria_id
  const categoriasUnicas = indicadoresPorCategoria.value.reduce((acc, cat) => {
    const existe = acc.find(c => c.categoria_id === cat.categoria_id)
    if (!existe) {
      acc.push(cat)
    } else {
      const index = acc.findIndex(c => c.categoria_id === cat.categoria_id)
      if (cat.id > acc[index].id) {
        acc[index] = cat
      }
    }
    return acc
  }, [])

  return {
    labels: categoriasUnicas.map(c => c.nombre_categoria),
    datasets: [
      {
        data: categoriasUnicas.map(c => c.total_ejecutados),
        backgroundColor: [
          'rgba(0, 135, 92, 0.8)',
          'rgba(34, 197, 94, 0.8)',
          'rgba(251, 191, 36, 0.8)',
          'rgba(239, 68, 68, 0.8)',
          'rgba(59, 130, 246, 0.8)',
          'rgba(168, 85, 247, 0.8)',
          'rgba(236, 72, 153, 0.8)',
          'rgba(14, 165, 233, 0.8)'
        ],
        borderWidth: 0
      }
    ]
  }
})

const doughnutChartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      position: 'bottom',
      labels: {
        padding: 15,
        font: {
          size: 12
        }
      }
    },
    tooltip: {
      callbacks: {
        label: (context) => {
          const label = context.label || ''
          const value = context.parsed || 0
          return `${label}: ${value} ejecutados`
        }
      }
    }
  }
}

// ✅ Funciones para colores
const getProgressBarColor = (porcentaje) => {
  const p = parseFloat(porcentaje)
  if (p >= 80) return 'bg-green-500'
  if (p >= 60) return 'bg-blue-500'
  if (p >= 40) return 'bg-yellow-500'
  return 'bg-red-500'
}

const getPercentageColor = (porcentaje) => {
  const p = parseFloat(porcentaje)
  if (p >= 80) return 'text-green-600'
  if (p >= 60) return 'text-blue-600'
  if (p >= 40) return 'text-yellow-600'
  return 'text-red-600'
}

const getChartBarColor = (porcentaje) => {
  if (porcentaje >= 80) return 'rgba(34, 197, 94, 0.8)'
  if (porcentaje >= 60) return 'rgba(59, 130, 246, 0.8)'
  if (porcentaje >= 40) return 'rgba(251, 191, 36, 0.8)'
  return 'rgba(239, 68, 68, 0.8)'
}

// ✅ Handlers
const handleCambioPeriodo = async () => {
  await dashboardStore.cambiarPeriodo(periodoSeleccionado.value)
}

const handleCambioSede = async () => {
  await dashboardStore.cambiarSede(sedeSeleccionada.value)
}

// ✅ Cargar sedes
const cargarSedes = async () => {
  try {
    const response = await api.get('/sedes')
    sedes.value = response
  } catch (error) {
    console.error('Error al cargar sedes:', error)
  }
}

onMounted(async () => {
  await Promise.all([
    dashboardStore.loadDashboardData(),
    mantenimientosStore.fetchMantenimientosHoy(),
    cargarSedes(),
    dashboardStore.fetchCumplimientoTrimestres(anioSeleccionado.value),
    dashboardStore.fetchCierresTrimestre(anioSeleccionado.value)
  ])

  // ✅ DEBUG: Ver qué hay en el store después de cargar
  console.log('📊 Estado del store después de cargar:', {
    indicadorGlobal: indicadorGlobal.value,
    indicadoresPorSede: indicadoresPorSede.value,
    indicadoresPorCategoria: indicadoresPorCategoria.value
  })
})
</script>