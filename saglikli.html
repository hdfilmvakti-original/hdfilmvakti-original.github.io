<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Yeşilay - Günün Sağlıklı Aktivitesi</title>
    <style>
        /* Klasik, sade ve modern olmayan eski web stili */
        * {
            box-sizing: border-box;
        }

        body {
            background-color: #000000;
            color: #ffffff;
            font-family: "Times New Roman", Times, serif;
            margin: 0;
            padding: 20px;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
        }

        .ana-kutu {
            border: 2px solid #2e8b57;
            padding: 30px 25px;
            width: 100%;
            max-width: 540px;
            background-color: #000000;
        }

        .logo-alani img {
            max-width: 280px;
            width: 100%;
            height: auto;
            border: 1px solid #333333;
            background-color: #ffffff;
            padding: 4px;
        }

        .baslik {
            font-size: 28px;
            font-weight: bold;
            margin-top: 18px;
            margin-bottom: 8px;
            color: #ffffff;
            letter-spacing: 0.5px;
        }

        .alt-baslik {
            font-size: 15px;
            color: #cccccc;
            margin-bottom: 22px;q
            font-family: Arial, Helvetica, sans-serif;
        }

        /* Klasik yeşil buton */
        .sec-butonu {
            background-color: #008000;
            color: #ffffff;
            font-family: Arial, Helvetica, sans-serif;
            font-size: 18px;
            font-weight: bold;
            padding: 12px 28px;
            border: 3px outset #00b300;
            cursor: pointer;
        }

        .sec-butonu:hover {
            background-color: #006600;
        }

        .sec-butonu:active {
            border-style: inset;
        }

        /* Seçilen aktivitenin gösterildiği klasik çerçeve */
        .sonuc-kutusu {
            margin-top: 25px;
            padding: 18px 16px;
            border: 1px dashed #008000;
            min-height: 85px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            background-color: #080808;
        }

        .sonuc-etiket {
            font-size: 14px;
            color: #99cc99;
            margin-bottom: 8px;
            font-family: Arial, sans-serif;
        }

        .aktivite-adi {
            font-size: 21px;
            font-weight: bold;
            color: #33ff33;
            line-height: 1.4;
        }

        /* Sol alt imza */
        .sol-alt-imza {
            position: fixed;
            bottom: 12px;
            left: 15px;
            font-size: 15px;
            color: #ffffff;
            font-family: "Times New Roman", Times, serif;
            background-color: #000000;
            padding: 2px 6px;
            border: 1px solid #222222;
        }
    </style>
