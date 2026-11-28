# Bulut Test Otomasyonu

Playwright ve pytest tabanlı test otomasyonu için yapılandırma ve başlangıç örneği.

> Bu depo demo ve öğrenme amaçlıdır. Gerçek müşteri verisi, üretim erişimi veya gizli şirket yapılandırması içermez.

## Mevcut durum

Depo çalıştırılmaya hazır bir test paketi değildir. `tests/`, `pages/` ve demo uygulaması depoda yer almaz. `conftest.py`, oturum açmak için `pages/login_page.py` içindeki `LoginPage` sınıfını bekler.

| Dosya | İçerik |
| --- | --- |
| `conftest.py` | Ortam ayarları, adres kontrolü, oturum ve raporlama kodu |
| `pytest.ini` | Tarayıcı, ekran görüntüsü, video, trace ve marker ayarları |
| `requirements.txt` | Python paketleri |
| `.env.example`, `.env.demo` | Örnek ortam ayarları |

## Yapılandırmada neler var?

- **Canlı ortam kontrolü:** `BASE_URL`, `YASAK_ADRESLER` listesindeki ifadelerden birini içeriyorsa testler başlamaz. Bu basit metin kontrolü tek başına yeterli bir güvenlik önlemi değildir.
- **Oturum:** Playwright `storage_state` ile oturumun yeniden kullanılması hedeflenir.
- **Hata kayıtları:** `pytest.ini`, hata durumunda ekran görüntüsü, video ve trace saklanacak şekilde ayarlanmıştır.
- **Raporlama:** `conftest.py`, sonuçları Excel dosyasına ve kısa bir metin özetine yazmak için kod içerir.
- **Marker'lar:** `smoke`, `regresyon` ve `edonusum` tanımlıdır.

## Kurulum

```bash
python -m venv .venv
```

Sanal ortamı Windows'ta `.venv\Scripts\activate`, Linux/macOS'ta `source .venv/bin/activate` ile etkinleştirin. Sonra:

```bash
pip install -r requirements.txt
playwright install chromium
```

`.env.example` dosyasını `.env` adıyla kopyalayın ve yalnızca kullanma yetkiniz olan bir test ortamının bilgilerini girin.

## Test paketine dönüştürmek için

1. `pages/login_page.py` içine, `conftest.py` ile uyumlu bir `LoginPage` sınıfı ekleyin.
2. `tests/` klasörüne sentetik veriyle çalışan test senaryoları ekleyin.
3. Canlı ortam kontrolünü kendi izinli adres listenizle güçlendirin.
4. Testleri önce yetkili olduğunuz bir test ortamında çalıştırın:

```bash
pytest -v
```

e-Dönüşüm gönderimlerini yalnızca yetkili test ortamında deneyin.

## Güvenlik

- `.env`, `.auth/`, parola, token ve oturum bilgilerini depoya eklemeyin.
- Gerçek müşteri verisi veya üretim adresi kullanmayın.
- Ekran görüntüsü, video ve trace dosyalarında gizli bilgi bulunabilir. Paylaşmadan önce kontrol edin.

## Lisans

Bu proje MIT License altında lisanslanmıştır.
