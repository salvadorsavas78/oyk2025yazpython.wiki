Welcome to the oyk2025yazpython wiki!
kullanilan_kuponlar = set() # kullanılan kuponları saklıyoruz (küme olduğu için aynı kuponu tekrar kaydetmez)
while True:
    kupon = input("Kupon : ").strip()

    if kupon.lower() == "cikis": # çıkış yapmak için
        print("Güle Güle")
        break

#geçerli bir kupon mu?
    if len(kupon) == 8 and kupon[-2:].isdigit(): # kupon tam 8 haneli olmalı ve son iki hanesi sayı olmalı
        if kupon in kullanilan_kuponlar: # kupon kullanılan_kuponların rapoların içinde mi kontrol ediliyor
            print("Bu kupon kullanıldı dikkat et!")
        else:
            print("Geçerli kupon kullanıldı. Ona göre tekrar kontrol et")
            kullanilan_kuponlar.add(kupon)
    else:
            print("Geçersiz bir kupon girdiniz. Yeniden tekrar deneyiniz!")
# yani yukarıdaki program ile 8 haneli ve son iki hanesi sayı olan bir kupon kontrolü yapıyoruz.
# istediğimiz kriterlere uygun bir kupon olmadığında geçersiz olduğunu söylüyoruz.
#çıkış ile programdan çıkış yapıyoruz.
#[]köşeli parantez aralığındaki elemanlar