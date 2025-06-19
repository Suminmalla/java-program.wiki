<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Project Home</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50 text-gray-800">

  <!-- Header -->
  <header class="bg-white shadow">
    <div class="container mx-auto px-4 py-4 flex justify-between items-center">
      <h1 class="text-2xl font-bold text-indigo-600">MyProject</h1>
      <nav class="space-x-4">
        <a href="#" class="text-gray-600 hover:text-indigo-600">Home</a>
        <a href="#" class="text-gray-600 hover:text-indigo-600">Features</a>
        <a href="#" class="text-gray-600 hover:text-indigo-600">Contact</a>
      </nav>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="bg-indigo-600 text-white py-20">
    <div class="container mx-auto px-4 text-center">
      <h2 class="text-4xl font-bold mb-4">Welcome to My Project</h2>
      <p class="text-lg mb-6">A simple starter home page for your web project.</p>
      <a href="#" class="bg-white text-indigo-600 font-semibold px-6 py-3 rounded-full shadow hover:bg-gray-100">
        Get Started
      </a>
    </div>
  </section>

  <!-- Features Section -->
  <section class="py-16">
    <div class="container mx-auto px-4">
      <h3 class="text-2xl font-bold text-center mb-10">Features</h3>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
        <div class="p-6 bg-white rounded shadow">
          <h4 class="text-xl font-semibold mb-2">Fast Setup</h4>
          <p>Easy to integrate with Laravel or any web framework.</p>
        </div>
        <div class="p-6 bg-white rounded shadow">
          <h4 class="text-xl font-semibold mb-2">Responsive</h4>
          <p>Mobile-friendly design that looks great on any device.</p>
        </div>
        <div class="p-6 bg-white rounded shadow">
          <h4 class="text-xl font-semibold mb-2">Customizable</h4>
          <p>Modify colors, sections, and layout as per your need.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-gray-100 py-6 text-center text-sm text-gray-500">
    &copy; 2025 MyProject. All rights reserved.
  </footer>

</body>
</html>
