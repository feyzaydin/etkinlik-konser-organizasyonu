# Modüller Arası Arayüzler (Sözleşme)

Bu dosya, modüllerin **birbirini çağırdığı** metodların imzalarını tanımlar.
Burada yazan metodlar herkes için bağlayıcıdır: adı, parametreleri ve dönüş tipi
değiştirilmeden kullanılır. Sınıfların geri kalanı (alanlar, yardımcı metodlar,
ekran kodu) tamamen sınıfın sahibine aittir.

| Kişi | Modül | Paket |
|---|---|---|
| 1. Kişi — ____________ | Etkinlik Kataloğu ve Kontrol Paneli | `com.biletapp.model` (etkinlik/mekan) |
| 2. Kişi — ____________ | Kullanıcı ve Bilet Sistemi | `com.biletapp.model` (kullanıcı/bilet) |
| 3. Kişi — ____________ | Ödeme, Raporlar ve Entegrasyon | `odeme`, `satis`, `rapor`, `veri`, `guvenlik`, `exception`, `ui` |

---

## 1. Ortak kurallar

- **Para:** her zaman `java.math.BigDecimal` (asla `double` / `float`).
- **Id'ler:** `String` (oluştururken `UUID.randomUUID().toString()`).
- **Tarih/saat:** `java.time.LocalDateTime`.
- **Listeler:** dışarıya `List<...>` döndürülür; mümkünse `List.copyOf(...)` ile
  değiştirilemez kopya verilir (encapsulation).
- **İsimlendirme:** sınıf ve metod adları Türkçe, karaktersiz (`ş`, `ğ`, `ı` yok):
  `Koltuk`, `fiyatHesapla()`, `isDolu()`.
- **Kaydetme:** tüm model sınıfları dosyaya kaydedilebilir olmalı. Alanlar sade
  tiplerden oluşsun (String, int, boolean, BigDecimal, LocalDateTime, List, enum);
  `Thread`, `JFrame` gibi ekran nesneleri model sınıflarında alan olarak tutulmaz.
- **Hassas veri:** model sınıflarında kart numarası, CVV veya düz metin şifre
  alanı bulunmaz (bkz. Bölüm 5).

---

## 2. 1. Kişi'nin sağladıkları — Etkinlik, Mekan, Koltuk

```java
package com.biletapp.model;

public abstract class Etkinlik {
    public String getId();
    public String getAd();
    public LocalDateTime getTarih();
    public Salon getSalon();
    public BigDecimal getTemelFiyat();
    public abstract String getTur();          // "Konser", "Tiyatro", "Festival", "StandUp"
}

public class Salon {
    public String getId();
    public String getAd();
    public Mekan getMekan();
    public List<Koltuk> getKoltuklar();
}

public class Mekan {
    public String getId();
    public String getAd();
    public String getSehir();
}

public class Koltuk {
    public String getId();
    public int getSira();
    public int getNo();
    public boolean isVip();
    public boolean isDolu();
    public void setDolu(boolean dolu);        // yalnızca SatisYoneticisi çağırır
}

public class EtkinlikKatalogu {               // Singleton
    public static EtkinlikKatalogu getInstance();
    public List<Etkinlik> getEtkinlikler();
    public void etkinlikEkle(Etkinlik e);
    public void etkinlikSil(String etkinlikId);
}
```

> `Tema` ve `KoltukPaneli` arayüz bileşenleri olduğu için burada yok;
> 1. Kişi kullanım şeklini ayrıca paylaşır.

---

## 3. 2. Kişi'nin sağladıkları — Kullanıcı, Bilet, Sepet

```java
package com.biletapp.model;

public enum Rol { MUSTERI, ORGANIZATOR, ADMIN }

public enum RezervasyonDurumu { AKTIF, IADE_EDILDI }

public enum BiletKategorisi { STANDART, VIP, OGRENCI }

public abstract class Kullanici {
    public String getId();
    public String getKullaniciAdi();
    public abstract Rol getRol();
}

public class Musteri extends Kullanici {
    public List<Bilet> getBiletler();
    public void biletEkle(Bilet b);           // yalnızca SatisYoneticisi çağırır
}

public abstract class Bilet {
    // Alt sınıflar: StandartBilet, VIPBilet, OgrenciBilet
    // Kurucu: new VIPBilet(Etkinlik e, Koltuk k)
    public String getId();
    public Etkinlik getEtkinlik();
    public Koltuk getKoltuk();
    public abstract BigDecimal fiyatHesapla();
    public abstract BiletKategorisi getKategori();
    public RezervasyonDurumu getDurum();
    public void setDurum(RezervasyonDurumu d); // yalnızca SatisYoneticisi çağırır
}

public class Sepet {
    public List<Bilet> getBiletler();
    public void biletEkle(Bilet b);
    public void biletCikar(Bilet b);
    public BigDecimal toplamTutar();          // fiyatHesapla() toplamı, indirimsiz
    public void temizle();
}
```

