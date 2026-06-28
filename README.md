# gurudeep   import React, { useState } from 'react';
import { ShoppingBag, Sparkles, ShieldCheck, Truck, Layers, ChevronRight, Menu, X } from 'lucide-react';

export default function PremiumLandingPage() {
  // State for Curation Category Tab
  const [activeTab, setActiveTab] = useState('monogram');
  
  // State for Interactive Live Customization Previewer
  const [previewText, setPreviewText] = useState('AM');
  const [selectedFont, setSelectedFont] = useState('font-serif'); // font-serif, font-sans, font-mono (representing script)
  const [selectedColor, setSelectedColor] = useState('#D4AF37'); // Gold, Silver, Rose Gold

  // Mock Data for Premium Products
  const products = {
    monogram: [
      { id: 1, name: 'The Saffiano Leather Travel Set', price: '$240', img: 'https://images.unsplash.com/photo-1547949003-9792a18a2601?auto=format&fit=crop&w=600&q=80', desc: 'Hand-burnished Italian calfskin leather.' },
      { id: 2, name: 'The Signature Noir Document Case', price: '$310', img: 'https://images.unsplash.com/photo-1622560480605-d83c853bc5c3?auto=format&fit=crop&w=600&q=80', desc: 'Matte black hardware with dual-padded sleeves.' },
    ],
    resin: [
      { id: 3, name: 'The Varmala Botanical Preservation Tray', price: '$450', img: 'https://images.unsplash.com/photo-1534447677768-be436bb09401?auto=format&fit=crop&w=600&q=80', desc: 'Museum-grade optical resin, UV protected.' },
      { id: 4, name: 'Bespoke Quartz Coaster Set (6pc)', price: '$180', img: 'https://images.unsplash.com/photo-1618220179428-22790b461013?auto=format&fit=crop&w=600&q=80', desc: 'Raw edged Brazilian quartz with dynamic gold leafing.' },
    ],
    corporate: [
      { id: 5, name: 'The Executive Welcome Chest', price: '$550', img: 'https://images.unsplash.com/photo-1513201099705-a9746e1e201f?auto=format&fit=crop&w=600&q=80', desc: 'Curated mahogany box featuring client-specific engraving.' },
      { id: 6, name: 'Sovereign Brass Writing Instrument', price: '$165', img: 'https://images.unsplash.com/photo-1583485088034-697b5bc54ccd?auto=format&fit=crop&w=600&q=80', desc: 'Perfect weight balance with a custom custom iridium nib.' },
    ]
  };

  // Font class mapping details
  const getFontFamilyName = () => {
    if (selectedFont === 'font-serif') return 'Playfair Display (Serif)';
    if (selectedFont === 'font-sans') return 'Inter (Minimalist Sans)';
    return 'Pinyon Script Style';
  };

  return (
    <div className="min-h-screen bg-[#FDFBF7] text-[#1A1A1A] antialiased selection:bg-[#D4AF37] selection:text-white">
      
      {/* 1. TOP UTILITY & NAVIGATION */}
      <div className="bg-[#111111] text-[#E5D5C5] text-xs uppercase tracking-[0.25em] py-2.5 text-center px-4">
        Complimentary White-Glove Courier Delivery on Orders Exceeding $200
      </div>
      
      <header className="sticky top-0 z-50 backdrop-blur-md bg-[#FDFBF7]/90 border-b border-[#EAE3D2]">
        <div className="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
          <div className="text-xs uppercase tracking-[0.3em] font-light hidden md:flex space-x-8">
            <a href="#collections" className="hover:text-[#D4AF37] transition">Collections</a>
            <a href="#studio" className="hover:text-[#D4AF37] transition">The Studio</a>
          </div>

          {/* Logo */}
          <div className="text-center">
            <h1 className="font-serif text-2xl tracking-[0.15em] uppercase font-bold text-[#1A1A1A]">
              Aura <span className="font-light text-[#D4AF37]">&amp;</span> Craft
            </h1>
            <p className="text-[9px] uppercase tracking-[0.4em] text-[#7A7265] -mt-1">Atelier of Memories</p>
          </div>

          <div className="flex items-center space-x-6 text-xs uppercase tracking-[0.2em] font-light">
            <a href="#corporate" className="hidden md:inline-block hover:text-[#D4AF37] transition">Corporate Concierge</a>
            <button className="relative p-1">
              <ShoppingBag className="w-5 h-5 text-[#1A1A1A] stroke-[1.25]" />
              <span className="absolute top-0 right-0 w-2 h-2 bg-[#D4AF37] rounded-full"></span>
            </button>
          </div>
        </div>
      </header>

      {/* 2. EDITORIAL HERO SECTION */}
      <section className="relative min-h-[calc(100vh-120px)] flex items-center justify-center overflow-hidden px-6 py-12">
        <div className="absolute inset-0 z-0">
          <img 
            src="https://images.unsplash.com/photo-1607344645866-009c320c5ab8?auto=format&fit=crop&w=1920&q=80" 
            alt="Luxury gift wrap close up detail" 
            className="w-full h-full object-cover object-center opacity-[0.12] filter grayscale contrast-125"
          />
          <div className="absolute inset-0 bg-gradient-to-b from-transparent via-[#FDFBF7]/40 to-[#FDFBF7]" />
        </div>

        <div className="relative z-10 max-w-4xl text-center mx-auto">
          <span className="text-xs uppercase tracking-[0.4em] text-[#D4AF37] font-semibold block mb-4">
            Bespoke Creation &amp; Curation
          </span>
          <h2 className="font-serif text-4xl sm:text-6xl md:text-7xl tracking-tight text-[#111111] leading-[1.15] mb-8 font-light">
            Artisanal Giving. <br />
            <span className="italic font-normal">Made Absolute.</span>
          </h2>
          <p className="text-base md:text-lg text-[#5A5245] max-w-2xl mx-auto font-light leading-relaxed mb-12">
            Transform ordinary keepsakes into generational artifacts. Discover museum-grade resin preservation, laser-etched Italian leathers, and tailored gifting concepts.
          </p>
          <div className="flex flex-col sm:flex-row justify-center items-center gap-4">
            <a 
              href="#previewer" 
              className="w-full sm:w-auto bg-[#1A1A1A] text-white font-light uppercase tracking-[0.2em] text-xs px-10 py-5 hover:bg-[#D4AF37] transition-all duration-300 shadow-xl"
            >
              Enter Personalization Studio
            </a>
            <a 
              href="#collections" 
              className="w-full sm:w-auto bg-transparent border border-[#A89E8D] text-[#1A1A1A] font-light uppercase tracking-[0.2em] text-xs px-10 py-5 hover:bg-[#1A1A1A] hover:text-white transition-all duration-300"
            >
              Explore Winter Lookbook
            </a>
          </div>
        </div>
      </section>

      {/* 3. INTERACTIVE BESPOKE CURATION HUB */}
      <section id="collections" className="max-w-7xl mx-auto px-6 py-24 border-t border-[#EAE3D2]">
        <div className="flex flex-col md:flex-row md:items-end justify-between mb-16">
          <div>
            <span className="text-xs uppercase tracking-[0.3em] text-[#7A7265] block mb-2">Curated Portfolios</span>
            <h3 className="font-serif text-3xl md:text-4xl font-light tracking-wide">Select Your Medium</h3>
          </div>
          
          {/* Custom Tabs Controls */}
          <div className="flex flex-wrap gap-2 mt-6 md:mt-0 border-b md:border-b-0 border-[#EAE3D2] pb-4 md:pb-0">
            <button 
              onClick={() => setActiveTab('monogram')} 
              className={`text-xs uppercase tracking-[0.2em] px-5 py-3 transition-all ${activeTab === 'monogram' ? 'border-b-2 border-[#D4AF37] text-[#1A1A1A] font-medium' : 'text-[#7A7265] hover:text-[#1A1A1A]'}`}
            >
              Monogrammed Leathers
            </button>
            <button 
              onClick={() => setActiveTab('resin')} 
              className={`text-xs uppercase tracking-[0.2em] px-5 py-3 transition-all ${activeTab === 'resin' ? 'border-b-2 border-[#D4AF37] text-[#1A1A1A] font-medium' : 'text-[#7A7265] hover:text-[#1A1A1A]'}`}
            >
              Resin &amp; Floral Keepsakes
            </button>
            <button 
              onClick={() => setActiveTab('corporate')} 
              className={`text-xs uppercase tracking-[0.2em] px-5 py-3 transition-all ${activeTab === 'corporate' ? 'border-b-2 border-[#D4AF37] text-[#1A1A1A] font-medium' : 'text-[#7A7265] hover:text-[#1A1A1A]'}`}
            >
              Corporate Executive Concierge
            </button>
          </div>
        </div>

        {/* Dynamic Product Grid */}
        <div className="grid md:grid-cols-2 gap-12">
          {products[activeTab].map((product) => (
            <div key={product.id} className="group cursor-pointer">
              <div className="relative aspect-[4/3] bg-[#F4F0E6] overflow-hidden mb-6">
                <img 
                  src={product.img} 
                  alt={product.name} 
                  className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700 ease-out mix-blend-multiply opacity-95"
                />
                <div className="absolute top-4 right-4 bg-[#FDFBF7] text-[#1A1A1A] font-serif italic text-xs py-1.5 px-3 rounded-full opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                  Tailored To Order
                </div>
              </div>
              <div className="flex justify-between items-start">
                <div>
                  <h4 className="font-serif text-lg text-[#1A1A1A] mb-1 group-hover:text-[#D4AF37] transition-colors">{product.name}</h4>
                  <p className="text-xs text-[#7A7265] font-light max-w-sm">{product.desc}</p>
                </div>
                <span className="text-sm font-light text-[#1A1A1A] font-mono tracking-wider">{product.price}</span>
              </div>
            </div>
          ))}
        </div>
      </section>

      {/* 4. LIVE PERSONALIZATION CANVAS PREVIEWER */}
      <section id="previewer" className="bg-[#111111] text-white py-24 px-6 relative overflow-hidden">
        <div className="max-w-7xl mx-auto grid lg:grid-cols-12 gap-16 items-center">
          
          {/* Controls Side */}
          <div className="lg:col-span-5 z-10">
            <span className="text-xs uppercase tracking-[0.4em] text-[#D4AF37] font-semibold block mb-3">Live Atelier Simulation</span>
            <h3 className="font-serif text-3xl md:text-5xl font-light tracking-wide mb-6 leading-tight">
              Visualize Your <br /><span className="italic">Signature Mark</span>
            </h3>
            <p className="text-[#A8A297] font-light text-sm leading-relaxed mb-8">
              Experience our personalization engineering instantly. Input details below to view how our master-smiths will stamp or engrave your luxury asset in real time.
            </p>

            {/* Inputs Container */}
            <div className="space-y-6 bg-[#1A1A1A] p-6 border border-[#2A2A2A]">
              <div>
                <label className="block text-[10px] uppercase tracking-[0.2em] text-[#A8A297] mb-2 font-medium">Desired Initials / Monogram Text</label>
                <input 
                  type="text" 
                  maxLength={12}
                  value={previewText}
                  onChange={(e) => setPreviewText(e.target.value.toUpperCase())}
                  className="w-full bg-black border border-[#333] px-4 py-3 text-sm text-white focus:outline-none focus:border-[#D4AF37] uppercase font-mono tracking-widest"
                  placeholder="E.G. AM"
                />
              </div>

              <div>
                <label className="block text-[10px] uppercase tracking-[0.2em] text-[#A8A297] mb-2 font-medium">Typography Paradigm</label>
                <div className="grid grid-cols-3 gap-2">
                  <button 
                    onClick={() => setSelectedFont('font-serif')}
                    className={`text-xs py-2 px-3 border transition-all ${selectedFont === 'font-serif' ? 'border-[#D4AF37] text-[#D4AF37] bg-black' : 'border-[#333] text-gray-400 hover:text-white'}`}
                  >
                    Regal Serif
                  </button>
                  <button 
                    onClick={() => setSelectedFont('font-sans')}
                    className={`text-xs py-2 px-3 border transition-all ${selectedFont === 'font-sans' ? 'border-[#D4AF37] text-[#D4AF37] bg-black' : 'border-[#333] text-gray-400 hover:text-white'}`}
                  >
                    Linear Sans
                  </button>
                  <button 
                    onClick={() => setSelectedFont('font-mono')}
                    className={`text-xs py-2 px-3 border transition-all ${selectedFont === 'font-mono' ? 'border-[#D4AF37] text-[#D4AF37] bg-black' : 'border-[#333] text-gray-400 hover:text-white'}`}
                  >
                    Chiseled Deco
                  </button>
                </div>
              </div>

              <div>
                <label className="block text-[10px] uppercase tracking-[0.2em] text-[#A8A297] mb-2 font-medium">Inlay Finish Material</label>
                <div className="flex space-x-3">
                  <button 
                    onClick={() => setSelectedColor('#D4AF37')}
                    className={`w-8 h-8 rounded-full bg-[#D4AF37] border-2 transition-transform ${selectedColor === '#D4AF37' ? 'scale-110 border-white' : 'border-transparent'}`}
                    title="24K Gold Foil"
                  />
                  <button 
                    onClick={() => setSelectedColor('#C0C0C0')}
                    className={`w-8 h-8 rounded-full bg-[#C0C0C0] border-2 transition-transform ${selectedColor === '#C0C0C0' ? 'scale-110 border-white' : 'border-transparent'}`}
                    title="Liquid Silver Etch"
                  />
                  <button 
                    onClick={() => setSelectedColor('#B76E79')}
                    className={`w-8 h-8 rounded-full bg-[#B76E79] border-2 transition-transform ${selectedColor === '#B76E79' ? 'scale-110 border-white' : 'border-transparent'}`}
                    title="Blushed Copper Tint"
                  />
                </div>
              </div>
            </div>
          </div>

          {/* Canvas Rendering Visual Side */}
          <div className="lg:col-span-7 flex justify-center">
            <div className="relative w-full max-w-lg aspect-square bg-gradient-to-tr from-[#161616] to-[#222] border border-[#2A2A2A] shadow-2xl flex flex-col items-center justify-center p-8 text-center group">
              
              {/* Luxury Item Silhouette Layer */}
              <div className="w-64 h-64 border border-[#333] rounded-sm bg-gradient-to-b from-[#1c1c1c] to-[#121212] shadow-inner relative flex items-center justify-center mb-4 overflow-hidden">
                <div className="absolute inset-0 opacity-10 bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:16px_16px]" />
                
                {/* Dynamic Monogram Text Layer */}
                <div 
                  className={`text-3xl md:text-4xl tracking-[0.2em] uppercase transition-all duration-300 drop-shadow-[0_2px_4px_rgba(0,0,0,0.8)] ${selectedFont}`}
                  style={{ color: selectedColor }}
                >
                  {previewText || 'YOUR MARK'}
                </div>
              </div>

              {/* Mock Status Overlay */}
              <span className="text-[10px] tracking-[0.3em] uppercase text-[#D4AF37] font-semibold flex items-center gap-1.5 mb-2">
                <Sparkles className="w-3 h-3 animate-pulse" /> Live Canvas Projection
              </span>
              <p className="text-xs text-[#7A7265] max-w-xs font-light">
                Rendered using {getFontFamilyName()} typography settings.
              </p>
              
              <button className="mt-6 w-3/4 bg-[#D4AF37] text-black font-light text-xs uppercase tracking-[0.2em] py-3.5 font-medium hover:bg-white transition-colors duration-300">
                Secure This Configuration
              </button>
            </div>
          </div>

        </div>
      </section>

      {/* 5. ARTISANAL METRICS / TRUST POINTS */}
      <section className="bg-[#F4F0E6] py-20 px-6">
        <div className="max-w-7xl mx-auto grid sm:grid-cols-3 gap-12 text-center">
          <div className="flex flex-col items-center">
            <div className="w-12 h-12 rounded-full border border-[#A89E8D] flex items-center justify-center mb-6">
              <Layers className="w-5 h-5 text-[#1A1A1A] stroke-[1.25]" />
            </div>
            <h5 className="font-serif text-lg mb-2 font-medium">Bespoke Production</h5>
            <p className="text-xs text-[#5A5245] max-w-xs font-light leading-relaxed">
              Every preservation and engraving request goes through dedicated hand-rendering inside our closed local design studio.
            </p>
          </div>

          <div className="flex flex-col items-center">
            <div className="w-12 h-12 rounded-full border border-[#A89E8D] flex items-center justify-center mb-6">
              <ShieldCheck className="w-5 h-5 text-[#1A1A1A] stroke-[1.25]" />
            </div>
            <h5 className="font-serif text-lg mb-2 font-medium">Conservation Grade Materials</h5>
            <p className="text-xs text-[#5A5245] max-w-xs font-light leading-relaxed">
              From our zero-yellowing preservation polymers to full grain organic vegetable dyed leathers, premium materials are guaranteed.
            </p>
          </div>

          <div className="flex flex-col items-center">
            <div className="w-12 h-12 rounded-full border border-[#A89E8D] flex items-center justify-center mb-6">
              <Truck className="w-5 h-5 text-[#1A1A1A] stroke-[1.25]" />
            </div>
            <h5 className="font-serif text-lg mb-2 font-medium">White-Glove Transport</h5>
            <p className="text-xs text-[#5A5245] max-w-xs font-light leading-relaxed">
              Shipped inside our heavy structured wax-sealed signature boxes utilizing temperature-stabilized private logistics pipelines.
            </p>
          </div>
        </div>
      </section>

      {/* 6. MINIMALIST BRAND FOOTER */}
      <footer className="bg-black text-[#7A7265] text-xs py-12 px-6 border-t border-[#111]">
        <div className="max-w-7xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6">
          <p className="font-light tracking-wide">
            &copy; {new Date().getFullYear()} Aura &amp; Craft Atelier Inc. All Sovereignty Reserved.
          </p>
          <div className="flex space-x-6 tracking-widest uppercase text-[10px] font-light">
            <a href="#privacy" className="hover:text-white transition">Privacy Architecture</a>
            <a href="#terms" className="hover:text-white transition">Terms of Craft</a>
            <a href="#concierge" className="hover:text-white transition">Atelier Contact</a>
          </div>
        </div>
      </footer>

    </div>
  );
}
