<script setup>
</script>
<template>
    <div class="transition-all max-w-sm sm:max-w-xl mx-auto shadow-md rounded-b-xl mt-2 bg-linear-to-tr/srgb from-indigo-200 via-violet-300/50 to-blue-100 border border-gray-400/60">
        <div class="w-3/4 mx-auto flex flex-col text-lg p-5 sm:p-10 m-10">
            <form>
                <div>
                    <label class="text-sm sm:text-lg font-semibold text-gray-700/80 select-none">Login</label>
                    <input type="text" v-model="login" class="w-full sm:h-10 text-center rounded-lg bg-gray-100/10 border border-gray-400 focus:outline-none focus:border-blue-500" placeholder="Ivan">
                </div>
        
                <div class="mt-1">
                    <label for="password" class="text-sm sm:text-lg text-gray-700/80 font-semibold select-none">Password</label>
                    <input
                    id="password"
                    v-model="password"
                    type="password"
                    class="w-full text-center rounded-lg sm:h-10 bg-gray-100/10 border border-gray-400 focus:outline-none focus:border-blue-500" placeholder="***">
                </div>
            </form>
            <form class="mx-auto sm:w-full flex flex-col sm:flex-row justify-between pt-8 gap-4">
                <button type="submit" class="cursor-pointer rounded-sm border p-1 px-6 hover:bg-indigo-400/16 active:bg-indigo-400/26 font-semibold text-sm sm:text-lg text-gray-800/85 sm:text-gray-800/90 border-gray-500/70">Войти</button>
                <button v-on:click="show" class="cursor-pointer border rounded-sm p-1 hover:bg-indigo-400/16 active:bg-indigo-400/26 font-semibold text-gray-800/85 text-sm sm:text-lg sm:text-gray-800/90 border-gray-500/70">Регистрация</button>
        </form>
        </div>
    </div>
</template>