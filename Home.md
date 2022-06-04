# Amazon-AWS-Putty-kullanimi wiki!

Ilk önce Putty programini indiriyoruz ve kuruyoruz: https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.77-installer.msi

Putty kurulunca yaninda ek olarak puttygen.exe de ayni dizine kurulmus olacak. Bu program birazdan lazim olacak.

![image](https://user-images.githubusercontent.com/62426828/172019903-d7ef198b-457d-47cb-80a1-f4d4ebfe9df8.png)


Amazonda bir sanal makina kurarken bizden yeni bir key olusturmamizi istiyordu (örn: awsdosya.pem) ve bunu bilgisayarimiza indirmistik. Bu dosyayi ayrica aws sayfasinda "Network Security" altinda "Key pairs" e tiklayinca da görebiliriz.

![image](https://user-images.githubusercontent.com/62426828/172020098-4e16d790-67a7-44ea-8fdd-50862e60f6e1.png)

Putty ile baglanti kurmak icin bu dosyaya ihtiyacimiz var ama putty normalde *.pem formatini desteklemiyor onun icin bu dosyayi *.ppk formatina cevirmemiz lazim, bunu da puttygen yapacak.

Windowsta arama kismina **puttygen** yazip programi aciyoruz.

![image](https://user-images.githubusercontent.com/62426828/172020228-170cf13f-987d-4633-9d70-58928d6ac576.png)


Ana ekranda sifreleme olarak "**RSA**" ve "**2048**" Bit secili olacak. Daha sonra Load kismindan pem dosyasinin oldugu yere gidip dosyayi acacagiz ama standart olarak puttygen *.ppk dosyasi acmak isteyecek o yüzden "File Name" kisminda "All Files" seciyoruz ve daha sonra da bizim örnek "**awsdosya.pem**" dosyasini aciyoruz. 

![image](https://user-images.githubusercontent.com/62426828/172020343-e9c346f6-0f54-456a-93fa-793c2d79f26c.png)


Dosyayi acinca hemen su sekilde bir ekran gelecek:


![image](https://user-images.githubusercontent.com/62426828/172020492-480b5fd6-1c85-48be-af12-6c4983d789e6.png)


Buna ok diyoruz ve "**key passphrase**" kismina kendimizin belirledigi bir sifreyi iki kez giriyoruz. Bu sifreyi ilk baglanti kurarken soracak o yüzden unutmayin. Orda "save private key" tusuna basip önceki dosya ile ayni isimde ama uzantisi ppk olacak sekilde kayit ediyoruz (awsdosya.ppk)


![image](https://user-images.githubusercontent.com/62426828/172020543-8cf5cfb0-4de5-4f64-9019-ae82f1108709.png)


Artik key dosyamiz hazir simdi de putty icinde baglanti ayarlarini yapiyoruz. Baglanti icin hostname (IP de olur) ve kullanici adi lazim, bunlari gidip amazon sayfamizdan alacagiz. 
Amazondaki kendi sunucuzu secip ordan connect yapiyoruz ve ortadaki "SSH Client" e tikliyoruz. Burada gerekli bilgiler var:


![image](https://user-images.githubusercontent.com/62426828/172020976-36d97ab3-97cc-4756-ba84-91f123ee8b4f.png)


Bize gerekli olan kisim Example da yaziyor ordan alacagiz, herkesin kendi isim ve sunucu adresi orda kendine göre cikacak:

 `ubuntu@ec2-3-120-122-9.eu-central-1.compute.amazonaws.com`

Bunu alip degistirmeden putty de host kismina yaziyoruz ve altta bir isim verip "Saved Sessions" kisminda save yapiyoruz. 


![image](https://user-images.githubusercontent.com/62426828/172021094-ccea0732-b9ec-4728-85bd-25ac75f87422.png)


Daha sonra solda "Connection" ve altinda "Auth" kismina tikliyoruz:


![image](https://user-images.githubusercontent.com/62426828/172021223-672886f4-74f9-4b0b-aca8-6d0650d84fbe.png)


Burdan browse yapip daha önceden olusturdugumuz ppk (awsdosya.ppk) dosyasini seciyoruz.

![image](https://user-images.githubusercontent.com/62426828/172021638-de4a8c60-2b8f-4e91-ad59-8b6a26d911e2.png)


Daha sonra da open:

![image](https://user-images.githubusercontent.com/62426828/172021322-38b9e0a1-d892-4cd3-a143-a46351339bfe.png)


Eveet icerdeyiz :)
