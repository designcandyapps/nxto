<script setup lang="ts">
const {data:page}=await useAsyncData('index',()=>queryContent('/').findOne());
useSeoMeta({titleTemplate:'',title:page.value.title,ogTitle:page.value.title,description:page.value.description,ogDescription:page.value.description});
//onMounted(()=>{
  //setTimeout(function(){
    //const prompt=document.querySelector("#prompt");
    //document.querySelector("h1").innerText="Test";
    //prompt.value=document.querySelector("h1").innerText;
    //alert("PR: "+prompt.value);
  //},600)
//});
</script>

<template>
  <span id="response" v-if="response" style="border:2px solid green;">{{response}}</span>
  <!--span class="zg">
    <input id="prompt" v-model="prompt" style="border:2px solid red;">
    <span id="response" v-if="response">{{response}}</span>
  </span-->
  <ULandingHero v-if="page.hero" v-bind="page.hero">
    <template #title><MDC :value="page.hero.title" /></template><MDC :value="page.hero.code" class="prose prose-primary dark:prose-invert mx-auto" />
  </ULandingHero>
</template>

<script lang="ts">
export default{
  data(){return{prompt:"",response:null}},
  mounted(){
    //this.send()
  },
  methods:{
    async send(){
      const response=await fetch("/api/chat",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({prompt:document.querySelector("#prompt").value})});
      const data=await response.json();
      this.response=data.reply;
      //alert("RES01: "+JSON.stringify(data));
      //alert("RES01a: "+this.response);
      //console.log(data.message.content);
      //document.querySelector("#h1n").innerText=this.response;
    },
  },
}
</script>
