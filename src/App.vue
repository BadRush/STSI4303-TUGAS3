<template>
  <div class="container">

    <!-- REFRESH BUTTON -->
    <button class="btn" @click="fetchData">Refresh</button>

    <!-- DATA CARD LIST -->
    <div class="list-container">
      <div 
        class="card"
        v-for="coin in coins"
        :key="coin.id"
      >
        <div class="left">
          <p class="rank">Rank {{ coin.rank }}</p>
          <p class="name">{{ coin.name }}</p>
        </div>
        <div class="right">
          <p class="symbol">{{ coin.symbol }}</p>
          <p class="price">USD {{ coin.price_usd }}</p>
        </div>
      </div>
    </div>

    <!-- PAGINATION -->
    <div class="pagination">
      <button 
        class="nav-btn"
        :disabled="page === 1"
        @click="prevPage"
      >
        Prev
      </button>

      <span class="page-number">Page {{ page }}</span>

      <button 
        class="nav-btn"
        @click="nextPage"
      >
        Next
      </button>
    </div>

  </div>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return {
      coins: [],
      page: 1,
      limit: 7,
    };
  },
  mounted() {
    this.fetchData();
  },
  methods: {
    async fetchData() {
      const start = (this.page - 1) * this.limit;

      try {
        const res = await axios.get(
          `https://api.coinlore.net/api/tickers/?start=${start}&limit=${this.limit}`
        );
        this.coins = res.data.data;
      } catch (err) {
        console.error(err);
      }
    },

    nextPage() {
      this.page++;
      this.fetchData();
    },

    prevPage() {
      if (this.page > 1) {
        this.page--;
        this.fetchData();
      }
    }
  },
};
</script>

<style>
/* CONTAINER */
.container {
  max-width: 420px;
  margin: auto;
  padding: 18px;
}

/* BUTTON */
.btn {
  width: 55%;
  background: #2e78ff;
  color: white;
  padding: 12px;
  border: none;
  border-radius: 8px;
  margin: 10px auto 20px auto;
  display: block;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.2s ease;
}

.btn:hover {
  background: #1f63d6;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0,0,0,0.25);
}

.btn:active {
  transform: scale(0.97);
}

/* CARD */
.card {
  display: flex;
  justify-content: space-between;
  background: #ffefc5;
  padding: 15px;
  margin-bottom: 12px;
  border-radius: 10px;
  transition: 
    transform 0.2s ease,
    box-shadow 0.2s ease,
    background 0.2s ease;
}

.card:hover {
  transform: translateY(-3px);
  box-shadow: 0px 6px 12px rgba(0,0,0,0.18);
  background: #ffe7a3;
  cursor: pointer;
}

.card:active {
  transform: scale(0.97);
}

/* TEXT */
.left p,
.right p {
  margin: 2px 0;
}

.rank {
  font-size: 14px;
  color: #777;
}

.name {
  font-size: 18px;
  font-weight: 700;
}

.symbol {
  text-align: right;
  font-size: 16px;
  font-weight: 600;
  color: #333;
}

.price {
  text-align: right;
  color: #2e78ff;
  font-weight: 700;
}

/* PAGINATION */
.pagination {
  margin-top: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav-btn {
  padding: 8px 16px;
  background: #2e78ff;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: 0.2s ease;
}

.nav-btn:hover:not(:disabled) {
  background: #1f63d6;
  transform: translateY(-2px);
}

.nav-btn:disabled {
  background: #9bb7f0;
  cursor: not-allowed;
}

.page-number {
  font-weight: bold;
  font-size: 16px;
}
</style>
