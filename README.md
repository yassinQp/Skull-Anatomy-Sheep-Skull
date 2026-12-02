<div align="center">

# 🐑 Skull Anatomy - Skull of Sheep
### تشريح جمجمة الخروف ثلاثي الأبعاد

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2ea44f?style=for-the-badge&logo=github)](https://yassinqp.github.io/Skull-Anatomy-Sheep-Skull/)
![Sketchfab](https://img.shields.io/badge/3D%20Model-Sketchfab-1CAAD9?style=for-the-badge&logo=sketchfab&logoColor=white)
![Blender](https://img.shields.io/badge/Colored%20with-Blender-F5792A?style=for-the-badge&logo=blender&logoColor=white)
![AI Assisted](https://img.shields.io/badge/Completed%20with-AI-8A2BE2?style=for-the-badge)
![Three.js](https://img.shields.io/badge/Built%20with-Three.js-000000?style=for-the-badge&logo=three.js)
![Offline Ready](https://img.shields.io/badge/Mode-Online%20%26%20Offline-blue?style=for-the-badge)

**Interactive 3D veterinary anatomy viewer for the sheep (*Ovis aries*) skull — built with Three.js.**  
**عارض تشريحي تفاعلي ثلاثي الأبعاد لجمجمة الخروف — يعمل عبر الإنترنت ومحليًا بدون إنترنت.**

[🌐 **Open Interactive 3D Viewer | افتح العارض التفاعلي**](https://yassinqp.github.io/Skull-Anatomy-Sheep-Skull/)

</div>

---

## ✨ Features | المميزات

| English | العربية |
| :--- | :--- |
| **Click-to-Identify Bones:** Click any bone on the 3D skull or from the sidebar to highlight **only that bone** while keeping the rest of the skull natural. | **تحديد فوري للعظام:** اضغط على أي عظمة على المجسم أو من القائمة الجانبية لتتلوّن **تلك العظمة وحدها** مع بقاء باقي الجمجمة بلونها الطبيعي. |
| **Smooth Camera Auto-Focus:** Automatically stops auto-rotation and glides the camera smoothly to frame the selected bone. | **انتقال تلقائي لموقع العظمة:** يتوقف التدوير التلقائي وتتحرك الكاميرا بسلاسة لتوجيه العرض مباشرة نحو العظمة المختارة. |
| **Anatomical Classification:** Organized into **Cranium** and **Facial Bones**, subdivided into **Single** and **Paired** bones. | **تصنيف تشريحي منظم:** قائمة مقسمة إلى **عظام القحف** و**عظام الوجه**، مع تقسيم كل قسم إلى **العظام المفردة** و**العظام المزدوجة (الثنائية)**. |
| **Dual Mode (Online + Offline):** Streams split GLB chunks over HTTPS and runs locally from bundled Base64 JS via `file://`. | **تشغيل مزدوج:** يعمل عبر الإنترنت بتحميل سريع للأجزاء، ويعمل محليًا بدون خادم أو إنترنت. |

---

## 🦴 Covered Bones | العظام المشمولة

### Cranium | عظام القحف
* **Single (العظام المفردة):** `Occipital - القفوي`, `Sphenoid - الوتدي`, `Ethmoid - الغربالي`
* **Paired (العظام المزدوجة / الثنائية):** `Interparietal - بين الجداريتين`, `Parietal - الجداري`, `Frontal - الجبهي`, `Temporal - الصدغي`

### Facial Bones | عظام الوجه
* **Single (العظام المفردة):** `Mandible - الفك السفلي`, `Vomer - الميكعة`, `Hyoid - اللامي`
* **Paired (العظام المزدوجة / الثنائية):** `Maxilla - الفك العلوي`, `Premaxilla - ما قبل الفك العلوي`, `Nasal - الأنفي`, `Malar - الوجني`, `Lacrimal - الدمعي`, `Palatine - الحنكي`, `Pterygoid - الجناحي`, `Dorsal turbinate - القرينة الظهرية`, `Ventral turbinate - القرينة البطنية`

---

## 🔄 Project Workflow & Coloring | مراحل بناء المشروع والتلوين

| Step | English | العربية |
| :---: | :--- | :--- |
| **1. Model** | **Sourced from Sketchfab:** The base 3D sheep skull (*Ovis aries*) model was obtained from **Sketchfab**. | **مصدر المجسم (Sketchfab):** تم أخذ النموذج ثلاثي الأبعاد لجمجمة الخروف من موقع **Sketchfab**. |
| **2. Coloring** | **Painted in Blender & Completed with AI:** The model was imported into **Blender**, initial bones were painted with solid Hex colors via `Texture Paint` and exported as `color.png`; the remaining bones, suture boundaries, and symmetry were then refined and completed using **AI** in 3D mesh space. | **التلوين بـ Blender والإكمال بالذكاء الاصطناعي:** تم إدخال المجسم إلى **Blender** وتلوين العظام الأساسية واستخراج خريطة الألوان (`color.png`) منه، ثم جرى إكمال باقي تلوين الجمجمة وتنظيف الحدود والتماثل باستخدام **الذكاء الاصطناعي**. |
| **3. Code** | **Interactive Web Viewer (`Three.js`):** The web application reads `color.png` via raycast UV coordinates to identify bones, highlight only the selected bone with a custom GLSL shader, and smoothly focus the camera (including unobstructed angles for deep cranial/palatal bones) on both desktop and mobile. | **الكود التفاعلي (`Three.js`):** تم بناء الكود ليربط النقر على المجسم بخريطة الألوان عبر إحداثيات `UV`، فيلوّن العظمة المختارة وحدها ويوجه الكاميرا نحوها (مع زوايا مخصصة واضحة للعظام العميقة) بسلاسة على الكمبيوتر والموبايل. |

---

## 🛠️ Tech Stack | التقنيات المستخدمة
* **3D Model Source:** [Sketchfab](https://sketchfab.com/) (3D sheep skull base mesh)
* **3D Painting & Color Extraction:** [Blender](https://www.blender.org/) (Texture Paint & initial `color.png` export)
* **3D Mesh Refinement & Completion:** **AI-assisted 3D segmentation & cleanup** (completing remaining bones, smoothing sutures, preserving clean teeth)
* **3D Web Engine:** [Three.js](https://threejs.org/) (`WebGLRenderer`, `OrbitControls`, `GLTFLoader`, custom GLSL shader highlighting via `onBeforeCompile`)
* **Color-Map UV Lookup:** Interactive pixel sampling on `color.png` mapped to 3D raycast UVs.
