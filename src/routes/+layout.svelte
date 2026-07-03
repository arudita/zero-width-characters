<script>
	import './layout.css';

	let { children } = $props();
</script>

<div class="container mx-auto py-8 lg:py-16 px-6 md:px-16 lg:px-24">
    <!-- <Navbar /> -->

    <div class="lg:pl-32 mt-12">
        {@render children()}
    </div>
    
    <!-- <Footer /> -->
</div>