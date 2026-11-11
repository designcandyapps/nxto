<script setup lang="ts">
const {data:page}=await useAsyncData('index',()=>queryContent('/').findOne())
useSeoMeta({titleTemplate:'',title:page.value.title,ogTitle:page.value.title,description:page.value.description,ogDescription:page.value.description})
const prompt=ref(""); //document.querySelector("#prompt");
onMounted(()=>{
  //setTimeout(function(){
    //alert(document.querySelector("h1"));
    document.querySelector("h1").innerText="Test";
    prompt.value=document.querySelector("h1").innerText;
    alert("PR: "+prompt.value);
  //},600)
});
</script>

<template>
  <ULandingHero v-if="page.hero" v-bind="page.hero">
    <template #title><MDC :value="page.hero.title" /></template><MDC :value="page.hero.code" class="prose prose-primary dark:prose-invert mx-auto" />
  </ULandingHero>
  <span class="g">
    <input id="prompt" v-model="prompt" style="border:2px solid red;">
    <span id="response" v-if="response">{{response}}</span>
  </span>
</template>

<script lang="ts">
export default{
  data(){return{prompt:"",response:null}},
  mounted(){
    //setTimeout(function(){
      this.send()
    //},1300)
  },
  methods:{
    async send(){
      //alert(prompt.value);
      //console.log
      //alert(data.message.content);
      const response=await fetch("/api/chat",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({message:document.querySelector("#prompt").value})});
      const data=await response.json();
      this.response=data.reply;
      alert("RES01: "+JSON.stringify(data));
      //alert("RES01a: "+this.response);
      //document.querySelector("#h1n").innerText=this.response;
    },
  },
}
</script>
