import React from 'react';

const packagesData = [
  {
    id: 1,
    title: '1 BHK Furnished Flat',
    price: '₹ 2999',
    originalPrice: '₹ 7999',
    badge: 'Offer Price',
    duration: '3hrs 30 mins',
    image: 'https://images.unsplash.com/photo-1502672260266-1c1ef2d93688?w=300&q=80'
  },
  {
    id: 2,
    title: '2 BHK Furnished Flat',
    price: '₹ 3999',
    originalPrice: '₹ 7999',
    badge: 'Offer Price',
    duration: '4 hrs',
    image: 'https://images.unsplash.com/photo-1560448204-e02f11c3d0e2?w=300&q=80'
  },
  {
    id: 3,
    title: '3 BHK Furnished Flat',
    price: '₹ 4599',
    originalPrice: '₹ 8559',
    badge: 'Offer Price',
    duration: '5 hrs 15 mins',
    image: 'https://images.unsplash.com/photo-1618221195710-dd6b41faaea6?w=300&q=80'
  },
  {
    id: 4,
    title: '4 BHK Furnished Flat',
    price: '₹ 5999',
    originalPrice: '₹ 9099',
    badge: 'Offer Price',
    duration: '6 hrs 30 min',
    image: 'https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?w=300&q=80'
  }
];

export default function Page() {
  return (
    <div style={styles.pageContainer}>
      <header style={styles.header}>
        <h1 style={styles.mainHeading}>Home Cleaning</h1>
        <h2 style={styles.subHeading}>
          Home cleaning subscription package 3 , 6 &amp; 12months
        </h2>
      </header>

      {/* Main UI Card */}
      <div style={styles.cardContainer}>
        {/* Dark Top Bar */}
        <div style={styles.darkBar}>
          Premium Furnished Home/Flat
        </div>

        {/* Info Banner Section */}
        <div style={styles.infoSection}>
          <div style={styles.bannerImageContainer}>
            <img 
              src="https://images.unsplash.com/photo-1581578731548-c64695cc6952?w=400&q=80" 
              alt="Cleaning Banner" 
              style={styles.bannerImage}
            />
          </div>
          <div style={styles.infoContent}>
            <h3 style={styles.infoTitle}>Premium Furnished Home/Flat</h3>
            <p style={styles.infoDescription}>
              Cleaning of kitchen cabinet interiors appliances, furniture interiors, upholstery, chandelier &amp; terrace, removal of utensils/ objects and reorganization, wet wiping of wall &amp; ceiling are not included <span style={{ color: '#ef4444', fontWeight: 'bold' }}>X</span>
            </p>
            <div style={styles.bulletList}>
              <span><span style={styles.dot}>●</span> Washroom Cleaning</span>
              <span><span style={styles.dot}>●</span> Kitchen Regular Cleaning</span>
              <span><span style={styles.dot}>●</span> Living Room &amp; Bedroom Cleaning</span>
              <span><span style={styles.dot}>●</span> Floor wiping + mopping</span>
              <span><span style={styles.dot}>●</span> Hard to reach spots' cleaning</span>
              <span><span style={styles.dot}>●</span> Dry Vacuuming on carpet, sofa &amp; chairs</span>
              <span><span style={styles.dot}>●</span> Wet wiping</span>
              <span><span style={styles.dot}>●</span> Dry Dusting on walls &amp; ceiling</span>
            </div>
          </div>
        </div>

        {/* Packages Grid */}
        <div style={styles.packagesSection}>
          <p style={styles.packagesLabel}>Packages</p>
          <div style={styles.grid}>
            {packagesData.map((pkg) => (
              <div key={pkg.id} style={styles.packageCard}>
                <div style={styles.packageDetails}>
                  <h4 style={styles.pkgTitle}>{pkg.title}</h4>
                  <div style={styles.priceRow}>
                    <span style={styles.price}>{pkg.price}</span>
                    <span style={styles.originalPrice}>{pkg.originalPrice}</span>
                    <span style={styles.badge}>{pkg.badge}</span>
                  </div>
                  <p style={styles.duration}>{pkg.duration}</p>
                </div>
                
                <div style={styles.imageActionWrapper}>
                  <img src={pkg.image} alt={pkg.title} style={styles.pkgImage} />
                  <button style={styles.addButton}>ADD +</button>
                </div>
              </div>
            ))}
          </div>
        </div>

        {/* Footer info */}
        <footer style={styles.footer}>
          <span>Ziffix.in</span>
        </footer>
      </div>

      <div style={styles.pageNumber}>3</div>
    </div>
  );
}

