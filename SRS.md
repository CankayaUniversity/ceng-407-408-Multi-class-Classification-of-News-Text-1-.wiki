Use case functions:

* Manage repositories (repos)
1. Add a document repository (repo)
2. Delete a repo
3. Browse a repo
* Manage models
1. Train a model (using a repo)
2. Browse models
3. Delete model
* Classify a document (using a model)

Yukarıda her satır bir bubble olacak. * olanlar ana işlevler. Altlarındaki işlevler (1,2,3) include ile bağlanacak ana işleve (onlar da bir işlev).

Açıklamak gerekirse, sisteme dokümanların klasörlerini (repo) veriyorsunuz. Bir repo kullanarak (ve bir yöntem seçerek) model oluşturuyorsunuz. Birden fazla model olabilir sistemde aynı repo'dan üretilmiş. Bir modeli kullanarak verilen bir dokümanı sınıflandırıyorsunuz (multi-label). Tekrar toplanalım ve size bunları tekrar açıklayayım. (ED)