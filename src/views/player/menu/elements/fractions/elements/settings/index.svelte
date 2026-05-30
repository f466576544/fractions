<script>
    import { translateText } from 'lang'
    import { executeClientToGroup, executeClientAsyncToGroup } from 'api/rage'

    export let settings = {};

    let vehicles = [];
    let ranks = [];
    let selectedRank = null;
    let searchText = "";

    const getVehicles = () => {
        executeClientToGroup('vehiclesLoad')
    }

    const getVehiclesData = (data1, _vehicles) => {
        if (_vehicles && typeof _vehicles === "string")
            vehicles = JSON.parse(_vehicles);
    }

    const getRanks = () => {
        executeClientAsyncToGroup("getRanks").then((result) => {
            if (result && typeof result === "string")
                ranks = JSON.parse(result);
        });
    }

    import { addListernEvent } from "api/functions";
    addListernEvent("table.vehicles", getVehiclesData);
    addListernEvent("table.ranks", getRanks);

    getVehicles();
    getRanks();

    const onUpVehicleRank = (number) => {
        executeClientToGroup('upVehicleRank', number);
    }

    const onDownVehicleRank = (number) => {
        executeClientToGroup('downVehicleRank', number);
    }

    const onGps = (number) => {
        executeClientToGroup('gps', number);
    }

    const onEvacuation = (number) => {
        executeClientToGroup('evacuation', number);
    }

    const onSelectRank = (rank) => {
        selectedRank = rank;
    }

    const onEditRank = (rank) => {
        // Открыть форму редактирования доступа ранга
    }

    let filteredVehicles = [];
    $: {
        if (searchText) {
            filteredVehicles = vehicles.filter(v => 
                v.model.toLowerCase().includes(searchText.toLowerCase()) ||
                v.number.toLowerCase().includes(searchText.toLowerCase())
            );
        } else {
            filteredVehicles = vehicles;
        }
    }
</script>

