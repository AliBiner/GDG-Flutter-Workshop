# 🌱 Alışkanlık Takipçisi — GDG Flutter Workshop
 
Google Developer Group (GDG) topluluğunda düzenlenen **Flutter workshop'unun** proje reposu. Workshop boyunca sıfırdan, Flutter ile basit bir **alışkanlık takip uygulaması** geliştirdik.
 
## 📱 Uygulama Hakkında
 
Uygulama tek bir ana sayfadan oluşuyor. Bu sayfada:
 
- ✅ Alışkanlıklarını **listeleyebilir**,
- ☑️ Bugün yaptığın alışkanlığı **işaretleyebilir**,
- 📊 Hedefe doğru **ilerlemeni** (tamamlanan gün / hedef gün ve ilerleme çubuğu) görebilir,
- 🗑️ İstemediğin alışkanlığı **silebilirsin**.
## 🎯 Workshop'ta Neler Öğrendik?
 
- Flutter proje yapısı ve temel widget'lar (`Scaffold`, `AppBar`, `Card`, `ListView.builder`, `Checkbox`, `LinearProgressIndicator`)
- `StatelessWidget` ve `StatefulWidget` farkı, `setState` ile ekranı güncelleme
- Veriyi bir **model** sınıfıyla temsil etme (`Hobi`)
- **Repository** deseni: veri kaynağını arayüzden ayırma
- Sahte (fake) veriyle çalışıp daha sonra gerçek bir arka uca geçebilecek şekilde kod yazma
- `async` / `await` ile asenkron veri yükleme
## 📝 Ödev: Alışkanlık Ekleme Sayfası
 
Workshop'ta **alışkanlık ekleme sayfasını** birlikte yapmadık, onu ödev olarak bıraktık. Ana sayfadaki `+` butonu şu an bilerek boş bırakıldı (`onPressed: null`).
 
Senden beklenenler:
 
1. Yeni bir alışkanlık ekleme ekranı oluştur (örneğin `lib/screens/add_habit_screen.dart`).
2. Kullanıcıdan alışkanlık **başlığını** (ve istersen **hedef gün sayısını**) al.
3. `hobiRepo` üzerinden yeni alışkanlığı kaydet. Gerekirse `HobiRepository` arayüzüne ve `SahteHobiRepository` sınıfına ekleme metodu ekle.
4. `+` butonuna basınca bu ekrana git, kaydettikten sonra ana sayfaya dön ve listeyi yenile.
> 💡 İpucu: Silme ve işaretleme metotlarının nasıl yazıldığına bakmak iyi bir başlangıç noktası.
 
## 🗂️ Proje Yapısı
 
```
lib/
├── main.dart                         # Uygulamanın giriş noktası, tema ayarları
├── models/
│   └── hobi.dart                     # Hobi (alışkanlık) modeli
├── screens/
│   └── home_screen.dart              # Ana sayfa: liste, işaretleme, silme
├── services/
│   ├── hobi_repository.dart          # Repository arayüzü
│   ├── sahte_hobi_repository.dart    # Sahte veri ile çalışan uygulama
│   └── services.dart                 # Kullanılan repository'nin seçildiği yer
└── utils/
    └── today.dart                    # Bugünün tarihini metne çeviren yardımcı
```
 
### Veri Modeli
 
| Alan | Tür | Açıklama |
|------|-----|----------|
| `id` | `String` | Alışkanlığın benzersiz kimliği |
| `baslik` | `String` | Alışkanlığın adı |
| `hedefGunSayisi` | `int` | Hedeflenen gün sayısı (varsayılan: 7) |
| `tamamlananGunSayisi` | `int` | Şu ana kadar tamamlanan gün sayısı |
| `sonIsaretlenenTarih` | `String` | En son işaretlenen tarih |
 
## 🚀 Kurulum ve Çalıştırma
 
**Gereksinimler**
 
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart `^3.14.0` ile uyumlu bir sürüm)
- Bir emülatör, simülatör ya da bağlı bir cihaz
**Adımlar**
 
```bash
# 1. Repoyu klonla
git clone https://github.com/AliBiner/GDG-Workshop.git
cd GDG-Workshop
 
# 2. Bağımlılıkları yükle
flutter pub get
 
# 3. Uygulamayı çalıştır
flutter run
```
 
Kurulumun doğru olup olmadığını `flutter doctor` komutuyla kontrol edebilirsin.
 
## 🧰 Kullanılan Teknolojiler
 
- [Flutter](https://flutter.dev/) & [Dart](https://dart.dev/)
- Material 3 tasarım dili (`colorSchemeSeed: Colors.teal`)
- Paketler: `material_ui`, `cupertino_icons`
## 🤝 Katkı
 
Ödevi tamamladıysan ve projeye ekstra özellik eklemek istersen kendi çözümünü bir **fork** üzerinden **pull request** olarak gönderebilirsin. Soruların için workshop sırasında ya da GDG topluluk kanallarından bize ulaşabilirsin.
 
## 👨‍💻 Workshop Eğitmeni
 
**Ali Biner** — GDG Teknik Yönetim  
GitHub: [@AliBiner](https://github.com/AliBiner)
 
---
 
⭐ Proje işine yaradıysa repoya yıldız vermeyi unutma!
 