# Hafta 11 — Next.js ile Back-end Geliştirme (Görev API'si)

Bu proje, Next.js App Router üzerinde katmanlı back-end mimarisini uygular:

- `proxy.ts`: `/api/*` yazma isteklerinde (`POST`, `PATCH`, `DELETE`) `x-api-anahtari` başlığını doğrular.
- `lib/semalar.ts`: Zod 4 doğrulama şemaları (`GorevOlusturSemasi`, `GorevGuncelleSemasi`, `ListeSorgusu`, `GorevTamamlaSemasi`).
- `lib/api.ts`: Tutarlı hata yanıtı yardımcıları (`hata`, `dogrulamaHatasi`, `govdeOku`, `idOku`).
- `lib/gorevler.ts`: `server-only` ile korunan bellek içi (`globalThis`) veri katmanı.
- `app/api/gorevler/route.ts`: `GET` (filtreli liste) ve `POST` (oluşturma, `201` + `Location`).
- `app/api/gorevler/[id]/route.ts`: `GET`, `PATCH`, `DELETE` uçları.
- `app/api/gorevler/[id]/tamamla/route.ts`: `POST /api/gorevler/[id]/tamamla` görev tamamlama ucu (`400`, `404`, `409`, `200 { oyuncu, kazanilanXp }`).
- `app/gorevler/page.tsx`, `app/gorevler/actions.ts`, `app/gorevler/yeni/page.tsx`, `app/gorevler/yeni/GorevFormu.tsx`: `useActionState` ile doğrulama hatalarını ve girilen değerleri koruyan görev formu.

## Kurulum ve Çalıştırma

1. Proje köküne `.env.local` dosyası oluşturun (örnek için `.env.example`):

   ```env
   API_ANAHTARI=gizli-anahtar-123
   ```

2. Bağımlılıkları yükleyip geliştirme sunucusunu başlatın:

   ```bash
   npm install
   npm run dev
   ```

## `curl` Test Çıktıları

### CRUD ve Proxy Kontrolleri

![CRUD ve Proxy curl Çıktıları](./screenshots/curl-crud-ciktilari.png)

### Görev Tamamlama (`POST /api/gorevler/[id]/tamamla`)

![Görev Tamamlama curl Çıktıları](./screenshots/curl-tamamla-ciktilari.png)
