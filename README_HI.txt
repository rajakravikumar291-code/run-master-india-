# Run Master India V6 — GitHub Pages Upload

यह पैकेज GitHub Pages पर अपलोड करने के लिए है।

## इसमें क्या है
- `index.html` — गेम का मुख्य पेज
- कोई अलग build या installation जरूरी नहीं
- Three.js CDN से लोड होता है, इसलिए गेम खोलते समय इंटरनेट चालू रखें

## GitHub पर अपलोड करने का तरीका (मोबाइल)
1. ZIP डाउनलोड करके अपने फोन में Extract करें।
2. GitHub खोलें और अपना `run-master-india-` repository खोलें।
3. `Add file` → `Upload files` चुनें।
4. Extract किए हुए फ़ोल्डर से `index.html` चुनें।
5. अगर GitHub पूछे तो पुरानी `index.html` को replace करें।
6. नीचे `Commit changes` दबाएँ।
7. GitHub Pages अपडेट होने के बाद वेबसाइट खोलें। जरूरत पड़े तो ब्राउज़र में refresh करें या cache साफ करें।

## जरूरी नोट
यह V6 एक playable prototype है, पूरा commercial game नहीं।
इस पैकेज में अभी Google login, server/database, real-money payment/QR verification,
Play Store billing, AdMob ads, cloud save या production-grade anti-cheat शामिल नहीं हैं।
इन सुविधाओं को सुरक्षित तरीके से जोड़ने के लिए अलग backend और संबंधित सेवाओं की configuration
और testing चाहिए। किसी QR पर सीधे पैसे लेने की सुविधा को बिना payment verification के
गेम में coin credit करने के लिए इस्तेमाल न करें।

## मोबाइल कंट्रोल
- स्क्रीन पर बाएं/दाएं swipe: लेन बदलें
- ऊपर swipe: jump
- नीचे swipe: slide
- कंप्यूटर पर Arrow keys / Space भी काम करते हैं
