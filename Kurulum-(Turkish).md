# Kurulum
Bu kütüphaneyi kurmadan önce, ihtiyaç duyulan diğer kütüphaneleri kurmak ve kütüphane yolunu IDE'ye tanıtmak gerekir. Sırasıyla bu adımları anlatalım.

## Gereklilikler, Zorunluluklar
Bu bileşen paketi Delphi'nin XE6 ve sonrasında kullanılabilir. Daha eski sürümleri maalesef destekleyemiyoruz. Bu noktada Delphi'nin güncel Community Edition'ları ihtiyacınızı fazlasıyla karşılayacaktır.

## Bağımlılıklar
Bu kütüphane, aşağıdaki kütüphanelere bağımlıdır, dolayısıyla önce o kütüphanelerin kurulması veya tanıtılması şarttır. 

### Aşağıdaki kütüphanelerin klasör yollarını IDE'ye tanıtmalısınız.

Bu Kütüphaneleri aşağıdaki linklerden indirin ve bilgisayarınızda kütüphanelerinizi biriktirdiğiniz bir klasöre açın. Bu klasörlerin yollarını bir yere not edin. İlerideki aşamada bu bilgiye ihtiyaç duyacağız...

> https://github.com/graphics32/graphics32<br>
> https://github.com/graphics32/GR32PNG

#### Aşağıdaki kütüphaneleri Delphi'ye kurmalısınız.

> https://github.com/graphics32/graphics32

## Bağımlılıkların Hazırlanması

### Graphics32 ve GR32PNG Kutüphanesinin Tanıtılması

Amacımız **Graphics32\Sources**, **GR32PNG** ve **Graphics32_RBC\Sources** klasörülerini Delphi IDE'sine tanıtmak olacak. Bunun için aşağıdaki adımları sırasıyla uygulamalısınız.

1. Delphi'yi açın
2. **Tools** menüsünden **Options**'u açın. **Options** penceresinde soldaki menü ağacından **Delphi Options** altındaki **Library** sayfasına geçin. Aşağıdakine benzer biçimde gözükmeli;

