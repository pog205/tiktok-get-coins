<template>
  <div class="container-fluid px-2 px-sm-3 px-md-4 px-lg-5">
    <div class="row justify-content-center">
      <div class="col-12 col-sm-10 col-md-8 col-lg-6 col-xl-5 mx-0 px-0 py-1">
        <div
          class="card shadow-sm border-0 rounded-0 bg-light bg-opacity-75 hover-lift"
        >
          <div class="card-body d-flex align-items-center p-3 p-sm-4">
            <!-- TikTok Icon -->
            <div class="flex-shrink-0 me-3">
              <img
                :src="logoUrl"
                alt="TikTok Logo"
                class="rounded-circle object-fit-contain tiktok-icon"
                width="48"
                height="48"
              />
            </div>

            <!-- Balance Info -->
            <div class="flex-grow-1">
              <div class="d-flex align-items-center text-muted small mb-1">
                {{ label }}
              </div>
              <div class="fw-bold text-dark balance-amount">
                <img
                  src="../img/coin-tiktok.png"
                  alt="TikTok Coin"
                  width="24"
                  height="24"
                  class="me-2 coin-icon"
                />
                {{ formatNumber(balance) }}
              </div>
            </div>

            <!-- Dropdown Button -->
            <div class="flex-shrink-0">
              <button
                class="btn btn-link text-muted p-2 border-0 dropdown-toggle-custom"
                @click="$emit('toggle-dropdown')"
                type="button"
              >
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
                  <path
                    d="M6 9L12 15L18 9"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import logoUrl from "../img/logo.png";

// Props definition với default values
defineProps({
  balance: {
    type: Number,
    required: true,
  },
  username: {
    type: String,
    required: true,
  },
  label: {
    type: String,
    default: "Recharge",
  },
});

// Emits definition
defineEmits(["toggle-dropdown"]);

// Helper functions
const formatNumber = (num) => {
  return num.toLocaleString();
};
</script>

<style scoped>
/* Custom Bootstrap enhancements */
.hover-lift {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.hover-lift:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15) !important;
}

.tiktok-icon {
  transition: transform 0.3s ease;
  color: #333 !important;
}

.dropdown-toggle-custom {
  transition: transform 0.2s ease;
}

.dropdown-toggle-custom:hover {
  transform: rotate(180deg);
}

.dropdown-toggle-custom:focus {
  box-shadow: none !important;
}

/* Responsive adjustments for Bootstrap */
@media (max-width: 575.98px) {
  .tiktok-icon {
    width: 40px !important;
    height: 40px !important;
  }

  .balance-amount {
    font-size: 1rem !important;
  }

  .card-body {
    padding: 0.75rem !important;
  }
}

@media (min-width: 576px) and (max-width: 767.98px) {
  .tiktok-icon {
    width: 44px !important;
    height: 44px !important;
  }

  .balance-amount {
    font-size: 1.1rem !important;
  }
}

@media (min-width: 768px) and (max-width: 991.98px) {
  .balance-amount {
    font-size: 1.25rem !important;
  }
}

@media (min-width: 992px) and (max-width: 1199.98px) {
  .tiktok-icon {
    width: 52px !important;
    height: 52px !important;
  }

  .balance-amount {
    font-size: 1.375rem !important;
  }
}

@media (min-width: 1200px) {
  .tiktok-icon {
    width: 56px !important;
    height: 56px !important;
  }

  .balance-amount {
    font-size: 1.5rem !important;
  }

  .card-body {
    padding: 1.5rem !important;
  }
}

/* TikTok Theme Colors */
.bg-tiktok-gradient {
  background: linear-gradient(
    135deg,
    rgba(255, 0, 80, 0.05),
    rgba(255, 255, 255, 0.95)
  ) !important;
}

.text-tiktok {
  color: #ff0050 !important;
}

.border-tiktok {
  border-color: rgba(255, 0, 80, 0.2) !important;
}

/* Coin Icon Enhancements */
.coin-icon {
  object-fit: contain;
  transition: transform 0.3s ease;
  filter: brightness(1.2) saturate(1.4) hue-rotate(15deg) contrast(1.1);
}


/* Responsive coin icon sizes */
@media (max-width: 575.98px) {
  .coin-icon {
    width: 20px !important;
    height: 20px !important;
  }
}

@media (min-width: 576px) and (max-width: 767.98px) {
  .coin-icon {
    width: 22px !important;
    height: 22px !important;
  }
}

@media (min-width: 992px) and (max-width: 1199.98px) {
  .coin-icon {
    width: 26px !important;
    height: 26px !important;
  }
}

@media (min-width: 1200px) {
  .coin-icon {
    width: 28px !important;
    height: 28px !important;
  }
}
</style>
