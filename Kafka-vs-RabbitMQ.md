Genel Özellikler ;

*Sistemler arası veri transferini saglar.
*Birden fazla kaynak ve hedefin oldugu sistemlerde ; verilerin nasıl aktarılacagı(TCP, HTTP, FTP, JDBC, REST, SOAP) devamında verilerin nası parse edileceği (JSON, CSV, XML, Avro, Thrift) gibi konularda sistemsel yogunlugu azaltır.
*Sistemlerin birbiri ile bağımlılıgını azaltır.
*Dağıtık (distrubuted) bir veri akış (streaming) platformudur. 

Kafka ile RabbitMQ Arasındaki Fark Nedir?

*Kafka ve RabbitMQ, akış işlemede kullanabileceğiniz mesaj kuyruğu sistemleridir. 

*Veri akışı, yüksek hızlı işleme gerektiren yüksek hacimli, sürekli, artımlı verilerdir. 
Örneğin, sıcaklık veya hava basıncındaki gerçek zamanlı değişiklikleri gözlemlemek için 
sürekli olarak toplamanız ve işlemeniz gereken ortamla ilgili sensör verileri olabilir. 

*RabbitMQ, işlenmek üzere farklı hedeflere yönlendirmek için birden fazla kaynaktan akış 
verilerini toplayan dağıtılmış bir mesaj aracısıdır. Apache Kafka, gerçek zamanlı veri 
hatları ve akış uygulamaları oluşturmaya yönelik açık kaynaklı bir platformdur. 

*Kafka, RabbitMQ'dan daha fazla yeteneklere sahip, yüksek oranda ölçeklenebilir, 
hata kaldırır ve dayanıklı bir mesajlaşma sistemi sağlar.

Mimari farklılıklar: Kafka ve RabbitMQ
RabbitMQ ve Apache Kafka, üreticilerin tüketicilere mesaj göndermesine izin verir. 
Üreticiler bilgi yayınlayan uygulamalardır, tüketiciler ise bilgilere abone olan ve işleyen uygulamalardır.

Üreticiler ve tüketiciler RabbitMQ ve Kafka’da etkileşime farklı girer. 
RabbitMQ’da, üretici mesajı gönderir ve amaçlanan tüketiciye ulaşıp ulaşmadığını izler. 
Diğer yandan, Kafka üreticileri, tüketicilerin bunları alıp almadığına bakılmaksızın sıraya mesajlar yayınlar.

RabbitMQ’yu posta alan ve amaçlanan alıcılara teslim eden bir postane olarak düşünebilirsiniz.. 
Kafka ise, üreticilerin yayınladıkları mesajları raflarda farklı türlere göre düzenleyen bir kütüphaneye benzer. 
Ardından, tüketiciler ilgili raflardaki mesajları okur ve ne okuduklarını hatırlar. 

RabbitMQ mimari yaklaşımı
Bir RabbitMQ aracısı, aşağıdaki bileşenlerle düşük gecikme süresi ve karmaşık mesaj dağıtımlarına olanak tanır:

**Alışveriş, üreticiden mesajlar alır ve nereye yönlendirilmesi gerektiğini belirler
**Kuyruk, bir aracıdan mesajlar alan ve bunları tüketicilere gönderen depolamadır
**Bağlama, bir alışverişi ve bir aracıyı birbirine bağlayan bir yoldur
**RabbitMQ'da yönlendirme anahtarı, mesajları bir alışverişten belirli bir 
kuyruğa yönlendirmek için kullanılan bir mesaj öz niteliğidir. 
**Bir üretici bir alışverişe mesaj gönderdiğinde, mesajın bir parçası olarak bir yönlendirme anahtarı içerir. 
Alışveriş daha sonra mesajın hangi kuyruğa teslim edilmesi gerektiğini belirlemek için bu yönlendirme anahtarını kullanır.

Kafka mimari yaklaşımı
Kafka kümesi, daha karmaşık bir mimariyle yüksek aktarım hızına sahip akış etkinliği işleme sağlar. 
Bunlar bazı önemli Kafka bileşenleridir:

