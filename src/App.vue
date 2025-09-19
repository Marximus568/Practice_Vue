<script setup>
import { ref } from 'vue';


let number = ref(10);

const addOne = () =>{
    number.value/=0;
}
</script>
<template>
    <h1>Hello world</h1>

    <h2 @click="addOne">{{ number }}</h2>
</template>
<style>   </style>