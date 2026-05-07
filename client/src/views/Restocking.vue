<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Review recommended items to restock, set a budget, and place a purchase order.</p>
    </div>

    <div v-if="loading" class="loading">Loading recommendations...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>

      <!-- Success state -->
      <div v-if="orderSuccess" class="success-banner">
        <div class="success-content">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="success-icon">
            <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
          </svg>
          <div>
            <strong>Order {{ placedOrderNumber }} placed successfully.</strong>
            Expected delivery in 7 days.
          </div>
        </div>
        <router-link to="/orders" class="orders-link">View Orders</router-link>
      </div>

      <!-- Top controls: budget slider + summary -->
      <div class="controls-grid">
        <!-- Budget slider card -->
        <div class="card budget-card">
          <div class="card-header">
            <h3 class="card-title">Budget</h3>
            <span class="budget-display">${{ budget.toLocaleString() }}</span>
          </div>
          <div class="slider-wrapper">
            <span class="slider-label">$0</span>
            <input
              type="range"
              min="0"
              max="50000"
              step="500"
              v-model.number="budget"
              class="budget-slider"
            />
            <span class="slider-label">$50,000</span>
          </div>
          <div class="slider-ticks">
            <span>$10K</span>
            <span>$20K</span>
            <span>$30K</span>
            <span>$40K</span>
          </div>
        </div>

        <!-- Summary card -->
        <div class="card summary-card">
          <div class="card-header">
            <h3 class="card-title">Order Summary</h3>
          </div>
          <div class="summary-body">
            <div class="summary-row">
              <span class="summary-label">Items selected</span>
              <span class="summary-value">{{ selectedCount }}</span>
            </div>
            <div class="summary-row">
              <span class="summary-label">Total cost</span>
              <span :class="['summary-value', 'total-cost', { 'over-budget': isOverBudget }]">
                ${{ selectedTotal.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}
              </span>
            </div>
            <div class="summary-row">
              <span class="summary-label">Budget</span>
              <span class="summary-value">${{ budget.toLocaleString() }}</span>
            </div>
            <div class="summary-divider"></div>
            <div class="summary-row remaining-row">
              <span class="summary-label">Remaining</span>
              <span :class="['summary-value', { 'over-budget': isOverBudget, 'under-budget': !isOverBudget }]">
                ${{ Math.abs(budget - selectedTotal).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}
                {{ isOverBudget ? 'over' : 'available' }}
              </span>
            </div>

            <div v-if="isOverBudget" class="budget-warning">
              Selection exceeds budget. Uncheck items to proceed.
            </div>

            <button
              class="place-order-btn"
              :disabled="selectedCount === 0 || isOverBudget || placing"
              @click="placeOrder"
            >
              {{ placing ? 'Placing Order...' : 'Place Order' }}
            </button>

            <div v-if="placeError" class="place-error">{{ placeError }}</div>
          </div>
        </div>
      </div>

      <!-- Recommendations table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">
            Recommendations
            <span class="rec-count">({{ recommendations.length }} items)</span>
          </h3>
          <div class="table-actions">
            <button class="text-btn" @click="selectAll">Select All</button>
            <button class="text-btn" @click="deselectAll">Deselect All</button>
          </div>
        </div>

        <!-- Empty state -->
        <div v-if="recommendations.length === 0" class="empty-state">
          All items are adequately stocked.
        </div>

        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th class="col-check"></th>
                <th>SKU</th>
                <th>Name</th>
                <th>Category</th>
                <th>Warehouse</th>
                <th class="col-num">On Hand</th>
                <th class="col-num">Reorder Point</th>
                <th class="col-num">Restock Qty</th>
                <th class="col-num">Unit Cost</th>
                <th class="col-num">Total Cost</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendations"
                :key="item.sku"
                :class="{ 'row-selected': selectedSkus.has(item.sku) }"
                @click="toggleItem(item)"
                class="rec-row"
              >
                <td class="col-check" @click.stop>
                  <input
                    type="checkbox"
                    :checked="selectedSkus.has(item.sku)"
                    @change="toggleItem(item)"
                    class="item-checkbox"
                  />
                </td>
                <td><strong>{{ item.sku }}</strong></td>
                <td>{{ item.name }}</td>
                <td>{{ item.category }}</td>
                <td>{{ item.warehouse }}</td>
                <td class="col-num">{{ item.quantity_on_hand }}</td>
                <td class="col-num">{{ item.reorder_point }}</td>
                <td class="col-num"><strong>{{ item.restock_quantity }}</strong></td>
                <td class="col-num">${{ item.unit_cost.toFixed(2) }}</td>
                <td class="col-num">
                  <strong>${{ item.total_cost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</strong>
                </td>
                <td>
                  <span :class="['badge', getUrgencyClass(item)]">
                    {{ getUrgencyLabel(item) }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t } = useI18n()

    const loading = ref(true)
    const error = ref(null)
    const recommendations = ref([])

    const budget = ref(10000)
    // Set of SKUs the user has selected
    const selectedSkus = ref(new Set())

    const placing = ref(false)
    const placeError = ref(null)
    const orderSuccess = ref(false)
    const placedOrderNumber = ref('')

    // --- Computed ---

    const selectedItems = computed(() => {
      return recommendations.value.filter(item => selectedSkus.value.has(item.sku))
    })

    const selectedCount = computed(() => selectedItems.value.length)

    const selectedTotal = computed(() => {
      return selectedItems.value.reduce((sum, item) => sum + item.total_cost, 0)
    })

    const isOverBudget = computed(() => selectedTotal.value > budget.value)

    // --- Auto-selection (greedy fill) ---

    const runAutoSelect = () => {
      const newSelected = new Set()
      let running = 0

      for (const item of recommendations.value) {
        if (running + item.total_cost <= budget.value) {
          newSelected.add(item.sku)
          running += item.total_cost
        }
      }

      selectedSkus.value = newSelected
    }

    // --- Watchers ---

    watch(budget, () => {
      runAutoSelect()
    })

    // --- Data loading ---

    const loadRecommendations = async () => {
      try {
        loading.value = true
        error.value = null
        recommendations.value = await api.getRestockingRecommendations()
        runAutoSelect()
      } catch (err) {
        error.value = 'Failed to load restocking recommendations.'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    // --- Item selection ---

    const toggleItem = (item) => {
      const next = new Set(selectedSkus.value)
      if (next.has(item.sku)) {
        next.delete(item.sku)
      } else {
        next.add(item.sku)
      }
      selectedSkus.value = next
    }

    const selectAll = () => {
      selectedSkus.value = new Set(recommendations.value.map(i => i.sku))
    }

    const deselectAll = () => {
      selectedSkus.value = new Set()
    }

    // --- Urgency helpers ---

    const getUrgencyLabel = (item) => {
      if (item.quantity_on_hand === 0) return 'Out of Stock'
      if (item.quantity_on_hand <= item.reorder_point) return 'Critical'
      return 'Low Stock'
    }

    const getUrgencyClass = (item) => {
      if (item.quantity_on_hand === 0) return 'danger'
      if (item.quantity_on_hand <= item.reorder_point) return 'warning'
      return 'info'
    }

    // --- Place order ---

    const placeOrder = async () => {
      if (selectedCount.value === 0 || isOverBudget.value) return

      placing.value = true
      placeError.value = null

      try {
        const items = selectedItems.value.map(item => ({
          sku: item.sku,
          name: item.name,
          quantity: item.restock_quantity,
          unit_cost: item.unit_cost
        }))

        const result = await api.createRestockingOrder(items)
        placedOrderNumber.value = result.order_number
        orderSuccess.value = true
        selectedSkus.value = new Set()
      } catch (err) {
        placeError.value = 'Failed to place order. Please try again.'
        console.error(err)
      } finally {
        placing.value = false
      }
    }

    onMounted(loadRecommendations)

    return {
      t,
      loading,
      error,
      recommendations,
      budget,
      selectedSkus,
      selectedItems,
      selectedCount,
      selectedTotal,
      isOverBudget,
      placing,
      placeError,
      orderSuccess,
      placedOrderNumber,
      toggleItem,
      selectAll,
      deselectAll,
      getUrgencyLabel,
      getUrgencyClass,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding-bottom: 2rem;
}

/* ---- Success banner ---- */
.success-banner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 1rem 1.25rem;
  border-radius: 10px;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
}

.success-content {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.success-icon {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
  color: #059669;
}

.orders-link {
  font-size: 0.875rem;
  font-weight: 600;
  color: #065f46;
  text-decoration: underline;
  white-space: nowrap;
}

.orders-link:hover {
  color: #047857;
}

/* ---- Controls grid ---- */
.controls-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.25rem;
  margin-bottom: 1.25rem;
}

@media (max-width: 768px) {
  .controls-grid {
    grid-template-columns: 1fr;
  }
}

/* ---- Budget card ---- */
.budget-card .card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.875rem;
  border-bottom: 1px solid #e2e8f0;
}

.budget-display {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.025em;
}

.slider-wrapper {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 0.375rem;
}

.slider-label {
  font-size: 0.75rem;
  color: #94a3b8;
  white-space: nowrap;
  font-weight: 500;
}

.budget-slider {
  flex: 1;
  -webkit-appearance: none;
  appearance: none;
  height: 6px;
  border-radius: 3px;
  background: #e2e8f0;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
  transition: box-shadow 0.15s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  box-shadow: 0 1px 8px rgba(37, 99, 235, 0.6);
}

.budget-slider::-moz-range-thumb {
  width: 18px;
  height: 18px;
  border: none;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
}

.slider-ticks {
  display: flex;
  justify-content: space-between;
  padding: 0 1rem;
  margin-top: 0.125rem;
}

.slider-ticks span {
  font-size: 0.688rem;
  color: #cbd5e1;
}

/* ---- Summary card ---- */
.summary-card .card-header {
  margin-bottom: 1rem;
  padding-bottom: 0.875rem;
  border-bottom: 1px solid #e2e8f0;
}

.summary-body {
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  font-size: 0.938rem;
}

.summary-label {
  color: #64748b;
  font-weight: 500;
}

.summary-value {
  font-weight: 600;
  color: #0f172a;
}

.total-cost {
  font-size: 1.125rem;
}

.over-budget {
  color: #dc2626 !important;
}

.under-budget {
  color: #059669;
}

.summary-divider {
  border-top: 1px solid #e2e8f0;
  margin: 0.25rem 0;
}

.remaining-row .summary-value {
  font-size: 0.875rem;
}

.budget-warning {
  font-size: 0.813rem;
  color: #b45309;
  background: #fef3c7;
  border: 1px solid #fde68a;
  border-radius: 6px;
  padding: 0.5rem 0.75rem;
}

.place-order-btn {
  margin-top: 0.5rem;
  width: 100%;
  padding: 0.75rem 1rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s ease, opacity 0.15s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.place-error {
  font-size: 0.813rem;
  color: #dc2626;
  background: #fef2f2;
  border: 1px solid #fecaca;
  border-radius: 6px;
  padding: 0.5rem 0.75rem;
}

/* ---- Recommendations table ---- */
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.rec-count {
  font-size: 0.875rem;
  font-weight: 400;
  color: #64748b;
  margin-left: 0.375rem;
}

.table-actions {
  display: flex;
  gap: 0.75rem;
}

.text-btn {
  background: none;
  border: none;
  font-size: 0.813rem;
  font-weight: 600;
  color: #2563eb;
  cursor: pointer;
  padding: 0.25rem 0;
  transition: color 0.15s ease;
}

.text-btn:hover {
  color: #1d4ed8;
  text-decoration: underline;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

.col-check {
  width: 40px;
  text-align: center;
}

.col-num {
  text-align: right;
}

.item-checkbox {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: #2563eb;
}

.rec-row {
  cursor: pointer;
}

.row-selected {
  background: #eff6ff !important;
}

.row-selected:hover {
  background: #dbeafe !important;
}
</style>