---

## 4. 3. Kişi'nin sağladıkları — Ödeme, Satış, Rapor, Kayıt

```java
package com.biletapp.odeme;

public interface Odeme {
    void ode(BigDecimal tutar) throws OdemeBasarisizException;
    String getYontemAdi();                    // "Kredi Kartı", "Havale", "Dijital Cüzdan"
}
// Uygulamalar: KrediKartiOdeme, HavaleOdeme, DijitalCuzdanOdeme
```

```java
package com.biletapp.satis;

public class SatisYoneticisi {               // Singleton
    public static SatisYoneticisi getInstance();

    public Fatura satinAl(Musteri m, Sepet s, Odeme o)
            throws KoltukDoluException, OdemeBasarisizException;

    public Fatura satinAl(Musteri m, Sepet s, Odeme o, String kuponKodu)
            throws KoltukDoluException, GecersizKuponException, OdemeBasarisizException;

    public void iadeEt(Musteri m, Bilet b) throws BiletSistemiException;
}
```

```java
package com.biletapp.rapor;

public class RaporServisi {
    public BigDecimal toplamGelir();
    public BigDecimal gelir(Etkinlik e);
    public int satilanBiletSayisi(Etkinlik e);
    public double dolulukOrani(Etkinlik e);   // 0.0 – 1.0
}
```

```java
package com.biletapp.veri;

public class VeriDeposu {                    // Singleton
    public static VeriDeposu getInstance();
    public void kaydet();                     // tüm veriyi dosyaya yazar
    public void yukle();                      // uygulama açılışında çağrılır
}
```

```java
package com.biletapp.ui;

public class EkranYoneticisi {               // ekranlar arası geçiş
    public static void goster(String ekranAdi);
    public static Kullanici getOturumdakiKullanici();
}
```

### Exception'lar (`com.biletapp.exception`)

```java
public class BiletSistemiException extends Exception        // temel sınıf
public class KoltukDoluException     extends BiletSistemiException
public class GecersizKuponException  extends BiletSistemiException
public class OdemeBasarisizException extends BiletSistemiException
```

Ekranlarda bu exception'lar yakalanır ve kullanıcıya yalnızca `getMessage()`
gösterilir; stack trace ekrana basılmaz.

---

## 5. Güvenlik kuralları (herkes için)

- **Koltuk ve bilet durumu** (`setDolu`, `setDurum`, `biletEkle`) yalnızca
  `SatisYoneticisi` üzerinden değiştirilir. Ekranlar bu metodları doğrudan çağırmaz;
  böylece ödeme yapılmadan koltuk dolu gösterilemez, bilet iki kez iade edilemez.
- **Yetki kontrolü servis katmanında yapılır**, sadece butonu gizlemek yetmez.
  Raporlar yalnızca `ADMIN` ve `ORGANIZATOR` içindir.
- **Kart bilgisi** modelde ve dosyada tutulmaz; faturada yalnızca maskeli hali
  (`**** **** **** 1234`) yer alır. Kart numarası arayüzde `char[]` olarak alınır.
- **Şifreler** düz metin saklanmaz; 3. Kişi `com.biletapp.guvenlik.SifreHasher`
  sınıfını sağlar:
  ```java
  public static String hashle(char[] sifre);
  public static boolean dogrula(char[] sifre, String kayitliHash);
  ```
  `Kullanici` sınıfı şifre yerine bu hash'i tutar.

---

## 6. Akış: bir satın alma nasıl işler

```
[2. Kişi] Koltuk seçimi → new VIPBilet(etkinlik, koltuk) → sepet.biletEkle(bilet)
[2. Kişi] "Ödemeye geç" → EkranYoneticisi.goster("odeme")
[3. Kişi] SatisYoneticisi.satinAl(musteri, sepet, odeme, kupon)
             1) Yetki kontrolü
             2) Sepetteki tüm koltuklar boş mu?   → değilse KoltukDoluException
             3) Kupon geçerli mi?                   → değilse GecersizKuponException
             4) odeme.ode(tutar)                    → başarısızsa OdemeBasarisizException
             5) koltuk.setDolu(true), musteri.biletEkle(bilet)
             6) Fatura oluştur, logla, VeriDeposu.kaydet()
[3. Kişi] Fatura ekranı → Raporlar sekmesinde satış görünür
```

---

## 7. Değişiklik süreci

1. Bu dosyadaki bir imzayı değiştirmek isteyen, önce gruba yazar.
2. Değişiklik PR ile yapılır; diğer iki kişiden en az biri onaylar.
3. İmza değişirse onu kullanan herkes haberdar edilir.

## 8. Onay

- [ ] 1. Kişi onayladı
- [ ] 2. Kişi onayladı
- [ ] 3. Kişi onayladı
