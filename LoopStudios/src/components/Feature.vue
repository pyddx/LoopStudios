<script setup>
// Container styles
const containerClasses = 'flex mx-auto my-20 flex-col max-w-6xl md:flex-row';
const imageClasses = 'w-[90%] mx-auto md:ml-0 md:max-w-150';
const contentClasses = 'mx-auto top-12 pr-0 bg-white md:absolute md:py-20 md:pl-20 md:left-[40%] md:top-[30%]';
const titleClasses = 'max-w-lg mt-10 mb-6 font-sans text-center text-4xl font-thin md:text-5xl md:mt-0 md:text-left';
const paragraphClasses = 'text-[#A9A9A9] max-w-md text-center md:text-left';
</script>

<template>
    <section class="relative">
        <div :class="containerClasses">
            <!-- Interactive image -->
            <img src="../assets/mobile/image-interactive.jpg" alt="photo" :class="imageClasses">
            
            <!-- Content section -->
            <div :class="contentClasses">
                <h2 :class="titleClasses">THE LEADER IN INTERACTIVE VR</h2>
                <p :class="paragraphClasses">
                    Founded in 2011, Loopstuidos has been producing world-class virtual reality projects for some of the best
                    companies around the globe, Our award winning creations have transformed business through digital
                    experiences that bind to their brand.
                </p>
            </div>
        </div>
    </section>
</template>