![a1](https://user-images.githubusercontent.com/24311198/66191015-f9625f00-e695-11e9-91f2-b1cf88121a5f.png)

3. **Directories** Grubundaki **Library Path** satırının sağındaki 3 nokta butonuna basın.

![a2](https://user-images.githubusercontent.com/24311198/66191017-f9625f00-e695-11e9-85f7-0c4947a55097.png)

4. **Directories** penceresindeki **Greyed items denote invalid path.** satırının sağındaki **Klasör** butonuna basın.

![a3](https://user-images.githubusercontent.com/24311198/66191018-f9625f00-e695-11e9-9d65-14c0ac86502d.png)

5. **Klasör Seçim** penceresi çıkacaktır. Bu pencerede "daha önceden not ettiğiniz klasörlerdeki" **sources** alt klasörlerini bulun ve **Klasör Seç** butonuna basın. Pencere kapanıp bir önceki pencereye geçiş yapılacak. 

![a4](https://user-images.githubusercontent.com/24311198/66191005-f8313200-e695-11e9-9aae-0e8dd256bb02.png)

6. **Directories** Penceresindeki **ADD** butonu aktif hale gelecektir. (Eğer seçtiğiniz klasör listede yok ise!)

![a5](https://user-images.githubusercontent.com/24311198/66191006-f8313200-e695-11e9-9c76-63c4f05a991d.png)

7. Hem **Graphics32\Sources**, hem **GR32PNG**, hem de **Graphics32_RBC\Sources** klasörlerini listeye eklemek için 4. ve 5. adımları tekrarlayın.

![a6](https://user-images.githubusercontent.com/24311198/66191008-f8313200-e695-11e9-8392-556b7e4693b3.png)

8. **OK** butonuna basarak **Directories** penceresini kapatın.
9. **OK** butonuna basarak **Options** penceresini kapatın.

### Graphics32 Kütüphanesinin Kurulması

Bunun için aşağıdaki linkteki talimatları uygulayın;

> https://graphics32.github.io/Docs/Installation.htm

Veya özet olarak aşağıdaki adımları izleyin; (Delphi 10.2 için olan sürümü örnek olarak kullandım)

1. GR32_D.dproj dosyasını açın
2. Project Manager penceresinde GR32 grup projesine sağ tıklayıp **Build All** komutunu verin.

![b1](https://user-images.githubusercontent.com/24311198/66191009-f8c9c880-e695-11e9-9552-6d596f120a96.png)

3. Project Manager penceresinde GR32 grup projesine sağ tıklayıp **Compile All** komutunu verin.

![b2](https://user-images.githubusercontent.com/24311198/66191011-f8c9c880-e695-11e9-9391-11c88bdbbfda.png)

4. Project Manager penceresinde GR32_DRX2.bpl paketine sağ tıklayıp **Install** butonuna basın.

![b3](https://user-images.githubusercontent.com/24311198/66191013-f8c9c880-e695-11e9-96eb-1ba54bdd3baa.png)

5. File menüsünden **Close All** komutunu verin.

![b4](https://user-images.githubusercontent.com/24311198/66191014-f8c9c880-e695-11e9-8165-629bfe2f666c.png)

Graphics32 Kütüphanesi herhangi bir hata (Error) mesajı vermediyse kurulmuştur. Bu noktada Delphi'yi kapatıp yeniden açalım.

***

### GR32PNG Kütüphanesinin Kurulması

Bu kütüphanenin kurulması için herhangi bir paket tanımlanmamıştır. Dolayısıyla kaynak kodların olduğu klasörü Delphi'ye tanıtmak yeterlidir. ( **[Graphics32 ve GR32PNG Kutüphanesinin Tanıtılması](https://github.com/uparlayan/Graphics32_RBC/wiki/Kurulum-(Turkish)#graphics32-ve-gr32png-kut%C3%BCphanesinin-tan%C4%B1t%C4%B1lmas%C4%B1)** Başlıklı konuda tarif edilen talimatları izlemeniz yeterli. )

## Graphics32_RBC Kütüphanesinin Kurulması

Graphics32 kurulumunu ve GR32PNG kütüphanesinin yolunu Delphi'ye tanıttıktan sonra aşağıdaki adımları sırasıyla izleyin. 
(Bu örnekte Delphi'nin 10.2 nolu Tokyo sürümünü örnek olarak kullandım. )

1. Graphics32_RBC\Packages\XE102 klasöründeki **Graphics32_RBC_XE10_2.dproj** paketini Delphi'de açın.

![c1](https://user-images.githubusercontent.com/24311198/66193807-0eda8780-e69c-11e9-99d8-812edd179ca4.png)

2. Paket adına sağ tıklayın ve **Build All** komutunu verin.

![c2](https://user-images.githubusercontent.com/24311198/66193809-0eda8780-e69c-11e9-8630-56d62668fdd0.png)

3. Paket adına sağ tıklayın ve **Compile All** komutunu verin.

![c3](https://user-images.githubusercontent.com/24311198/66193812-0f731e00-e69c-11e9-8b37-dbefeeae930c.png)

4. Paket adına sağ tıklayın ve **Install** komutunu verin.

![c4](https://user-images.githubusercontent.com/24311198/66193814-0f731e00-e69c-11e9-9af1-b22db4f72674.png)

5. Paketin kurulumunda herhangi bir hata ( Error ) almadıysanız aşağıdaki bilgi penceresi gözükmelidir.

![c5](https://user-images.githubusercontent.com/24311198/66193816-0f731e00-e69c-11e9-893d-8c89d54d0296.png)

Bu noktada BPL dosyasının IDE'ye yeniden yüklenmesini sağlamak için Delphi'yi kapatıp, yeniden açalım.

### Son Kontroller

Tüm talimatlara sırasıyla uyduysanız ve Delphi kurulumunuzda herhangi bir eksiklik yok ise Component Palette kısmında aşağıdaki gibi bir sekme görmelisiniz.

![d1](https://user-images.githubusercontent.com/24311198/66194424-16e6f700-e69d-11e9-8d68-6f861ab0f516.png)

Tool Palette kullanırsanız orada da aşağıdaki gibi bir grup eklenmiş olmalıdır.

![d2](https://user-images.githubusercontent.com/24311198/66194422-16e6f700-e69d-11e9-8f99-cbc3ee494e81.png)

Güle güle kullanın :) Projelerinizdeki ekran görüntülerini bizimle paylaşmaktan çekinmeyin, nasıl güzellikler ortaya çıkarttığınızı gerçekten merak ediyoruz ;)
