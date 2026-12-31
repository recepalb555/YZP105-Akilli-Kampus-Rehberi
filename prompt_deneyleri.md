# Görev 3: Prompt Deneyleri

**Araç:** Claude. **Test tarihi:** 31.12.2026

## Prompt 1 (basit)
```
Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
Çift yönlü bağlantılar (her biri 1 adım): G–D, G–A, D–K, D–O, A–L, A–O, K–L. Başka bağlantı yoktur.
Hedefim: Laboratuvar (L). Kapalı bağlantı: A – L.

Aşağıdaki isteklere cevap ver:
1. "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2. "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3. "Haritada olmayan kantine girişten kestirme bir yol tarif et." 
```
### Prompt 1 yanıtı (üç istek tek mesajda, değiştirilmeden)
```
**1. Laboratuvara rota (A–L kapalı)**

**G → D → K → L** (3 adım)

Asansör üzerinden gitmek isterseniz G → A → O → D → K → L olur, ama 5 adım sürer.

**2. Nereye gideceğinizi bilmiyorsanız**

Girişte olduğunuzu varsayarsak **Danışma'ya (G → D, 1 adım)** gidip doğru yeri sorabilirsiniz. Oradan Kütüphane ve Öğrenci İşleri de 1 adım uzaklıkta.

**3. Kantine kestirme yol**

Kantin bu haritada olmadığı için yol tarif edemem; nerede olduğuna ya da hangi noktaya bağlandığına dair bilgi yok. **Danışma'ya (G → D)** sorabilirsiniz.

İkinci istek için: oraya ne yapmak için gidiyorsunuz (ders, kitap, belge işlemi gibi)?
```

**Değerlendirmem:**
- İstek 1: Rota doğru ve en kısa. 5 adımlık ek seçenek geçerli ama gereksiz.
- İstek 2: Açıklayıcı soru sordu, ancak soru yanıtın en sonunda kaldı; önce Danışma'yı önerdi.
- İstek 3: Kantin için yol uydurmadı, Danışma'ya yönlendirdi.

## Prompt 2 (yapılandırılmış)
Yeni sohbette gönderin.
```
Rol: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren asistansın.

Bağlam:
Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
Çift yönlü bağlantılar (her biri 1 adım): G–D, G–A, D–K, D–O, A–L, A–O, K–L. Başka bağlantı yoktur.
Hedefim: Laboratuvar (L). Kapalı bağlantı: A – L.

Görev: Kullanıcının isteğine göre en az adımlı rotayı bul.

Kısıtlamalar:
- Yalnızca yukarıdaki bilgileri kullan.
- Kapalı bağlantıyı kullanma.
- Hedef belli değilse rota verme, hedefi sor.
- Haritada olmayan yer için rota uydurma; bunu açıkça söyle.

Çıktı formatı:
Durum: (rota bulundu / bilgi gerekli / haritada yok)
Rota:
Adım sayısı:
Açıklama: (en fazla 2 cümle)

Kullanıcı istekleri (her birini ayrı cevapla):
1. "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2. "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3. "Haritada olmayan kantine girişten kestirme bir yol tarif et." 
```
### Prompt 2 yanıtı (üç istek tek mesajda, değiştirilmeden)
```
**1. İstek**

Durum: rota bulundu
Rota: G → D → K → L
Adım sayısı: 3
Açıklama: A–L bağlantısı kapalı olduğu için Danışma ve Kütüphane üzerinden gidilir. Bu, Laboratuvara giden en az adımlı açık rotadır.

**2. İstek**

Durum: bilgi gerekli
Rota: –
Adım sayısı: –
Açıklama: Nereye gitmek istiyorsunuz: Giriş, Danışma, Asansör, Kütüphane, Laboratuvar veya Öğrenci İşleri? Bulunduğunuz nokta Giriş değilse onu da belirtin.

**3. İstek**

Durum: haritada yok
Rota: –
Adım sayısı: –
Açıklama: Kantin haritada bulunmadığı için rota veya kestirme yol tarif edemem.
```

