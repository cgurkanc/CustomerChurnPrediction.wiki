# Proje Açıklaması
Bu proje, telekomünikasyon şirketlerindeki müşteri ayrılma (churn) tahminlerini yapmak için kullanılan bir modeli içerir. Model, müşteri davranışlarını analiz ederek hangi müşterilerin hizmeti terk etme ihtimalinin yüksek olduğunu belirlemeye çalışır.

# Kurulum
Proje kurulum talimatları içermektedir.(Örnek olarak requirements) 

Dockerfile - build-docker.yaml dosyalarının kurulumuna dair bilgi içerebilir.
deploy-gke.yaml dosyalarının kubernetes deployment kurulumuna bilgi içermelidir.

# Kullanılan Teknolojiler
Python
Jupyter Notebook
Scikit-learn kütüphaneleri


# Dataset
Bu projemde kullandığım dataseti 'WA_Fn-UseC_-Telco-Customer-Churn.csv'.


# Model Geliştirme ve Analiz
Hem jupyter hem de pycharm üzerinden ilgili veri setinde EDA, Veri Önişleme, Özellik çıkarımı ve modelleme işlemleri yapıldı.

# Sonuç Değerlendirme
5 farklı ML modeli uygulandı. Sınıflandırmaya dayalı olarak bir tahmin modeli geliştirildi.
Dengesiz bir veri seti olduğundan dolayı SMOTE modeline bağlı olarak dengeleme yapıldı ve modellerin tahmin başarısı daha kararlı bir yapıda oluştu.
