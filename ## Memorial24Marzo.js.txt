## **Memorial24Marzo.js**

```javascript
import React, { useState } from 'react';
import { X, ChevronLeft, ChevronRight } from 'lucide-react';
import '../styles/memorial.css';

const Memorial24Marzo = () => {
  const [selectedImage, setSelectedImage] = useState(null);

  const images = [
    {
      id: 1,
      url: 'https://customer-assets.emergentagent.com/job_a1a4cb3b-190d-443b-9392-786c7b5c77e1/artifacts/5w66r2iw_1ro.jpg',
      title: 'El Encierro',
      description: 'La representación del confinamiento y la desesperanza vivida en los centros clandestinos de detención. Una figura solitaria en la oscuridad, simbolizando la desaparición forzada y el dolor silenciado.'
    },
    {
      id: 2,
      url: 'https://customer-assets.emergentagent.com/job_a1a4cb3b-190d-443b-9392-786c7b5c77e1/artifacts/xa0o4vuf_2do.jpg',
      title: 'Infancia Interrumpida',
      description: 'Una bicicleta desinflada y abandonada en la oscuridad, sin mantenimiento desde hace mucho tiempo. Símbolo de la infancia robada: miles de niños crecieron sin sus padres, otros fueron apropiados, y muchos nunca pudieron vivir su niñez con plenitud.'
    },
    {
      id: 3,
      url: 'https://customer-assets.emergentagent.com/job_a1a4cb3b-190d-443b-9392-786c7b5c77e1/artifacts/08rn44ib_3ro.jpg',
      title: 'Vulnerabilidad',
      description: 'La vulnerabilidad y el miedo de una juventud perseguida. Una figura que se abraza a sí misma, buscando protección ante un horror indescriptible. El impacto psicológico de la represión.'
    }
  ];

  const openModal = (image) => {
    setSelectedImage(image);
    document.body.style.overflow = 'hidden';
  };

  const closeModal = () => {
    setSelectedImage(null);
    document.body.style.overflow = 'unset';
  };

  const goToNextImage = () => {
    const currentIndex = images.findIndex(img => img.id === selectedImage.id);
    const nextIndex = (currentIndex + 1) % images.length;
    setSelectedImage(images[nextIndex]);
  };

  const goToPreviousImage = () => {
    const currentIndex = images.findIndex(img => img.id === selectedImage.id);
    const previousIndex = (currentIndex - 1 + images.length) % images.length;
    setSelectedImage(images[previousIndex]);
  };

  React.useEffect(() => {
    // Load Google Fonts
    const link = document.createElement('link');
    link.href = 'https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Inter:wght@400;600&display=swap';
    link.rel = 'stylesheet';
    document.head.appendChild(link);

    // Keyboard navigation
    const handleKeyPress = (e) => {
      if (selectedImage) {
        if (e.key === 'ArrowRight') {
          goToNextImage();
        } else if (e.key === 'ArrowLeft') {
          goToPreviousImage();
        } else if (e.key === 'Escape') {
          closeModal();
        }
      }
    };

    window.addEventListener('keydown', handleKeyPress);

    return () => {
      document.body.style.overflow = 'unset';
      window.removeEventListener('keydown', handleKeyPress);
    };
  }, [selectedImage]);

  return (
    <div className="memorial-page">
      {/* Header */}
      <header className="memorial-header">
        <div className="memorial-header-content">
          <div className="memorial-header-badge fade-in-up">
            Exhibición Conmemorativa
          </div>
          <h1 className="memorial-hero-title fade-in-up-delay-1">
            24 de Marzo
          </h1>
          <p className="memorial-date fade-in-up-delay-2">
            Día Nacional de la Memoria por la Verdad y la Justicia
          </p>
          <div className="memorial-header-spacing"></div>
          <p className="memorial-subtitle fade-in-up-delay-3">
            Una reflexión visual sobre la última dictadura cívico-militar argentina (1976-1983) 
            y su impacto en la vida de miles de personas. Nunca más.
          </p>
          <div className="memorial-header-spacing"></div>
          <p className="memorial-body-text fade-in-up-delay-3" style={{ maxWidth: '900px', margin: '0 auto', textAlign: 'left', padding: '0 2rem' }}>
            En estas obras buscamos representar, a través de símbolos visuales, las experiencias 
            de terror, pérdida y dolor que marcaron a toda una generación. El encierro de los centros 
            clandestinos de detención, la infancia robada de miles de niños que crecieron sin sus padres 
            o fueron apropiados, y la vulnerabilidad de quienes vivieron bajo constante amenaza. 
            Cada imagen es un testimonio silencioso de lo que nunca debe repetirse.
          </p>
        </div>
      </header>

      {/* Gallery */}
      <section className="memorial-section">
        <div className="memorial-container">
          <div className="memorial-gallery">
            {images.map((image, index) => (
              <div 
                key={image.id} 
                className={`memorial-gallery-item fade-in-up-delay-${index + 1}`}
                onClick={() => openModal(image)}
                role="button"
                tabIndex={0}
                onKeyPress={(e) => e.key === 'Enter' && openModal(image)}
              >
                <div className="memorial-image-wrapper">
                  <img 
                    src={image.url} 
                    alt={image.title}
                    className="memorial-image"
                    loading="lazy"
                  />
                  <div className="memorial-image-overlay">
                    <h3 className="memorial-image-title">{image.title}</h3>
                    <p className="memorial-image-description">{image.description}</p>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Modal */}
      {selectedImage && (
        <div className="memorial-modal" onClick={closeModal}>
          <button 
            className="memorial-modal-close" 
            onClick={closeModal}
            aria-label="Cerrar"
          >
            <X size={24} />
          </button>
          
          <button 
            className="memorial-modal-nav memorial-modal-nav-left" 
            onClick={(e) => {
              e.stopPropagation();
              goToPreviousImage();
            }}
            aria-label="Imagen anterior"
          >
            <ChevronLeft size={32} />
          </button>
          
          <button 
            className="memorial-modal-nav memorial-modal-nav-right" 
            onClick={(e) => {
              e.stopPropagation();
              goToNextImage();
            }}
            aria-label="Imagen siguiente"
          >
            <ChevronRight size={32} />
          </button>

          <div className="memorial-modal-content" onClick={(e) => e.stopPropagation()}>
            <img 
              src={selectedImage.url} 
              alt={selectedImage.title}
              className="memorial-modal-image"
            />
            <div className="memorial-modal-text">
              <h3 className="memorial-modal-title">{selectedImage.title}</h3>
              <p className="memorial-modal-description">{selectedImage.description}</p>
            </div>
          </div>
        </div>
      )}
    </div>
  );
};

export default Memorial24Marzo;
```

