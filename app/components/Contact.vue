<template>
  <section class="py-20 bg-dark" id="contact">
    <div class="container mx-auto px-6">
      <div class="max-w-4xl mx-auto">
        <div class="text-center mb-16">
          <h2 class="text-3xl md:text-4xl font-bold text-white mb-4"><span class="border-b-4 border-primary pb-2">Get In Touch</span></h2>
          <p class="text-slate-400">Have a project in mind or just want to say hi? I'd love to hear from you.</p>
        </div>

        <div class="grid md:grid-cols-2 gap-12">
           <!-- Contact Info -->
           <div class="space-y-8">
             <div class="flex items-start gap-4">
               <div class="w-12 h-12 rounded-full bg-white/5 flex items-center justify-center text-primary shrink-0">
                 <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" /></svg>
               </div>
               <div>
                 <h3 class="text-lg font-bold text-white">Email</h3>
                 <p class="text-slate-400 mt-1">contact@ej-portfolio.dev</p>
                 <p class="text-xs text-slate-500 mt-1">Typical response time: &lt; 24 hours</p>
               </div>
             </div>
             
             <div class="flex items-start gap-4">
               <div class="w-12 h-12 rounded-full bg-white/5 flex items-center justify-center text-primary shrink-0">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" /><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" /></svg>
               </div>
               <div>
                 <h3 class="text-lg font-bold text-white">Location</h3>
                 <p class="text-slate-400 mt-1">Remote / Worldwide</p>
               </div>
             </div>

             <div class="p-6 bg-gradient-to-br from-primary/10 to-secondary/10 rounded-2xl border border-white/5 mt-8">
               <p class="text-slate-300 italic">"Simplicity is the soul of efficiency."</p>
               <p class="text-right text-sm text-primary font-bold mt-2">- Austin Freeman</p>
             </div>
           </div>

           <!-- Contact Form -->
           <form class="space-y-4" @submit.prevent>
             <div>
               <label for="name" class="block text-sm font-medium text-slate-400 mb-2">Name</label>
               <input type="text" id="name" class="w-full bg-darklighter border border-white/10 rounded-lg px-4 py-3 text-white focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors" placeholder="Your Name">
             </div>
             <div>
               <label for="email" class="block text-sm font-medium text-slate-400 mb-2">Email</label>
               <input type="email" id="email" class="w-full bg-darklighter border border-white/10 rounded-lg px-4 py-3 text-white focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors" placeholder="your@email.com">
             </div>
             <div>
               <label for="message" class="block text-sm font-medium text-slate-400 mb-2">Message</label>
               <textarea id="message" rows="4" class="w-full bg-darklighter border border-white/10 rounded-lg px-4 py-3 text-white focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors" placeholder="Tell me about your project..."></textarea>
             </div>
             <button type="submit" class="w-full bg-white text-dark font-bold py-3 rounded-lg hover:bg-slate-200 transition-colors shadow-lg shadow-white/10">
               Send Message
             </button>
           </form>
        </div>
      </div>
    </div>
  </section>
</template>
