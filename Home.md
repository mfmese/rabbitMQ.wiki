# Nedir?
* Mesaj kuyruğu sistemidir.
* Publish ve Subscribe mantığı üzerine çalışmaktadır.
* Bir çok yazılım diline destek veren ve bir çok işletim sisteminde çalışan open source bir yazılımdır.
* Kargolama mantığına benzetilebilir. Kargo firmasının kargoyu göndericiden alıp belli bir sıra ile bunu ilgili alıcıya iletmesi gibi.

# Ne için kullanılır?
* Scability(Ölçeklenebilir) bir ortam oluşturmak için kullanılır.
* Anlık yapılmayan (Asenkron) işlemlerde uygulamanın gereksiz response-time maliyetini azaltmak. Aynı zamanda, concurency-process (eşzamanlılık) maliyetini ölçeklendirebilir hale getirmek için kullanılır.
* * RabbitMQ yerine SQL üzerinden kuyruk sistemini geliştirmek istersek
* * * RDBMS üzerinde yoğun transaction trafiği oluşturmuş oluruz.
* * * RDBMS (Relational Database) üzerinde hem queue eklerken hemde tüketirken yoğun transactionlara sebep olunacağı için ölçeklendirilebilirlik (scability) pek söz konusu olmaz.
* * * Maintanance ve performans sorunları da ortaya çıkar.


# Terimler?
* Publisher: kuyruğa mesaj gönderen uygulama
* Consumer: Kuyruktağı mesajı dinleyen uygulama
* Queue: Mesajların RabbitMQ tarafından eklendiği kuyruk
* Exchange: Routing Key'e göre mesajı ilgili Queue'ye yönlendirmek.
* ExchangeType: Mesajın Routing Key'e göre hangi Queue'ye nasıl yönlendirileceğini belirtir.

# Kurulumu
* erlang dilinde geliştirme yapldığı için bu dil kurulmalıdır. http://www.erlang.org/downloads
* Ortam değişkenlerinde aşağıdaki şekilde yeni değişkenler tanımlanmalıdır.
* * RABBITMQ_BASE : c:/RabbitMQ
* * RABBITMQ_NODENAME: bilgisayar adınız olmalı ve türkçe karakter içermemelidir.
* rabbitMQ kurulmalıdır. http://www.rabbitmq.com/install-windows.html
* command prompt açılır ve path:  C:\Program Files\RabbitMQ Server\rabbitmq_server-3.6.0\sbin gidilir.
* rabbitmq-plugins enable rabbitmq_management komutu çalıştırılarak pluginler enable edilir.
* http://localhost:15672  portu ile ilgili ekrana ulaşılır.

