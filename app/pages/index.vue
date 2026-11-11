<script setup lang="ts">
const {data:page}=await useAsyncData('index',()=>queryContent('/').findOne())
useSeoMeta({titleTemplate:'',title:page.value.title,ogTitle:page.value.title,description:page.value.description,ogDescription:page.value.description})
onMounted(()=>{
  setTimeout(function(){
    const pr=document.querySelector("#pr").value;
    const prompt=document.querySelector("#prompt").value;
    alert("PR: "+pr);
    alert("PROMPT: "+prompt);
  },600)
});
</script>

<template>
  <ULandingHero v-if="page.hero" v-bind="page.hero">
    <span class="g"><h1>Headline</h1>
      <input id="prompt" v-model="prompt" style="border:2px solid red;">
<span id="response" v-if="response">{{response}}</span>
    </span>
    <template #title><MDC :value="page.hero.title" /></template><MDC :value="page.hero.code" class="prose prose-primary dark:prose-invert mx-auto" />
  </ULandingHero>
  <ULandingSection :title="page.features.title" :links="page.features.links"><UPageGrid><ULandingCard v-for="(item,index) of page.features.items" :key="index" v-bind="item" /></UPageGrid></ULandingSection>
  <ULandingSection :title="page.lower.title" :links="page.lower.links"><UPageGrid><ULandingCard v-for="(item,index) of page.lower.items" :key="index" v-bind="item" /></UPageGrid></ULandingSection>
</template>

<script lang="ts">
export default{
  data(){return{prompt:"",response:null}},
  mounted(){
    setTimeout(function(){
      this.send()
    },300)
  },
  methods:{
    async send(){
      const response=await fetch("/api/chat",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({message:document.querySelector("#pr").value})});
      const data=await response.json();
      this.response=data.reply;
      alert("RES01: "+JSON.stringify(data));
      //alert("RES01a: "+this.response);
      //console.log(data.message.content);
      document.querySelector("#h1n").innerText=this.response;
    },
  },
}
</script>
