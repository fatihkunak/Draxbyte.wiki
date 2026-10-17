# Güvenlik ve Gizlilik

(English: [[Safety and Privacy]])

## Asla dokunulmayanlar
- Windows klasörü (`Windows\Temp` hariç), Program Files, `/usr` `/etc` gibi sistem ağaçları
- `~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.kube`
- Dosya sistemi kökü, ev klasörünün kendisi (*içeriği* temizlenebilir), Draxbyte'ın kendi verisi
- Sembolik bağlar ve junction'lar takip edilmez, silinmez

## Kategoriler
| Renk | Anlamı |
|---|---|
| 🟢 Güvenli | Eski geçici/log/önbellek dosya ve klasörleri |
| 🟡 Dikkat | Yeniden üretilebilir (`node_modules`, derleme çıktısı) ya da kuralların tanıyamadığı büyük/eski dosyalar |
| 🔴 Silme | Sistem/uygulama dosyaları, son 24 saatte değişen büyük dosyalar — **seçilemez** |

## Her silmeden hemen önceki kontroller
1. Kırmızı öğe ya da korumalı yol değil
2. Hâlâ var ve sembolik bağ değil
3. Taramadan beri değişmemiş (boyut + değişme zamanı; klasörde: içinde daha yeni dosya yok)
4. Başka bir süreç kilitlememiş (Windows)

Biri tutmazsa öğe **atlanır** ve rapor nedenini yazar.

## Silme
- **Varsayılan Çöp Kutusu** — **Temizlik → Geri al** ile geri alınır (Windows/Linux)
- **Kuru çalıştırma** hiçbir şeye dokunmadan ne olacağını raporlar
- **Kalıcı sil** ek onay ister (`SIL` yazarsın)

## Ağa ne çıkar
| Durum | Ağ |
|---|---|
| AI kapalı (varsayılan) | **Hiç.** Telemetri yok, güncelleme denetimi yok, hesap yok |
| AI açık | Yalnızca **Modelleri getir**, **Bağlantıyı test et** ya da "AI'ya Sor" penceresinde **Gönder**'e bastığında |
| Bağlantıya tıklama | Yalnızca tıkladığında tarayıcında açılır |

AI sağlayıcısına giden: dosyanın **yolu**, türü, boyutu, gün cinsinden yaşı ve kural ipucu — dosya içeriği asla.
Her istekten önce gönderilecek metni görürsün. Yanıtlar yerelde yol + boyut + değişme zamanına göre önbelleğe alınır.

API anahtarları `~/.draxbyte/config.toml` içinde düz metin saklanır; `DRAXBYTE_API_KEY` ortam değişkeni daha güvenlidir ve önceliklidir.

## İmzalı sürümler
Sürüm exe'leri **kendinden imzalı** sertifikayla imzalanır (bütünlüğü kanıtlar, SmartScreen uyarısını kaldırmaz). Sürüm notundaki SHA256 ile doğrula ya da kaynaktan derle.
