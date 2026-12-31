# Görev 1: Rota ve Kurallar

## Rotalar (Giriş → Laboratuvar (L))
| Durum | Rota | Adım |
|---|---|---|
| Tüm bağlantılar açık | G → A → L | 2 |
| A – L kapalı | G → D → K → L | 3 |

## BFS izlemesi (kapalı bağlantı ile)
1. G işlenir: D ve A kuyruğa girer.
2. D işlenir: K ve O eklenir.
3. A işlenir: A–L kapalıdır, yeni nokta yok.
4. K işlenir: L bulunur.

## BFS ve DFS
BFS noktaları girişe uzaklık sırasıyla tarar. Tüm bağlantıların maliyeti 1 olduğundan en az adımlı yolu garanti eder.

DFS bir dalı sonuna kadar izler ve ilk bulduğu yol en kısa olmayabilir. Komşular D önce seçilirse DFS G → D → K → L (3 adım) bulur; en kısa yol 2 adımdır.

**Sonuç:** Bu problem için BFS daha uygundur.

## Karar kuralları
**Kural 1:** EĞER (IF) bir bağlantı kapalıysa, O HÂLDE (THEN) o bağlantıyı haritadan çıkar, rotayı BFS ile yeniden hesapla ve kullanıcıyı bilgilendir.

Senaryoda: A – L kapalı olduğu için G → A → L yerine G → D → K → L önerilir.

**Kural 2:** EĞER kullanıcı hedef belirtmediyse, O HÂLDE rota üretme; "Nereye gitmek istiyorsunuz?" diye sor ve seçenekleri sun (Danışma, Asansör, Kütüphane, Laboratuvar, Öğrenci İşleri).

Senaryoda: "Bir yere gitmem gerekiyor" diyen kullanıcıya Laboratuvar (L) varsayılmaz, önce hedefi sorulur.
