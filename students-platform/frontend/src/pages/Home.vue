<template>
  <div class="min-h-screen bg-gradient-to-br from-custom-lightBlue to-custom-lightGreen">
    <!-- Hero Section -->
    <div class="max-w-6xl mx-auto px-4 py-20">
      <div class="text-center mb-16">
        <h1 class="text-5xl font-heading font-bold text-custom-textDark mb-6 leading-tight">
          Welcome to ISC.<br>
          <span class="text-primary-blue">Make your Abroad Dream a Reality</span>
        </h1>
        <p class="text-xl text-custom-textLight max-w-2xl mx-auto mb-8 leading-relaxed">
          Your comprehensive guide to studying abroad with scholarships, university information, online courses, and a supportive community.
        </p>
        <div class="flex justify-center space-x-4">
          <button class="bg-primary-blue hover:bg-primary-darkBlue text-white font-sans font-semibold px-8 py-4 rounded-lg shadow-lg transition duration-300 transform hover:scale-105">
            GET STARTED
          </button>
          <button class="bg-white hover:bg-gray-50 text-primary-blue border-2 border-primary-blue font-sans font-semibold px-8 py-4 rounded-lg shadow-md transition duration-300">
            Learn More
          </button>
        </div>
      </div>

      <!-- Resources Section -->
      <div class="bg-white/80 backdrop-blur-sm rounded-2xl shadow-xl p-12 border border-white">
        <div class="text-center mb-12">
          <h2 class="text-3xl font-heading font-bold text-custom-textDark mb-4">
            Explore Our Resources
          </h2>
          <p class="text-lg text-custom-textLight max-w-2xl mx-auto">
            Everything you need to make your international education journey successful
          </p>
        </div>

        <!-- Features Grid -->
        <div class="grid md:grid-cols-2 gap-8">
          <!-- Scholarships Card -->
          <div class="bg-gradient-to-br from-primary-blue to-primary-darkBlue rounded-xl shadow-lg p-8 text-white transform hover:scale-105 transition duration-300">
            <h3 class="text-2xl font-heading font-bold mb-4">SCHOLARSHIPS</h3>
            <p class="text-blue-100 mb-6 leading-relaxed">Find funding opportunities to support your education abroad</p>
            <button class="bg-white text-primary-blue hover:bg-gray-100 font-sans font-semibold px-6 py-3 rounded-lg transition duration-200">
              Explore
            </button>
          </div>

          <!-- Universities Card -->
          <div class="bg-gradient-to-br from-primary-green to-primary-darkGreen rounded-xl shadow-lg p-8 text-white transform hover:scale-105 transition duration-300">
            <h3 class="text-2xl font-heading font-bold mb-4">UNIVERSITIES</h3>
            <p class="text-green-100 mb-6 leading-relaxed">Discover the perfect university and program for your goals</p>
            <button class="bg-white text-primary-green hover:bg-gray-100 font-sans font-semibold px-6 py-3 rounded-lg transition duration-200">
              Discover
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'HomePage'
}
</script>