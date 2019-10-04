# Kurulum
Bu kütüphaneyi kurmadan önce, ihtiyaç duyulan diğer kütüphaneleri kurmak ve kütüphane yolunu IDE'ye tanıtmak gerekir. Sırasıyla bu adımları anlatalım.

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
3. **Directories** Grubundaki **Library Path** satırının sağındaki 3 nokta butonuna basın.
4. **Directories** penceresindeki **Greyed items denote invalid path.** satırının sağındaki **Klasör** butonuna basın.
5. **Klasör Seçim** penceresi çıkacaktır. Bu pencerede "daha önceden not ettiğiniz klasörlerdeki" **sources** alt klasörlerini bulun ve **Klasör Seç** butonuna basın. Pencere kapanıp bir önceki pencereye geçiş yapılacak. 
6. **Directories** Penceresindeki **ADD** butonu aktif hale gelecektir. (Eğer seçtiğiniz klasör listede yok ise!)
7. Hem **Graphics32\Sources**, hem **GR32PNG**, hem de **Graphics32_RBC\Sources** klasörlerini listeye eklemek için 4. ve 5. adımları tekrarlayın.
8. **OK** butonuna basarak **Directories** penceresini kapatın.
9. **OK** butonuna basarak **Options** penceresini kapatın.

### Graphics32 Kütüphanesinin Kurulması

Bunun için aşağıdaki linkteki talimatları uygulayın;

> https://graphics32.github.io/Docs/Installation.htm

Veya özet olarak aşağıdaki adımları izleyin; (Delphi 10.2 için olan sürümü örnek olarak kullandım)

1. GR32_D.dproj dosyasını açın
2. Project Manager penceresinde GR32 grup projesine sağ tıklayıp "Build All" komutunu verin.
3. Project Manager penceresinde GR32 grup projesine sağ tıklayıp "Compile All" komutunu verin.
4. Project Manager penceresinde GR32_DRX2.bpl paketine sağ tıklayıp **Install** butonuna basın.
5. File menüsünden Close All komutunu verin.
