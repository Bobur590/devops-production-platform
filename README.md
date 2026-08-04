# 🏗 Ubuntu Server Foundation Architecture


![alt text](01-linux-foundation/task-09-log-analysis/screenshots/ProjectFull.png)


## 📖 Diagram haqida

Quyidagi diagramma ushbu loyihaning umumiy ish jarayonini ko'rsatadi. Ubuntu Server o'rnatilgandan so'ng tizimni DevOps muhiti uchun tayyorlash bosqichlari ketma-ket bajariladi. Har bir bosqich keyingisiga poydevor bo'lib xizmat qiladi va yakunda server Docker, Kubernetes, Monitoring, CI/CD hamda boshqa DevOps texnologiyalarini o'rnatishga tayyor holatga keladi.

---

## 🔄 Ish jarayoni

```text
Ubuntu Server
       │
       ▼
System Update
       │
       ▼
Essential Packages
       │
       ▼
Environment Configuration
       │
       ▼
System Verification
       │
       ▼
Ready for DevOps
```

---

## 📌 Bosqichlar haqida

### 🖥 Ubuntu Server

Loyiha yangi o'rnatilgan Ubuntu Server muhitidan boshlanadi. Bu server hali konfiguratsiya qilinmagan bo'lib, DevOps ish jarayonlari uchun tayyor emas.

---

### 🔄 System Update

Birinchi bosqichda operatsion tizim yangilanadi.

Maqsad:

- Paketlar ro'yxatini yangilash
- Xavfsizlik yangilanishlarini o'rnatish
- Eski paketlarni yangilash
- Tizimni barqaror holatga keltirish

Natijada server eng so'nggi paketlar bilan ishlashga tayyor bo'ladi.

---

### 📦 Essential Packages

Yangilashdan so'ng administrator uchun zarur bo'lgan asosiy dasturlar o'rnatiladi.

Masalan:

- Git
- Curl
- Wget
- Vim
- Htop
- Btop
- Tree

Bu vositalar serverni boshqarish, monitoring qilish va keyingi DevOps loyihalarini bajarish uchun asos bo'ladi.

---

### ⚙ Environment Configuration

Keyingi bosqichda ish muhiti tayyorlanadi.

Bunda:

- Terminal sozlanadi
- Zarur konfiguratsiyalar tekshiriladi
- Server administrator ishlashi uchun qulay holatga keltiriladi

---

### ✅ System Verification

Barcha o'rnatilgan paketlar va konfiguratsiyalar tekshiriladi.

Tekshiruv davomida:

- Paketlar muvaffaqiyatli o'rnatilgani
- Buyruqlar ishlayotgani
- Tizim barqaror holatda ekani
- Muhit keyingi bosqichlarga tayyorligi tasdiqlanadi

---

### 🚀 Ready for DevOps

Yakuniy natijada Ubuntu Server to'liq tayyor holatga keladi.

Endi ushbu server quyidagi texnologiyalarni o'rnatish uchun tayyor:

- Docker
- Docker Compose
- Kubernetes
- Helm
- Terraform
- Ansible
- Jenkins
- GitLab Runner
- Prometheus
- Grafana
- Loki
- Nginx

---

## 🎯 Yakuniy natija

Ushbu diagramma loyiha davomida bajarilgan barcha asosiy bosqichlarni umumlashtiradi. Har bir bosqich keyingi bosqich uchun mustahkam poydevor yaratadi va yakunda professional DevOps muhitini qurishga xizmat qiladi.

> **Ubuntu Server → Yangilash → Zarur paketlar → Muhitni sozlash → Tekshirish → DevOps uchun tayyor server**