## **memorial.css**

```css
/* Memorial 24 de Marzo - Styles */

:root {
  --memorial-black: #000000;
  --memorial-white: #ffffff;
  --memorial-gray-100: #f5f5f5;
  --memorial-gray-200: #e5e5e5;
  --memorial-gray-300: #d4d4d4;
  --memorial-gray-500: #737373;
  --memorial-gray-700: #404040;
  --memorial-gray-800: #262626;
  --memorial-gray-900: #171717;
}

/* Typography */
.memorial-hero-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2rem, 5vw, 4rem);
  font-weight: 700;
  line-height: 1.1;
  letter-spacing: -0.02em;
  color: var(--memorial-black);
  margin: 0;
}

.memorial-date {
  font-family: 'Playfair Display', serif;
  font-size: clamp(1.25rem, 3vw, 2rem);
  font-weight: 600;
  color: var(--memorial-gray-700);
  margin: 0;
}

.memorial-subtitle {
  font-family: 'Inter', sans-serif;
  font-size: clamp(1rem, 2vw, 1.25rem);
  font-weight: 400;
  line-height: 1.6;
  color: var(--memorial-gray-700);
  max-width: 800px;
}

.memorial-body-text {
  font-family: 'Inter', sans-serif;
  font-size: clamp(0.95rem, 1.5vw, 1.1rem);
  font-weight: 400;
  line-height: 1.75;
  color: var(--memorial-gray-700);
}

.memorial-caption {
  font-family: 'Inter', sans-serif;
  font-size: 0.875rem;
  font-weight: 400;
  line-height: 1.5;
  color: var(--memorial-gray-500);
  font-style: italic;
}

/* Layout */
.memorial-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: clamp(1rem, 4vw, 3rem);
}

.memorial-section {
  padding: clamp(3rem, 8vw, 6rem) 0;
}

.memorial-section-large {
  padding: clamp(4rem, 10vw, 8rem) 0;
}

/* Header */
.memorial-header {
  text-align: center;
  padding: clamp(2rem, 6vw, 4rem) 0;
  background: linear-gradient(180deg, var(--memorial-gray-100) 0%, var(--memorial-white) 100%);
  border-bottom: 1px solid var(--memorial-gray-200);
}

.memorial-header-content {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 clamp(1rem, 4vw, 2rem);
}

.memorial-header-badge {
  display: inline-block;
  padding: 0.5rem 1.25rem;
  background: var(--memorial-black);
  color: var(--memorial-white);
  font-family: 'Inter', sans-serif;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  border-radius: 50px;
  margin-bottom: 1.5rem;
}

.memorial-header-spacing {
  margin-top: 1.5rem;
}

/* Gallery Grid */
.memorial-gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: clamp(1.5rem, 4vw, 3rem);
  padding: clamp(2rem, 6vw, 4rem) 0;
}

@media (min-width: 1024px) {
  .memorial-gallery {
    grid-template-columns: repeat(3, 1fr);
  }
}

/* Gallery Item */
.memorial-gallery-item {
  position: relative;
  background: var(--memorial-gray-900);
  border-radius: 4px;
  overflow: hidden;
  cursor: pointer;
  transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1), 
              box-shadow 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.memorial-gallery-item:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
}

.memorial-image-wrapper {
  position: relative;
  width: 100%;
  padding-bottom: 133.33%; /* 3:4 aspect ratio */
  overflow: hidden;
}

.memorial-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1),
              opacity 0.4s ease;
}

.memorial-gallery-item:hover .memorial-image {
  transform: scale(1.05);
}

.memorial-image-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.85) 0%, rgba(0, 0, 0, 0.4) 50%, transparent 100%);
  padding: 2rem 1.5rem 1.5rem;
  opacity: 1;
  transition: opacity 0.4s ease;
}

.memorial-gallery-item:hover .memorial-image-overlay {
  opacity: 0.95;
}

.memorial-image-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--memorial-white);
  margin: 0 0 0.5rem;
  line-height: 1.3;
}

.memorial-image-description {
  font-family: 'Inter', sans-serif;
  font-size: 0.875rem;
  font-weight: 400;
  line-height: 1.5;
  color: rgba(255, 255, 255, 0.85);
  margin: 0;
}

/* Modal */
.memorial-modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.95);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 2rem;
  opacity: 0;
  animation: fadeIn 0.3s ease forwards;
}

@keyframes fadeIn {
  to {
    opacity: 1;
  }
}

.memorial-modal-content {
  position: relative;
  max-width: 1200px;
  max-height: 90vh;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  animation: slideUp 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

@keyframes slideUp {
  from {
    transform: translateY(40px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.memorial-modal-image {
  max-width: 100%;
  max-height: 70vh;
  object-fit: contain;
  border-radius: 4px;
  box-shadow: 0 30px 60px rgba(0, 0, 0, 0.5);
}

.memorial-modal-text {
  margin-top: 2rem;
  text-align: center;
  max-width: 700px;
}

.memorial-modal-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.75rem;
  font-weight: 600;
  color: var(--memorial-white);
  margin: 0 0 1rem;
}

.memorial-modal-description {
  font-family: 'Inter', sans-serif;
  font-size: 1rem;
  line-height: 1.7;
  color: rgba(255, 255, 255, 0.85);
  margin: 0;
}

.memorial-modal-close {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: var(--memorial-white);
  width: 48px;
  height: 48px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 1.5rem;
  transition: background 0.3s ease, transform 0.2s ease;
  z-index: 1001;
}

.memorial-modal-close:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: scale(1.1);
}

/* Navigation Buttons */
.memorial-modal-nav {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: var(--memorial-white);
  width: 56px;
  height: 56px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background 0.3s ease, transform 0.2s ease;
  z-index: 1001;
}

.memorial-modal-nav:hover {
  background: rgba(255, 255, 255, 0.25);
  transform: translateY(-50%) scale(1.1);
}

.memorial-modal-nav-left {
  left: 2rem;
}

.memorial-modal-nav-right {
  right: 2rem;
}

/* Context Section */
.memorial-context {
  background: var(--memorial-gray-900);
  color: var(--memorial-white);
  padding: clamp(3rem, 8vw, 6rem) clamp(1rem, 4vw, 2rem);
}

.memorial-context-content {
  max-width: 900px;
  margin: 0 auto;
}

.memorial-context-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(1.75rem, 4vw, 2.5rem);
  font-weight: 700;
  color: var(--memorial-white);
  margin: 0 0 2rem;
  text-align: center;
}

.memorial-context-text {
  font-family: 'Inter', sans-serif;
  font-size: clamp(0.95rem, 1.5vw, 1.1rem);
  line-height: 1.8;
  color: rgba(255, 255, 255, 0.9);
  margin-bottom: 1.5rem;
}

.memorial-context-text strong {
  color: var(--memorial-white);
  font-weight: 600;
}

/* Footer */
.memorial-footer {
  background: var(--memorial-black);
  color: rgba(255, 255, 255, 0.7);
  padding: 3rem clamp(1rem, 4vw, 2rem);
  text-align: center;
  border-top: 1px solid var(--memorial-gray-800);
}

.memorial-footer-text {
  font-family: 'Inter', sans-serif;
  font-size: 0.875rem;
  line-height: 1.6;
  max-width: 700px;
  margin: 0 auto;
}

/* Animations */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.fade-in-up {
  animation: fadeInUp 0.8s ease forwards;
}

.fade-in-up-delay-1 {
  animation: fadeInUp 0.8s ease 0.2s forwards;
  opacity: 0;
}

.fade-in-up-delay-2 {
  animation: fadeInUp 0.8s ease 0.4s forwards;
  opacity: 0;
}

.fade-in-up-delay-3 {
  animation: fadeInUp 0.8s ease 0.6s forwards;
  opacity: 0;
}

/* Responsive */
@media (max-width: 768px) {
  .memorial-gallery {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  
  .memorial-modal {
    padding: 1rem;
  }
  
  .memorial-modal-close {
    top: 0.5rem;
    right: 0.5rem;
    width: 40px;
    height: 40px;
  }
  
  .memorial-modal-nav {
    width: 44px;
    height: 44px;
  }
  
  .memorial-modal-nav-left {
    left: 0.5rem;
  }
  
  .memorial-modal-nav-right {
    right: 0.5rem;
  }
}
```

Ahí está todo el código en crudo! 🇦🇷