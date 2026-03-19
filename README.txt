# Metin Kasası (Basit)

## Ne işe yarar?
- Paragraf/metin yapıştır → başlık ver → kaydet
- Kategorilere ayır (A/B gibi) ve solda gruplu gör
- Soldaki listede **sürükle-bırak** ile kategori/metin sırasını değiştir
- Kayıtları listeden aç → düzenle → tekrar kaydet
- **Tek tıkla kopyala** (buton)
- İstersen **Dışa aktar / İçe aktar** ile yedek

## Çalıştırma
### En kolay (çoğu durumda)
1) `index.html` dosyasını çift tıkla, tarayıcıda aç.

### Kopyala butonu çalışmazsa (bazı tarayıcılar file:// kısıtlar)
Yerel sunucuyla aç:

PowerShell:
```powershell
cd "d:\Etsy Prompt"
python -m http.server 5173
```

Sonra tarayıcıdan:
- `http://localhost:5173/index.html`

## Kısayollar
- Kaydet: `Ctrl + S`
- Hızlı kopya: `Ctrl + Shift + C`

## Notlar
- Kayıtlar tarayıcıda `localStorage`’da saklanır (aynı tarayıcı profilinde kalır).
- Bilgisayar değiştirince taşımak için **Dışa aktar** kullan.