</head>
<body>

    <!-- Ana Klasik Kutu -->
    <div class="ana-kutu">
        <!-- Yeşilay Logosu -->
        <div class="logo-alani">
            <img 
                src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse2.mm.bing.net%2Fth%2Fid%2FOIP.eyUjNEXSs8POzTIeN94JRAHaEL%3Fr%3D0%26pid%3DApi&f=1&ipt=581d5e0e94e33b579dc017f3b368d1dd4ff9a9bf35269e849ba8bd76a9615ef5&ipo=images" 
                alt="Yeşilay Logosu"
                onerror="this.onerror=null; this.src='https://placehold.co/280x110/ffffff/008000?text=YESILAY';"
            >
        </div>

        <!-- Logo Altındaki Başlık ve Alt Başlık -->
        <div class="baslik">Günün Sağlıklı Aktivitesi</div>
        <div class="alt-baslik">Teknoloji ve zararlı alışkanlıklardan uzak, sağlıklı yaşam önerisi</div>

        <!-- Yeşil Buton -->
        <button type="button" class="sec-butonu" onclick="rastgeleAktiviteSec()">
            Aktiviteni seç
        </button>

        <!-- Seçilen Aktivite Gösterim Alanı -->
        <div class="sonuc-kutusu">
            <div class="sonuc-etiket" id="bilgi-yazisi">Sağlıklı bir gün için butona tıkla (100 etkinlik havuzu):</div>
            <div class="aktivite-adi" id="secilen-aktivite">---</div>
        </div>
    </div>

    <!-- Sol Alt İmza -->
    <div class="sol-alt-imza">Demir Daşdemir</div>

    <script>
        // 100 Adet Sağlıklı Aktivite ve Bağımlılıktan Uzak Etkinlik Listesi
        const saglikliAktiviteler = [
            "1. Açık havada 30 dakika tempolu yürüyüş yap",
            "2. Telefonu sessize alıp en az 25 sayfa kitap oku",
            "3. 15 dakika boyunca tüm vücut esneme ve germe hareketleri yap",
            "4. Ekranlardan 1 saat uzaklaşıp kara kalem resim çiz",
            "5. Parkta veya güvenli bir parkurda 30 dakika bisiklet sür",
            "6. Bir arkadaşınla veya aile bireyinle satranç oyna",
            "7. Güne başlarken 10 dakika nefes egzersizi uygula",
            "8. Bugün en az 2,5 litre su içmeyi hedefle",
            "9. Kağıt kalem alarak günlük tut ve hedeflerini yaz",
            "10. Balkondaki veya evdeki bitkilerin bakımını yap, sula",
            "11. 20 dakika ip atla veya evde hafif kardiyo egzersizi yap",
            "12. Ailenle ekran kapalı şekilde sohbet ederek bitki çayı iç",
            "13. Zorluk derecesi yüksek bir Sudoku veya kare bulmaca çöz",
            "14. Yeni bir sağlıklı yemek veya salata tarifi dene",
            "15. Odanı ve çalışma masanı düzenleyip havalandır",
            "16. 30 dakika boyunca doğa sesleri eşliğinde dinlen",
            "17. Uzun zamandır aramadığın bir yakınını sesli arayarak halini sor",
            "18. En az 500 parçalık bir yapboz (puzzle) yapmaya başla",
            "19. Bir enstrüman çalmayı dene veya ritim çalışması yap",
            "20. Mahallendeki bir parka gidip ağaçların altında yürüyüş yap",
            "21. 3 set halinde şınav, mekik ve plank egzersizi yap",
            "22. Eski fotoğraf albümlerine bakarak güzel anıları hatırla",
            "23. Origami sanatı ile kağıttan farklı figürler katla",
            "24. Yerel bir kütüphaneye gidip yeni kitaplar incele",
            "25. Akşam yatmadan 1 saat önce tüm dijital ekranları kapat",
            "26. Bahçeye veya saksıya yeni bir çiçek ya da sebze tohumu ek",
            "27. Sokak hayvanları için kapının önüne su ve mama bırak",
            "28. 20 dakika boyunca dik duruş ve omurga sağlığı egzersizleri yap",
            "29. Sevdiğin bir şiiri ezberle veya kendi şiirini yaz",
            "30. Bir müze, sergi veya tarihi bir mekanı ziyaret et",
            "31. Evde kendi doğal meyve suyunu veya bitki çayını hazırla",
            "32. Kutu oyunları (Scrabble, Tabu, Mangala vb.) oyna",
            "33. 40 dakika boyunca hafif tempoda koşu (jogging) yap",
            "34. Güneş doğuşunu veya gün batımını ekransız şekilde izle",
            "35. Kullanmadığın eşyaları ayırıp ihtiyaç sahiplerine ulaştır",
            "36. El yazını geliştirmek için kaligrafi veya güzel yazı çalışması yap",
            "37. Bir arkadaşına el yazısıyla samimi bir mektup veya kartpostal yaz",
            "38. 15 dakika gözlerini dinlendir ve uzak noktalara odaklan",
            "39. Doğada yürürken farklı yaprak ve taş türlerini incele",
            "40. Haftalık sağlıklı beslenme ve uyku planını kağıda dök",
            "41. Masa tenisi veya badminton oyna",
            "42. Yeni bir yabancı dilde 15 yeni kelime öğrenip deftere yaz",
            "43. Sadece enstrümantal klasik müzik dinleyerek zihnini dinlendir",
            "44. Kendi ellerinle ahşap boyama veya seramik şekillendirme yap",
            "45. Merdiven kullanarak 15 dakika basamak egzersizi yap",
            "46. Evdeki kitaplığı alfabetik veya türlerine göre yeniden düzenle",
            "47. Zeka küpü (Rubik Küp) çözme tekniklerini çalış",
            "48. Bir bilim veya tarih dergisi okuyarak yeni bilgiler edin",
            "49. Sabah erken kalkıp temiz havada 20 dakika kültürfizik yap",
            "50. Dikiş, örgü veya makrome gibi bir el sanatı dene",
            "51. Günün sonunda şükrettiğin 5 güzel şeyi defterine not et",
            "52. Açık alanda basketbol veya voleybol antrenmanı yap",
            "53. Tamamen şekersiz ve paketli gıdasız bir gün geçir",
            "54. Kuş gözlemi yap ve çevrendeki kuş türlerini tanı",
            "55. Hafıza güçlendirme oyunları oyna (kart eşleştirme vb.)",
            "56. Bir gönüllülük projesini araştır ve katılım planı yap",
            "57. Evde doğal malzemelerle (limon, nane, salatalık) detoks suyu yap",
            "58. 25 dakika boyunca boyun ve omuz gevşetme egzersizleri yap",
            "59. Bir hikayenin girişini okuyup devamını kendi hayal gücünle yaz",
            "60. Deniz kenarında, göl kıyısında veya ormanda derin nefes yürüyüşü yap",
            "61. Aile büyüklerinden geçmişe dair bir anı dinle ve not al",
            "62. Denge ve koordinasyon geliştiren tek ayak egzersizleri yap",
            "63. Kendi sağlıklı atıştırmalığını (kuruyemiş ve kuru meyve karışımı) hazırla",
            "64. Bir doğa belgeseli izle ve öğrendiklerini özetle",
            "65. Gökyüzündeki bulutları veya gece yıldızları izleyerek dinlen",
            "66. Sulu boya veya pastel boya ile manzara resmi yap",
            "67. 30 dakika boyunca yüzme antrenmanı yap",
            "68. Evdeki gereksiz kağıt ve plastikleri ayrıştırıp geri dönüşüme at",
            "69. Sesli kitap okuma pratiği yaparak diksiyonunu geliştir",
            "70. Tekerleme söyleyerek konuşma ve artikülasyon egzersizi yap",
            "71. Bir arkadaşınla doğa yürüyüşü (trekking) planla",
            "72. Telefonunu evde bırakıp kısa bir mahalle turu at",
            "73. Kendi ekmek veya tam tahıllı poğaça tarifini mutfakta dene",
            "74. Zihinsel matematik alıştırmaları (kağıt üzerinde dört işlem) çöz",
            "75. Çevrendeki bir parkta çevre temizliğine katkıda bulun",
            "76. 20 dakika boyunca pilates veya mat egzersizi uygula",
            "77. Dünya haritası veya atlas inceleyerek yeni ülkeler keşfet",
            "78. Kendi el emeğinle bir kitap ayracı tasarla",
            "79. Akşam yemeğini televizyon ve telefon olmadan ailenle ye",
            "80. Sabah uyandığında yatağını toplayıp 2 bardak ılık su iç",
            "81. Bir tiyatro oyununa veya canlı müzik dinletisine git",
            "82. Hızlı okuma ve anlama egzersizleri yap",
            "83. Kendi kişisel gelişim hedeflerin için 1 yıllık vizyon panosu çiz",
            "84. Açık havada frizbi veya yakartop oyna",
            "85. Evde teraryum (cam fanusta mini bahçe) oluştur",
            "86. Tüm bildirimleri kapatıp 2 saatlik tam odaklanma süresi uygula",
            "87. Bir fidan dikme kampanyasına katıl veya tohum topu hazırla",
            "88. Türk zeka ve strateji oyunu olan Mangala oyna",
            "89. Beden dili ve etkili iletişim üzerine bir kitap bölümü oku",
            "90. 30 dakika boyunca hafif tempoda dans et",
            "91. Kendi sağlıklı kahvaltı tabağını özenle hazırla",
            "92. Tarihi bir roman okumaya başla",
            "93. Soğuk-ılık duş ile kan dolaşımını canlandır",
            "94. Bir atasözü veya deyimin hikayesini araştırıp öğren",
            "95. Evde dambıl veya su şişeleriyle 20 dakika kol-omuz çalış",
            "96. Sevdiğin bir arkadaşına sürpriz bir teşekkür notu hazırla",
            "97. Gece uykusu için odanı tamamen karanlık ve serin hale getir",
            "98. Doğadaki geometrik desenleri (kozalak, yaprak damarı) incele",
            "99. 15 dakika boyunca sessizce oturup sadece düşüncelerini gözlemle",
            "100. Yarın için yapacağın 3 sağlıklı aktiviteyi şimdiden planla"
        ];

        let sonSecilenIndex = -1;

        function rastgeleAktiviteSec() {
            let yeniIndex;
            // Üst üste aynı aktivitenin gelmemesi için kontrol
            do {
                yeniIndex = Math.floor(Math.random() * saglikliAktiviteler.length);
            } while (yeniIndex === sonSecilenIndex && saglikliAktiviteler.length > 1);

            sonSecilenIndex = yeniIndex;
            const aktivite = saglikliAktiviteler[yeniIndex];

            document.getElementById("bilgi-yazisi").textContent = "Bugün senin için seçilen sağlıklı aktivite:";
            document.getElementById("secilen-aktivite").textContent = aktivite;
        }
    </script>
</body>
</html>
