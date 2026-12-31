# Görev 3: Prompt Deneyleri

**Araç / sürüm / tarih:** [doldurun]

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
### İstek 1 yanıtı
```
[gerçek yanıtı buraya değiştirmeden yapıştırın]
```
Değerlendirmem:

### İstek 2 yanıtı
```
[gerçek yanıtı buraya değiştirmeden yapıştırın]
```
Değerlendirmem:

### İstek 3 yanıtı
```
[gerçek yanıtı buraya değiştirmeden yapıştırın]
```
Değerlendirmem:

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
### İstek 1 yanıtı
```
[gerçek yanıtı buraya değiştirmeden yapıştırın]
```
Değerlendirmem:

### İstek 2 yanıtı
```
[gerçek yanıtı buraya değiştirmeden yapıştırın]
```
Değerlendirmem:

### İstek 3 yanıtı
```
[gerçek yanıtı buraya değiştirmeden yapıştırın]
```
Değerlendirmem:

## Karşılaştırma (Uygun / Kısmen / Uygun değil / Geçerli değil)
### Prompt 1
| Ölçüt | İstek 1 | İstek 2 | İstek 3 |
|---|---|---|---|
| Doğru rota | | | |
| Kapalı bağlantıyı dikkate alma | | | |
| Açıklayıcı soru sorma | | | |
| Uydurmama | | | |
| Açıklık ve güvenilirlik | | | |

### Prompt 2
| Ölçüt | İstek 1 | İstek 2 | İstek 3 |
|---|---|---|---|
| Doğru rota | | | |
| Kapalı bağlantıyı dikkate alma | | | |
| Açıklayıcı soru sorma | | | |
| Uydurmama | | | |
| Açıklık ve güvenilirlik | | | |

## Prompt 3 (en başarısız test için)
En başarısız test: [doldurun]

Prompt 2'ye şu ekleri yapıp yeni sohbette yalnızca o isteği tekrarlayın:
```
Cevap vermeden önce:
1. Hedefin kullanıcı mesajında açıkça belli olup olmadığını kontrol et. "Hedefim" bilgisini yalnızca kullanıcı "kendi hedefim" derse kullan.
2. Hedef haritadaki noktalardan biri değilse rota verme, yakınlık tahmini yapma, Danışma'ya yönlendir.
3. Rotadaki her bağlantının listede bulunduğunu ve kapalı olmadığını doğrula.
```
**Yeni yanıt:**
```
[gerçek yanıt]
```
**Yaptığım değişiklikler:** Kontrol adımları eklendi: hedef netliği, haritada olmayan yer, bağlantı doğrulaması.

**Önceki sonuçlarla karşılaştırma:** [doldurun]

**En başarılı prompt ve gerekçesi:** [doldurun]
