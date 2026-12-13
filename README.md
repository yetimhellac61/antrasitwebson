# Antrasit Ağız ve Diş Sağlığı Polikliniği — Web Projesi

Next.js (App Router) + TypeScript + Tailwind CSS v4 ile geliştirilmiş, **hem localhost hem de GitHub Pages (Static Export)** ortamlarında çalışacak şekilde mimarilendirilmiş kurumsal web uygulaması.

## Yerel Ortamda (Localhost) Çalıştırma

1. Bağımlılıkları yükleyin:
   ```bash
   npm install
   ```
2. Geliştirme modunda çalıştırın (`http://localhost:5173`):
   ```bash
   npm run dev
   ```
3. Statik üretim çıktısı (`out/`) alıp yerelde önizleyin (`http://localhost:5173`):
   ```bash
   npm run build
   npm run preview
   ```

## GitHub & GitHub Pages Üzerinde Yayınlama

Proje, `.github/workflows/deploy.yml` iş akışı ve `next.config.ts` içindeki `output: 'export'` + `trailingSlash: true` yapılandırması sayesinde **GitHub Pages** üzerinde doğrudan statik olarak yayınlanır.

1. Bu klasörü GitHub'da yeni bir depoya (`main` dalına) yükleyin.
2. GitHub deponuzda **Settings → Pages → Build and deployment → Source** bölümünden **GitHub Actions** seçeneğini seçin.
3. `main` dalına her gönderimde (push) GitHub Actions otomatik olarak `out/` statik paketini üretip yayınlayacaktır (`NEXT_PUBLIC_BASE_PATH` depo adınıza göre otomatik ayarlanır).

## Kurumsal İçerik ve Görsel Güncelleme

- Adres, iletişim, logo ve renk tokenları: `src/data/clinicConfig.ts`
- Görseller: `public/images/` klasörüne ekleyip `MediaSlot` veya `clinicConfig.ts` üzerinden bağlayabilirsiniz.
