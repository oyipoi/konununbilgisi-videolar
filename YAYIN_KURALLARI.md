# Konunun Bilgisi – Yayın Kuralları (YouTube agent skill'lerine bağlı)

Her video yayından önce `youtube-agent-skill-tr` skill'lerinden geçer:

1. **Kanca (yt-script / yt-shorts):** En az 5 açılış cümlesi yazılır, `hookscore.py` ile puanlanır, en iyi ikisi gösterilir. Araç İngilizce regex kullandığı için puanlama cümlelerin İngilizce karşılıkları üzerinden yapılır.
2. **İlk 15 saniye:** Başlığın sözünü doğrula, kapatılamayacak bir soru aç, cevabın geleceğini göster. Kanal tanıtımı / abone çağrısı açılışta yok.
3. **Gövde:** Her bölümde tek fikir, her cümlede ekranda yeni bir şey.
4. **Kapanış:** Tek ana çağrı (yorumlara yaz) + kanalın standart "Konunun Bilgisi için takipte kalın" satırı.
5. **Başlık (yt-package `title.py`):** Asıl bilgi ilk 40-60 karakterde, bir sayı/isim içerir, kapak yazısıyla kelime tekrarı yok. Sona "| Konunun Bilgisi #shorts" eklenir.
6. **Kapak:** En fazla 3 kelime, başlığı tekrar etmez, tek odak (bir yüz/nesne). Kapak videonun ilk 0.2 sn'sine konur (Instagram thumbnailOffset 100).
7. **Yayın sonrası (yt-retention / yt-audit):** 1-2 gün sonra YouTube Studio izleyici tutma CSV'si alınıp düşüş noktaları bir sonraki videoda düzeltilir.
