<template>
    <div class="card">
      <h2>{{ purity }} GOLD CALCULATOR</h2>
      <h4>{{ purity }} Please input the gold gram/s you have.</h4>
      <p>Gold Rate: ₱{{ rate }} / gram</p>
  
      <label>Grams</label>
      <input type="number" v-model.number="grams" />
  
      <button @click="calculate">Calculate</button>
  
      <div v-if="receipt" class="receipt">
        <hr />
        <p><strong>Breakdown for your gold</strong></p>
        <p>Gold Price: ₱{{ goldPrice.toFixed(2) }}</p>
        <p>Making Charge: ₱{{ makingCharge.toFixed(2) }}</p>
        <p>Subtotal: ₱{{ subtotal.toFixed(2) }}</p>
        <p>VAT (12%): ₱{{ vat.toFixed(2) }}</p>
        <hr />
        <p><strong>Total: ₱{{ total.toFixed(2) }}</strong></p>
      </div>
    </div>
  </template>
  
  <script>
  export default {
    props: {
      purity: String,
      rate: Number
    },
    data() {
      return {
        grams: 0,
        receipt: false,
        goldPrice: 0,
        makingCharge: 0,
        subtotal: 0,
        vat: 0,
        total: 0
      };
    },
    methods: {
      calculate() {
        this.goldPrice = this.rate * this.grams;
        this.makingCharge = this.goldPrice * 0.03;
        this.subtotal = this.goldPrice + this.makingCharge;
        this.vat = this.subtotal * 0.12;
        this.total = this.subtotal + this.vat;
        this.receipt = true;
      }
    }
  };
  </script>
  
  <style scoped>
  .receipt {
    margin-top: 15px;
    font-size: 14px;
  }
  </style>

  
  