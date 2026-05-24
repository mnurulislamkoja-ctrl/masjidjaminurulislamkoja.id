Baik! Saya akan tampilkan semua source code lengkap di chat ini. Website ini menggunakan **React** (bukan HTML murni), jadi ada beberapa file utama:

---

## 📁 **STRUCTURE WEBSITE:**

```
masjid-nurul-islam-koja/
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── pages/Home.jsx
│   │   ├── styles/Home.css
│   │   ├── mock.js
│   │   ├── App.js
│   │   ├── App.css
│   │   ├── index.js
│   │   └── index.css
│   ├── package.json
│   ├── tailwind.config.js
│   └── .env
└── backend/
    ├── server.py
    ├── requirements.txt
    └── .env
```

---

## 📄 **1. PUBLIC/INDEX.HTML**

```html
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" href="%PUBLIC_URL%/favicon.ico" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#166534" />
    <meta name="description" content="Masjid Jami' Nurul Islam Koja - Tempat Ibadah, Silaturahmi, dan Kebersamaan Umat" />
    <title>Masjid Jami' Nurul Islam Koja</title>
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
  </body>
</html>
```

---

## 📄 **2. SRC/MOCK.JS** (Data Website)

```javascript
// Mock data untuk Masjid Jami' Nurul Islam Koja

export const mosqueLogo = "https://customer-assets.emergentagent.com/job_masjid-koja-digital/artifacts/562pmllu_FB_IMG_1779613736669.jpg";

export const mosqueInfo = {
  name: "MASJID JAMI' NURUL ISLAM KOJA",
  tagline: "Tempat Ibadah, Silaturahmi, dan Kebersamaan Umat",
  description: "Masjid Jami' Nurul Islam Koja merupakan tempat ibadah dan pusat kegiatan masyarakat yang aktif dalam kegiatan keagamaan, sosial, dan kebersamaan umat.",
  address: "Jl Cipeucang I NO 6/8 RT 004 RW 012 Kec Koja Kel Koja Jakarta Utara",
  whatsapp: "082249805357",
  bankAccount: {
    bank: "BANK DKI",
    number: "00370247",
    name: "Masjid Jami' Nurul Islam Koja"
  },
  socialMedia: {
    instagram: "@masjidjaminurulislamkoja.id",
    facebook: "masjidjaminurulislamkoja.id",
    youtube: "masjidjaminurulislamkoja.id",
    tiktok: "@masjidjaminurulislamkoja.id"
  }
};

export const programs = [
  {
    id: 1,
    title: "Yasinan Bersama",
    description: "Kegiatan rutin pembacaan Surat Yasin dan doa bersama untuk keberkahan dan ketenangan jiwa.",
    schedule: "Setiap Kamis Malam",
    time: "19:30 - 21:00 WIB"
  },
  {
    id: 2,
    title: "Makan Bersama",
    description: "Kegiatan kebersamaan jamaah setelah acara keagamaan untuk mempererat tali silaturahmi.",
    schedule: "Setiap Jum'at",
    time: "Setelah Sholat Jum'at"
  }
];

export const prayerTimes = {
  date: "2026-01-15",
  location: "Jakarta Utara (Koja)",
  times: {
    subuh: "04:35",
    dzuhur: "12:05",
    ashar: "15:25",
    maghrib: "18:15",
    isya: "19:30"
  }
};

export const galleryImages = [
  {
    id: 1,
    url: "https://customer-assets.emergentagent.com/job_masjid-koja-digital/artifacts/adqxqjls_menuju%20hari%20raya_20260524_192804_0002.jpg",
    title: "Jadwal Kegiatan Mingguan",
    description: "Kegiatan rutin masjid setiap minggu"
  },
  {
    id: 2,
    url: "https://customer-assets.emergentagent.com/job_masjid-koja-digital/artifacts/xvelwbsg_menuju%20hari%20raya_20260524_173417_0000.jpg",
    title: "Program Qurban",
    description: "Kegiatan qurban dan berbagi bersama"
  },
  {
    id: 3,
    url: "https://customer-assets.emergentagent.com/job_masjid-koja-digital/artifacts/a8ltc8bu_menuju%20hari%20raya_20260524_192804_0001.jpg",
    title: "Jadwal Kegiatan 2026",
    description: "Kalender kegiatan masjid"
  }
];
```

---

