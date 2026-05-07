<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)
const selectedExp = ref(null)

const openModal = (exp) => { selectedExp.value = exp }
const closeModal = () => { selectedExp.value = null }



const projects = [
  {
    id: 1,
    title: 'Eco Inventory',
    category: 'Fullstack App',
    bg: 'bg-[#1A1A1A]',
    light: false,
  },
  {
    id: 2,
    title: 'Admin Dashboard',
    category: 'Vue + Laravel',
    bg: 'bg-[#E8E4DC]',
    light: true,
  },
  {
    id: 3,
    title: 'Portfolio v1',
    category: 'Frontend',
    bg: 'bg-[#C8D8E4]',
    light: true,
  },
]

const services = [
  {
    name: 'Web Development',
    desc: 'Building fast, scalable web apps with Vue, Django, and Laravel.',
  },
  {
    name: 'UI / UX Design',
    desc: 'Clean, user-centered interfaces that feel intuitive and premium.',
  },
  {
    name: 'API & Backend',
    desc: 'RESTful APIs, database design, and server-side architecture.',
  },
  {
    name: 'Consultation',
    desc: 'Tech stack advice, architecture review, and project planning.',
  },
]

const clients = ['Acme', 'Kanba', 'Goldline', 'Asgardia']

const navLinks = ['About', 'Projects', 'Contact']

const experiences = [
  {
    type: 'competition',
    badge: '🌏',
    badgeBg: 'bg-white/10',
    badgeText: 'text-white',
    label: 'International',
    gradient: 'from-neutral-900 to-neutral-800',
    scrim: 'from-transparent via-black/50 to-black/100',
    title: 'WorldSkills ASEAN Singapore 2023',
    org: 'WorldSkills · Singapore',
    year: '2023',
    desc: 'ตัวแทนประเทศไทยสาขา Web Technology ในระดับอาเซียน สร้าง Web App สโมสรฟุตบอลครบวงจร',
    tags: ['React TS', 'Laravel', 'MySQL', 'Redis'],
    details: 'เป็นตัวแทนประเทศไทยเข้าร่วมการแข่งขัน WorldSkills ASEAN ณ ประเทศสิงคโปร์ ในสาขา Web Technology\n\nโจทย์การแข่งขัน: พัฒนา Web Application ครบวงจรสำหรับสโมสรฟุตบอล ประกอบด้วยระบบจำหน่ายและจัดการตั๋วชมการแข่งขัน, แสดงผลคะแนนแบบ Real-time, ตารางการแข่งขัน, และข้อมูลนักกีฬา\n\nกระบวนการทำงาน: วิเคราะห์ Requirements, Software Architecture Design, UX/UI Design, Database Design, Full-stack Development, Deployment บน Simulated Server\n\nเทคโนโลยี: React TypeScript, Laravel, MySQL, Redis',
    image: new URL('../assets/worldskills-asean.jpeg', import.meta.url).href,
  },
  {
    type: 'competition',
    badge: '🥈',
    badgeBg: 'bg-white/10',
    badgeText: 'text-white',
    label: 'National',
    gradient: 'from-neutral-900 to-neutral-800',
    scrim: 'from-transparent via-black/50 to-black/100',
    title: 'งานแข่งขันฝีมือแรงงานแห่งชาติ ครั้งที่ 29',
    org: 'กรมพัฒนาฝีมือแรงงาน · ไทย',
    year: '2023',
    desc: 'รางวัลเหรียญเงิน อันดับ 2 ของประเทศ สาขา Web Technology ในการแข่งขันระดับชาติ',
    tags: ['React', 'Laravel', 'MySQL', 'CSS Advanced'],
    details: 'คว้ารางวัลเหรียญเงิน (อันดับที่ 2 ของประเทศ) ในการแข่งขันฝีมือแรงงานแห่งชาติ ครั้งที่ 29 สาขา Web Technology\n\nการแข่งขันแบ่งเป็นหลาย Module ได้แก่:\n• การออกแบบ UX/UI สำหรับเว็บไซต์\n• การเขียน HTML/CSS ขั้นสูง\n• การพัฒนา Web Application แบบ End-to-End ด้วย REST API\n• การ Deploy ระบบลง Simulated Server\n\nเทคโนโลยี: React, Laravel, MySQL',
    image: new URL('../assets/worldskill-national.jpeg', import.meta.url).href,
  },
  {
    type: 'internship',
    badge: '💼',
    badgeBg: 'bg-white/10',
    badgeText: 'text-white',
    label: 'Internship',
    gradient: 'from-neutral-900 to-neutral-800',
    scrim: 'from-transparent via-black/50 to-black/100',
    title: 'Software Developer Intern',
    org: 'Gosoft (Thailand) · CPALL Group',
    year: '2024',
    desc: 'พัฒนาระบบ ERP สำหรับ OCR Stock และจัดการคลังสินค้าของเครือ CP (7-Eleven)',
    tags: ['React TS', 'Express.js', 'AWS', 'PostgreSQL', 'MongoDB'],
    details: 'ร่วมพัฒนาระบบ ERP Web Application สำหรับกลุ่มบริษัทในเครือ CPALL (รวมถึง 7-Eleven) โดยมุ่งเน้นระบบ OCR เพื่อสแกนและจัดการข้อมูล Stock อย่างเป็นระบบ\n\nขอบเขตงาน:\n• ออกแบบ UX/UI ตั้งแต่ต้นจนสมบูรณ์ (Wireframe, Hi-Fi Design)\n• พัฒนา Frontend 80% ด้วย React TypeScript\n• ร่วมพัฒนา Backend กับทีม และออกแบบ Solution สำหรับ OCR ให้มีประสิทธิภาพสูงสุด\n• Backend พัฒนาไปได้ประมาณ 50% ของ Feature ทั้งหมด\n\nเทคโนโลยี: React TypeScript, Express.js, AWS, PostgreSQL, MongoDB',
    image: new URL('../assets/gosoft.jpg', import.meta.url).href,
  },
]
</script>

