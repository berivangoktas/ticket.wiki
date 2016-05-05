	MALTA MAĞAZA AÇILIŞI
Canlı ortamda malta mağaza açılışları tamamen CRM üzerinden yapılmaktadır ( Test ortamında bu işlem yine curl istekleriyle yapılabilmektedir. ). Web sitesi üzerinden emlak, motosiklet, kiralık araç ve vasıta mağazası açmaya çalışan kullanıcılar iletişim bilgilerini bırakacakları bir form ile karşılaşırlar. Kullanıcılar bu formu doldurduktan sonra satış ekibimiz bu kullanıcılarımıza ulaşıp mağaza açılış işlemlerini gerçekleştirirler.


         MLP MAĞAZA UPGRADE
Mlp mağazaları için mağaza upgrade işlemi mlp normal mağazadan mlp süper mağazaya geçerek paket yükseltme işlemidir. Malta mağazaları için de bu işlem vardır ve Malta Mağazaları Genel Özellikleri > Upgrade başlığı altında anlatılmıştır. Bir mlp mağazası ile login olduktan sonra Mağaza Yönetimi > Mağaza Bilgileri sekmesine tıklanılır ve Şekil 1.3 görüldüğü gibi “Hemen Süper Mağaza Yap ” butonuna tıklanılır ve ödeme sayfasına yönlenilir.Ödeme doğru bir şekilde tamamlandıktan sonra success sayfasına yönlenir ve kullanıcı daha gelişmiş özelliklere ( daha fazla ilan verebilme, daha fazla fotoğraf yükleyebilme, ücretsiz dopingler ) sahip olan süper mağaza statüsüne geçmiş olur.
Upgrade işlemi, mevcut paketinin kendisine yetmeyeceğini düşünen müşterilerimizin, sahibinden.com u arayarak aynı lokasyonda daha fazla ilan hakkına sahip bir pakete geçiş yapmasıdır. CRM üzerinden, generator ekranından, mağazası olan kullanıcılar için link üretildiği zaman, bu linkte fırsat türünden mağaza yükseltme seçilip, kullanıcının paketini yükseltebileceği öneriler sunulur.

      TAAHHÜTLÜ VE TAAHHÜTSÜZ MAĞAZALAR
Kurumsal üyelik sisteminde her paketin taahhütlü ve taahhütsüz olmak üzere iki türü vardır. Bir yere ait taahhütlü paketin id sinin bir fazlası, o yerin taahhütsüz paketinin id sidir. Adından da anlaşılacağı üzere taahhütlü paketlerde kullanıcılar bir yıl boyunca mağazalarını kullanma sözü vererek, üyeliklerini daha ucuza kullanabilmektedirler. Taahhütlü paket sahibi üyelerimiz süre dolmadan üyeliklerini sonlandırmak istediklerinde,  kullandıkları indirimlerin toplamı, cayma bedeli olarak faturalarına yansıtılır. 

 	MALTA MAĞAZALARININ GENEL ÖZELLİKLERİ

Malta emlak mağazaları Türkiye'nin heryerinde ilan verebilirler, herhangi bir il sınırlaması yoktur. Ancak fiyatlandırma açısından Türkiye 4 ayrı bölgeye ayrılmıştır. Kullanıcılar default adreslerindeki ilin bulunduğu bölgeye göre malta paketlerini daha ucuz ya da daha pahalı bir fiyata satın alabilirler.
Mlp emlak mağazalarına verilen ücretsiz güncelim malta emlak mağazalarına da verildiği için bu kullanıcılara hediye güncelim dopingi verilmez.
Malta emlak mağazalarında vasıta mağazalarından farklı olarak, ilan verme ikinci adımda konum alanına da frozen field kuralı uygulanmaktadır.
Emlak paketleri tüm Türkiye için tanımlanmış olduğundan dolayı, ilan verme, düzenleme, yayına alma adımlarında “mevcut paketin sınırları içerisinde mi” kontrolü yapılmaz.
Emlak mağazalarına tüm Türkiye de ilan verebildiklerinden dolayı ek paket satışı yapılmaz, sadece upgrade ve downgrade işlemleri yapılabilir.



       MAĞAZA DOWNGRADE İŞLEMİ

Downgrade işlemi, müşterinin paketinin fiyatının veya ilan limitinin fazla olduğunu düşündüğü durumda aynı lokasyonda daha düşük ilan limitinin olduğu bir pakete geçiş işlemi yapmasıdır. Bu işlemi yapmak için yine müşteri hizmetlerini arayıp, işlemin  CRM üzerinden yapılmasını sağlamalıdır.
CRM üzerinden, generator ekranından, mağazası olan kullanıcılar için link üretildiği zaman, bu linkte fırsat türünden mağaza düşürme seçilip, kullanıcının paketini düşürebileceği öneriler sunulur. Bu önerileri test ortamında görmek için “curl -XGET http://testbox:7082/sahibinden-ral/rest/storePackets/suggestion/DOWNGRADE?userId=18919167&productId=2600189” isteğini yapmak yeterlidir.
Mağaza downgrade işlemi sadece kullanıcının downgrade etmek istediği paketin iki alt paketine göre kadar yapılabilir. Yani sahibinden.com da var olan ilan paketleri 5, 10, 15, 25, 35... diye devam ederken, 35 lik ilan paketine sahip bir kullanıcı sadece 15 ve 25 lik ilan paketlerine geçiş işlemi yapabilir.
Mağaza limit düşürme işleminde kullanıcının mevcut paketi taahhütlü ise, taahhütsüz bir pakete geçişine izin verilmez.
Ödeme günü gelmiş ama ödenmemiş faturası olan müşteriler bu hizmetten yararlanamazlar.
Upgrade işleminden farklı olarak downgrade işlemi sadece dönem sonu yapılabilir. Aşağıdaki json da bulunan “ executionTime” parametresi ne olursa olsun, downgrade işlemi fatura kesildiği anda gerçekleşir. Yani kullanıcı faturası kesilene kadar mevcut paketini kullanmaya devam eder.
Test ortamında downgrade işlemini CRM ortamı olmadan yapmak için “http://testbox:7082/sahibinden-ral/rest/packetChangeRequest/DOWNGRADE_PACKET” resource una aşağıdaki json ı “POST” isteğiyle göndermek yeterlidir.

    EK PAKET SATIN ALMA

Emlak harici malta mağazalarında, ilan paketinin olduğu ilin dışındaki herhangi bir ilde ilan girişi yapmak isteyen müşterilerimizin o il için de bir paket alması gerekmektedir.
CRM üzerinden, generator ekranından, mağazası olan kullanıcılar için link üretildiği zaman, bu linkte fırsat türünden yeni paket  seçilip, kullanıcının alabileceği yeni paketler için öneriler sunulur ve bunlardan biri seçilip onaylanarak işlemin yapılması sağlanır.
Ek paket satın alma işlemini  CRM in olmadığı test ortamında yapmak için http://testbox:7082/sahibinden-ral/rest/packetChangeRequest/NEW_PACKET resource una aşağıdaki json ı POST isteğiyle göndermek yeterlidir.

	E-FATURA

Kağıt faturanın gönderilmesi, saklanması ve kağıt israfı göz önüne alınıp, kurumsal şirketlerin büyük çoğunluğu e-fatura kullanmaktadır.
E-fatura isteyen kullanıcılar, bunu bana özel hesabından belirttikleri durumda, fatura kesildiğinde, faturaları mail hesaplarına pdf formatında gönderilir, ayrıca bana özel hesaplarında her zaman indirebilmeleri için de bulunur.



 