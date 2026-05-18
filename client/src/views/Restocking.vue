<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Recommend and place replenishment orders based on inventory levels and demand forecasts.</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Controls -->
      <div class="card controls-card">
        <div class="controls-row">
          <div class="control-group">
            <label class="control-label">Budget</label>
            <div class="slider-row">
              <input
                type="range"
                v-model.number="budget"
                min="0"
                max="500000"
                step="5000"
                class="budget-slider"
              />
              <span class="budget-value">{{ formatCurrency(budget) }}</span>
            </div>
          </div>
          <div class="control-group">
            <label class="control-label">Lead Time</label>
            <select v-model.number="leadTimeDays" class="lead-select">
              <option :value="7">7 days</option>
              <option :value="14">14 days</option>
              <option :value="30">30 days</option>
            </select>
          </div>
        </div>

        <div class="summary-row">
          <div class="summary-chip">
            <span class="chip-label">Recommended</span>
            <span class="chip-value">{{ recommendedItems.length }} items</span>
          </div>
          <div class="summary-chip">
            <span class="chip-label">Total</span>
            <span class="chip-value">{{ formatCurrency(totalCost) }}</span>
          </div>
          <div class="summary-chip" :class="{ 'chip-tight': remainingBudget < 0 }">
            <span class="chip-label">Remaining</span>
            <span class="chip-value">{{ formatCurrency(remainingBudget) }}</span>
          </div>
        </div>
      </div>

      <!-- Recommendations table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Items Below Reorder Point ({{ recommendations.length }})</h3>
          <span v-if="recommendations.length === 0" class="no-items-note">
            All items are adequately stocked.
          </span>
        </div>

        <div v-if="recommendations.length > 0" class="table-container">
          <table class="restock-table">
            <thead>
              <tr>
                <th class="col-sku">SKU</th>
                <th class="col-name">Item Name</th>
                <th class="col-num">In Stock</th>
                <th class="col-num">Reorder Point</th>
                <th class="col-num">Gap</th>
                <th class="col-cost">Unit Cost</th>
                <th class="col-cost">Est. Total</th>
                <th class="col-status">Status</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendations"
                :key="item.sku"
                :class="{ 'row-over-budget': item.status === 'over-budget' }"
              >
                <td class="col-sku"><strong>{{ item.sku }}</strong></td>
                <td class="col-name">{{ item.item_name }}</td>
                <td class="col-num">{{ item.quantity_on_hand }}</td>
                <td class="col-num">{{ item.reorder_point }}</td>
                <td class="col-num"><strong>{{ item.gap }}</strong></td>
                <td class="col-cost">{{ formatCurrency(item.unit_cost) }}</td>
                <td class="col-cost"><strong>{{ formatCurrency(item.itemCost) }}</strong></td>
                <td class="col-status">
                  <span v-if="item.status === 'recommended'" class="badge success">Recommended</span>
                  <span v-else class="badge warning">Over Budget</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Place Order -->
      <div class="action-row">
        <div v-if="submitSuccess" class="submit-success">
          Order submitted successfully. It will appear in the Orders tab with status "Submitted".
          <button class="btn-secondary" @click="submitSuccess = false">Place Another Order</button>
        </div>
        <template v-else>
          <div v-if="submitError" class="error submit-error">{{ submitError }}</div>
          <button
            class="btn-primary"
            :disabled="recommendedItems.length === 0 || submitting"
            @click="placeOrder"
          >
            {{ submitting ? 'Submitting...' : 'Place Order' }}
          </button>
        </template>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const forecasts = ref([])
    const inventory = ref([])

    const budget = ref(100000)
    const leadTimeDays = ref(14)

    const submitting = ref(false)
    const submitSuccess = ref(false)
    const submitError = ref(null)

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null
        // Fetch forecasts and full inventory in parallel; no filters — restocking
        // always considers the global stock position regardless of active filters
        const [forecastData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory()
        ])
        forecasts.value = forecastData
        inventory.value = inventoryData
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    // Build a SKU lookup map to avoid O(n²) cross-reference in the computed property
    const inventoryBySku = computed(() => {
      const map = {}
      for (const item of inventory.value) {
        map[item.sku] = item
      }
      return map
    })

    const recommendations = computed(() => {
      const candidates = []

      for (const forecast of forecasts.value) {
        const inv = inventoryBySku.value[forecast.item_sku]
        if (!inv) continue

        const gap = Math.max(0, inv.reorder_point - inv.quantity_on_hand)
        if (gap === 0) continue // already adequately stocked

        const itemCost = gap * inv.unit_cost
        candidates.push({
          ...forecast,
          sku: inv.sku,
          unit_cost: inv.unit_cost,
          quantity_on_hand: inv.quantity_on_hand,
          reorder_point: inv.reorder_point,
          gap,
          itemCost
        })
      }

      // Sort by gap descending so most urgent items are funded first
      candidates.sort((a, b) => b.gap - a.gap)

      // Greedy pass: mark items as recommended while they fit in the budget
      let running = 0
      return candidates.map(item => {
        if (running + item.itemCost <= budget.value) {
          running += item.itemCost
          return { ...item, status: 'recommended' }
        }
        return { ...item, status: 'over-budget' }
      })
    })

    const recommendedItems = computed(() =>
      recommendations.value.filter(r => r.status === 'recommended')
    )

    const totalCost = computed(() =>
      recommendedItems.value.reduce((sum, r) => sum + r.itemCost, 0)
    )

    const remainingBudget = computed(() => budget.value - totalCost.value)

    const formatCurrency = (value) =>
      value.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 })

    const placeOrder = async () => {
      submitting.value = true
      submitError.value = null
      try {
        const now = new Date()
        const delivery = new Date(now)
        delivery.setDate(delivery.getDate() + leadTimeDays.value)
        const toISO = d => d.toISOString().slice(0, 19)

        await api.createOrder({
          customer: 'Internal Restock',
          items: recommendedItems.value.map(r => ({
            sku: r.sku,
            name: r.item_name,
            quantity: r.gap,
            unit_price: r.unit_cost
          })),
          status: 'Submitted',
          order_date: toISO(now),
          expected_delivery: toISO(delivery),
          total_value: Math.round(totalCost.value * 100) / 100
        })
        submitSuccess.value = true
      } catch (err) {
        submitError.value = 'Failed to submit order. Please try again.'
        console.error('Order submission failed:', err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadData)

    return {
      loading,
      error,
      budget,
      leadTimeDays,
      recommendations,
      recommendedItems,
      totalCost,
      remainingBudget,
      submitting,
      submitSuccess,
      submitError,
      formatCurrency,
      placeOrder
    }
  }
}
</script>