## 📄 **3. SRC/PAGES/HOME.JSX** (Halaman Utama)
Action: file_editor view /app/frontend/src/pages/Home.jsx
Observation: [Showing lines 1-265 of 265 total] /app/frontend/src/pages/Home.jsx:
1|import React, { useState, useEffect } from 'react';
2|import { PhoneCall, MapPin, Copy, Check, ArrowUp, Clock } from 'lucide-react';
3|import { Button } from '../components/ui/button';
4|import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '../components/ui/card';
5|import {
6|  Accordion,
7|  AccordionContent,
8|  AccordionItem,
9|  AccordionTrigger,
10|} from '../components/ui/accordion';
11|import { mosqueInfo, programs, prayerTimes, galleryImages, mosqueLogo } from '../mock';
12|import '../styles/Home.css';
13|
14|const Home = () => {
15|  const [copied, setCopied] = useState(false);
16|  const [showBackToTop, setShowBackToTop] = useState(false);
17|
18|  useEffect(() => {
19|    const handleScroll = () => {
20|      setShowBackToTop(window.scrollY > 300);
21|    };
22|    window.addEventListener('scroll', handleScroll);
23|    return () => window.removeEventListener('scroll', handleScroll);
24|  }, []);
25|
26|  const copyToClipboard = (text) => {
27|    navigator.clipboard.writeText(text);
28|    setCopied(true);
29|    setTimeout(() => setCopied(false), 2000);
30|  };
31|
32|  const scrollToTop = () => {
33|    window.scrollTo({ top: 0, behavior: 'smooth' });
34|  };
35|
36|  const openWhatsApp = () => {
37|    window.open(`https://wa.me/62${mosqueInfo.whatsapp}`, '_blank');
38|  };
39|
40|  return (
41|    <div className="home-container">
42|      {/* Navbar */}
43|      <nav className="navbar">
44|        <div className="navbar-content">
45|          <div className="navbar-logo">
46|            <img src={mosqueLogo} alt="Logo Masjid" className="logo-img" />
47|            <span className="logo-text">Masjid Nurul Islam</span>
48|          </div>
49|          <div className="navbar-links">
50|            <a href="#tentang">Tentang</a>
51|            <a href="#program">Program</a>
52|            <a href="#jadwal">Jadwal Sholat</a>
53|            <a href="#galeri">Galeri</a>
54|            <a href="#donasi">Donasi</a>
55|            <a href="#kontak">Kontak</a>
56|          </div>
57|        </div>
58|      </nav>
59|
60|      {/* Hero Section */}
61|      <section className="hero-section">
62|        <div className="hero-content">
63|          <div className="hero-logo-wrapper">
64|            <img src={mosqueLogo} alt="Logo Masjid Jami' Nurul Islam Koja" className="hero-logo" />
65|          </div>
66|          <h1 className="hero-title">{mosqueInfo.name}</h1>
67|          <p className="hero-subtitle">{mosqueInfo.tagline}</p>
68|          <div className="hero-buttons">
69|            <Button onClick={openWhatsApp} size="lg" className="btn-primary">
70|              <PhoneCall className="mr-2 h-5 w-5" />
71|              Hubungi Kami
72|            </Button>
73|            <Button onClick={() => document.getElementById('donasi').scrollIntoView({ behavior: 'smooth' })} size="lg" variant="outline" className="btn-secondary">
74|              Donasi Sekarang
75|            </Button>
76|          </div>
77|        </div>
78|        <div className="hero-pattern"></div>
79|      </section>
80|
81|      {/* About Section */}
82|      <section id="tentang" className="section about-section">
83|        <div className="container">
84|          <div className="section-header">
85|            <h2 className="section-title">Tentang Masjid</h2>
86|            <div className="title-underline"></div>
87|          </div>
88|          <Card className="about-card">
89|            <CardContent className="about-content">
90|              <p className="about-text">{mosqueInfo.description}</p>
91|              <div className="about-location">
92|                <MapPin className="location-icon" />
93|                <p>{mosqueInfo.address}</p>
94|              </div>
95|            </CardContent>
96|          </Card>
97|        </div>
98|      </section>
99|
100|      {/* Programs Section */}
101|      <section id="program" className="section programs-section">
102|        <div className="container">
103|          <div className="section-header">
104|            <h2 className="section-title">Program Kegiatan</h2>
105|            <div className="title-underline"></div>
106|          </div>
107|          <div className="programs-grid">
108|            {programs.map((program) => (
109|              <Card key={program.id} className="program-card">
110|                <CardHeader>
111|                  <CardTitle className="program-title">{program.title}</CardTitle>
112|                  <CardDescription className="program-schedule">
113|                    <Clock className="inline mr-2 h-4 w-4" />
114|                    {program.schedule} • {program.time}
115|                  </CardDescription>
116|                </CardHeader>
117|                <CardContent>
118|                  <p className="program-description">{program.description}</p>
119|                </CardContent>
120|              </Card>
121|            ))}
122|          </div>
123|        </div>
124|      </section>
125|
126|      {/* Prayer Times Section */}
127|      <section id="jadwal" className="section prayer-section">
128|        <div className="container">
129|          <div className="section-header">
130|            <h2 className="section-title">Jadwal Sholat</h2>
131|            <div className="title-underline"></div>
132|            <p className="section-subtitle">{prayerTimes.location}</p>
133|          </div>
134|          <div className="prayer-grid">
135|            {Object.entries(prayerTimes.times).map(([name, time]) => (
136|              <Card key={name} className="prayer-card">
137|                <CardContent className="prayer-content">
138|                  <h3 className="prayer-name">{name.charAt(0).toUpperCase() + name.slice(1)}</h3>
139|                  <p className="prayer-time">{time}</p>
140|                </CardContent>
141|              </Card>
142|            ))}
143|          </div>
144|        </div>
145|      </section>
146|
147|      {/* Gallery Section */}
148|      <section id="galeri" className="section gallery-section">
149|        <div className="container">
150|          <div className="section-header">
151|            <h2 className="section-title">Galeri Kegiatan</h2>
152|            <div className="title-underline"></div>
153|          </div>
154|          <div className="gallery-grid">
155|            {galleryImages.map((image) => (
156|              <div key={image.id} className="gallery-item">
157|                <img src={image.url} alt={image.title} className="gallery-image" />
158|                <div className="gallery-overlay">
159|                  <h3 className="gallery-title">{image.title}</h3>
160|                  <p className="gallery-description">{image.description}</p>
161|                </div>
162|              </div>
163|            ))}
164|          </div>
165|        </div>
166|      </section>
167|
168|      {/* Donation Section */}
169|      <section id="donasi" className="section donation-section">
170|        <div className="container">
171|          <Card className="donation-card">
172|            <CardHeader className="donation-header">
173|              <CardTitle className="donation-title">Donasi Masjid</CardTitle>
174|              <CardDescription className="donation-subtitle">
175|                Salurkan donasi Anda untuk pembangunan dan operasional masjid
176|              </CardDescription>
177|            </CardHeader>
178|            <CardContent className="donation-content">
179|              <div className="bank-info">
180|                <h3 className="bank-name">{mosqueInfo.bankAccount.bank}</h3>
181|                <div className="account-number-wrapper">
182|                  <p className="account-number">{mosqueInfo.bankAccount.number}</p>
183|                  <Button
184|                    onClick={() => copyToClipboard(mosqueInfo.bankAccount.number)}
185|                    variant="outline"
186|                    size="sm"
187|                    className="copy-button"
188|                  >
189|                    {copied ? <Check className="h-4 w-4" /> : <Copy className="h-4 w-4" />}
190|                    {copied ? 'Tersalin!' : 'Salin'}
191|                  </Button>
192|                </div>
193|                <p className="account-name">a.n. {mosqueInfo.bankAccount.name}</p>
194|              </div>
195|            </CardContent>
196|          </Card>
197|        </div>
198|      </section>
199|
200|      {/* Contact Section */}
201|      <section id="kontak" className="section contact-section">
202|        <div className="container">
203|          <div className="section-header">
204|            <h2 className="section-title">Hubungi Kami</h2>
205|            <div className="title-underline"></div>
206|          </div>
207|          <Card className="contact-card">
208|            <CardContent className="contact-content">
209|              <div className="contact-info">
210|                <PhoneCall className="contact-icon" />
211|                <div>
212|                  <h3 className="contact-label">Customer Service / WhatsApp</h3>
213|                  <p className="contact-value">{mosqueInfo.whatsapp}</p>
214|                </div>
215|              </div>
216|              <Button onClick={openWhatsApp} size="lg" className="btn-whatsapp">
217|                <PhoneCall className="mr-2 h-5 w-5" />
218|                Chat WhatsApp
219|              </Button>
220|            </CardContent>
221|          </Card>
222|
223|          {/* Google Maps */}
224|          <div className="map-container">
225|            <iframe
226|              src={`https://www.google.com/maps/embed/v1/place?key=${process.env.REACT_APP_GOOGLE_MAPS_API_KEY}&q=${encodeURIComponent(mosqueInfo.address)}`}
227|              width="100%"
228|              height="400"
229|              style={{ border: 0, borderRadius: '12px' }}
230|              allowFullScreen=""
231|              loading="lazy"
232|              referrerPolicy="no-referrer-when-downgrade"
233|              title="Lokasi Masjid"
234|            ></iframe>
235|          </div>
236|        </div>
237|      </section>
238|
239|      {/* Footer */}
240|      <footer className="footer">
241|        <div className="container">
242|          <div className="footer-content">
243|            <div className="footer-logo-section">
244|              <img src={mosqueLogo} alt="Logo" className="footer-logo" />
245|              <h3 className="footer-name">{mosqueInfo.name}</h3>
246|            </div>
247|            <div className="footer-info">
248|              <p className="footer-text">© 2026 Masjid Jami' Nurul Islam Koja</p>
249|              <p className="footer-dua">Semoga menjadi amal jariyah untuk kita semua.</p>
250|            </div>
251|          </div>
252|        </div>
253|      </footer>
254|
255|      {/* Back to Top Button */}
256|      {showBackToTop && (
257|        <button onClick={scrollToTop} className="back-to-top" aria-label="Back to top">
258|          <ArrowUp className="h-6 w-6" />
259|        </button>
260|      )}
261|    </div>
262|  );
263|};
264|
265|export default Home;
[End of file]