const styles: { [key: string]: React.CSSProperties } = {
  pageContainer: {
    backgroundColor: '#eef2f5',
    padding: '40px',
    fontFamily: 'Arial, sans-serif',
    minHeight: '100vh',
    position: 'relative',
    boxSizing: 'border-box'
  },
  header: {
    marginBottom: '20px'
  },
  mainHeading: {
    fontSize: '36px',
    margin: '0 0 10px 0',
    color: '#1e293b',
    fontWeight: 'normal'
  },
  subHeading: {
    fontSize: '32px',
    margin: 0,
    color: '#1e293b',
    fontWeight: 'normal'
  },
  cardContainer: {
    backgroundColor: '#ffffff',
    border: '1px solid #cbd5e1',
    borderRadius: '4px',
    overflow: 'hidden',
    boxShadow: '0 4px 6px -1px rgba(0, 0, 0, 0.1)'
  },
  darkBar: {
    backgroundColor: '#475569',
    color: '#ffffff',
    padding: '8px 16px',
    fontSize: '13px',
    fontWeight: 'bold'
  },
  infoSection: {
    display: 'flex',
    gap: '20px',
    padding: '16px',
    borderBottom: '1px solid #e2e8f0'
  },
  bannerImageContainer: {
    width: '180px',
    height: '110px',
    flexShrink: 0,
    borderRadius: '4px',
    overflow: 'hidden'
  },
  bannerImage: {
    width: '100%',
    height: '100%',
    objectFit: 'cover'
  },
  infoContent: {
    flex: 1
  },
  infoTitle: {
    margin: '0 0 6px 0',
    fontSize: '14px',
    color: '#0f172a',
    fontWeight: 'bold'
  },
  infoDescription: {
    fontSize: '11px',
    color: '#475569',
    margin: '0 0 10px 0',
    lineHeight: '1.4'
  },
  bulletList: {
    display: 'flex',
    flexWrap: 'wrap',
    gap: '6px 16px',
    fontSize: '11px',
    color: '#334155'
  },
  dot: {
    color: '#22c55e',
    marginRight: '4px',
    fontSize: '9px'
  },
  packagesSection: {
    padding: '20px 16px'
  },
  packagesLabel: {
    fontSize: '12px',
    color: '#64748b',
    margin: '0 0 16px 0'
  },
  grid: {
    display: 'grid',
    gridTemplateColumns: '1fr 1fr',
    gap: '30px 40px'
  },
  packageCard: {
    display: 'flex',
    justifyContent: 'space-between',
    alignItems: 'flex-start'
  },
  packageDetails: {
    flex: 1,
    paddingRight: '10px'
  },
  pkgTitle: {
    fontSize: '14px',
    margin: '0 0 6px 0',
    color: '#0f172a',
    fontWeight: 'bold'
  },
  priceRow: {
    display: 'flex',
    alignItems: 'center',
    gap: '6px',
    fontSize: '12px',
    marginBottom: '6px'
  },
  price: {
    fontWeight: 'bold',
    color: '#0f172a'
  },
  originalPrice: {
    textDecoration: 'line-through',
    color: '#94a3b8'
  },
  badge: {
    backgroundColor: '#22c55e',
    color: '#ffffff',
    fontSize: '10px',
    padding: '2px 6px',
    borderRadius: '2px',
    fontWeight: 'bold'
  },
  duration: {
    fontSize: '11px',
    color: '#64748b',
    margin: 0
  },
  imageActionWrapper: {
    display: 'flex',
    flexDirection: 'column',
    alignItems: 'center',
    gap: '6px',
    width: '110px'
  },
  pkgImage: {
    width: '100%',
    height: '75px',
    objectFit: 'cover',
    borderRadius: '4px',
    border: '1px solid #e2e8f0'
  },
  addButton: {
    width: '100%',
    padding: '5px 0',
    backgroundColor: '#ffffff',
    border: '1px solid #94a3b8',
    color: '#475569',
    fontSize: '11px',
    fontWeight: 'bold',
    cursor: 'pointer',
    borderRadius: '3px',
    textAlign: 'center'
  },
  footer: {
    textAlign: 'center',
    padding: '12px',
    fontSize: '12px',
    color: '#64748b'
  },
  pageNumber: {
    position: 'absolute',
    bottom: '20px',
    right: '30px',
    fontSize: '24px',
    color: '#0f172a'
  }
};
