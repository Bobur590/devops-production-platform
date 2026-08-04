# 👥 Task 02 - Foydalanuvchilarni boshqarish (User Management)

## 📌 Loyiha haqida

Ushbu vazifada Ubuntu Server tizimida foydalanuvchilar va guruhlarni boshqarish bo‘yicha asosiy amaliy ishlar bajarildi. Loyiha Linux administratorining kundalik vazifalarini bajarish ko‘nikmalarini namoyish etadi.

---

# 🎯 Maqsad

Quyidagi amaliy ishlarni bajarish:

- Yangi foydalanuvchi yaratish
- Foydalanuvchini o‘zgartirish
- Foydalanuvchini o‘chirish
- Guruh yaratish
- Foydalanuvchini guruhga qo‘shish
- Sudo huquqini berish
- Parolni o‘zgartirish
- Foydalanuvchi ma'lumotlarini tekshirish

---

# 🛠 Bajarilgan ishlar

✅ Yangi foydalanuvchilar yaratildi

![alt text](screenshots/adduser.png)

✅ Guruhlar yaratildi

![alt text](screenshots/grop.png)

✅ Foydalanuvchilar guruhlarga qo‘shildi

![alt text](screenshots/groups.png)

✅ Administrator (sudo) huquqlari berildi

![alt text](screenshots/sudo.png)

✅ Foydalanuvchi parollari o‘zgartirildi

![alt text](screenshots/parol.png)

✅ Home kataloglari tekshirildi

![alt text](screenshots/home.png)

✅ Foydalanuvchi va guruh ma'lumotlari tekshirildi

---

# 💻 Ishlatilgan buyruqlar

## Foydalanuvchi yaratish

```bash
sudo adduser devops
```
![alt text](screenshots/adduser.png)

## Guruh yaratish

```bash
sudo groupadd developers
```
![alt text](screenshots/grouppp.png)

## Foydalanuvchini guruhga qo‘shish

```bash
sudo usermod -aG developers devops
```
![alt text](screenshots/add-grop.png)

## Foydalanuvchi haqida ma'lumot

```bash
id devops
```
![alt text](screenshots/info-user.png)

## Foydalanuvchi guruhlari

```bash
groups devops
```
![alt text](screenshots/user-grop.png)

## Tizimdagi foydalanuvchilar

```bash
cat /etc/passwd
```
![alt text](screenshots/cat.png)

## Tizimdagi guruhlar

```bash
cat /etc/group
```
![alt text](screenshots/system-group.png)

## Parolni o‘zgartirish

```bash
sudo passwd devops
```
![alt text](screenshots/update-passwd.png)

## Foydalanuvchini o‘chirish

```bash
sudo deluser testuser
```
![alt text](screenshots/delet-user.png)


# 📚 Ushbu vazifada nimalarni o‘rgandim

- Linux foydalanuvchilarini boshqarish
- Guruhlarni boshqarish
- Administrator huquqlarini berish
- Parollarni boshqarish
- Foydalanuvchi ma'lumotlarini tekshirish
- Linux tizimidagi foydalanuvchi fayllari bilan ishlash

---

# 🚀 Egallangan ko‘nikmalar

- Linux Administration
- User Management
- Group Management
- Ubuntu Server
- Bash
- System Security