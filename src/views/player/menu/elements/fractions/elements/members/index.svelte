<script>
    import { translateText } from 'lang'
    import { executeClientToGroup, executeClientAsyncToGroup } from 'api/rage'
    import { charUUID } from 'store/chars'

    export let settings = {};

    let members = [];
    let searchText = "";
    let selectMember = null;

    const getMembers = () => {
        executeClientToGroup('membersLoad')
    }

    const getMembersData = (_member, _members, _onlineData) => {
        if (_members && typeof _members === "string")
            members = JSON.parse(_members);
        if (!selectMember && _member && typeof _member === "string") {
            selectMember = JSON.parse(_member);
        }
    }

    import { addListernEvent } from "api/functions";
    addListernEvent("table.members", getMembersData)
    getMembers();

    const onSelectMember = (member) => {
        selectMember = member;
    }

    const onUpRank = (uuid) => {
        executeClientToGroup('upMemberRank', uuid);
    }

    const onDownRank = (uuid) => {
        executeClientToGroup('downMemberRank', uuid);
    }

    const onDeletePlayer = (uuid) => {
        executeClientToGroup('deletePlayer', uuid);
    }

    const onLeave = () => {
        executeClientToGroup('leave');
    }

    let filteredMembers = [];
    $: {
        if (searchText) {
            filteredMembers = members.filter(m => 
                m.name.toLowerCase().includes(searchText.toLowerCase()) ||
                m.rankName.toLowerCase().includes(searchText.toLowerCase())
            );
        } else {
            filteredMembers = members;
        }
    }
</script>

<div class="members__container">
    <div class="members__header">
        <div class="members__title">{translateText('player1', 'Имя для поиска')}</div>
        <div class="fractions__input medium">
            <div class="fractionsicon-loop"></div>
            <input 
                type="text" 
                placeholder={translateText('player1', 'Поиск по имени')}
                bind:value={searchText}
            >
        </div>
    </div>

    <div class="members__table_header">
        <div class="col-name">{translateText('player1', 'Имя')}</div>
        <div class="col-rank">{translateText('player1', 'Должность')}</div>
        <div class="col-date">{translateText('player1', 'Посл. вход')}</div>
        <div class="col-actions">{translateText('player1', 'Действия')}</div>
    </div>

    <div class="members__list">
        {#each filteredMembers as member}
            <div class="members__row hover" on:click={() => onSelectMember(member)}>
                <div class="col-name">
                    <div class="member-dot" class:online={member.isOnline}></div>
                    {member.name}
                </div>
                <div class="col-rank">{member.rankName}</div>
                <div class="col-date">{member.lastLogin}</div>
                <div class="col-actions">
                    {#if settings.memberRank && member.uuid !== $charUUID}
                        <div class="action-btn up" on:click|stopPropagation={() => onUpRank(member.uuid)} title={translateText('player1', 'Повысить')}>
                            <span class="fractionsicon-up"></span>
                        </div>
                        <div class="action-btn down" on:click|stopPropagation={() => onDownRank(member.uuid)} title={translateText('player1', 'Понизить')}>
                            <span class="fractionsicon-down"></span>
                        </div>
                        <div class="action-btn fire" on:click|stopPropagation={() => onDeletePlayer(member.uuid)} title={translateText('player1', 'Уволить')}>
                            <span class="fractionsicon-fired"></span>
                        </div>
                    {/if}
                </div>
            </div>
        {/each}
    </div>

    <div class="members__footer">
        {#if !settings.isLeader}
            <button class="members__leave_btn" on:click={onLeave}>
                {translateText('player1', 'Покинуть фракцию')}
            </button>
        {/if}
    </div>
</div>

<style lang="sass">
    @import '@/views/assets/css/main.sass'

    .members__container
        display: flex
        flex-direction: column
        width: 100%
        height: 100%
        @include fluid("padding", 24)

    .members__header
        display: flex
        justify-content: space-between
        align-items: center
        @include fluid("margin-bottom", 24)

    .members__title
        @include fluid("font-size", 16)
        color: #869199
        font-family: 'TTNorms-Medium'

    .members__table_header
        display: grid
        grid-template-columns: 1fr 1fr 1fr 1fr
        @include fluid("gap", 16)
        @include fluid("padding-bottom", 16)
        @include fluid("margin-bottom", 16)
        border-bottom: 1px solid rgba(255, 255, 255, 0.1)

        div
            @include fluid("font-size", 12)
            color: #869199
            font-family: 'TTNorms-Medium'
            font-weight: 500

    .members__list
        flex: 1
        overflow-y: auto
        @include fluid("padding-right", 12)

        &::-webkit-scrollbar
            @include fluid("width", 4)

        &::-webkit-scrollbar-track
            background: transparent

        &::-webkit-scrollbar-thumb
            background: #5CC48B
            @include fluid("border-radius", 2)

    .members__row
        display: grid
        grid-template-columns: 1fr 1fr 1fr 1fr
        @include fluid("gap", 16)
        @include fluid("padding", 12, 16)
        @include fluid("margin-bottom", 8)
        background: rgba(255, 255, 255, 0.05)
        @include fluid("border-radius", 6)
        cursor: pointer
        transition: all 0.3s ease
        align-items: center

        &.hover:hover
            background: rgba(255, 255, 255, 0.1)

        div
            @include fluid("font-size", 14)
            color: #FFFFFF
            font-family: 'TTNorms-Medium'
            overflow: hidden
            text-overflow: ellipsis
            white-space: nowrap

    .member-dot
        display: inline-block
        @include fluid("width", 8)
        @include fluid("height", 8)
        @include fluid("border-radius", 50%)
        background: #FB4F69
        @include fluid("margin-right", 8)

        &.online
            background: #5CC48B

    .col-actions
        display: flex
        @include fluid("gap", 8)
        justify-content: flex-end

    .action-btn
        @include fluid("width", 28)
        @include fluid("height", 28)
        display: flex
        align-items: center
        justify-content: center
        background: #1E262F
        @include fluid("border-radius", 4)
        cursor: pointer
        transition: all 0.3s ease

        &:hover
            background: #3D444B

        &.up:hover
            background: #5CC48B

        &.down:hover
            background: #FB4F69

        &.fire:hover
            background: #EB5757

    .members__footer
        display: flex
        justify-content: flex-end
        @include fluid("margin-top", 20)

    .members__leave_btn
        background: rgba(255, 255, 255, 0.2)
        color: white
        @include fluid("padding", 12, 24)
        @include fluid("border-radius", 6)
        border: none
        cursor: pointer
        font-family: 'TTNorms-Medium'
        @include fluid("font-size", 14)
        transition: all 0.3s ease

        &:hover
            background: rgba(235, 87, 87, 0.3)
</style>