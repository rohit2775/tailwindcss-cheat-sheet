 TAILWIND CSS CHEAT SHEET (ALL-IN-ONE)

📦 Layout

container      mx-auto
block          inline-block
hidden



📐 Flexbox

flex           inline-flex
flex-row       flex-col
items-start    items-center    items-end
justify-start  justify-center  justify-between  justify-around
gap-2 gap-4 gap-6



🧱 Grid

grid
grid-cols-2    grid-cols-3    grid-cols-4
gap-4 gap-6
col-span-2



📏 Spacing (Margin & Padding)

m-4   mt-4   mb-4   ml-4   mr-4
mx-4  my-4

p-4   pt-4   pb-4   pl-4   pr-4
px-4  py-4



📐 Width & Height

w-full      w-screen
h-full      h-screen
max-w-sm    max-w-md    max-w-xl    max-w-7xl



🔤 Typography (Text)

text-xs   text-sm   text-base   text-lg   text-xl   text-2xl   text-4xl
font-light   font-normal   font-semibold   font-bold
text-left   text-center   text-right
uppercase   lowercase   capitalize



🎨 Colors

text-black   text-white
text-gray-500
text-red-500   text-green-500   text-blue-500

bg-white
bg-gray-100
bg-indigo-600
bg-black/50
text-white/80



🔲 Border & Radius

border
border-2
border-gray-300

rounded
rounded-md
rounded-lg
rounded-full




🌫 Shadow

shadow
shadow-md
shadow-lg
shadow-xl



🖱 Hover / Focus / Active

hover:bg-indigo-700
hover:text-white
focus:outline-none
active:scale-95
transition
duration-300
ease-in-out



📍 Position

relative
absolute
fixed
sticky

top-0 left-0 right-0 bottom-0
z-10 z-50



📱 Responsive Breakpoints

sm:   ≥640px
md:   ≥768px
lg:   ≥1024px
xl:   ≥1280px
Example:
text-sm md:text-lg lg:text-xl



🖼 Image

w-full
h-auto
object-cover
rounded-lg



🧩 Common Utility

cursor-pointer
select-none
overflow-hidden
overflow-x-auto
min-h-screen



🔘 Button (Most Common)
<button class="bg-indigo-600 text-white px-6 py-2 rounded-lg hover:bg-indigo-700 transition">
  Click Me
</button>

# example to understand the tailwindccs


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Tailwind CSS Landing Page</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50 text-gray-800">

  <!-- Navbar -->
  <nav class="bg-white shadow-md px-6 py-4 flex justify-between items-center">
    <h1 class="text-2xl font-bold text-blue-600">TailwindSite</h1>
    <ul class="hidden md:flex gap-6 font-medium">
      <li class="hover:text-blue-500 cursor-pointer">Home</li>
      <li class="hover:text-blue-500 cursor-pointer">Features</li>
      <li class="hover:text-blue-500 cursor-pointer">Pricing</li>
      <li class="hover:text-blue-500 cursor-pointer">Contact</li>
    </ul>
    <button class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 transition">
      Login
    </button>
  </nav>

  <!-- Hero Section -->
  <section class="flex flex-col md:flex-row items-center px-8 py-16 gap-10">
    <div class="md:w-1/2">
      <h2 class="text-4xl font-extrabold mb-4">
        Build Faster with <span class="text-blue-600">Tailwind CSS</span>
      </h2>
      <p class="text-gray-600 mb-6">
        Utility-first CSS framework to build modern UI without writing custom CSS.
      </p>
      <div class="flex gap-4">
        <button class="bg-blue-600 text-white px-6 py-3 rounded-lg hover:scale-105 transition">
          Get Started
        </button>
        <button class="border border-blue-600 text-blue-600 px-6 py-3 rounded-lg hover:bg-blue-50">
          Learn More
        </button>
      </div>
    </div>

    <div class="md:w-1/2">
      <div class="bg-blue-100 p-10 rounded-xl shadow-lg text-center">
        <p class="text-xl font-semibold">🔥 No CSS Files</p>
        <p class="mt-2 text-gray-600">Everything using classes</p>
      </div>
    </div>
  </section>

  <!-- Features Section -->
  <section class="px-8 py-16 bg-white">
    <h3 class="text-3xl font-bold text-center mb-12">Features</h3>

    <div class="grid md:grid-cols-3 gap-8">
      <div class="bg-gray-100 p-6 rounded-lg shadow hover:shadow-xl transition">
        <h4 class="text-xl font-semibold mb-2">⚡ Fast</h4>
        <p class="text-gray-600">No context switching, write styles directly.</p>
      </div>

      <div class="bg-gray-100 p-6 rounded-lg shadow hover:shadow-xl transition">
        <h4 class="text-xl font-semibold mb-2">📱 Responsive</h4>
        <p class="text-gray-600">Mobile-first utilities built-in.</p>
      </div>

      <div class="bg-gray-100 p-6 rounded-lg shadow hover:shadow-xl transition">
        <h4 class="text-xl font-semibold mb-2">🎨 Customizable</h4>
        <p class="text-gray-600">Fully customizable using config.</p>
      </div>
    </div>
  </section>

  <!-- Pricing Section -->
  <section class="px-8 py-16 bg-gray-50">
    <h3 class="text-3xl font-bold text-center mb-12">Pricing</h3>

    <div class="flex flex-col md:flex-row gap-8 justify-center">
      <div class="bg-white p-8 rounded-xl shadow w-72 text-center">
        <h4 class="text-xl font-bold mb-2">Free</h4>
        <p class="text-3xl font-extrabold mb-4">₹0</p>
        <button class="bg-blue-600 text-white w-full py-2 rounded hover:bg-blue-700">
          Choose
        </button>
      </div>

      <div class="bg-blue-600 text-white p-8 rounded-xl shadow w-72 text-center scale-105">
        <h4 class="text-xl font-bold mb-2">Pro</h4>
        <p class="text-3xl font-extrabold mb-4">₹499</p>
        <button class="bg-white text-blue-600 w-full py-2 rounded hover:bg-gray-100">
          Choose
        </button>
      </div>
    </div>
  </section>

  <!-- Contact Form -->
  <section class="px-8 py-16 bg-white">
    <h3 class="text-3xl font-bold text-center mb-8">Contact Us</h3>

    <form class="max-w-md mx-auto bg-gray-100 p-6 rounded-lg shadow">
      <input
        type="text"
        placeholder="Your Name"
        class="w-full mb-4 p-3 rounded border focus:outline-none focus:ring-2 focus:ring-blue-500"
      />
      <input
        type="email"
        placeholder="Email"
        class="w-full mb-4 p-3 rounded border focus:outline-none focus:ring-2 focus:ring-blue-500"
      />
      <textarea
        placeholder="Message"
        class="w-full mb-4 p-3 rounded border focus:outline-none focus:ring-2 focus:ring-blue-500"
      ></textarea>
      <button class="bg-blue-600 text-white w-full py-3 rounded hover:bg-blue-700">
        Send Message
      </button>
    </form>
  </section>

  <!-- Footer -->
  <footer class="bg-gray-900 text-white text-center py-6">
    <p class="text-sm">© 2026 TailwindSite. All rights reserved.</p>
  </footer>

</body>
</html>