<style scoped>
.controls-card {
  margin-bottom: 1.25rem;
}

.controls-row {
  display: flex;
  gap: 3rem;
  align-items: flex-end;
  flex-wrap: wrap;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.control-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.slider-row {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.budget-slider {
  width: 280px;
  accent-color: #2563eb;
  cursor: pointer;
}

.budget-value {
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
  min-width: 90px;
}

.lead-select {
  padding: 0.5rem 0.75rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  font-size: 0.938rem;
  color: #0f172a;
  background: white;
  cursor: pointer;
  outline: none;
  min-width: 130px;
}

.lead-select:focus {
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}

.summary-row {
  display: flex;
  gap: 1rem;
  margin-top: 1.25rem;
  padding-top: 1.25rem;
  border-top: 1px solid #e2e8f0;
  flex-wrap: wrap;
}

.summary-chip {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 0.625rem 1rem;
  min-width: 140px;
}

.summary-chip.chip-tight .chip-value {
  color: #dc2626;
}

.chip-label {
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: #64748b;
}

.chip-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

/* Table */
.restock-table {
  table-layout: fixed;
  width: 100%;
}

.col-sku   { width: 110px; }
.col-name  { width: auto; }
.col-num   { width: 120px; }
.col-cost  { width: 130px; }
.col-status { width: 140px; }

.row-over-budget {
  opacity: 0.45;
}

.no-items-note {
  font-size: 0.875rem;
  color: #64748b;
}

/* Action row */
.action-row {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 1rem;
  margin-top: 1rem;
}

.btn-primary {
  padding: 0.625rem 1.5rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.btn-secondary {
  padding: 0.5rem 1.125rem;
  background: white;
  color: #2563eb;
  border: 1px solid #2563eb;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-secondary:hover {
  background: #eff6ff;
}

.submit-success {
  display: flex;
  align-items: center;
  gap: 1rem;
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.75rem 1.25rem;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 500;
}

.submit-error {
  margin: 0;
  padding: 0.625rem 1rem;
}
</style>
