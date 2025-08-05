<template>
  <Head title="Welcome" />
  <div :class="['min-h-screen transition-colors duration-500', darkMode ? 'bg-gradient-to-br from-gray-900 to-[#0f172a]' : 'bg-gradient-to-br from-gray-50 to-gray-100']">
    <!-- Animated background elements -->
    <div :class="['fixed inset-0 overflow-hidden', darkMode ? 'opacity-30' : 'opacity-20']">
      <div class="absolute top-1/4 left-1/4 w-64 h-64 bg-blue-400 rounded-full mix-blend-multiply filter blur-3xl opacity-70 animate-blob"></div>
      <div class="absolute top-1/3 right-1/4 w-64 h-64 bg-purple-400 rounded-full mix-blend-multiply filter blur-3xl opacity-70 animate-blob animation-delay-2000"></div>
      <div class="absolute bottom-1/4 left-1/2 w-64 h-64 bg-indigo-400 rounded-full mix-blend-multiply filter blur-3xl opacity-70 animate-blob animation-delay-4000"></div>
    </div>

    <!-- Navigation -->
    <nav class="relative z-50 px-6 py-4 flex justify-between items-center">
      <div class="flex items-center space-x-2">
        <div :class="['w-10 h-10 rounded-lg flex items-center justify-center text-white font-bold text-xl', darkMode ? 'bg-gradient-to-r from-blue-600 to-indigo-600' : 'bg-gradient-to-r from-blue-600 to-indigo-600']">
          J
        </div>
        <span :class="['text-xl font-bold bg-clip-text text-transparent', darkMode ? 'bg-gradient-to-r from-blue-400 to-indigo-400' : 'bg-gradient-to-r from-blue-600 to-indigo-600']">
          TradeWithJay
        </span>
      </div>
      
      <div class="hidden md:flex items-center space-x-8">
        <a href="#" :class="navLinkClass">Home</a>
        <a href="#" :class="navLinkClass">Courses</a>
        <a href="#" :class="navLinkClass">Mentorship</a>
        <a href="#" :class="navLinkClass">Community</a>
      </div>
      
      <div class="flex items-center space-x-4">
        <button @click="toggleDarkMode" :class="['p-2 rounded-full', darkMode ? 'bg-gray-700 text-gray-200' : 'bg-gray-200 text-gray-700']">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 20 20" fill="currentColor">
            <path v-if="darkMode" fill-rule="evenodd" d="M10 2a1 1 0 011 1v1a1 1 0 11-2 0V3a1 1 0 011-1zm4 8a4 4 0 11-8 0 4 4 0 018 0zm-.464 4.95l.707.707a1 1 0 001.414-1.414l-.707-.707a1 1 0 00-1.414 1.414zm2.12-10.607a1 1 0 010 1.414l-.706.707a1 1 0 11-1.414-1.414l.707-.707a1 1 0 011.414 0zM17 11a1 1 0 100-2h-1a1 1 0 100 2h1zm-7 4a1 1 0 011 1v1a1 1 0 11-2 0v-1a1 1 0 011-1zM5.05 6.464A1 1 0 106.465 5.05l-.708-.707a1 1 0 00-1.414 1.414l.707.707zm1.414 8.486l-.707.707a1 1 0 01-1.414-1.414l.707-.707a1 1 0 011.414 1.414zM4 11a1 1 0 100-2H3a1 1 0 000 2h1z" clip-rule="evenodd" />
            <path v-else d="M17.293 13.293A8 8 0 016.707 2.707a8.001 8.001 0 1010.586 10.586z" />
          </svg>
        </button>
        <a href="/login" class="px-4 py-2 text-indigo-600 dark:text-indigo-400 font-medium hover:bg-indigo-50 dark:hover:bg-gray-800 rounded-lg transition-colors">Login</a>
        <a href="/register" class="px-4 py-2 bg-gradient-to-r from-blue-600 to-indigo-600 text-white font-medium rounded-lg hover:opacity-90 transition-opacity shadow-lg hover:shadow-xl">Get Started</a>
      </div>
    </nav>

    <!-- Hero Section -->
    <div class="relative z-10 max-w-7xl mx-auto px-6 py-16 sm:py-24 lg:py-32">
      <div class="text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight">
          <span class="block text-gray-900 dark:text-white mb-2">Master Trading Like</span>
          <span class="relative inline-block">
            <span class="relative">
              <span class="bg-gradient-to-r from-blue-600 to-indigo-600 bg-clip-text text-transparent dark:from-blue-400 dark:to-indigo-400">A Nigerian Pro</span>
              <span class="absolute inset-x-0 -bottom-1 h-3 bg-indigo-100 dark:bg-indigo-900/40 opacity-70 transform -skew-x-12"></span>
            </span>
          </span>
        </h1>
        
        <p class="mt-6 max-w-2xl mx-auto text-xl text-gray-600 dark:text-gray-300">
          Join Nigeria's premier trading education platform. Learn Forex, Crypto, and Stocks with expert mentorship tailored for the Nigerian market.
        </p>
        
        <div class="mt-10 flex flex-col sm:flex-row justify-center gap-4">
          <a href="/register" class="px-8 py-4 bg-gradient-to-r from-blue-600 to-indigo-600 text-white font-medium rounded-lg hover:opacity-90 transition-opacity shadow-lg hover:shadow-xl transform hover:-translate-y-1 transition-transform">
            Start Learning Free
          </a>
          <a href="#courses" class="px-8 py-4 bg-white dark:bg-gray-800 border border-gray-300 dark:border-gray-700 text-gray-700 dark:text-gray-300 font-medium rounded-lg hover:bg-gray-50 dark:hover:bg-gray-700 transition-colors shadow hover:shadow-md">
            Explore Courses
          </a>
        </div>
      </div>
    </div>

    <!-- Animated Stats -->
    <div class="relative z-10 max-w-7xl mx-auto px-6 py-8">
      <div class="bg-white dark:bg-gray-800 rounded-2xl shadow-xl p-6 grid grid-cols-1 md:grid-cols-3 gap-6 divide-y md:divide-y-0 md:divide-x divide-gray-200 dark:divide-gray-700">
        <div class="text-center px-4 py-2">
          <div class="text-4xl font-bold text-indigo-600 dark:text-indigo-400 mb-2">
            <animated-number :value="10000" :duration="2000"></animated-number>+
          </div>
          <div class="text-gray-600 dark:text-gray-300">Traders Empowered</div>
        </div>
        <div class="text-center px-4 py-2">
          <div class="text-4xl font-bold text-indigo-600 dark:text-indigo-400 mb-2">
            <animated-number :value="150" :duration="2000"></animated-number>+
          </div>
          <div class="text-gray-600 dark:text-gray-300">Hours of Content</div>
        </div>
        <div class="text-center px-4 py-2">
          <div class="text-4xl font-bold text-indigo-600 dark:text-indigo-400 mb-2">
            <animated-number :value="95" :duration="2000"></animated-number>%
          </div>
          <div class="text-gray-600 dark:text-gray-300">Success Rate</div>
        </div>
      </div>
    </div>

    <!-- Features Section -->
    <div id="features" class="relative z-10 max-w-7xl mx-auto px-6 py-16 sm:py-24">
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 dark:text-white">Why Learn With TradeWithJay?</h2>
        <p class="mt-4 max-w-2xl mx-auto text-lg text-gray-600 dark:text-gray-300">
          We combine global trading knowledge with local Nigerian market insights to give you an unbeatable edge.
        </p>
      </div>
      
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <div v-for="(feature, index) in features" :key="index" 
             class="bg-white dark:bg-gray-800 rounded-xl p-6 shadow-lg hover:shadow-xl transition-shadow transform hover:-translate-y-2 transition-transform"
             :class="{'md:mt-8': index === 1, 'md:mt-16': index === 2}">
          <div class="w-14 h-14 bg-indigo-100 dark:bg-indigo-900/30 rounded-lg flex items-center justify-center mb-4">
            <component :is="feature.icon" class="w-6 h-6 text-indigo-600 dark:text-indigo-400" />
          </div>
          <h3 class="text-xl font-bold text-gray-900 dark:text-white mb-2">{{ feature.title }}</h3>
          <p class="text-gray-600 dark:text-gray-300">{{ feature.description }}</p>
        </div>
      </div>
    </div>

    <!-- Course Preview Section -->
    <div id="courses" class="relative z-10 bg-gray-50 dark:bg-gray-900/50 py-16 sm:py-24">
      <div class="max-w-7xl mx-auto px-6">
        <div class="text-center mb-16">
          <h2 class="text-3xl md:text-4xl font-bold text-gray-900 dark:text-white">Popular Courses</h2>
          <p class="mt-4 max-w-2xl mx-auto text-lg text-gray-600 dark:text-gray-300">
            Start your trading journey with our most popular courses, designed for Nigerian learners.
          </p>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div v-for="(course, index) in courses" :key="index"
               class="bg-white dark:bg-gray-800 rounded-xl overflow-hidden shadow-lg hover:shadow-xl transition-shadow">
            <div class="relative h-48 overflow-hidden">
              <img :src="course.image" :alt="course.title" class="w-full h-full object-cover transition-transform duration-500 hover:scale-110">
              <div class="absolute inset-0 bg-gradient-to-t from-black/70 to-transparent"></div>
              <div class="absolute bottom-4 left-4">
                <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-medium bg-indigo-100 text-indigo-800 dark:bg-indigo-900/30 dark:text-indigo-200">
                  {{ course.level }}
                </span>
              </div>
            </div>
            <div class="p-6">
              <h3 class="text-xl font-bold text-gray-900 dark:text-white mb-2">{{ course.title }}</h3>
              <p class="text-gray-600 dark:text-gray-300 mb-4">{{ course.description }}</p>
              <div class="flex justify-between items-center">
                <div class="flex items-center">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-yellow-400" viewBox="0 0 20 20" fill="currentColor">
                    <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z" />
                  </svg>
                  <span class="ml-1 text-gray-700 dark:text-gray-300">{{ course.rating }}</span>
                </div>
                <span class="text-lg font-bold text-gray-900 dark:text-white">{{ course.price }}</span>
              </div>
            </div>
          </div>
        </div>
        
        <div class="text-center mt-12">
          <a href="/courses" class="inline-flex items-center px-6 py-3 border border-transparent text-base font-medium rounded-md shadow-sm text-white bg-indigo-600 hover:bg-indigo-700 transition-colors">
            View All Courses
            <svg xmlns="http://www.w3.org/2000/svg" class="ml-2 -mr-1 w-5 h-5" viewBox="0 0 20 20" fill="currentColor">
              <path fill-rule="evenodd" d="M12.293 5.293a1 1 0 011.414 0l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414-1.414L14.586 11H3a1 1 0 110-2h11.586l-2.293-2.293a1 1 0 010-1.414z" clip-rule="evenodd" />
            </svg>
          </a>
        </div>
      </div>
    </div>

    <!-- Testimonials -->
    <div class="relative z-10 max-w-7xl mx-auto px-6 py-16 sm:py-24">
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 dark:text-white">Success Stories</h2>
        <p class="mt-4 max-w-2xl mx-auto text-lg text-gray-600 dark:text-gray-300">
          Hear from Nigerians who transformed their trading with our platform.
        </p>
      </div>
      
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <div v-for="(testimonial, index) in testimonials" :key="index" 
             class="bg-white dark:bg-gray-800 rounded-xl p-6 shadow-lg hover:shadow-xl transition-shadow">
          <div class="flex items-center mb-4">
            <img :src="testimonial.avatar" :alt="testimonial.name" class="w-12 h-12 rounded-full object-cover">
            <div class="ml-4">
              <h4 class="font-bold text-gray-900 dark:text-white">{{ testimonial.name }}</h4>
              <p class="text-sm text-gray-600 dark:text-gray-400">{{ testimonial.location }}</p>
            </div>
          </div>
          <p class="text-gray-600 dark:text-gray-300 italic">"{{ testimonial.quote }}"</p>
          <div class="mt-4 flex">
            <svg v-for="star in 5" :key="star" xmlns="http://www.w3.org/2000/svg" 
                 class="h-5 w-5" :class="star <= testimonial.rating ? 'text-yellow-400' : 'text-gray-300 dark:text-gray-600'" 
                 viewBox="0 0 20 20" fill="currentColor">
              <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z" />
            </svg>
          </div>
        </div>
      </div>
    </div>

    <!-- CTA Section -->
    <div class="relative z-10 bg-gradient-to-r from-blue-600 to-indigo-600 rounded-2xl mx-6 md:mx-16 my-16 overflow-hidden">
      <div class="absolute inset-0 opacity-10">
        <div class="absolute inset-y-0 left-0 w-1/3 bg-white opacity-20 transform -skew-x-12"></div>
      </div>
      <div class="relative max-w-7xl mx-auto px-6 py-16 sm:py-20 text-center">
        <h2 class="text-3xl md:text-4xl font-bold text-white mb-6">Ready to Start Your Trading Journey?</h2>
        <p class="text-xl text-blue-100 max-w-3xl mx-auto mb-8">
          Join thousands of Nigerians learning to trade profitably with expert mentorship and a supportive community.
        </p>
        <div class="flex flex-col sm:flex-row justify-center gap-4">
          <a href="/register" class="px-8 py-4 bg-white text-indigo-600 font-bold rounded-lg hover:bg-gray-100 transition-colors shadow-lg hover:shadow-xl transform hover:-translate-y-1 transition-transform">
            Get Started Free
          </a>
          <a href="#" class="px-8 py-4 bg-transparent border-2 border-white text-white font-bold rounded-lg hover:bg-white/10 transition-colors">
            Book a Consultation
          </a>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <footer class="relative z-10 bg-white dark:bg-gray-900 pt-16 pb-8">
      <div class="max-w-7xl mx-auto px-6">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div>
            <div class="flex items-center space-x-2 mb-4">
              <div class="w-10 h-10 bg-gradient-to-r from-blue-600 to-indigo-600 rounded-lg flex items-center justify-center text-white font-bold text-xl">
                J
              </div>
              <span class="text-xl font-bold bg-gradient-to-r from-blue-600 to-indigo-600 bg-clip-text text-transparent dark:from-blue-400 dark:to-indigo-400">
                TradeWithJay
              </span>
            </div>
            <p class="text-gray-600 dark:text-gray-300 mb-4">
              Empowering Nigerian traders with world-class education and mentorship.
            </p>
            <div class="flex space-x-4">
              <a href="#" class="text-gray-500 dark:text-gray-400 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">
                <span class="sr-only">Facebook</span>
                <svg class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                  <path fill-rule="evenodd" d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z" clip-rule="evenodd" />
                </svg>
              </a>
              <a href="#" class="text-gray-500 dark:text-gray-400 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">
                <span class="sr-only">Twitter</span>
                <svg class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                  <path d="M8.29 20.251c7.547 0 11.675-6.253 11.675-11.675 0-.178 0-.355-.012-.53A8.348 8.348 0 0022 5.92a8.19 8.19 0 01-2.357.646 4.118 4.118 0 001.804-2.27 8.224 8.224 0 01-2.605.996 4.107 4.107 0 00-6.993 3.743 11.65 11.65 0 01-8.457-4.287 4.106 4.106 0 001.27 5.477A4.072 4.072 0 012.8 9.713v.052a4.105 4.105 0 003.292 4.022 4.095 4.095 0 01-1.853.07 4.108 4.108 0 003.834 2.85A8.233 8.233 0 012 18.407a11.616 11.616 0 006.29 1.84" />
                </svg>
              </a>
              <a href="#" class="text-gray-500 dark:text-gray-400 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">
                <span class="sr-only">Instagram</span>
                <svg class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                  <path fill-rule="evenodd" d="M12.315 2c2.43 0 2.784.013 3.808.06 1.064.049 1.791.218 2.427.465a4.902 4.902 0 011.772 1.153 4.902 4.902 0 011.153 1.772c.247.636.416 1.363.465 2.427.048 1.067.06 1.407.06 4.123v.08c0 2.643-.012 2.987-.06 4.043-.049 1.064-.218 1.791-.465 2.427a4.902 4.902 0 01-1.153 1.772 4.902 4.902 0 01-1.772 1.153c-.636.247-1.363.416-2.427.465-1.067.048-1.407.06-4.123.06h-.08c-2.643 0-2.987-.012-4.043-.06-1.064-.049-1.791-.218-2.427-.465a4.902 4.902 0 01-1.772-1.153 4.902 4.902 0 01-1.153-1.772c-.247-.636-.416-1.363-.465-2.427-.047-1.024-.06-1.379-.06-3.808v-.63c0-2.43.013-2.784.06-3.808.049-1.064.218-1.791.465-2.427a4.902 4.902 0 011.153-1.772A4.902 4.902 0 015.45 2.525c.636-.247 1.363-.416 2.427-.465C8.901 2.013 9.256 2 11.685 2h.63zm-.081 1.802h-.468c-2.456 0-2.784.011-3.807.058-.975.045-1.504.207-1.857.344-.467.182-.8.398-1.15.748-.35.35-.566.683-.748 1.15-.137.353-.3.882-.344 1.857-.047 1.023-.058 1.351-.058 3.807v.468c0 2.456.011 2.784.058 3.807.045.975.207 1.504.344 1.857.182.466.399.8.748 1.15.35.35.683.566 1.15.748 1.15.353.137.882.3 1.857.344 1.054.048 1.37.058 4.041.058h.08c2.597 0 2.917-.01 3.96-.058.976-.045 1.505-.207 1.858-.344.466-.182.8-.398 1.15-.748.35-.35.566-.683.748-1.15.137-.353.3-.882.344-1.857.048-1.055.058-1.37.058-4.041v-.08c0-2.597-.01-2.917-.058-3.96-.045-.976-.207-1.505-.344-1.858a3.097 3.097 0 00-.748-1.15 3.098 3.098 0 00-1.15-.748c-.353-.137-.882-.3-1.857-.344-1.023-.047-1.351-.058-3.807-.058zM12 6.865a5.135 5.135 0 110 10.27 5.135 5.135 0 010-10.27zm0 1.802a3.333 3.333 0 100 6.666 3.333 3.333 0 000-6.666zm5.338-3.205a1.2 1.2 0 110 2.4 1.2 1.2 0 010-2.4z" clip-rule="evenodd" />
                </svg>
              </a>
            </div>
          </div>
          
          <div>
            <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">Platform</h3>
            <ul class="space-y-2">
              <li><a href="#" class="text-gray-600 dark:text-gray-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Courses</a></li>
              <li><a href="#" class="text-gray-600 dark:text-gray-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Mentorship</a></li>
              <li><a href="#" class="text-gray-600 dark:text-gray-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Community</a></li>
              <li><a href="#" class="text-gray-600 dark:text-gray-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Pricing</a></li>
            </ul>
          </div>
          
          <div>
            <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">Resources</h3>
            <ul class="space-y-2">
              <li><a href="#" class="text-gray-600 dark:text-gray-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Blog</a></li>
              <li><a href="#" class="text-gray-600 dark:text-gray-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Guides</a></li>
              <li><a href="#" class="text-gray-600 dark:text-gray-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Webinars</a></li>
              <li><a href="#" class="text-gray-600 dark:text-gray-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Support</a></li>
            </ul>
          </div>
          
          <div>
            <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">Company</h3>
            <ul class="space-y-2">
              <li><a href="#" class="text-gray-600 dark:text-gray-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">About</a></li>
              <li><a href="#" class="text-gray-600 dark:text-gray-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Careers</a></li>
              <li><a href="#" class="text-gray-600 dark:text-gray-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Contact</a></li>
              <li><a href="#" class="text-gray-600 dark:text-gray-300 hover:text-indigo-600 dark:hover:text-indigo-400 transition-colors">Legal</a></li>
            </ul>
          </div>
        </div>
        
        <div class="mt-12 pt-8 border-t border-gray-200 dark:border-gray-700 flex flex-col md:flex-row justify-between items-center">
          <p class="text-gray-500 dark:text-gray-400 text-sm">
            &copy; 2023 TradeWithJay. All rights reserved.
          </p>
          <div class="mt-4 md:mt-0 flex space-x-6">
            <a href="#" class="text-gray-500 dark:text-gray-400 hover:text-gray-700 dark:hover:text-gray-200 text-sm transition-colors">Privacy Policy</a>
            <a href="#" class="text-gray-500 dark:text-gray-400 hover:text-gray-700 dark:hover:text-gray-200 text-sm transition-colors">Terms of Service</a>
            <a href="#" class="text-gray-500 dark:text-gray-400 hover:text-gray-700 dark:hover:text-gray-200 text-sm transition-colors">Cookie Policy</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { 
  AcademicCapIcon,
  UserGroupIcon,
  ChatBubbleLeftRightIcon,
  CurrencyDollarIcon,
  DevicePhoneMobileIcon,
  GlobeAltIcon 
} from '@heroicons/vue/24/outline';

