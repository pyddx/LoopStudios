<script setup>
defineProps({
  menuItems: {
    type: Array,
    required: true,
  },
});

// Container styles
const mainContainerClasses = 'bg-black text-white py-12 px-6 mt-24';
const wrapperClasses = 'w-full md:flex md:justify-between md:items-start md:px-6 lg:max-w-6xl lg:mx-auto lg:px-0';
const leftSectionClasses = 'flex flex-col items-center text-center gap-6 md:items-start md:text-left';
const logoClasses = 'w-40';
const menuContainerClasses = 'flex flex-col gap-4 md:flex-row md:gap-6';
const rightSectionClasses = 'flex flex-col items-center text-center gap-6 mt-8 md:mt-0 md:items-end md:text-right';
const socialContainerClasses = 'flex gap-5';
const copyrightClasses = 'text-gray-400 text-sm';
</script>

<template>
  <section :class="mainContainerClasses">
    <!-- Container -->
    <div :class="wrapperClasses">
      <!-- LEFT SIDE -->
      <div :class="leftSectionClasses">
        <!-- Logo -->
        <img src="../assets/logo.svg" alt="logo" :class="logoClasses" />

        <!-- Menu -->
        <div :class="menuContainerClasses">
          <div v-for="item in menuItems" :key="item.name" class="group">
            <a href="#" class="relative">
              {{ item.name }}
              <!-- hover underline -->
              <span class="block h-0.5 w-0 bg-white transition-all duration-300 group-hover:w-full"></span>
            </a>
          </div>
        </div>
      </div>

      <!-- RIGHT SIDE -->
      <div :class="rightSectionClasses">
        <!-- Social -->
        <div :class="socialContainerClasses">
          <img src="../assets/icon-facebook.svg" />
          <img src="../assets/icon-twitter.svg" />
          <img src="../assets/icon-pinterest.svg" />
          <img src="../assets/icon-instagram.svg" />
        </div>

        <!-- Copyright -->
        <p :class="copyrightClasses">
          © 2022 Loopstudios. All Rights Reserved
        </p>
      </div>
    </div>
  </section>
</template>