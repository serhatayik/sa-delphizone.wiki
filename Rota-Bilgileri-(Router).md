
	Method -------- YOL			Tanım  
	GET		/		MongoDB'den gelen verilere göre resimleri anasayfada listeler
	GET		/View/ID:	Id'si üzerinden gelen veriyi görüntüler
	GET		/ID:		Id ile gelen veriyi güncelleme için yeni bir sayfada çağırır.
	GET		/addOrEdit	Yeni resim için boş bir form çağırır.
	GET		/list		Tablo olarak tüm verileri görüntüleyen bir sayfa çağırır.
	GET		/delete/ID	Id ile eşleşen kayıtı siler
	POST		/addOrEdit/ID:	Id ile eşleşen kayıtı güncellemek için post eder.
	POST            /addOrEdit	Yeni resim eklememiz için bir form/data verisi post eder
	PUT		/addOrEdit/ID:  api desteği olarak eklendi. 
	DELETE 		/delete/ID:  	api desteği olarak eklendi. 