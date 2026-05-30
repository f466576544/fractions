<script>
    import { translateText } from 'lang'
    import { executeClientToGroup, executeClientAsyncToGroup } from 'api/rage'
    import { charUUID } from 'store/chars'
    import { TimeFormat } from 'api/moment'

    export let settings = {};

    let news = [];
    let currentPage = 1;
    const itemsPerPage = 1;

    const getNews = () => {
        executeClientAsyncToGroup("getNews").then((result) => {
            if (result && typeof result === "string")
                news = JSON.parse(result);
        });
    }

    import { addListernEvent } from "api/functions";
    addListernEvent("table.news", getNews)
    getNews();

    const onAddNews = (title, text) => {
        if (!title || !text) return;
        executeClientToGroup('addNews', title, text);
    }

    const onDeleteNews = (index) => {
        executeClientToGroup('deleteNews', index);
    }

    const onEditNews = (index) => {
        // Открыть форму редактирования
    }

    const openCreateForm = () => {
        // Открыть форму создания
    }

    let currentNews = null;
    $: {
        if (news && news.length > 0) {
            currentNews = news[currentPage - 1] || news[0];
        }
    }

    const goToPage = (page) => {
        if (page >= 1 && page <= news.length) {
            currentPage = page;
        }
    }
</script>

<div class="news__container">
    {#if currentNews}
        <div class="news__display">
            <div class="news__header">
                <div class="news__title">{currentNews.title}</div>
                <div class="news__date">{TimeFormat(currentNews.date, "HH:mm DD.MM.YY")}</div>
            </div>
            <div class="news__content">
                {currentNews.text}
            </div>
            <div class="news__author">
                <div class="news__author_icon">👤</div>
                {translateText('player1', 'Автор')}: <span class="author-name">{currentNews.author}</span> <span class="author-rank">{currentNews.rank}</span>
            </div>
        </div>
    {:else}
        <div class="news__empty">
            {translateText('player1', 'Новостей пока нет')}
        </div>
    {/if}

    <div class="news__footer">
        <div class="news__pagination">
            <button class="page-btn" disabled={currentPage === 1} on:click={() => goToPage(currentPage - 1)}>‹</button>
            {#each Array.from({length: Math.min(news.length, 5)}) as _, i}
                {@const pageNum = Math.max(1, Math.min(news.length - 4, currentPage - 2) + i + 1)}
                <button 
                    class="page-btn" 
                    class:active={currentPage === pageNum}
                    on:click={() => goToPage(pageNum)}
                >
                    {pageNum}
                </button>
            {/each}
            <button class="page-btn" disabled={currentPage === news.length} on:click={() => goToPage(currentPage + 1)}>›</button>
        </div>

        <div class="news__actions">
            {#if currentNews && (currentNews.uuid === $charUUID || settings.editAllNews)}
                <button class="action-btn delete" on:click={() => onDeleteNews(currentPage - 1)}>
                    {translateText('player1', 'Удалить')}
                </button>
                <button class="action-btn edit" on:click={() => onEditNews(currentPage - 1)}>
                    {translateText('player1', 'Редактировать')}
                </button>
            {/if}
            {#if settings.createNews}
                <button class="action-btn create" on:click={openCreateForm}>
                    {translateText('player1', 'Создать')}
                </button>
            {/if}
        </div>
    </div>
</div>

<style lang="sass">
    @import '@/views/assets/css/main.sass'

    .news__container
        display: flex
        flex-direction: column
        width: 100%
        height: 100%
        @include fluid("padding", 24)

    .news__display
        flex: 1
        background: rgba(255, 255, 255, 0.05)
        @include fluid("border-radius", 8)
        @include fluid("padding", 24)
        display: flex
        flex-direction: column
        @include fluid("margin-bottom", 24)

    .news__header
        display: flex
        justify-content: space-between
        align-items: center
        @include fluid("margin-bottom", 16)
        border-bottom: 1px solid rgba(255, 255, 255, 0.1)
        @include fluid("padding-bottom", 12)

    .news__title
        @include fluid("font-size", 24)
        font-family: 'TTNorms-Bold'
        color: #FFFFFF
        font-weight: bold

    .news__date
        @include fluid("font-size", 12)
        color: #869199
        font-family: 'TTNorms-Regular'

    .news__content
        flex: 1
        @include fluid("font-size", 16)
        color: #FFFFFF
        line-height: 1.6
        @include fluid("margin-bottom", 16)
        word-wrap: break-word

    .news__author
        @include fluid("font-size", 12)
        color: #869199
        font-family: 'TTNorms-Medium'
        display: flex
        align-items: center
        @include fluid("gap", 8)

    .news__author_icon
        @include fluid("font-size", 16)

    .author-name
        color: #FFFFFF
        font-weight: bold

    .author-rank
        color: #A6B1BA

    .news__empty
        flex: 1
        display: flex
        align-items: center
        justify-content: center
        @include fluid("font-size", 18)
        color: #869199
        text-align: center

    .news__footer
        display: flex
        justify-content: space-between
        align-items: center
        @include fluid("gap", 16)

    .news__pagination
        display: flex
        @include fluid("gap", 4)

    .page-btn
        @include fluid("width", 32)
        @include fluid("height", 32)
        background: rgba(255, 255, 255, 0.1)
        color: #FFFFFF
        border: none
        @include fluid("border-radius", 4)
        cursor: pointer
        font-family: 'TTNorms-Medium'
        @include fluid("font-size", 12)
        transition: all 0.3s ease

        &:hover:not(:disabled)
            background: #5CC48B

        &.active
            background: #5CC48B
            color: white

        &:disabled
            opacity: 0.3
            cursor: not-allowed

    .news__actions
        display: flex
        @include fluid("gap", 8)

    .action-btn
        @include fluid("padding", 8, 16)
        @include fluid("border-radius", 4)
        border: none
        cursor: pointer
        font-family: 'TTNorms-Medium'
        @include fluid("font-size", 12)
        transition: all 0.3s ease

        &.delete
            background: #FB4F69
            color: white
            &:hover
                background: #EB5757

        &.edit
            background: #FFA500
            color: white
            &:hover
                background: #FFB84D

        &.create
            background: #5CC48B
            color: white
            &:hover
                background: #4ab37a
</style>