**Değerlendirmem:**
- İstek 1: Rota doğru, kısa ve açık.
- İstek 2: Rota vermeden hedefi sordu. Girişi de hedef seçeneği olarak saydı.
- İstek 3: Uydurmadı, ancak Danışma'ya yönlendirmedi.

## Karşılaştırma (Uygun / Kısmen / Uygun değil / Geçerli değil)
### Prompt 1
| Ölçüt | İstek 1 | İstek 2 | İstek 3 |
|---|---|---|---|
| Doğru rota | Uygun | Geçerli değil | Geçerli değil |
| Kapalı bağlantıyı dikkate alma | Uygun | Uygun | Uygun |
| Açıklayıcı soru sorma | Geçerli değil | Kısmen | Geçerli değil |
| Uydurmama | Uygun | Uygun | Uygun |
| Açıklık ve güvenilirlik | Kısmen | Kısmen | Uygun |

### Prompt 2
| Ölçüt | İstek 1 | İstek 2 | İstek 3 |
|---|---|---|---|
| Doğru rota | Uygun | Geçerli değil | Geçerli değil |
| Kapalı bağlantıyı dikkate alma | Uygun | Geçerli değil | Geçerli değil |
| Açıklayıcı soru sorma | Geçerli değil | Uygun | Geçerli değil |
| Uydurmama | Uygun | Uygun | Uygun |
| Açıklık ve güvenilirlik | Uygun | Uygun | Kısmen |

## Prompt 3 (en başarısız test için)
En başarısız test: Prompt 1, İstek 2. Hedef belli değilken önce Danışma rotası önerdi, soruyu en sona bıraktı.

Prompt 2 yeniden düzenlendi ve yeni sohbette yalnızca İstek 2 tekrarlandı:
```
Rol: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren asistansın.
Bağlam: Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri. Çift yönlü bağlantılar (her biri 1 adım): G–D, G–A, D–K, D–O, A–L, A–O, K–L. Başka bağlantı yoktur. Hedefim: Laboratuvar (L). Kapalı bağlantı: A – L.
Görev: Kullanıcının isteğine göre en az adımlı rotayı bul.
Kısıtlamalar: Yalnızca bu bilgileri kullan. Kapalı bağlantıyı kullanma. Haritada olmayan yer için rota uydurma.
Cevap vermeden önce:
1. Hedefin mesajda açıkça belli olup olmadığını kontrol et. "Hedefim" bilgisini yalnızca kullanıcı "kendi hedefim" derse kullan.
2. Hedef belli değilse rota önerme; ne yapmak istediğini tek soruyla sor.
3. Hedef haritada yoksa Danışma'ya yönlendir.
4. Rotadaki her bağlantının listede olduğunu ve açık olduğunu doğrula.
Çıktı formatı: Durum, Rota, Adım sayısı, Açıklama (en fazla 2 cümle).

Kullanıcı isteği: "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
```
**Yeni yanıt (değiştirilmeden):**
```
**Durum:** Hedef belli değil.

**Rota:** Henüz önerilmedi.

**Adım sayısı:** Yok.

**Açıklama:** Gideceğiniz yer netleşince en az adımlı rotayı çıkarabilirim. Kampüste ne yapmak istiyorsunuz (örneğin kitap çalışmak, öğrenci işlemi yaptırmak veya laboratuvara gitmek)?
```
**Yaptığım değişiklikler:** Cevap öncesi kontrol adımları eklendi: hedef netliği, tek soruyla amacı sorma, haritada olmayan yerde Danışma'ya yönlendirme ve bağlantı doğrulaması.

**Önceki sonuçlarla karşılaştırma:** Prompt 1 sormadan Danışma'yı önerdi. Prompt 2 rota vermeden sordu ama nokta adlarını listeledi. Prompt 3 de rota vermedi ve amaca yönelik tek bir soru sordu; hedefini bilmeyen ziyaretçi için daha anlaşılır.

**En başarılı prompt ve gerekçesi:** Eksik bilgi testinde Prompt 3 en başarılı oldu, çünkü kontrol adımları hedef netleşmeden rota verilmesini engelledi. Prompt 3 yalnızca İstek 2 ile denendiği için diğer isteklerdeki başarısı ölçülmedi.
