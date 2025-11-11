<script>
    let tasks = [];
    let newTaskText = '';

    function addTask() {
        if (newTaskText.trim() === '') {
            return;
        }
        
        tasks = [
            ...tasks, 
            {
                id: Date.now(),
                text: newTaskText,
                done: false
            }
        ];
        
        newTaskText = '';
    }

    function deleteTask(taskId) {
        tasks = tasks.filter(task => task.id !== taskId);
    }
</script>

<main>
    <h1>Мій список завдань</h1>

    <form on:submit|preventDefault={addTask}>
        <input
            type="text"
            placeholder="Що потрібно зробити?"
            bind:value={newTaskText} 
        />
        <button type="submit">Додати</button>
    </form>

    <h2>Завдання:</h2>
    <ul>
        {#each tasks as task (task.id)}
            <li>
                <span 
                    on:click={() => task.done = !task.done} 
                    class:done={task.done}
                >
                    {task.text}
                </span>

                <button on:click={() => deleteTask(task.id)}>
                    Видалити
                </button>
            </li>
        {/each}
    </ul>
</main>

<style>
    main {
        font-family: Arial, sans-serif;
        max-width: 500px;
        margin: 0 auto;
    }
    
    .done {
        text-decoration: line-through;
        color: grey;
    }
    
    li {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 8px;
    }
    
    span {
        cursor: pointer;
    }
</style>