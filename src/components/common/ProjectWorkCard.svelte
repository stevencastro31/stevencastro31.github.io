<script>
    import { onMount } from 'svelte'
    import { PROJECT_WORK_DATA } from '../objects/ProjectWorkData';   
	import SourceButton from './SourceButton.svelte';

    let isActive = $state();
    const images = $derived(PROJECT_WORK_DATA.map((data) => data.background));
    let items = ['idx0', 'idx1', 'idx2', 'idx3', 'idx4']

    onMount(() => { isActive = items[0] });
</script>

<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_static_element_interactions -->

<div class="container">
    {#each PROJECT_WORK_DATA as info, index (index)}
        <div class="panel" class:active={isActive === items[index]} style="background-image: url({images[index]})" onclick={() => isActive = items[index]}>
            {#if info.url}
                <a href={info.url} target="_blank" rel="noopener noreferrer">
                    <h3 class="bg-white h-fit overflow-hidden text-left text-lg md:text-2xl text-black px-6 py-1 select-none hover:underline cursor-pointer">
                        {info.name}
                    </h3>
                </a>
            {:else}
                <h3 class="bg-white h-fit overflow-hidden text-left text-lg md:text-2xl text-black px-6 py-1 select-none">
                    {info.name}
                </h3>
            {/if}
            <div class="source">
                {#if info.source}
                    <SourceButton source={info.source}/>
                {/if}
            </div>
        </div>
    {/each}
</div>

<style>
    .panel {
        background-size: cover;
        background-position: center;
        background-repeat: no-repeat;
        height: 24rem;
        border-radius: 32px;
        border: solid 2px white;
        color: #fff;
        cursor: pointer;
        flex: 0.5;
        margin: 10px;
        padding: 1rem;
        position: relative;
        -webkit-transition: all 700ms ease-in;
    }

    .panel.active {
        flex: 3;   
        right: -1px;
        bottom: -1px;
    }

    .panel h3 {
        position: absolute;
        border-bottom-left-radius: 32px;
        border-top-right-radius: 32px;
        border-bottom-right-radius: 20px;
        bottom: -1px;
        left: -1px;
        margin: 0;
        opacity: 0;
        font-weight: 500;
        width: 0%;
    }

    .panel.active h3 {
        width: fit-content;
        opacity: 1;
        transition: opacity 0.3s ease-in 0.4s;
        transition-delay: 0.7s;
    }

    .source {
        position: absolute;
        pointer-events: none;
        opacity: 0;
        top: 16px;
        right: 16px;
    }

    .panel.active div.source {
        opacity: 1;
        transition: opacity 0.3s ease-in 0.4s;
        pointer-events: auto;
    }

    @media (max-width: 480px) {
        .panel:nth-of-type(5),
        .panel:nth-of-type(6) {
            display: none;
        }
    }


    /* Desktop: horizontal */
    .container {
        display: flex;
        flex-direction: row;
    }

    /* Mobile: vertical */
    @media (max-width: 768px) {
        .container {
            flex-direction: column;
        }

        .panel {
            flex: 1;
            width: auto;
            height: 200px;
        }

        .panel.active {
            flex: 5;
        }
    }
</style>