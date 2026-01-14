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