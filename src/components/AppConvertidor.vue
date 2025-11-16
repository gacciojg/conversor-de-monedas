<template>
    <div class="container pt-3">
        <div class="row">
            <div class="col-lg-12">
                <div class="mb-3">
    <label for="Cantidad" class="form-label">Ingrese Cantidad</label>
    <input type="number" class="form-control form-control-lg" v-model="cantidad" v-on:keyup="convertirMoneda" id="Cantidad" placeholder="Ingrese Cantidad...">
  </div>
            </div>
        </div>
        <div class="row">
            <div class="col-lg-6">
                <div class="mb-3">
    <label for="tengo" class="form-label">Tengo:</label>
    <select class="form-control form-control-lg" id="tengo" v-model="tengo" v-on:change="convertirMoneda">
        <option v-for="(moneda, index) in monedas" v-bind:key="index">
            {{ moneda }}
        </option>
    </select>
  </div>
            </div>
            <div class="col-lg-6">
                <div class="mb-3">
    <label for="quiero" class="form-label">Quiero:</label>
    <select class="form-control form-control-lg" id="quiero" v-model="quiero" v-on:change="convertirMoneda">
        <option v-for="(moneda, index) in monedas" v-bind:key="index">
            {{ moneda }}
        </option>
    </select>
  </div>
            </div>
            </div>
            <div class="text-center pt-3"><h5>
                 <span class="badge badge-success"> {{ cantidad }} {{ tengo }}</span>
                <span class="badge badge-dark"> SON</span>
                 <span class="badge badge-success"> {{ total }} {{ quiero }}</span>
            </h5>
            </div>
        </div>
</template>

<script>


export default {
  data(){
    return{
        monedas: ['USD', 'EURO', 'LIBRA'],
        cantidad: 0,
        tengo: 'USD',
        quiero: 'EURO',
        total: 0
    }
  },
  methods:{
    convertirMoneda(){
        switch(this.tengo){
            case 'USD':
                if(this.quiero === 'USD'){
                    this.total = this.cantidad;
                }
                if(this.quiero === 'EURO'){
                    this.total = this.cantidad * 0.86;
                }
                if(this.quiero === 'LIBRA'){
                    this.total = this.cantidad * 0.76;
                }
                break;
            case 'EURO':
                if(this.quiero === 'EURO'){
                    this.total = this.cantidad;
                }
                if(this.quiero === 'USD'){
                    this.total = this.cantidad * 1.16;
                }
                if(this.quiero === 'LIBRA'){
                    this.total = this.cantidad * 0.88;
                }
                break;
            case 'LIBRA':
            if(this.quiero === 'EURO'){
                    this.total = this.cantidad * 1.13;
                }
                if(this.quiero === 'USD'){
                    this.total = this.cantidad * 1.32;
                }
                if(this.quiero === 'LIBRA'){
                    this.total = this.cantidad;
                }
                break;
            }
    }
    
  }
}
</script>

<style scoped>
    label{
        font-weight: 700;
        font-size: 130%;
    }

    .badge{
        margin: 2px;
        font-size: 150%;
    }
</style>