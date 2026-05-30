<script>
    import { translateText } from 'lang'
    import { executeClientToGroup, executeClientAsyncToGroup } from 'api/rage'

    export let settings = {};

    let bankAmount = 0;
    let warehouseStatus = false;
    let craftStatus = false;

    const getBank = () => {
        executeClientAsyncToGroup("getBank").then((result) => {
            if (result && typeof result === "number")
                bankAmount = result;
        });
    }

    const getWarehouseStatus = () => {
        executeClientAsyncToGroup("getWarehouseStatus").then((result) => {
            warehouseStatus = result;
        });
    }

    const getCraftStatus = () => {
        executeClientAsyncToGroup("getCraftStatus").then((result) => {
            craftStatus = result;
        });
    }

    import { addListernEvent } from "api/functions";
    addListernEvent("table.bank", getBank);
    addListernEvent("table.warehouseStatus", getWarehouseStatus);
    addListernEvent("table.craftStatus", getCraftStatus);

    getBank();
    getWarehouseStatus();
    getCraftStatus();

    const onToggleWarehouse = () => {
        executeClientToGroup('toggleWarehouse');
    }

    const onToggleCraft = () => {
        executeClientToGroup('toggleCraft');
    }

    const onAddNews = () => {
        // Открыть форму добавления новости
    }
</script>

<div class="management__container">
    <div class="management__left">
        <div class="management__section">
            <div class="section__icon">💰</div>
            <div class="section__title">{translateText('player1', 'Банк организации')}</div>
            <div class="bank__amount">${bankAmount.toLocaleString()}</div>
        </div>

        <div class="management__section">
            <div class="section__label">{translateText('player1', 'Склад')}</div>
            {#if settings.warehouseManage}
                <button 
                    class="toggle__btn" 
                    class:open={warehouseStatus}
                    on:click={onToggleWarehouse}
                >
                    {warehouseStatus ? translateText('player1', 'Закрыть') : translateText('player1', 'Открыть')}
                </button>
            {/if}
        </div>

        <div class="management__section">
            <div class="section__label">{translateText('player1', 'Крафт')}</div>
            {#if settings.craftManage}
                <button 
                    class="toggle__btn" 
                    class:open={craftStatus}
                    on:click={onToggleCraft}
                >
                    {craftStatus ? translateText('player1', 'Закрыть') : translateText('player1', 'Открыть')}
                </button>
            {/if}
        </div>
    </div>

    <div class="management__right">
        <div class="management__news_section">
            <div class="section__title">{translateText('player1', 'Новости')}</div>
            <div class="news__form_group">
                <input 
                    type="text" 
                    placeholder={translateText('player1', 'Заголовок')}
                    class="news__input"
                >
            </div>
            <div class="news__form_group">
                <textarea 
                    placeholder={translateText('player1', 'Текст')}
                    class="news__textarea"
                ></textarea>
            </div>
            <button class="create__btn" on:click={onAddNews}>
                {translateText('player1', 'Создать')}
            </button>
        </div>
    </div>
</div>

<style lang="sass">
    @import '@/views/assets/css/main.sass'

    .management__container
        display: grid
        grid-template-columns: 1fr 1fr
        @include fluid("gap", 24)
        width: 100%
        height: 100%
        @include fluid("padding", 24)

    .management__left
        display: flex
        flex-direction: column
        @include fluid("gap", 16)

    .management__section
        background: rgba(255, 255, 255, 0.05)
        @include fluid("border-radius", 8)
        @include fluid("padding", 20)
        display: flex
        flex-direction: column
        @include fluid("gap", 12)

    .section__icon
        @include fluid("font-size", 32)

    .section__title
        @include fluid("font-size", 18)
        font-family: 'TTNorms-Bold'
        color: #FFFFFF
        font-weight: bold

    .section__label
        @include fluid("font-size", 12)
        color: #869199
        font-family: 'TTNorms-Medium'
        text-transform: uppercase

    .bank__amount
        @include fluid("font-size", 36)
        font-family: 'TTNorms-Bold'
        color: #5CC48B
        font-weight: bold

    .toggle__btn
        background: rgba(255, 255, 255, 0.2)
        color: #FFFFFF
        @include fluid("padding", 8, 16)
        @include fluid("border-radius", 6)
        border: none
        cursor: pointer
        font-family: 'TTNorms-Medium'
        @include fluid("font-size", 12)
        transition: all 0.3s ease

        &.open
            background: #5CC48B
            color: white

        &:hover
            opacity: 0.8

    .management__right
        display: flex
        flex-direction: column

    .management__news_section
        background: rgba(255, 255, 255, 0.05)
        @include fluid("border-radius", 8)
        @include fluid("padding", 20)
        display: flex
        flex-direction: column
        @include fluid("gap", 16)

    .news__form_group
        display: flex
        flex-direction: column
        @include fluid("gap", 8)

    .news__input,
    .news__textarea
        background: rgba(255, 255, 255, 0.1)
        color: #FFFFFF
        border: 1px solid rgba(255, 255, 255, 0.1)
        @include fluid("padding", 12, 16)
        @include fluid("border-radius", 6)
        font-family: 'TTNorms-Regular'
        @include fluid("font-size", 12)
        outline: none
        transition: all 0.3s ease

        &:focus
            border-color: #5CC48B
            background: rgba(92, 196, 139, 0.1)

        &::placeholder
            color: #869199

    .news__textarea
        @include fluid("min-height", 80)
        resize: vertical

    .create__btn
        background: #FF8C00
        color: white
        @include fluid("padding", 12, 16)
        @include fluid("border-radius", 6)
        border: none
        cursor: pointer
        font-family: 'TTNorms-Medium'
        @include fluid("font-size", 14)
        transition: all 0.3s ease
        font-weight: bold

        &:hover
            background: #FFB84D
</style>