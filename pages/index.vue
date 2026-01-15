<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-900 via-purple-900 to-slate-900">
    <!-- Animated Background Elements -->
    <div class="fixed inset-0 overflow-hidden pointer-events-none">
      <div class="absolute top-20 left-10 w-72 h-72 bg-purple-500 rounded-full mix-blend-multiply filter blur-xl opacity-20 animate-float"></div>
      <div class="absolute top-40 right-20 w-72 h-72 bg-blue-500 rounded-full mix-blend-multiply filter blur-xl opacity-20 animate-float" style="animation-delay: 2s"></div>
      <div class="absolute bottom-20 left-40 w-72 h-72 bg-pink-500 rounded-full mix-blend-multiply filter blur-xl opacity-20 animate-float" style="animation-delay: 4s"></div>
    </div>

    <!-- Navigation -->
    <nav class="relative z-50 bg-white/5 backdrop-blur-lg border-b border-white/10">
      <div class="container mx-auto px-4 py-4">
        <div class="flex items-center justify-between">
          <div class="flex items-center space-x-3">
            <div class="w-10 h-10 bg-gradient-to-br from-blue-500 to-purple-600 rounded-xl flex items-center justify-center">
              <span class="text-white text-xl font-black">G</span>
            </div>
            <span class="text-white text-xl font-black">GTFS Tools Suite</span>
          </div>
          
          <div class="hidden md:flex items-center space-x-6">
            <a href="#tools" class="text-gray-300 hover:text-white transition-colors">Tools</a>
            <a href="#features" class="text-gray-300 hover:text-white transition-colors">Features</a>
            <a href="https://gtfs.org" target="_blank" class="text-gray-300 hover:text-white transition-colors">Documentation</a>
          </div>
          
          <button class="bg-gradient-to-r from-blue-500 to-purple-600 text-white px-6 py-2 rounded-lg font-semibold hover:shadow-lg hover:shadow-purple-500/50 transition-all">
            Get Started
          </button>
        </div>
      </div>
    </nav>

    <!-- Hero Section -->
    <section class="relative pt-20 pb-32 px-4">
      <div class="container mx-auto max-w-7xl">
        <div class="text-center mb-16 animate-slide-down">
          <div class="inline-block mb-6">
            <span class="bg-gradient-to-r from-blue-500 to-purple-600 text-white px-6 py-2 rounded-full text-sm font-semibold">
              🚀 Professional Transit Tools
            </span>
          </div>
          
          <h1 class="text-6xl md:text-8xl font-black text-white mb-6 leading-tight">
            Build Perfect
            <span class="block text-gradient bg-gradient-to-r from-blue-400 via-purple-400 to-pink-400 bg-clip-text text-transparent">
              GTFS Feeds
            </span>
          </h1>
          
          <p class="text-xl md:text-2xl text-gray-300 max-w-3xl mx-auto mb-8 leading-relaxed">
            Comprehensive suite of tools for creating, validating, and managing GTFS transit feeds. 
            <span class="text-purple-400 font-semibold">Fast, free, and 100% compliant.</span>
          </p>

          <!-- Stats -->
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 max-w-4xl mx-auto mt-12">
            <div class="bg-white/5 backdrop-blur-lg border border-white/10 rounded-2xl p-6 hover:bg-white/10 transition-all">
              <div class="text-4xl font-black text-white mb-2">7</div>
              <div class="text-sm text-gray-400 font-medium">Professional Tools</div>
            </div>
            <div class="bg-white/5 backdrop-blur-lg border border-white/10 rounded-2xl p-6 hover:bg-white/10 transition-all">
              <div class="text-4xl font-black text-white mb-2">100%</div>
              <div class="text-sm text-gray-400 font-medium">GTFS Compliant</div>
            </div>
            <div class="bg-white/5 backdrop-blur-lg border border-white/10 rounded-2xl p-6 hover:bg-white/10 transition-all">
              <div class="text-4xl font-black text-white mb-2">⚡</div>
              <div class="text-sm text-gray-400 font-medium">Lightning Fast</div>
            </div>
            <div class="bg-white/5 backdrop-blur-lg border border-white/10 rounded-2xl p-6 hover:bg-white/10 transition-all">
              <div class="text-4xl font-black text-white mb-2">∞</div>
              <div class="text-sm text-gray-400 font-medium">Free Forever</div>
            </div>
          </div>
        </div>

        <!-- Tools Grid -->
        <div id="tools" class="scroll-mt-20">
          <div class="text-center mb-12">
            <h2 class="text-4xl md:text-5xl font-black text-white mb-4">Choose Your Tool</h2>
            <p class="text-xl text-gray-400 max-w-2xl mx-auto">
              Click any card to start using the tool instantly
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <!-- Frequencies Generator -->
            <NuxtLink 
              to="/gtfs" 
              class="group relative bg-white/5 backdrop-blur-lg border border-white/10 rounded-3xl overflow-hidden hover:border-blue-500/50 transition-all duration-300 hover:shadow-2xl hover:shadow-blue-500/20 hover:scale-105"
            >
              <div class="absolute inset-0 bg-gradient-to-br from-blue-500/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity"></div>
              
              <div class="relative p-8">
                <div class="flex items-center justify-between mb-6">
                  <div class="text-6xl">📊</div>
                  <div class="bg-blue-500/20 text-blue-400 px-3 py-1 rounded-full text-xs font-bold">
                    GENERATOR
                  </div>
                </div>
                
                <h3 class="text-2xl font-black text-white mb-3">Frequencies Generator</h3>
                <p class="text-gray-400 text-sm mb-6 leading-relaxed">
                  Generate GTFS frequencies.txt from trip schedules with automatic interval detection
                </p>
                
                <ul class="space-y-3 mb-6">
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-blue-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    CSV upload & processing
                  </li>
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-blue-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Smart interval merging
                  </li>
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-blue-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Configure exact_times
                  </li>
                </ul>
                
                <div class="flex items-center justify-between text-blue-400 font-semibold group-hover:text-blue-300 transition-colors">
                  <span>Open Tool</span>
                  <svg class="w-5 h-5 group-hover:translate-x-2 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                  </svg>
                </div>
              </div>
            </NuxtLink>

            <!-- Shapes & Stops Generator -->
            <NuxtLink 
              to="/gtfs2" 
              class="group relative bg-white/5 backdrop-blur-lg border border-white/10 rounded-3xl overflow-hidden hover:border-green-500/50 transition-all duration-300 hover:shadow-2xl hover:shadow-green-500/20 hover:scale-105"
            >
              <div class="absolute inset-0 bg-gradient-to-br from-green-500/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity"></div>
              
              <div class="relative p-8">
                <div class="flex items-center justify-between mb-6">
                  <div class="text-6xl">🗺️</div>
                  <div class="bg-green-500/20 text-green-400 px-3 py-1 rounded-full text-xs font-bold">
                    CONVERTER
                  </div>
                </div>
                
                <h3 class="text-2xl font-black text-white mb-3">Shapes & Stops</h3>
                <p class="text-gray-400 text-sm mb-6 leading-relaxed">
                  Convert KML files to GTFS shapes.txt and stops.txt with coordinate validation
                </p>
                
                <ul class="space-y-3 mb-6">
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-green-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Import KML routes
                  </li>
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-green-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Generate shapes.txt
                  </li>
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-green-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Create stops file
                  </li>
                </ul>
                
                <div class="flex items-center justify-between text-green-400 font-semibold group-hover:text-green-300 transition-colors">
                  <span>Open Tool</span>
                  <svg class="w-5 h-5 group-hover:translate-x-2 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                  </svg>
                </div>
              </div>
            </NuxtLink>

            <!-- Stop Times Editor -->
            <NuxtLink 
              to="/gtfs3" 
              class="group relative bg-white/5 backdrop-blur-lg border border-white/10 rounded-3xl overflow-hidden hover:border-purple-500/50 transition-all duration-300 hover:shadow-2xl hover:shadow-purple-500/20 hover:scale-105"
            >
              <div class="absolute inset-0 bg-gradient-to-br from-purple-500/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity"></div>
              
              <div class="relative p-8">
                <div class="flex items-center justify-between mb-6">
                  <div class="text-6xl">⏱️</div>
                  <div class="bg-purple-500/20 text-purple-400 px-3 py-1 rounded-full text-xs font-bold">
                    EDITOR
                  </div>
                </div>
                
                <h3 class="text-2xl font-black text-white mb-3">Stop Times Editor</h3>
                <p class="text-gray-400 text-sm mb-6 leading-relaxed">
                  Generate and edit stop_times.txt with automatic time distribution
                </p>
                
                <ul class="space-y-3 mb-6">
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-purple-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Create new schedules
                  </li>
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-purple-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Edit existing trips
                  </li>
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-purple-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Auto time distribution
                  </li>
                </ul>
                
                <div class="flex items-center justify-between text-purple-400 font-semibold group-hover:text-purple-300 transition-colors">
                  <span>Open Tool</span>
                  <svg class="w-5 h-5 group-hover:translate-x-2 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                  </svg>
                </div>
              </div>
            </NuxtLink>

            <!-- GTFS Validator -->
            <NuxtLink 
              to="/gtfs4" 
              class="group relative bg-white/5 backdrop-blur-lg border border-white/10 rounded-3xl overflow-hidden hover:border-red-500/50 transition-all duration-300 hover:shadow-2xl hover:shadow-red-500/20 hover:scale-105"
            >
              <div class="absolute inset-0 bg-gradient-to-br from-red-500/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity"></div>
              
              <div class="relative p-8">
                <div class="flex items-center justify-between mb-6">
                  <div class="text-6xl">✅</div>
                  <div class="bg-red-500/20 text-red-400 px-3 py-1 rounded-full text-xs font-bold">
                    VALIDATOR
                  </div>
                </div>
                
                <h3 class="text-2xl font-black text-white mb-3">GTFS Validator</h3>
                <p class="text-gray-400 text-sm mb-6 leading-relaxed">
                  Comprehensive GTFS validation with detailed reports in 5-15 seconds
                </p>
                
                <ul class="space-y-3 mb-6">
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-red-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Lightning fast validation
                  </li>
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-red-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Detailed error reports
                  </li>
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-red-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    100% client-side
                  </li>
                </ul>
                
                <div class="flex items-center justify-between text-red-400 font-semibold group-hover:text-red-300 transition-colors">
                  <span>Open Tool</span>
                  <svg class="w-5 h-5 group-hover:translate-x-2 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                  </svg>
                </div>
              </div>
            </NuxtLink>

            <!-- Zones & Fares Generator -->
            <NuxtLink 
              to="/fares" 
              class="group relative bg-white/5 backdrop-blur-lg border border-white/10 rounded-3xl overflow-hidden hover:border-emerald-500/50 transition-all duration-300 hover:shadow-2xl hover:shadow-emerald-500/20 hover:scale-105"
            >
              <div class="absolute inset-0 bg-gradient-to-br from-emerald-500/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity"></div>
              
              <div class="relative p-8">
                <div class="flex items-center justify-between mb-6">
                  <div class="text-6xl">🎯</div>
                  <div class="bg-emerald-500/20 text-emerald-400 px-3 py-1 rounded-full text-xs font-bold">
                    GENERATOR
                  </div>
                </div>
                
                <h3 class="text-2xl font-black text-white mb-3">Zones & Fares</h3>
                <p class="text-gray-400 text-sm mb-6 leading-relaxed">
                  Generate fare zones and pricing rules with 100% FK compliance
                </p>
                
                <ul class="space-y-3 mb-6">
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-emerald-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Auto zone generation
                  </li>
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-emerald-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Fare matrix creation
                  </li>
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-emerald-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Perfect compliance
                  </li>
                </ul>
                
                <div class="flex items-center justify-between text-emerald-400 font-semibold group-hover:text-emerald-300 transition-colors">
                  <span>Open Tool</span>
                  <svg class="w-5 h-5 group-hover:translate-x-2 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                  </svg>
                </div>
              </div>
            </NuxtLink>

            <!-- Speed Fixer -->
            <NuxtLink 
              to="/clean" 
              class="group relative bg-white/5 backdrop-blur-lg border border-white/10 rounded-3xl overflow-hidden hover:border-cyan-500/50 transition-all duration-300 hover:shadow-2xl hover:shadow-cyan-500/20 hover:scale-105"
            >
              <div class="absolute inset-0 bg-gradient-to-br from-cyan-500/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity"></div>
              
              <div class="relative p-8">
                <div class="flex items-center justify-between mb-6">
                  <div class="text-6xl">🚀</div>
                  <div class="bg-cyan-500/20 text-cyan-400 px-3 py-1 rounded-full text-xs font-bold">
                    FIXER
                  </div>
                </div>
                
                <h3 class="text-2xl font-black text-white mb-3">Speed Fixer</h3>
                <p class="text-gray-400 text-sm mb-6 leading-relaxed">
                  Fix speed violations and timing issues without losing data
                </p>
                
                <ul class="space-y-3 mb-6">
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-cyan-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Correct speed violations
                  </li>
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-cyan-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Fix same-time errors
                  </li>
                  <li class="flex items-center text-sm text-gray-300">
                    <svg class="w-5 h-5 mr-3 text-cyan-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                    </svg>
                    Preserve all trips
                  </li>
                </ul>
                
                <div class="flex items-center justify-between text-cyan-400 font-semibold group-hover:text-cyan-300 transition-colors">
                  <span>Open Tool</span>
                  <svg class="w-5 h-5 group-hover:translate-x-2 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                  </svg>
                </div>
              </div>
            </NuxtLink>
          </div>
        </div>
      </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="relative py-24 px-4 scroll-mt-20">
      <div class="container mx-auto max-w-7xl">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-black text-white mb-4">Why Choose Us?</h2>
          <p class="text-xl text-gray-400 max-w-2xl mx-auto">
            Built by transit professionals, for transit professionals
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div class="bg-white/5 backdrop-blur-lg border border-white/10 rounded-2xl p-8 text-center hover:bg-white/10 transition-all">
            <div class="bg-gradient-to-br from-blue-500 to-purple-600 w-16 h-16 rounded-2xl flex items-center justify-center mx-auto mb-6">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>
              </svg>
            </div>
            <h3 class="text-xl font-bold text-white mb-3">Lightning Fast</h3>
            <p class="text-gray-400 text-sm leading-relaxed">
              Client-side processing means instant results with no server delays
            </p>
          </div>

          <div class="bg-white/5 backdrop-blur-lg border border-white/10 rounded-2xl p-8 text-center hover:bg-white/10 transition-all">
            <div class="bg-gradient-to-br from-green-500 to-emerald-600 w-16 h-16 rounded-2xl flex items-center justify-center mx-auto mb-6">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
              </svg>
            </div>
            <h3 class="text-xl font-bold text-white mb-3">100% Private</h3>
            <p class="text-gray-400 text-sm leading-relaxed">
              Your data never leaves your browser - complete privacy guaranteed
            </p>
          </div>

          <div class="bg-white/5 backdrop-blur-lg border border-white/10 rounded-2xl p-8 text-center hover:bg-white/10 transition-all">
            <div class="bg-gradient-to-br from-purple-500 to-pink-600 w-16 h-16 rounded-2xl flex items-center justify-center mx-auto mb-6">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
              </svg>
            </div>
            <h3 class="text-xl font-bold text-white mb-3">GTFS Compliant</h3>
            <p class="text-gray-400 text-sm leading-relaxed">
              100% specification compliant output ready for any GTFS consumer
            </p>
          </div>

          <div class="bg-white/5 backdrop-blur-lg border border-white/10 rounded-2xl p-8 text-center hover:bg-white/10 transition-all">
            <div class="bg-gradient-to-br from-orange-500 to-red-600 w-16 h-16 rounded-2xl flex items-center justify-center mx-auto mb-6">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
              </svg>
            </div>
            <h3 class="text-xl font-bold text-white mb-3">Free Forever</h3>
            <p class="text-gray-400 text-sm leading-relaxed">
              No subscriptions, no hidden costs - completely free to use
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="relative py-24 px-4">
      <div class="container mx-auto max-w-4xl text-center">
        <div class="bg-gradient-to-r from-blue-600 via-purple-600 to-pink-600 rounded-3xl p-12 md:p-16 relative overflow-hidden">
          <div class="absolute inset-0 bg-black/20"></div>
          
          <div class="relative z-10">
            <h2 class="text-4xl md:text-5xl font-black text-white mb-6">
              Ready to Get Started?
            </h2>
            <p class="text-xl text-purple-100 mb-8 max-w-2xl mx-auto leading-relaxed">
              Choose a tool above and start creating professional GTFS feeds in minutes
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4 justify-center">
              <a href="#tools" class="inline-block bg-white text-purple-600 px-8 py-4 rounded-xl font-bold text-lg hover:bg-purple-50 transition-all shadow-lg hover:shadow-xl transform hover:scale-105">
                Browse Tools
              </a>
              <a href="https://gtfs.org" target="_blank" class="inline-block bg-white/20 backdrop-blur-lg text-white px-8 py-4 rounded-xl font-bold text-lg hover:bg-white/30 transition-all border-2 border-white/30 hover:border-white/50">
                GTFS Docs
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="relative bg-black/20 backdrop-blur-lg border-t border-white/10 py-12 px-4">
      <div class="container mx-auto max-w-7xl">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
          <div>
            <div class="flex items-center space-x-3 mb-4">
              <div class="w-10 h-10 bg-gradient-to-br from-blue-500 to-purple-600 rounded-xl flex items-center justify-center">
                <span class="text-white text-xl font-black">G</span>
              </div>
              <span class="text-white text-xl font-black">GTFS Tools</span>
            </div>
            <p class="text-gray-400 text-sm leading-relaxed">
              Professional tools for creating and managing GTFS transit feeds.
            </p>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-4">Tools</h4>
            <ul class="space-y-2 text-sm">
              <li><NuxtLink to="/gtfs" class="text-gray-400 hover:text-white transition-colors">Frequencies</NuxtLink></li>
              <li><NuxtLink to="/gtfs2" class="text-gray-400 hover:text-white transition-colors">Shapes & Stops</NuxtLink></li>
              <li><NuxtLink to="/gtfs3" class="text-gray-400 hover:text-white transition-colors">Stop Times</NuxtLink></li>
              <li><NuxtLink to="/gtfs4" class="text-gray-400 hover:text-white transition-colors">Validator</NuxtLink></li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-4">More Tools</h4>
            <ul class="space-y-2 text-sm">
              <li><NuxtLink to="/fares" class="text-gray-400 hover:text-white transition-colors">Zones & Fares</NuxtLink></li>
              <li><NuxtLink to="/clean" class="text-gray-400 hover:text-white transition-colors">Speed Fixer</NuxtLink></li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-4">Resources</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="https://gtfs.org" target="_blank" class="text-gray-400 hover:text-white transition-colors">GTFS Spec</a></li>
              <li><a href="https://gtfs.org/schedule/reference/" target="_blank" class="text-gray-400 hover:text-white transition-colors">Reference</a></li>
              <li><a href="https://gtfs.org/schedule/best-practices/" target="_blank" class="text-gray-400 hover:text-white transition-colors">Best Practices</a></li>
            </ul>
          </div>
        </div>
        
        <div class="border-t border-white/10 pt-8 text-center">
          <p class="text-gray-400 text-sm">&copy; 2026 GTFS Tools Suite. Built with Nuxt 3 & Vue 3.</p>
          <p class="text-gray-500 text-sm mt-2">Made with ❤️ for the transit community</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
useHead({
  title: 'GTFS Tools Suite - Professional Transit Data Tools',
  meta: [
    { name: 'description', content: 'Comprehensive suite of tools for creating, validating, and managing GTFS transit feeds. Fast, free, and 100% compliant.' },
  ]
})
</script>

<style scoped>
/* Smooth scrolling */
html {
  scroll-behavior: smooth;
}

</style>
