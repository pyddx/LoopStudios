<script setup>
defineProps({
    creationItems: {
        type: Array,
        required: true,
    }
})

// Container styles
const headerClasses = 'max-w-6xl mx-auto mt-24 mb-12 px-6 text-[#a9a9a9] md:px-0';
const headerTitleClasses = 'text-4xl mx-auto md:ml-0 md:text-5xl';
const seeAllButtonClasses = 'hidden text-black md:block md:px-10 md:py-2 md:my-0 font-bold border-2 border-black hover:bg-black hover:text-white';

// Item grid styles
const gridClasses = 'flex flex-col max-w-329 w-full gap-6 justify-around mx-auto md:flex-row md:gap-8 md:flex-wrap';
const itemClasses = 'relative overflow-hidden bg-cover h-full w-full md:w-1/5 group';
const imageClasses = 'w-full transition duration-200 group-hover:scale-110';
const overlayClasses = 'absolute inset-0 bg-linear-to-b from-transparent to-gray-900 transition duration-200 group-hover:from-gray-300/40 group-hover:to-gray-200/70';
const textClasses = 'absolute px-6 md:px-10 bottom-4 md:bottom-8 w-52 text-2xl text-white uppercase transition duration-200 group-hover:scale-110 group-hover:text-black';

// Mobile button styles
const mobileButtonClasses = 'flex mt-6 justify-center border-2 font-medium w-full px-10 py-2 tracking-widest hover:bg-black hover:text-white transition duration-200 md:hidden';
</script>

<template>
    <section class="px-5 mx-auto">
        <!-- Header section -->
        <div :class="headerClasses">
            <div class="flex justify-between items-center">
                <h1 :class="headerTitleClasses">OUR CREATIONS</h1>
                <button :class="seeAllButtonClasses">SEE ALL</button>
            </div>
        </div>

        <!-- Items grid -->
        <div :class="gridClasses">
            <div v-for="item in creationItems" :key="item.name" :class="itemClasses">
                <!-- Mobile image -->
                <img :src="item.mobileImg" class="w-full md:hidden">

                <!-- Desktop image -->
                <img :src="item.img" :class="['hidden md:block w-full', imageClasses]">

                <!-- Overlay effect -->
                <div :class="overlayClasses"></div>

                <!-- Item title -->
                <h5 :class="textClasses">{{ item.name }}</h5>
            </div>
        </div>

        <!-- Mobile see all button -->
        <div :class="mobileButtonClasses">
            <button>SEE ALL</button>
        </div>
    </section>
</template>