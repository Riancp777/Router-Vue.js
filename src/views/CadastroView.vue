<template>
    <div>
        <h4>Rota pai</h4>
        <input type="text" name="email" placeholder="E-mail"><br>
        <input type="text" name="nome" placeholder="nome"><br>
        <button>Teste!</button>
        <h4> {{parametroDaRota}}</h4>
    </div>    
</template>

<script>
export default {
    created(){
        this.parametroDaRota = this.$route.params.dado;
    },
    data(){
        return {
            parametroDaRota: "Nada"
        }
    }
}



</script>