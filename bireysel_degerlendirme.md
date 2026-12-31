# Görev 4: Bireysel Değerlendirme

**1. Tabela tanıma için makine öğrenmesi türü:** Denetimli öğrenme. Etiketli tabela fotoğraflarıyla bir sınıflandırma modeli eğitilir.

**2. CNN ve aktarımlı öğrenme:** CNN görüntüdeki kenar, şekil ve sembol gibi özellikleri öğrenir. Aktarımlı öğrenmede büyük bir veri kümesinde önceden eğitilmiş bir CNN (ör. ResNet, MobileNet) alınır, son katmanı kampüs sınıflarına göre değiştirilir ve az sayıda tabela fotoğrafıyla ince ayar yapılır.

**3. ELIZA ile büyük dil modelleri:** ELIZA (1966) elle yazılmış kalıp eşleştirme ve dönüştürme kurallarıyla çalışır, veriden öğrenmez. Büyük dil modelleri çok büyük metin verisinden istatistiksel örüntüler öğrenir ve bağlama göre yeni metin üretir; yine de yanılabilir.

**4. Kural tabanlı sistem ne zaman?** Kapalı yol, eksik hedef, haritada olmayan yer ve acil durum gibi sonucun öngörülebilir ve denetlenebilir olması gereken durumlarda.

**5. Yanlış yönlendirme nasıl önlenir?** Rota dil modeline bırakılmayıp BFS ile hesaplanır, harita güncel tutulur, bilinmeyen yer için "bilmiyorum" denir, düşük güvenli tahminler insana gönderilir ve düzenli test yapılır.

**6. Kişisel veriler:** Yalnızca gerekli veri toplanır, açık rıza ve aydınlatma sağlanır (KVKK), görüntülerdeki yüzler bulanıklaştırılır veya görüntü saklanmaz, veriler şifrelenir, erişim sınırlanır ve süresi dolunca silinir.

**7. Deneylerde karşılaştığım en önemli hata:** Basit promptta hedef belli değilken (İstek 2) yapay zekâ, soru sormadan önce Danışma rotasını önerdi. Verilen model sonuçlarında dikkat çeken hata: Örnek 2'de L'nin %84 güvenle K sanılması.

**8. İnsan kontrolü:** Güven %80'in altındaysa, tabela okunamıyorsa, harita ile tabela çelişiyorsa, hedefe açık yol yoksa, kullanıcı hata bildirirse veya acil durum varsa. Yüksek güvenli hatalar için otomatik kabul edilenlerden de örneklem denetlenmelidir.
