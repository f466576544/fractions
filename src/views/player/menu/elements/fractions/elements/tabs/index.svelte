<script>
    import { translateText } from 'lang'
    import './main.sass'
    import { executeClientToGroup, executeClientAsyncToGroup } from 'api/rage'

    export let selectView;

    import Members from './members/index.svelte'
    import News from './news/index.svelte'
    import Management from './management/index.svelte'
    import Settings from './settings/index.svelte'

    let tableInfo = {};
    let settings = {};

    const onTableInfo = (json) => {
        tableInfo = JSON.parse(json);
    }

    const getSettings = () => {
        executeClientAsyncToGroup("getSettings").then((result) => {
            if (result && typeof result === "string")
                settings = JSON.parse(result);
        });
    }

    import { addListernEvent } from "api/functions";
    addListernEvent("table.tableInfo", onTableInfo)
    
    getSettings();

    let selectedTab = "members";

    const onSelectTab = (tab) => {
        selectedTab = tab;
    }

</script>

<div class="fractions__tabs">
    <div class="fractions__tabs_header">
        <div 
            class="fractions__tabs_item" 
            class:active={selectedTab === 'members'}
            on:click={() => onSelectTab('members')}
        >
            <span class="fractionsicon-members"></span>
            <span>{translateText('player1', 'Участники')}</span>
        </div>
        <div 
            class="fractions__tabs_item" 
            class:active={selectedTab === 'news'}
            on:click={() => onSelectTab('news')}
        >
            <span class="fractionsicon-news"></span>
            <span>{translateText('player1', 'Новости')}</span>
        </div>
        <div 
            class="fractions__tabs_item" 
            class:active={selectedTab === 'management'}
            on:click={() => onSelectTab('management')}
        >
            <span class="fractionsicon-settings"></span>
            <span>{translateText('player1', 'Управление')}</span>
        </div>
        <div 
            class="fractions__tabs_item" 
            class:active={selectedTab === 'settings'}
            on:click={() => onSelectTab('settings')}
        >
            <span class="fractionsicon-rank"></span>
            <span>{translateText('player1', 'Настройки')}</span>
        </div>
        <div class="fractions__tabs_close">
            <span class="fractionsicon-close"></span>
        </div>
    </div>

    <div class="fractions__tabs_content">
        {#if selectedTab === 'members'}
            <Members {settings} />
        {:else if selectedTab === 'news'}
            <News {settings} />
        {:else if selectedTab === 'management'}
            <Management {settings} />
        {:else if selectedTab === 'settings'}
            <Settings {settings} />
        {/if}
    </div>
</div>