const darkMode = ref(false);

const toggleDarkMode = () => {
  darkMode.value = !darkMode.value;
  if (darkMode.value) {
    document.documentElement.classList.add('dark');
  } else {
    document.documentElement.classList.remove('dark');
  }
};

const features = [
  {
    icon: AcademicCapIcon,
    title: "Nigerian-Centric Curriculum",
    description: "Courses tailored to Nigeria's unique market conditions and economic realities."
  },
  {
    icon: UserGroupIcon,
    title: "Live Mentorship",
    description: "Weekly Zoom sessions with expert traders who understand the Nigerian context."
  },
  {
    icon: ChatBubbleLeftRightIcon,
    title: "Community Support",
    description: "Active WhatsApp & Telegram groups with thousands of Nigerian traders."
  },
  {
    icon: CurrencyDollarIcon,
    title: "Practical Strategies",
    description: "Learn trading approaches that work with Nigerian brokers and exchanges."
  },
  {
    icon: DevicePhoneMobileIcon,
    title: "Mobile-Friendly",
    description: "Access lessons and tools on your phone, perfect for Nigeria's mobile-first users."
  },
  {
    icon: GlobeAltIcon,
    title: "Global + Local Insights",
    description: "Combine international trading wisdom with local Nigerian market knowledge."
  }
];

