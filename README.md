# Manyetik Levitasyon (MagLev) Sistemi 🧲

Bu proje, elektromanyetik prensipler ve geri beslemeli kontrol sistemleri kullanılarak fiziksel bir objenin havada asılı (levite) kalmasını sağlayan bir manyetik kaldırma sistemidir. 

## 📝 Proje Hakkında

Sistem, objenin konumunu sürekli olarak ölçerek elektromıknatısa uygulanan gücü dinamik olarak ayarlar. Bu sayede yerçekimi kuvveti ile manyetik çekim kuvveti dengelenerek objenin stabil bir şekilde havada kalması sağlanır.
Proje, hem elektronik devre tasarımı hem de kontrol algoritmaları (geri besleme döngüsü) açısından kapsamlı bir mühendislik çalışmasıdır.

## 🛠️ Kullanılan Donanım ve Malzemeler

* **Mikrodenetleyici:** Arduino (veya kullanılan diğer kontrolcü)
* **Sensör:** Hall Effect Sensörü (Manyetik alan şiddetini ve obje konumunu ölçmek için)
* **Aktüatör:** Özel sarım elektromıknatıs (Bobin)
* **Sürücü Devresi:** MOSFET / Motor Sürücü Modülü (Elektromıknatısın akım kontrolü için)
* **Güç Kaynağı:** 31V DC Kaynak


## ⚙️ Çalışma Mantığı ve Devre Tasarımı

Sistemin kalbinde, Hall Effect sensöründen alınan analog verilerin işlenmesi yatar. Sensör, havada duran objenin (genellikle bir neodyum mıknatıs) elektromıknatısa olan uzaklığını algılar.
Mikrodenetleyici bu veriyi okur ve objenin düşmesini veya mıknatısa yapışmasını engellemek için PWM (Darbe Genişlik Modülasyonu) sinyalleri ile bobine giden akımı saniyede yüzlerce kez ayarlar.


## 🚀 Kurulum ve Kullanım

1. Devre şemasına uygun olarak bağlantıları gerçekleştirin.
2. Bu depodaki `.ino` (veya ilgili kod) dosyasını mikrodenetleyiciye yükleyin.
3. Objenin ağırlığına ve bobinin gücüne göre kod içerisindeki eşik (threshold) değerlerini veya kontrolcü katsayılarını (PID kullanıldıysa Kp, Ki, Kd) kalibre edin.
4. Sisteme güç verin ve objeyi sensörün altına yavaşça yaklaştırarak denge noktasına oturtun.


## 👨‍💻 Geliştirici

**Resul Can Alar** Elektrik-Elektronik Mühendisi Adayı  
https://www.linkedin.com/in/resul-can-alar-0082612ba?utm_source=share_via&utm_content=profile&utm_medium=member_android