<template>
  <!-- Warm gray page background -->
  <div class="min-h-screen  font-sans antialiased">

    <!-- ─── Navbar ─── -->
    <header class="sticky top-0 z-50 bg backdrop-blur-md">
      <div class="max-w-[1126px] mx-auto px-5 h-14 flex items-center justify-between">

        <!-- Brand -->
        <div class="flex items-center gap-2">
          
          <span class="text-[#111] font-medium text-md tracking-tight">Prakan Suma <span class="font-light"> Portfolio</span></span>
        </div>

        <!-- Menu -->
         <ul class="flex gap-10">
           <li v-for="link in navLinks" :key="link">
             <a
               :href="`#${link.toLowerCase()}`"
               class="text-[#111] text-sm py-2  hover:opacity-60 transition-opacity duration-200"
               @click="menuOpen = false"
             >
               {{ link }}
             </a>
           </li>
         </ul>
        
      </div>

    </header>

    <!-- ─── Page Body ─── -->
    <main class="max-w-[1126px] mx-auto px-5">

      <!-- ─── Hero ─── -->
      <section id="about" class="flex flex-col items-center py-10 px-8 my-4 mt-0  bg-[#F5F5F7] rounded-2xl">

        <!-- Avatar + name row -->
        <div class="flex flex-col items-center gap-3 mb-7">
          <!-- Avatar wrapper with KMITL badge -->
          <div class="relative inline-flex shrink-0">
            <!-- Main avatar circle -->
            <img
              src="../assets/avatar.jpg"
              alt="Prakan Suma"
              class="size-30 rounded-full object-cover ring-4 ring-white shadow-md"
            />
            <!-- KMITL badge -->
            <div class="absolute -top-1 -right-1 z-10 size-10 rounded-full bg-white ring-1 ring-white shadow-md overflow-hidden flex items-center justify-center">
              <img
                src="../assets/kmitl.png"
                alt="KMITL"
                class="w-full h-full object-cover rounded-full"
              />
            </div>
          </div>
          <div>
            <p class="text-[#111] font-semibold text-center">Mr. Prakan Suma</p>
            <p class="text-[#888] text-sm text-center">Fullstack Developer</p>
          </div>
        </div>


        <!-- Subtext -->
        <p class="text-[#555] text-sm leading-relaxed max-w-sm mb-7 text-center">
          สวัสดีครับ ผม <span class="font-medium text-[#111]">เนตร</span>, Fullstack Developer ที่ถนัดสร้าง Web Application ตั้งแต่ฝั่ง Frontend จนถึง Backend จบการศึกษาจากสถาบันเทคโนโลยีพระจอมเกล้าเจ้าคุณทหารลาดกระบัง (KMITL) ชอบออกแบบ UX ที่ใช้งานง่าย และสร้างระบบที่ Scale ได้จริงครับ
        </p>

        <!-- CTAs -->
        <div class="flex items-center gap-3 mt-8">
          <a
            id="cta-contact"
            href="#contact"
            class="inline-flex items-center gap-2 bg-[#111] text-white text-sm font-medium px-5 py-2.5 rounded-full hover:bg-[#333] transition-all duration-200"
          >
            Contact Me
            <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
            </svg>
          </a>
          <a
            id="cta-projects"
            href="#projects"
            class="inline-flex items-center gap-1.5 text-[#111] text-sm font-medium px-5 py-2.5 rounded-full border border-[#D0D0D0] bg-white hover:bg-[#F5F5F5] transition-all duration-200"
          >
            Projects
          </a>
        </div>
      </section>

      <!-- ─── Experience & Achievements ─── -->
      <section id="experience" class="py-10 px-8 bg-[#F5F5F7] rounded-2xl my-4">
        <!-- Section header -->
        <div class="flex items-center justify-between mb-8">
          <div>
            <h2 class="text-[#111] font-semibold text-xl tracking-tight">Experience &amp; Achievements</h2>
          </div>
          <span class="text-xs font-medium text-[#6E6E73] bg-white border border-[#E5E5E5] px-3 py-1 rounded-full">3 highlights</span>
        </div>

        <!-- Cards grid -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
          <div
            v-for="exp in experiences"
            :key="exp.title"
            class="relative rounded-2xl overflow-hidden h-82 shadow-[0_2px_12px_rgba(0,0,0,0.08)] hover:shadow-[0_12px_40px_rgba(0,0,0,0.15)] hover:-translate-y-1.5 active:scale-[0.98] transition-all duration-200 group cursor-pointer"
            @click="openModal(exp)"
          >
            <!-- ── Layer 0: Full-bleed background image ── -->
            <div class="absolute inset-0 z-0 overflow-hidden">
              <img
                v-if="exp.image"
                :src="exp.image"
                :alt="exp.title"
                class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
              />
              <!-- Fallback gradient if no image -->
              <div
                v-else
                :class="['absolute inset-0 bg-gradient-to-br', exp.gradient]"
              ></div>

              <!-- Decorative circles (subtle overlay on image) -->
              <div class="absolute -top-8 -right-8 w-36 h-36 rounded-full bg-white/10"></div>
              
              <!-- Big emoji centered (optional overlay or fallback) -->
              <div v-if="!exp.image" class="absolute inset-0 flex items-center justify-center">
                <span class="text-7xl select-none drop-shadow-md group-hover:scale-110 transition-transform duration-300">{{ exp.badge }}</span>
              </div>

              <!-- Year pill top-right -->
              <span class="absolute top-3 right-3 text-[10px] font-semibold text-white bg-black/40 backdrop-blur-sm px-2.5 py-1 rounded-full">{{ exp.year }}</span>
            </div>

            <!-- ── Layer 1: Scrim — transparent top, tinted black bottom ── -->
            <div
              :class="['absolute inset-0 z-10 bg-gradient-to-b', exp.scrim]"
            ></div>

            <!-- ── Layer 2: Content floating on top ── -->
            <div class="absolute inset-0 z-20 flex flex-col justify-end p-5">
              <!-- Type badge -->
              <span :class="['self-start text-[10px] font-semibold px-2.5 py-1 rounded-full mb-2 backdrop-blur-md border border-white/10', exp.badgeBg, exp.badgeText]">
                {{ exp.label }}
              </span>
              <h3 class="text-white font-semibold text-sm leading-snug mb-1 group-hover:text-blue-200 transition-colors duration-200">{{ exp.title }}</h3>
              <p class="text-blue-300 text-xs font-medium mb-2">{{ exp.org }}</p>
              <p class="text-white/80 text-xs leading-relaxed line-clamp-2">{{ exp.desc }}</p>
              <!-- Tech tags -->
              <div class="flex flex-wrap gap-1 mt-2">
                <span v-for="tag in exp.tags" :key="tag" class="text-[9px] font-medium text-white/90 bg-white/10 px-2 py-0.5 rounded-full border border-white/5">
                  {{ tag }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ─── Projects ─── -->
      <section id="projects" class="py-10 px-8 bg-[#F5F5F7] rounded-2xl my-4">
        <!-- Section header -->
        <div class="flex items-center justify-between mb-8">
          <div>
            <h2 class="text-[#111] font-semibold text-xl tracking-tight">Projects</h2>
          </div>
          <span class="text-xs font-medium text-[#6E6E73] bg-white border border-[#E5E5E5] px-3 py-1 rounded-full">3 projects</span>
        </div>

        <div class="flex flex-col gap-5">

          <!-- ── Card 1: BLYLAB — Full width, Graduation Project ── -->
          <a
            href="https://018e5d5b-917b-4707-9e10-f2373f4fd767.cloud.ce.kmitl.ac.th/"
            target="_blank"
            rel="noopener noreferrer"
            class="group relative rounded-2xl overflow-hidden h-[340px] shadow-[0_2px_12px_rgba(0,0,0,0.08)] hover:shadow-[0_16px_48px_rgba(0,0,0,0.18)] hover:-translate-y-1 active:scale-[0.99] transition-all duration-300 cursor-pointer block"
          >
            <!-- Background gradient -->
            <div class="absolute inset-0 bg-gradient-to-br from-[#0f0f14] via-[#1a1035] to-[#0d2340]"></div>
            
            <!-- Project Image/Mockup Floating -->
            <div class=" absolute top-6 -right-20 w-[600px] h-[400px] opacity-40 group-hover:opacity-60 group-hover:-translate-x-5 transition-all duration-700 pointer-events-none ">
              <img
                src="../assets/BLYLAB-preview.png"
                alt="BLYLAB Preview"
                class=" w-full h-full object-contain rounded-xl shadow-2xl rotate-2 "
              />
            </div>

            <!-- Animated glow orbs -->
            <div class="absolute top-1/4 left-1/4 w-64 h-64 bg-violet-600/20 rounded-full blur-3xl group-hover:bg-violet-500/30 transition-colors duration-700"></div>
            <div class="absolute bottom-1/4 right-1/4 w-48 h-48 bg-cyan-500/15 rounded-full blur-3xl group-hover:bg-cyan-400/25 transition-colors duration-700"></div>
            
            <!-- Content -->
            <div class="absolute inset-0 flex flex-col justify-between p-8 z-10">
              <!-- Top row -->
              <div class="flex items-start justify-between">
                <div class="flex items-center gap-2">
                  <span class="text-[10px] font-semibold text-violet-300 bg-violet-500/20 border border-violet-400/20 px-2.5 py-1 rounded-full backdrop-blur-sm">Graduation Project</span>
                  <span class="text-[10px] font-semibold text-cyan-300 bg-cyan-500/20 border border-cyan-400/20 px-2.5 py-1 rounded-full backdrop-blur-sm">KMITL · 2025</span>
                </div>
                <!-- Live link indicator -->
                <span class="flex items-center gap-1.5 text-[10px] font-semibold text-emerald-300 bg-emerald-500/15 border border-emerald-400/20 px-2.5 py-1 rounded-full backdrop-blur-sm group-hover:bg-emerald-400/25 transition-colors duration-200">
                  <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                  Live
                </span>
              </div>

              <!-- Main content -->
              <div>
                <h3 class="text-left text-white font-bold text-2xl md:text-3xl tracking-tight leading-tight mb-3 group-hover:text-violet-200 transition-colors duration-300">
                  BLYLAB
                  <span class="text-violet-400 font-light sha drop-shadow-pink-400"> — Assembly Visual Programming</span>
                </h3>
                <p class="text-left text-white/60 text-sm leading-relaxed max-w-2xl mb-5">
                  โปรเจคจบการศึกษา สจล. นำภาษา Assembly มาสู่รูปแบบ Visual Programming ด้วยการลากวางโหนดแทนการเขียนโค้ด พร้อมจำลองสิ่งที่ปกติมองไม่เห็น ทั้ง Debug Log, Terminal, Registers, Flags, Memory และ Hardware Simulator เช่น 7-Segment Display และ LED Panel รองรับการเข้าสู่ระบบผ่าน Google OAuth และจัดการ Session ด้วย JWT
                </p>

                <!-- Tech stack -->
                <div class="flex flex-wrap gap-1.5 mt-4">
                  <span v-for="tag in ['Next.js TS', 'Tailwind', 'Golang', 'PostgreSQL', 'KMITL CE Cloud', 'Google OAuth', 'JWT']" :key="tag"
                    class="text-[10px] font-medium text-white/70 bg-white/8 border border-white/10 px-2.5 py-1 rounded-full">
                    {{ tag }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Arrow indicator -->
            <div class="absolute bottom-8 right-8 w-10 h-10 rounded-full bg-white/10 border border-white/15 flex items-center justify-center group-hover:bg-white/20 group-hover:translate-x-1 transition-all duration-300 z-20">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
              </svg>
            </div>
          </a>

          <!-- ── Cards 2 & 3: UX/UI Projects — 2-column grid ── -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-5">

            <!-- Card 2: Gomate -->
            <a
              href="https://www.figma.com/design/K9GXCUxHDVyrTYu0OlSxPL/Gomate?node-id=1511-816&t=Xh0HgAUtNFmAEbaR-1"
              target="_blank"
              rel="noopener noreferrer"
              class="group relative rounded-2xl overflow-hidden h-[280px] shadow-[0_2px_12px_rgba(0,0,0,0.08)] hover:shadow-[0_16px_48px_rgba(0,0,0,0.18)] hover:-translate-y-1 active:scale-[0.99] transition-all duration-300 cursor-pointer block"
            >
              <!-- Background Image with Overlay -->
              <div class="absolute inset-0 z-0">
                <img
                  src="../assets/GOMATE-preview.png"
                  alt="Gomate Preview"
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/60 to-black/20"></div>
              </div>

              <div class="absolute inset-0 flex flex-col justify-between p-7 z-10">
                <div class="flex items-start justify-between">
                  <span class="text-[10px] font-semibold text-blue-300 bg-blue-500/20 border border-blue-400/20 px-2.5 py-1 rounded-full backdrop-blur-sm">UX/UI Design</span>
                  <span class="flex items-center gap-1.5 text-[10px] font-semibold text-white/70 bg-white/5 border border-white/10 px-2.5 py-1 rounded-full backdrop-blur-sm">
                    <svg width="8" height="12" viewBox="0 0 8 12" fill="none" xmlns="http://www.w3.org/2000/svg" class="w-2 h-3">
                      <path d="M2 0C0.89543 0 0 0.89543 0 2C0 3.10457 0.89543 4 2 4H4V0H2Z" fill="#F24E1E"/>
                      <path d="M6 0C4.89543 0 4 0.89543 4 2C4 3.10457 4.89543 4 6 4C7.10457 4 8 3.10457 8 2C8 0.89543 7.10457 0 6 0Z" fill="#FF7262"/>
                      <path d="M4 4H2C0.89543 4 0 4.89543 0 6C0 7.10457 0.89543 8 2 8H4V4Z" fill="#A259FF"/>
                      <path d="M4 8H2C0.89543 8 0 8.89543 0 10C0 11.1046 0.89543 12 2 12C3.10457 12 4 11.1046 4 10V8Z" fill="#1ABCFE"/>
                      <path d="M8 6C8 4.89543 7.10457 4 6 4C4.89543 4 4 4.89543 4 6C4 7.10457 4.89543 8 6 8C7.10457 8 8 7.10457 8 6Z" fill="#0ACF83"/>
                    </svg>
                    Figma
                  </span>
                </div>

                <div>
                  <h3 class="text-white font-semibold text-xl tracking-tight mb-2 group-hover:text-blue-200 transition-colors duration-300">Gomate</h3>
                  <p class="text-white/60 text-xs leading-relaxed mb-4">
                    ออกแบบ Mobile App สำหรับการเดินทางร่วมกัน, แชร์ค่าใช้จ่าย ลดมลพิษ เชื่อมต่อคนที่เดินทางไปทิศทางเดียวกันในเวลาที่ใช่
                  </p>
                  <div class="flex flex-wrap gap-1.5 mt-4">
                    <span v-for="tag in ['Mobile App', 'Ride Sharing', 'Green Tech']" :key="tag"
                      class="text-[10px] font-medium text-white/60 bg-white/8 border border-white/10 px-2.5 py-1 rounded-full">
                      {{ tag }}
                    </span>
                  </div>
                </div>
              </div>

              <div class="absolute bottom-7 right-7 w-9 h-9 rounded-full bg-white/10 border border-white/15 flex items-center justify-center group-hover:bg-white/20 group-hover:translate-x-1 transition-all duration-300 z-20">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                </svg>
              </div>
            </a>

            <!-- Card 3: DKSH -->
            <a
              href="https://www.figma.com/design/Rf4I6XJu1BHy6969pho8Br/DKSH?node-id=0-1&t=FICHAJ8w7Brmy3tU-1"
              target="_blank"
              rel="noopener noreferrer"
              class="group relative rounded-2xl overflow-hidden h-[280px] shadow-[0_2px_12px_rgba(0,0,0,0.08)] hover:shadow-[0_16px_48px_rgba(0,0,0,0.18)] hover:-translate-y-1 active:scale-[0.99] transition-all duration-300 cursor-pointer block"
            >
              <!-- Background Image with Overlay -->
              <div class="absolute inset-0 z-0">
                <img
                  src="../assets/DKSH-preview.png"
                  alt="DKSH Preview"
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/60 to-black/20"></div>
              </div>

              <div class="absolute inset-0 flex flex-col justify-between p-7 z-10">
                <div class="flex items-start justify-between">
                  <span class="text-[10px] font-semibold text-red-300 bg-red-500/20 border border-red-400/20 px-2.5 py-1 rounded-full backdrop-blur-sm">UX/UI Design</span>
                  <span class="flex items-center gap-1.5 text-[10px] font-semibold text-white/70 bg-white/5 border border-white/10 px-2.5 py-1 rounded-full backdrop-blur-sm">
                    <svg width="8" height="12" viewBox="0 0 8 12" fill="none" xmlns="http://www.w3.org/2000/svg" class="w-2 h-3">
                      <path d="M2 0C0.89543 0 0 0.89543 0 2C0 3.10457 0.89543 4 2 4H4V0H2Z" fill="#F24E1E"/>
                      <path d="M6 0C4.89543 0 4 0.89543 4 2C4 3.10457 4.89543 4 6 4C7.10457 4 8 3.10457 8 2C8 0.89543 7.10457 0 6 0Z" fill="#FF7262"/>
                      <path d="M4 4H2C0.89543 4 0 4.89543 0 6C0 7.10457 0.89543 8 2 8H4V4Z" fill="#A259FF"/>
                      <path d="M4 8H2C0.89543 8 0 8.89543 0 10C0 11.1046 0.89543 12 2 12C3.10457 12 4 11.1046 4 10V8Z" fill="#1ABCFE"/>
                      <path d="M8 6C8 4.89543 7.10457 4 6 4C4.89543 4 4 4.89543 4 6C4 7.10457 4.89543 8 6 8C7.10457 8 8 7.10457 8 6Z" fill="#0ACF83"/>
                    </svg>
                    Figma
                  </span>
                </div>

                <div>
                  <h3 class="text-white font-bold text-xl tracking-tight mb-2 group-hover:text-red-200 transition-colors duration-300">DKSH Document Portal</h3>
                  <p class="text-white/60 text-xs leading-relaxed mb-4">
                    ออกแบบ Web Application สำหรับองค์กร ระบบอัปโหลดและจัดการเอกสาร PDF ภายใน เน้นความชัดเจน ใช้งานง่าย และ Workflow แบบ B2B ที่สะอาดตา
                  </p>
                  <div class="flex flex-wrap gap-1.5 mt-4 ">
                    <span v-for="tag in ['Web App', 'Enterprise', 'Document Mgmt']" :key="tag"
                      class="text-[10px] font-medium text-white/60 bg-white/8 border border-white/10 px-2.5 py-1 rounded-full">
                      {{ tag }}
                    </span>
                  </div>
                </div>
              </div>

              <div class="absolute bottom-7 right-7 w-9 h-9 rounded-full bg-white/10 border border-white/15 flex items-center justify-center group-hover:bg-white/20 group-hover:translate-x-1 transition-all duration-300 z-20">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                </svg>
              </div>
            </a>

          </div>
        </div>
      </section>

      <!-- ─── Contact ─── -->
      <section id="contact" class="py-10 px-8 bg-[#F5F5F7] rounded-2xl my-4">
        <!-- Section header -->
        <div class="flex items-center justify-between mb-8">
          <div>
            <h2 class="text-[#111] text-left  font-semibold text-xl tracking-tight">Contact</h2>
            <p class="text-[#888] text-sm mt-0.5">ติดต่อผมได้ที่ช่องทางเหล่านี้เลยครับ</p>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">

          <!-- Email -->
          <a
            href="mailto:prakan.suma@gmail.com"
            class="group flex items-center gap-4 bg-white rounded-2xl px-5 py-4 shadow-[0_2px_8px_rgba(0,0,0,0.06)] hover:shadow-[0_8px_24px_rgba(0,0,0,0.12)] hover:-translate-y-0.5 transition-all duration-200"
          >
            <div class="w-10 h-10 rounded-full bg-red-50 flex items-center justify-center shrink-0 group-hover:bg-red-100 transition-colors duration-200">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 text-red-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
              </svg>
            </div>
            <div>
              <p class="text-[#111] text-left text-sm font-medium">Email</p>
              <p class="text-[#888] text-xs">prakan.suma@gmail.com</p>
            </div>
            <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-[#CCC] ml-auto group-hover:text-[#111] group-hover:translate-x-0.5 transition-all duration-200" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
            </svg>
          </a>

          <!-- Phone -->
          <a
            href="tel:0653312203"
            class="group flex items-center gap-4 bg-white rounded-2xl px-5 py-4 shadow-[0_2px_8px_rgba(0,0,0,0.06)] hover:shadow-[0_8px_24px_rgba(0,0,0,0.12)] hover:-translate-y-0.5 transition-all duration-200"
          >
            <div class="w-10 h-10 rounded-full bg-green-50 flex items-center justify-center shrink-0 group-hover:bg-green-100 transition-colors duration-200">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 text-green-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
              </svg>
            </div>
            <div>
              <p class="text-[#111] text-left text-sm font-medium">Phone</p>
              <p class="text-[#888] text-xs">065-331-2203</p>
            </div>
            <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-[#CCC] ml-auto group-hover:text-[#111] group-hover:translate-x-0.5 transition-all duration-200" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
            </svg>
          </a>

          <!-- Facebook -->
          <a
            href="https://web.facebook.com/porddavitz/"
            target="_blank"
            rel="noopener noreferrer"
            class="group flex items-center gap-4 bg-white rounded-2xl px-5 py-4 shadow-[0_2px_8px_rgba(0,0,0,0.06)] hover:shadow-[0_8px_24px_rgba(0,0,0,0.12)] hover:-translate-y-0.5 transition-all duration-200"
          >
            <div class="w-10 h-10 rounded-full bg-blue-50 flex items-center justify-center shrink-0 group-hover:bg-blue-100 transition-colors duration-200">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 text-blue-600" viewBox="0 0 24 24" fill="currentColor">
                <path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/>
              </svg>
            </div>
            <div>
              <p class="text-[#111] text-left text-sm font-medium">Facebook</p>
              <p class="text-[#888] text-xs">Prakan Suma</p>
            </div>
            <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-[#CCC] ml-auto group-hover:text-[#111] group-hover:translate-x-0.5 transition-all duration-200" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
            </svg>
          </a>

          <!-- LinkedIn -->
          <a
            href="https://www.linkedin.com/in/prakan-suma-329aa930a/"
            target="_blank"
            rel="noopener noreferrer"
            class="group flex items-center gap-4 bg-white rounded-2xl px-5 py-4 shadow-[0_2px_8px_rgba(0,0,0,0.06)] hover:shadow-[0_8px_24px_rgba(0,0,0,0.12)] hover:-translate-y-0.5 transition-all duration-200"
          >
            <div class="w-10 h-10 rounded-full bg-sky-50 flex items-center justify-center shrink-0 group-hover:bg-sky-100 transition-colors duration-200">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 text-sky-600" viewBox="0 0 24 24" fill="currentColor">
                <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
              </svg>
            </div>
            <div>
              <p class="text-[#111] text-left text-sm font-medium">LinkedIn</p>
              <p class="text-[#888] text-xs">Prakan Suma</p>
            </div>
            <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-[#CCC] ml-auto group-hover:text-[#111] group-hover:translate-x-0.5 transition-all duration-200" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
            </svg>
          </a>

        </div>
      </section>

    </main>

    <!-- ─── Footer ─── -->
    <footer class="border-t border-[#DDDDD9] bg-[#EFEFED]">
      <div class="max-w-[580px] mx-auto px-5 py-6 flex items-center justify-between">
        <span class="text-[#AAA] text-xs">© 2025 Prakan Suma</span>
        <span class="text-[#AAA] text-xs">Built with Vue &amp; Tailwind</span>
      </div>
    </footer>

  </div>

  <!-- ─── Experience Modal ─── -->
  <Transition name="modal">
    <div
      v-if="selectedExp"
      class="fixed inset-0 z-[100] flex items-end sm:items-center justify-center p-4"
      @click.self="closeModal"
    >
      <!-- Backdrop -->
      <div class="absolute inset-0 bg-black/40 backdrop-blur-sm" @click="closeModal"></div>

      <!-- Modal card -->
      <div class="relative z-10 w-full max-w-lg bg-white rounded-3xl shadow-2xl overflow-hidden">
        <!-- Modal header gradient -->
        <div class="h-44 relative overflow-hidden flex items-center justify-center">
          <img
            v-if="selectedExp.image"
            :src="selectedExp.image"
            :alt="selectedExp.title"
            class="absolute inset-0 w-full h-full object-cover"
          />
          <div
            v-else
            :class="['absolute inset-0 bg-gradient-to-br', selectedExp.gradient]"
          ></div>

          <!-- Overlay to make close button and badge more visible -->
          <div class="absolute inset-0 bg-black/10"></div>

          <div class="absolute -top-6 -right-6 w-28 h-28 rounded-full bg-white/10"></div>
          
          <!-- Emoji shown only if no image -->
          <span v-if="!selectedExp.image" class="relative z-10 text-6xl drop-shadow-md">{{ selectedExp.badge }}</span>
          
          <!-- Close btn -->
          <button
            @click="closeModal"
            class="absolute top-3 right-3 w-8 h-8 rounded-full bg-black/40 backdrop-blur-md flex items-center justify-center text-white hover:bg-black/60 transition-colors duration-200 z-20"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
          <!-- Type + year -->
          <span :class="['absolute bottom-3 left-4 text-[10px] font-semibold px-2.5 py-1 rounded-full z-20', selectedExp.badgeBg, selectedExp.badgeText]">
            {{ selectedExp.label }}
          </span>
          <span class="absolute bottom-3 right-4 text-[10px] font-semibold text-white bg-black/40 backdrop-blur-sm px-2.5 py-1 rounded-full z-20">
            {{ selectedExp.year }}
          </span>
        </div>

        <!-- Modal body -->
        <div class="p-6">
          <h3 class="text-[#111] font-semibold text-base leading-snug mb-1">{{ selectedExp.title }}</h3>
          <p class="text-[#0071E3] text-xs font-medium mb-4">{{ selectedExp.org }}</p>

          <!-- Details (line breaks rendered) -->
          <div class="text-[#444] text-sm leading-relaxed space-y-3 mb-5">
            <p v-for="(line, i) in selectedExp.details.split('\\n\\n')" :key="i" class="whitespace-pre-line">
              {{ line }}
            </p>
          </div>

          <!-- Tags -->
          <div class="flex flex-wrap gap-1.5">
            <span
              v-for="tag in selectedExp.tags"
              :key="tag"
              class="text-xs font-medium text-[#555] bg-[#F5F5F7] border border-[#E5E5E5] px-3 py-1 rounded-full"
            >
              {{ tag }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </Transition>

</template>

<style scoped>
.fade-down-enter-active,
.fade-down-leave-active {
  transition: all 0.2s ease;
}
.fade-down-enter-from,
.fade-down-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}

/* Hide scrollbar for project row */
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
.scrollbar-hide::-webkit-scrollbar {
  display: none;
}

/* Smooth scroll */
:global(html) {
  scroll-behavior: smooth;
}
</style>