<div class="settings__container">
    <div class="settings__left">
        <div class="settings__header">
            <h3>{translateText('player1', 'Управление транспортом')}</h3>
            <div class="search__box">
                <input 
                    type="text" 
                    placeholder={translateText('player1', 'Поиск машины')}
                    bind:value={searchText}
                    class="search__input"
                >
            </div>
        </div>

        <div class="vehicles__list_header">
            <div class="vh-col-number">{translateText('player1', 'Номер')}</div>
            <div class="vh-col-rank">{translateText('player1', 'Доступ ранга')}</div>
            <div class="vh-col-actions">{translateText('player1', 'Действия')}</div>
        </div>

        <div class="vehicles__list">
            {#each filteredVehicles as vehicle}
                <div class="vehicle__row">
                    <div class="vh-col-number">{vehicle.number}</div>
                    <div class="vh-col-rank">{vehicle.rankName}</div>
                    <div class="vh-col-actions">
                        {#if settings.vehicleRankManage}
                            <button class="vh-btn up" on:click={() => onUpVehicleRank(vehicle.number)} title="Повысить ранг">
                                <span class="fractionsicon-up"></span>
                            </button>
                            <button class="vh-btn down" on:click={() => onDownVehicleRank(vehicle.number)} title="Понизить ранг">
                                <span class="fractionsicon-down"></span>
                            </button>
                        {/if}
                        <button class="vh-btn gps" on:click={() => onGps(vehicle.number)} title="GPS метка">
                            <span class="fractionsicon-gps"></span>
                        </button>
                        <button class="vh-btn home" on:click={() => onEvacuation(vehicle.number)} title="Вернуть на базу">
                            <span class="fractionsicon-home"></span>
                        </button>
                    </div>
                </div>
            {/each}
        </div>
    </div>

    <div class="settings__right">
        <div class="settings__header">
            <h3>{translateText('player1', 'Управление рангами')}</h3>
        </div>

        <div class="ranks__list">
            {#each ranks as rank}
                <div 
                    class="rank__item" 
                    class:active={selectedRank?.uuid === rank.uuid}
                    on:click={() => onSelectRank(rank)}
                >
                    <div class="rank__info">
                        <span class="rank__name">{rank.name}</span>
                        <span class="rank__level">#{rank.level}</span>
                    </div>
                    <button 
                        class="rank__edit_btn" 
                        on:click|stopPropagation={() => onEditRank(rank)}
                        title="Редактировать доступ"
                    >
                        <span class="fractionsicon-pencil"></span>
                    </button>
                </div>
            {/each}
        </div>
    </div>
</div>

<style lang="sass">
    @import '@/views/assets/css/main.sass'

    .settings__container
        display: grid
        grid-template-columns: 1fr 1fr
        @include fluid("gap", 24)
        width: 100%
        height: 100%
        @include fluid("padding", 24)

    .settings__left,
    .settings__right
        display: flex
        flex-direction: column
        @include fluid("gap", 16)

    .settings__header
        h3
            @include fluid("font-size", 18)
            font-family: 'TTNorms-Bold'
            color: #FFFFFF
            font-weight: bold
            margin: 0

    .search__box
        margin-top: auto

    .search__input
        width: 100%
        background: rgba(255, 255, 255, 0.1)
        color: #FFFFFF
        @include fluid("padding", 8, 12)
        @include fluid("border-radius", 4)
        border: 1px solid rgba(255, 255, 255, 0.1)
        font-family: 'TTNorms-Regular'
        @include fluid("font-size", 12)
        outline: none

        &:focus
            border-color: #5CC48B

        &::placeholder
            color: #869199

    .vehicles__list_header
        display: grid
        grid-template-columns: 1fr 1fr 1fr
        @include fluid("gap", 12)
        @include fluid("padding-bottom", 12)
        border-bottom: 1px solid rgba(255, 255, 255, 0.1)

        div
            @include fluid("font-size", 11)
            color: #869199
            font-family: 'TTNorms-Medium'
            font-weight: 500
            text-transform: uppercase

    .vehicles__list,
    .ranks__list
        flex: 1
        overflow-y: auto
        @include fluid("padding-right", 8)

        &::-webkit-scrollbar
            @include fluid("width", 4)

        &::-webkit-scrollbar-thumb
            background: #5CC48B
            @include fluid("border-radius", 2)

    .vehicle__row
        display: grid
        grid-template-columns: 1fr 1fr 1fr
        @include fluid("gap", 12)
        @include fluid("padding", 10, 12)
        @include fluid("margin-bottom", 8)
        background: rgba(255, 255, 255, 0.05)
        @include fluid("border-radius", 4)
        align-items: center

        div
            @include fluid("font-size", 12)
            color: #FFFFFF
            font-family: 'TTNorms-Medium'

    .vh-col-actions
        display: flex
        @include fluid("gap", 4)
        justify-content: flex-end

    .vh-btn
        @include fluid("width", 24)
        @include fluid("height", 24)
        display: flex
        align-items: center
        justify-content: center
        background: #1E262F
        @include fluid("border-radius", 3)
        border: none
        cursor: pointer
        color: #FFFFFF
        @include fluid("font-size", 10)
        transition: all 0.3s ease

        &:hover
            background: #3D444B

        &.up:hover
            background: #5CC48B

        &.down:hover
            background: #FB4F69

        &.gps:hover
            background: #FFA500

        &.home:hover
            background: #9370DB

    .rank__item
        background: rgba(255, 255, 255, 0.05)
        @include fluid("padding", 12, 16)
        @include fluid("margin-bottom", 8)
        @include fluid("border-radius", 4)
        display: flex
        justify-content: space-between
        align-items: center
        cursor: pointer
        transition: all 0.3s ease

        &:hover
            background: rgba(255, 255, 255, 0.1)

        &.active
            background: rgba(92, 196, 139, 0.2)
            border-left: 3px solid #5CC48B
            @include fluid("padding-left", 13)

    .rank__info
        display: flex
        flex-direction: column
        @include fluid("gap", 4)

    .rank__name
        @include fluid("font-size", 14)
        font-family: 'TTNorms-Medium'
        color: #FFFFFF
        font-weight: bold

    .rank__level
        @include fluid("font-size", 10)
        color: #869199

    .rank__edit_btn
        @include fluid("width", 28)
        @include fluid("height", 28)
        display: flex
        align-items: center
        justify-content: center
        background: rgba(255, 165, 0, 0.2)
        @include fluid("border-radius", 4)
        border: none
        cursor: pointer
        color: #FFA500
        @include fluid("font-size", 14)
        transition: all 0.3s ease

        &:hover
            background: #FFA500
            color: white
</style>