const courses = [
  {
    title: "Forex Trading Fundamentals (NGN Edition)",
    description: "Master forex trading basics with Nigerian market examples and broker setups.",
    level: "Beginner",
    rating: "4.9",
    price: "₦15,000",
    image: "https://images.unsplash.com/photo-1611974789855-9c2a0a7236a3?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80"
  },
  {
    title: "Crypto Trading for Nigerians",
    description: "Buy, sell and trade cryptocurrencies using Nigerian exchanges and payment methods.",
    level: "Intermediate",
    rating: "4.8",
    price: "₦25,000",
    image: "https://images.unsplash.com/photo-1622630998477-9422ca4f4d71?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1471&q=80"
  },
  {
    title: "Stock Market Investing (Nigeria Focus)",
    description: "Learn how to invest in Nigerian and international stocks from Nigeria.",
    level: "Beginner",
    rating: "4.7",
    price: "₦20,000",
    image: "https://images.unsplash.com/photo-1468254095679-bbcba94a7066?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1458&q=80"
  }
];

const testimonials = [
  {
    name: "Adebayo Johnson",
    location: "Lagos, Nigeria",
    quote: "TradeWithJay transformed my trading. I went from losing money to consistent profits within 3 months. The Nigerian-focused content made all the difference.",
    rating: 5,
    avatar: "https://randomuser.me/api/portraits/men/32.jpg"
  },
  {
    name: "Chioma Okonkwo",
    location: "Abuja, Nigeria",
    quote: "The mentorship program is gold! Having a mentor who understands Nigerian market challenges helped me avoid costly mistakes.",
    rating: 5,
    avatar: "https://randomuser.me/api/portraits/women/44.jpg"
  },
  {
    name: "Emeka Okafor",
    location: "Port Harcourt, Nigeria",
    quote: "I tried many trading courses before, but TradeWithJay's approach tailored for Nigerians is what finally made trading click for me.",
    rating: 4,
    avatar: "https://randomuser.me/api/portraits/men/75.jpg"
  }
];
</script>

<style>
@keyframes blob {
  0% {
    transform: translate(0px, 0px) scale(1);
  }
  33% {
    transform: translate(30px, -50px) scale(1.1);
  }
  66% {
    transform: translate(-20px, 20px) scale(0.9);
  }
  100% {
    transform: translate(0px, 0px) scale(1);
  }
}

.animate-blob {
  animation: blob 7s infinite;
}

.animation-delay-2000 {
  animation-delay: 2s;
}

.animation-delay-4000 {
  animation-delay: 4s;
}
</style>