PostgreSQL bloglarındaki içeriklerde, PostgreSQL sunucu parametrelerini (https://postgresqlco.nf/doc/en/param/) aratıp (web crawling), eşleşiyorsa parametreyi, blog başlığını ve blog bağlantısını bir postgresql tablosunda json dokümanı olarak saklayacak ve bunu bir rest api olarak sunacak 2 modüllü bir uygulamaya ihtiyaç vardır. Uygulama https://postgresqlco.nf/ içerisinde kullanılmak üzere istenmektedir.


* Uygulamanın ilk modülü zamanlı bir yığın işlemi (batch job) olarak çalışacaktır.


* web servisle birlikte ayağa kalkması ve dbden verilen parametrelere göre zamanlı çalışacaktır.


* Toplanan veride PostgreSQL parametresi ve bağlantı adresi birlikte unique olarak tabloya kaydedilecektir.


* 2. modülde, VT içeriğini web hizmeti olarak sunmak için bir rest web servisi geliştirilecektir.


* Parametre olarak postgresql server parametresini alacak ve json dokümanı olarak blog başlığı ve blog bağlantısını dönecektir.


* Web servisinde jwt ile kimlik doğrulama olacaktır. jwt, web servisini kullanacak her bir kullanıcı için ayrı bir tabloda tutulacaktır.


* Uygulama istenilen programlama dilinde yazılabilir.


* clean code prensiplerine uyularak yazılması beklenmektedir.