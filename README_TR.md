# Telegram Müşteri Destek Arka Ucu

Bu proje, Chat Data'nın **Custom Backend / Özel arka uç** seçeneği için hazırlanmış bir API örneğidir. Chat Data bu servise konuşma geçmişini gönderir; servis de kısa ve kurumsal yanıtı düz metin olarak döndürür.

> Önemli: Bu API tek başına Telegram botu oluşturmaz. Telegram bağlantısı Chat Data panelindeki Telegram entegrasyonundan yapılır. BotFather token'ı Telegram entegrasyonuna girilir; bu API'nin `BACKEND_BEARER_TOKEN` değeri ise özel arka uç bağlantısında kullanılır. İkisi farklı anahtarlardır.

## Dosyalar

- `app.py`: Güvenli, bearer token kontrollü API. `/chat` mesaj endpoint'i, `/health` sağlık kontrolü.
- `support_knowledge.md`: İşletmeye ait doğrulanmış bilgileri gireceğin dosya.
- `quick_replies.json`: Chat Data hızlı yanıt / önerilen soru listesi.
- `telegram_menu.json`: İki sütunlu Telegram menüsünün satır sırası ve buton metinleri.
- `.env.example`: Gerekli ayarların örneği.
- `Dockerfile`: Sunucuya dağıtım dosyası.

## 1) Önce işletme bilgilerini doldur

`support_knowledge.md` dosyasındaki köşeli parantezli alanları gerçek bilgilerle değiştir. İade politikası, fiyat, adres, çalışma saati gibi bilgileri tahmin ederek yazma. Dosyaya yalnızca müşteriye açıklanmasına izin verilen bilgileri ekle.

## 2) Özel arka uç olarak çalıştırma

Bir Docker destekli sunucuya bu klasörü dağıt. Sunucuya şu ortam değişkenlerini gir:

- `BACKEND_BEARER_TOKEN`: Uzun ve rastgele bir gizli anahtar.
- `AI_API_KEY`: Seçtiğin yapay zekâ sağlayıcısının API anahtarı.
- `AI_BASE_URL`: Sağlayıcının OpenAI uyumlu API adresi. Varsayılan OpenAI adresidir.
- `AI_MODEL`: Sağlayıcının hesabında erişimin olan model adı.
- `BUSINESS_NAME`: Müşteriye görünen işletme adı.

Sunucu çalışınca şu adresler oluşur:

- `https://SUNUCU-ADRESIN/health`
- `https://SUNUCU-ADRESIN/chat`

Chat Data'da özel arka uç seçerken Backend API URL alanına `https://SUNUCU-ADRESIN/chat` yaz. Bearer / Authorization alanına sunucudaki `BACKEND_BEARER_TOKEN` değerinin aynısını gir.

## 3) Chat Data Telegram bağlantısı

1. Telegram'da doğrulanmış `@BotFather` hesabını aç.
2. `/newbot` gönder; botun görünen adını ve `bot` ile biten kullanıcı adını belirle.
3. BotFather'ın verdiği Telegram bot token'ını kopyala.
4. Chat Data'da Agents → ilgili chatbot → Integrations → Telegram bölümüne gir.
5. BotFather token'ını **Telegram entegrasyonu** alanına yapıştırıp bağla.
6. Test için botu açıp `/start` gönder.

BotFather token'ını özel arka uç URL alanına veya bu projedeki `.env` dosyasına yazma.

## 4) Telegram menüsü, hızlı butonlar ve canlı temsilci

Menü iki sütunlu ve aşağıdaki sırada tasarlandı. Bu yerleşim, kullanıcının istediği gibi Sorgu Botu'nu Sorgu Paneli'nin; Gruba Katıl'ı Ödeme ve Fatura'nın altına yerleştirir:

| Sol sütun | Sağ sütun |
|---|---|
| Sorgu Paneli | Yönetici İletişim |
| Sorgu Botu | Ödeme ve Fatura |
| İşlem Takibi | Gruba Katıl |
| İade / İptal | Teknik Destek |
| Şikâyet / Öneri | Canlı Temsilci |

`telegram_menu.json` yerleşim şablonudur. `quick_replies.json` içindeki aynı başlıkları Chat Data Telegram entegrasyonunda Suggested Questions / Action Buttons alanına ekle. Chat Data panelindeki menü düzenleyici iki sütunlu özel sıralamayı sunmuyorsa butonları yukarıdaki satır sırasına göre yerleştir.

**Bağlantı gerektiren butonlar:** Şu anda gerçek Yönetici İletişim, Sorgu Paneli, Sorgu Botu ve Gruba Katıl URL'leri verilmediği için butonlar kullanıcı mesajı gönderir. Doğrudan bağlantı açmaları için `telegram_menu.json` içindeki ilgili `url` alanlarına gerçek ve doğrulanmış bağlantıları ekle. Uydurma bağlantı kullanma. Chat Data'nın kullandığı buton türüne göre bunlar URL button olarak ayrıca tanımlanmalıdır.

Canlı temsilci devri için Chat Data Live Chats / Live Chat özelliğini ayrıca etkinleştir ve Telegram konuşmalarını panelden takip et. Sadece buton metni eklemek gerçek temsilci aktarımını etkinleştirmez.

## 5) Yerel test

Python 3.11 veya üstü gerekir.

```bash
python -m venv .venv
```

Windows:
```bash
.venv\\Scripts\\activate
```

Linux / macOS / Termux:
```bash
source .venv/bin/activate
```

Bağımlılıkları yükle:
```bash
pip install -r requirements.txt
```

`.env.example` dosyasını `.env` adıyla kopyala ve değerleri doldur. Ardından:

```bash
uvicorn app:app --host 0.0.0.0 --port 8000
```

Bu yerel adresi Chat Data'ya doğrudan veremezsin. Chat Data'nın ulaşabilmesi için API'nin internete açık, HTTPS kullanan bir sunucuda çalışması gerekir.

## 6) İstek ve yanıt biçimi

`POST /chat` isteği Chat Data'nın gönderdiği `messages`, `temperature` ve `stream` alanlarını kabul eder. Yanıt `text/plain` biçimindedir. Örnek test:

```bash
curl -X POST "https://SUNUCU-ADRESIN/chat" \\
  -H "Authorization: Bearer BACKEND_BEARER_TOKEN_DEGERI" \\
  -H "Content-Type: application/json" \\
  -d '{"stream": false, "temperature": 0.2, "messages": [{"role": "user", "content": "Merhaba, nasıl destek alabilirim?"}]}'
```

## Güvenlik notları

- `.env` dosyasını kimseyle paylaşma ve GitHub'a yükleme.
- Telegram BotFather token'ı tam bot kontrolü sağlar. Sızarsa BotFather üzerinden yenile.
- Kullanıcıdan parola, tek kullanımlık kod, PIN, kart numarası veya CVV isteme.
- Gerçek müşteri verileriyle yayına almadan önce bilgi dosyasını, gizlilik metnini, saklama sürecini ve canlı destek sorumlularını belirle.
- Bu proje işlem/sipariş sistemine kendiliğinden bağlanmaz. Takip, ödeme, iade gibi gerçek işlemler için ilgili güvenli servis API'leri ayrıca entegre edilmelidir.
