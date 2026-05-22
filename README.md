export default function NZShop() { const products = [ { id: 1, name: 'Alo Signature Set', price: '129€', image: 'https://images.unsplash.com/photo-1529139574466-a303027c1d8b?q=80&w=1200&auto=format&fit=crop', }, { id: 2, name: 'Luxury Minimal Jacket', price: '249€', image: 'https://images.unsplash.com/photo-1523398002811-999ca8dec234?q=80&w=1200&auto=format&fit=crop', }, { id: 3, name: 'Premium Street Hoodie', price: '159€', image: 'https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?q=80&w=1200&auto=format&fit=crop', }, { id: 4, name: 'Designer Sport Pants', price: '119€', image: 'https://images.unsplash.com/photo-1509631179647-0177331693ae?q=80&w=1200&auto=format&fit=crop', }, ];

return ( <div className="min-h-screen bg-white text-black font-sans"> <header className="fixed top-0 left-0 right-0 z-50 backdrop-blur-md bg-white/70 border-b border-gray-200"> <div className="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between"> <div className="flex items-center gap-3"> <img
src="/logo-nzshop.jpg"
alt="NZ Shop Logo"
className="w-12 h-12 rounded-full object-cover border-2 border-black"
/> <h1 className="text-3xl font-black tracking-[0.3em]">NZ SHOP</h1> </div>

<nav className="hidden md:flex gap-8 text-sm font-medium uppercase tracking-widest">
        <a href="#home" className="hover:opacity-60 transition">Home</a>
        <a href="#shop" className="hover:opacity-60 transition">Shop</a>
        <a href="#collection" className="hover:opacity-60 transition">Collection</a>
        <a href="#contact" className="hover:opacity-60 transition">Contact</a>
      </nav>

      <button className="bg-black text-white px-5 py-2 rounded-full text-sm hover:scale-105 transition">
        Cart (0)
      </button>
    </div>
  </header>

  <section
    id="home"
    className="relative h-screen flex items-center justify-center overflow-hidden"
  >
    <img
      src="https://images.unsplash.com/photo-1496747611176-843222e1e57c?q=80&w=1600&auto=format&fit=crop"
      alt="hero"
      className="absolute inset-0 w-full h-full object-cover"
    />

    <div className="absolute inset-0 bg-black/40" />

    <div className="relative z-10 text-center text-white px-6">
      <img
        src="/logo-nzshop.jpg"
        alt="NZ Shop"
        className="w-36 h-36 mx-auto rounded-full object-cover border-4 border-white shadow-2xl mb-8"
      />
      <p className="uppercase tracking-[0.5em] text-sm mb-4">
        Luxury Fashion Experience
      </p>

      <h2 className="text-6xl md:text-8xl font-black leading-none mb-6">
        NZ SHOP
      </h2>

      <p className="max-w-xl mx-auto text-lg text-gray-200 mb-8">
        Discover premium fashion inspired by luxury fashion, TikTok trends and elite modern streetwear aesthetics.
      </p>

      <div className="flex gap-4 justify-center flex-wrap">
        <button className="bg-white text-black px-8 py-4 rounded-full font-semibold hover:scale-105 transition">
          Shop Now
        </button>

        <button className="border border-white px-8 py-4 rounded-full font-semibold hover:bg-white hover:text-black transition">
          Explore Collection
        </button>
      </div>
    </div>
  </section>

  <section id="shop" className="py-24 px-6 max-w-7xl mx-auto">
    <div className="flex items-end justify-between mb-14 flex-wrap gap-6">
      <div>
        <p className="uppercase tracking-[0.4em] text-gray-500 text-sm mb-2">
          New Collection
        </p>
        <h3 className="text-5xl font-black">Trending Products</h3>
      </div>

      <button className="border border-black px-6 py-3 rounded-full hover:bg-black hover:text-white transition">
        View All
      </button>
    </div>

    <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
      {products.map((product) => (
        <div
          key={product.id}
          className="group rounded-3xl overflow-hidden bg-gray-50 hover:-translate-y-2 transition duration-300 shadow-sm hover:shadow-2xl"
        >
          <div className="overflow-hidden">
            <img
              src={product.image}
              alt={product.name}
              className="h-[420px] w-full object-cover group-hover:scale-110 transition duration-500"
            />
          </div>

          <div className="p-6">
            <div className="flex justify-between items-center mb-4">
              <div>
                <h4 className="font-bold text-xl">{product.name}</h4>
                <p className="text-gray-500">Luxury Edition</p>
              </div>

              <span className="font-black text-lg">{product.price}</span>
            </div>

            <button className="w-full bg-black text-white py-3 rounded-full hover:opacity-90 transition font-semibold">
              Add to Cart
            </button>
          </div>
        </div>
      ))}
    </div>
  </section>

  <section
    id="collection"
    className="py-28 bg-black text-white px-6"
  >
    <div className="max-w-7xl mx-auto grid lg:grid-cols-2 gap-16 items-center">
      <div>
        <p className="uppercase tracking-[0.4em] text-gray-400 text-sm mb-4">
          Exclusive Collection
        </p>

        <h3 className="text-6xl font-black leading-tight mb-8">
          Modern Luxury Meets Streetwear.
        </h3>

        <p className="text-gray-300 text-lg leading-relaxed mb-8">
          NZ SHOP delivers a premium shopping experience inspired by luxury
          fashion houses and elevated activewear culture.
        </p>

        <button className="bg-white text-black px-8 py-4 rounded-full font-bold hover:scale-105 transition">
          Discover More
        </button>
      </div>

      <div className="grid grid-cols-2 gap-5">
        <img
          src="https://images.unsplash.com/photo-1483985988355-763728e1935b?q=80&w=1200&auto=format&fit=crop"
          className="rounded-3xl h-[260px] object-cover w-full"
        />

        <img
          src="https://images.unsplash.com/photo-1495385794356-15371f348c31?q=80&w=1200&auto=format&fit=crop"
          className="rounded-3xl h-[260px] object-cover w-full mt-12"
        />

        <img
          src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?q=80&w=1200&auto=format&fit=crop"
          className="rounded-3xl h-[260px] object-cover w-full"
        />

        <img
          src="https://images.unsplash.com/photo-1512436991641-6745cdb1723f?q=80&w=1200&auto=format&fit=crop"
          className="rounded-3xl h-[260px] object-cover w-full mt-12"
        />
      </div>
    </div>
  </section>

  <section className="py-24 px-6 max-w-6xl mx-auto">
    <div className="bg-gray-100 rounded-[40px] p-10 md:p-16 text-center">
      <p className="uppercase tracking-[0.4em] text-gray-500 text-sm mb-4">
        Newsletter
      </p>

      <h3 className="text-5xl font-black mb-6">
        Join The NZ Community
      </h3>

      <p className="max-w-2xl mx-auto text-gray-600 text-lg mb-8">
        Get exclusive drops, premium collections, and luxury fashion news.
      </p>

      <div className="flex flex-col md:flex-row gap-4 max-w-2xl mx-auto">
        <input
          type="email"
          placeholder="Enter your email"
          className="flex-1 px-6 py-4 rounded-full border border-gray-300 outline-none"
        />

        <button className="bg-black text-white px-8 py-4 rounded-full font-semibold hover:scale-105 transition">
          Subscribe
        </button>
      </div>
    </div>
  </section>

  <footer
    id="contact"
    className="bg-black text-white py-14 px-6"
  >
    <div className="max-w-7xl mx-auto grid md:grid-cols-4 gap-10">
      <div>
        <h4 className="text-3xl font-black mb-4 tracking-[0.3em]">
          NZ SHOP
        </h4>
        <p className="text-gray-400 leading-relaxed">
          Premium luxury fashion ecommerce inspired by viral TikTok aesthetics and modern designer culture.
        </p>
      </div>

      <div>
        <h5 className="font-bold mb-4">Shop</h5>
        <ul className="space-y-2 text-gray-400">
          <li>New Arrivals</li>
          <li>Women</li>
          <li>Men</li>
          <li>Accessories</li>
        </ul>
      </div>

      <div>
        <h5 className="font-bold mb-4">Support</h5>
        <ul className="space-y-2 text-gray-400">
          <li>Contact</li>
          <li>Shipping</li>
          <li>Returns</li>
          <li>FAQ</li>
        </ul>
      </div>

      <div>
        <h5 className="font-bold mb-4">Socials</h5>
        <ul className="space-y-2 text-gray-400">
          <li>Instagram</li>
          <li>TikTok</li>
          <li>Pinterest</li>
          <li>Facebook</li>
        </ul>
      </div>
    </div>

    <div className="border-t border-white/10 mt-12 pt-8 text-center text-gray-500 text-sm">
      © 2026 NZ SHOP — All rights reserved.
    </div>
  </footer>
</div>

); }
