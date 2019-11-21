### 1- Repositoryi klonla
`git clone https://github.com/mutcato/shortmessage.git`

### 2- Gerekli modülleri yükle
`pip install -r requirements.txt`

### 3- bit.ly hesabı oluştur. Sonra aşağıdaki yolu izleyerek access tokeni kopyala
`Click Settings on top right > Settings > Advanced Settings > API Support > User settings > Type your password and click Generate Token > Copy that token`

### 4- proje klasörüne .env isminde bir dosya oluştur.
Bu dosya tek bir satır koddan oluşacak. bit.ly den kopyaladığın access tokeni buraya yapıştuır.
`access_token=fd***************1d`

### 5- Bu [readme](https://github.com/mutcato/AutoLoginTest) dosyasındaki 1-5 yönergelerini izleyerek bir google app oluştur. Oluşturulan json dosyasını proje klasörüne indir. Daha basit bir isim ver. Mesela: googlecredentials.json

### 6- doc.google.com adresinde bir sheet dosyası oluştur. Bu dosyaya bir isim ver. Sol üstteki paylaş butonuna bas. sheet dosyasını googlecredentials.json dosyasının içindeki email adresi ile paylaş.

### 7- Tablonun ilk satırına sırası ile tel,shortened-video-url,sent,clicked kolon isimlerini verin.

### 8- settings.py dosyasındaki ilgili kısımları değiştir.

### 9- 
`python shortener.py`

### 10-
Önce text kolonundaki hücreleri doldur. Sonra da
`python post.py`

### 11-
Tıklamaları saydırmak için de
`python count_clicks.py`