*Kafka aracısı, üreticilerin tüketicilere veri akışı yapmasına olanak tanıyan bir Kafka sunucusudur. 
*Kafka aracısı konuları ve ilgili bölümlerini içerir. 
*Konu, bir Kafka aracısındaki benzer verileri gruplandıran veri depolamadır. 
*Bölüm, tüketicilerin abone olduğu bir konu içinde daha küçük veri depolamadır. 
*ZooKeeper hataya dayanıklı akış sağlamak için Kafka kümeleri ve bölümlerini yöneten özel bir yazılımdır. 
*ZooKeeper yakın zamanda Apache Kafka Raft (KRaft) protokolü ile değiştirildi.
**Kafka'daki üreticiler her mesaj için bir mesaj anahtarı atar. Ardından, Kafka aracısı mesajı söz konusu 
konunun önde gelen bölümünde saklar. 
**KRaft protokolü, önde gelen bölümü belirlemek için konsensüs algoritmaları kullanır.

Kafka ve RabbitMQ mesajlaşmayı nasıl farklı şekilde ele alır??
RabbitMQ ve Apache Kafka, verileri üreticilerden tüketicilere farklı şekillerde taşır. 
RabbitMQ, uçtan uca mesaj teslimatına öncelik veren genel amaçlı bir mesaj aracısıdır. 
Kafka, sürekli büyük verilerin gerçek zamanlı alışverişini destekleyen dağıtılmış bir etkinlik akışı platformudur.

RabbitMQ ve Kafka farklı kullanım durumları için tasarlanmıştır, bu yüzden mesajlaşmayı farklı şekilde ele alırlar. 
Şimdi, bazı özel farklılıkları tartışalım.

***Mesaj tüketimi:
RabbitMQ’da, aracı tüketicilerin mesajı almasını sağlar. 
Tüketici uygulaması pasif bir rol üstlenir ve RabbitMQ aracısının mesajı sıraya itmesini bekler. 
Örneğin, bir bankacılık uygulaması, merkezi işlem işleme yazılımından gelen SMS uyarılarını bekleyebilir.

Fakat, Kafka tüketicileri bilgileri okuma ve izleme konusunda daha proaktiftir Mesajlar fiziksel günlük dosyalarına eklendikçe, 
Kafka tüketicileri okudukları son mesajı takip eder ve ofset izleyicilerini buna göre günceller. 
Ofset izleyici, bir mesajı okuduktan sonra artan bir sayaçtır. Kafka ile, üretici tüketiciler tarafından mesaj alımından haberdar değildir. 

***Mesaj önceliği:
RabbitMQ aracıları, üretici yazılımının öncelik kuyruğunu kullanarak belirli mesajları yükseltmesine izin verir. 
Aracı, mesajları ilk giren ilk çıkar sırasıyla göndermek yerine, daha öncelikli mesajları normal mesajlardan önce işler. 
Örneğin, bir perakende uygulaması satış işlemlerini her saat sıraya alabilir. 
Ancak, sistem yöneticisi öncelikli bir yedekleme veritabanı mesajı verirse, aracı hemen gönderir.

RabbitMQ'dan farklı olarak Apache Kafka öncelik sıralarını desteklemez. Tüm mesajları kendi bölümlerine dağıtırken eşit olarak değerlendirir. 

***Mesaj sıralaması:
RabbitMQ iletileri belirli bir sırayla gönderir ve sıraya alır.
Sistemde daha yüksek öncelikli bir mesaj sıraya alınmadıkça, tüketiciler mesajları gönderildikleri sırayla alırlar.

Bu arada, Kafka, mesajları sıraya almak için konuları ve bölümleri kullanır.
Bir üretici bir mesaj gönderdiğinde, belirli bir konuya ve bölüme girer. 
Kafka doğrudan üretici-tüketici alışverişlerini desteklemediğinden, tüketici bölümden farklı bir sırayla mesaj alır. 

***Mesaj silme:
RabbitMQ aracısı mesajı hedef sıraya yönlendirir. Okunduktan sonra, 
tüketici aracıya bir onay (ACK) yanıtı gönderir ve ardından aracı mesajı sıradan siler.

RabbitMQ'dan farklı olarak, Apache Kafka, mesajı saklama süresi sona erene kadar saklanan bir günlük dosyasına ekler. 
Bu şekilde, tüketiciler akışlı verileri öngörülen süre içinde istedikleri zaman yeniden işleyebilir.

