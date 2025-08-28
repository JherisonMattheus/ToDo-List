<script setup>
import { computed, ref } from 'vue';
let id = 0;
let hidden = ref(false);

const todos = ref ([
    { id: id++, title: 'Meditar', completed: true},
    { id: id++, title: 'Corrida', completed: false},
    { id: id++, title: 'Café da manhã', completed: false},
]);

const newTodo = ref('');

function addNewTodo() {
    todos.value.push({id: id++, title: newTodo.value, completed: false });
    newTodo.value = '';
}

function deleteTodo(todo) {
        todos.value = todos.value.filter((t) => 
            t !== todo
        );
}

function hiddenComplete() {
    hidden.value = !hidden.value;
}

const filteredTodo = computed(() => {
        const list = todos.value.filter((t) => !t.completed)
        return  hidden.value ?
                list :
                todos.value; 
    })

</script>


<template>
    <div class="todolist">
        <h1 class="title">ToDo List</h1>
        <form class="form-add" @submit.prevent="addNewTodo">
            <input type="text" v-model="newTodo" required placeholder="Digite uma nova Task">
            <button>add</button>
        </form>
        <ul class="lista">
            <li v-for="todo in filteredTodo" :key="todo.id">

                <label>
                    <input type="checkbox" v-model="todo.completed">
                    <h3 class="title">{{ todo.title }}</h3>
                </label>

                <button class="delButton" @click="deleteTodo(todo)">X</button>
            </li>
        </ul>
        <button class="hiddenButton" @click="hiddenComplete()">{{ hidden ? 'mostrar tudo' : 'esconder tudo' }}</button>
    </div>
</template>

<style scoped>
    .todolist {
        display: flex;
        flex-direction: column;
        background-color: #FFF;
        width: 500px;  
        height: 500px;
        border-radius: 10px;
        padding: 10px;
        color: #000;
    }

    .title {
        width: 100%;
        text-align: center;
    }

    .form-add {
        display: flex;
        padding: 10px;
        margin-bottom: 20px;
    }

    .form-add input {
        flex: 1;
        padding: 10px;
        box-shadow: 1px 1px 2px #808080;
        border: none;
        outline-style: none;
        border-radius: 4px 0 0 4px;
    }

    .form-add input:focus {
        box-shadow: 0px 0px 2px #1798ee;
    }

    .form-add button {
        background-color: #0494f5;
        padding: 10px 18px 10px 18px;
        box-shadow: 1px 1px 2px #808080;
        border: none;
        border-radius: 0 4px 4px 0;
    }

    .lista {
        padding: 0;
        margin: 0;
        list-style: none;
    }
    .lista li {
        display: flex;
        width: 100%;
        justify-content: space-between;
        align-items: center;
        padding: 5px;
    }


    .title {
        display: inline;
        margin: 0 5px ;
    }

    .delButton {
        background-color: #f82c2c;
        width: 30px;
        height: 30px;
        border: none;
        border-radius: 50%;
        font-weight: bold;
    }

    .delButton:hover {
        background-color: #ce2424;
    }

    .delButton:active {
        background-color: #f32a2a;
    }

    .hiddenButton {
        background-color: #0494f5;
        width: 150px;
        height: 30px;
        bottom: 10px;
        padding: 5px;
        margin: auto auto 0 auto;
        border: none;
        box-shadow:  1px 1px 2px #808080;
        border-radius: 4px;
    }

    .hiddenButton:hover, .form-add button:hover {
        background-color: #0584d8;
    }

    .hiddenButton:active, .form-add button:active {
        background-color: #058be4;
    }
</style>