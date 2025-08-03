<script lang="ts">




    import Header from "./header.svelte";

let formState=$state({
    name:"",
    birthday:"",
    answers:{},
    step:0,
    error:''
})


const QUESTIONS=[
    {
        question:"What is your name ?",
        id:"name",
        type:"text"
        
    },
    {
        question:"What is your birthday ?",
         id:"birthday",
        type:"date"
        
       
    },
    {
        question:"What is your favorite color ?",
         id:"color",
        type:"color"
        
       
    },
]


function nextStep(id:string){
    if(formState.answers[id]){
        formState.step+=1
        formState.error=""

    }else{
         formState.error="Please fill out the form."

    }
}


// $effect(()=>{

//     console.info("i will run once")


    
// })


$effect(()=>{

console.info("step ",formState.step)



})
</script>

<main>
<Header name={formState.answers.name}>

</Header>

{#if formState.step+1 > QUESTIONS.length}
<p>Thanks for your answers</p>
{:else}
<p>Step:  {formState.step+1}</p>
{/if}



<!-- {JSON.stringify(formState)} -->

{#each QUESTIONS as question,index (question.id)}
{#if formState.step===index}
{@render formStep(question)}
{/if}
{/each}

{#if formState.error}
<p class="error">{formState.error}</p>
{/if}
</main>

{#snippet formStep({question ,id,type}:{
    type:string,
    id:string,
    question:string
})}

<article> 
<div>
    <label for={id} >{question}</label>
    <input {id} {type} bind:value={formState.answers[id]}/>
</div>
<button onclick={()=>nextStep(id)}>Next</button>
</article>  
{/snippet}



<style>
    .error{
        color: red;
    }
</style>